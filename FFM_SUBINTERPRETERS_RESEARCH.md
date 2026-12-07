# jpy FFM and CPython sub-interpreters

Research note, 2026-10-07. Branch `worktree-ffm-prototype`. Code references were taken at commit 78bb283; class names were updated after the 2026-10-07 rename (`Slots` is now `PyTypeSlotUpcalls`, `JTypes` `JavaTypeRegistry`, `JObjects` `JavaObjectRegistry`, `PyObjects` `JpyJavaApiAccess`). Line numbers still refer to 78bb283.

## Short answer

The FFM jpy makes sub-interpreter support easier, but it does not get it for free. The hard C-extension work is already done or not needed. The `jpy` module is pure Python, so it loads in any interpreter (tested). The Java types are heap types, made with `PyType_FromMetaclass`. The rest is still to do, and it is the same work the JNI jpy would need. Java threads pick an interpreter through `PyGILState_Ensure`, which always uses the main interpreter (tested). `org.jpy.PyObject` carries no interpreter. All bridge state sits in process-wide static fields. Two blockers are outside jpy. First, sub-interpreters are not a security boundary. Second, numpy, pandas and pyarrow do not load in isolated (own-GIL) sub-interpreters (tested), and Deephaven's Python package imports numpy and pandas. For Deephaven, separate Python processes (for security) and free-threaded Python (for parallelism) meet the stated goals better than sub-interpreters.

## 1. CPython facts

### Timeline

| | 3.12 | 3.13 | 3.14 |
|---|---|---|---|
| Per-interpreter GIL ([PEP 684](https://peps.python.org/pep-0684/)) | yes, C API only (`Py_NewInterpreterFromConfig`, `PyInterpreterConfig_OWN_GIL`) | yes | yes |
| Python API | private `_xxsubinterpreters` | private `_interpreters` | public [`concurrent.interpreters`](https://docs.python.org/3.14/library/concurrent.interpreters.html) ([PEP 734](https://peps.python.org/pep-0734/)), plus `_interpreters` |
| Stdlib isolated ([PEP 687](https://peps.python.org/pep-0687/)) | mostly. `_ctypes` is broken in sub-interpreters (tested, see 4) | yes, `ctypes` works | yes |
| Free-threaded build | no | yes (3.13t, experimental) | yes (3.14t, supported) |

[PEP 554](https://peps.python.org/pep-0554/) (a stdlib `interpreters` module) was superseded by PEP 734. [PEP 489](https://peps.python.org/pep-0489/) defines multi-phase init. [PEP 630](https://peps.python.org/pep-0630/) explains how to isolate an extension: module state instead of globals, and heap types instead of static types. Python 3.12 also added the `Py_mod_multiple_interpreters` slot. With it, a module declares itself not supported, supported, or supported with its own GIL.

### Configs

`PyInterpreterConfig` controls each sub-interpreter ([C API: Multiple interpreters](https://docs.python.org/3.14/c-api/subinterpreters.html)). I printed `_interpreters.new_config()` on each build:

| field | `isolated` (default of `concurrent.interpreters.create()`) | `legacy` (`Py_NewInterpreter`) |
|---|---|---|
| `gil` | `own` | `shared` |
| `use_main_obmalloc` | False | True |
| `check_multi_interp_extensions` | True | False on 3.13/3.14. **True on 3.13t/3.14t** |
| `allow_fork` / `allow_exec` | False / False | True / True |
| `allow_threads` / `allow_daemon_threads` | True / False | True / True |

The docs set two rules. Own GIL requires `use_main_obmalloc=0`, and `use_main_obmalloc=0` requires `check_multi_interp_extensions=1`. So an own-GIL interpreter refuses single-phase extension modules. On free-threaded builds the legacy config also refuses them (measured above).

Single-phase modules in a legacy sub-interpreter share state with the first interpreter. The docs say the init function is not called again. The new module is filled from a shallow copy of the first module's dict, so "objects in the module's dictionary thus end up shared across (sub-)interpreters".

### Thread states

- `PyGILState_*` cannot target a sub-interpreter. The docs (Bugs and caveats) say these APIs "assume a bijection between Python thread states and OS-level threads, an assumption broken by the presence of sub-interpreters". They add that extensions calling Python from non-Python threads "will probably be broken when using sub-interpreters". On a new thread, `PyGILState_Ensure` creates its thread state in the main interpreter (tested in E3).
- The way to target one interpreter on 3.12 to 3.14: `PyThreadState_New(interp)`, then `PyEval_RestoreThread(ts)` to attach and `PyEval_SaveThread()` to detach, or `PyThreadState_Swap`. Use `PyInterpreterState_Get()` and `PyInterpreterState_GetID()` to identify the current interpreter. `Py_NewInterpreterFromConfig` returns with the new interpreter's thread state attached. With an own GIL, it detaches the caller's thread state.
- [PEP 788](https://peps.python.org/pep-0788/) (Final, Python 3.15) adds `PyThreadState_Ensure(PyInterpreterGuard*)` and `PyThreadState_EnsureFromView`. They attach a foreign thread to a chosen interpreter. The PEP says `PyGILState_Ensure` "can use the wrong (sub)interpreter". Unverified: whether 3.15 has shipped these exact names.

### Objects

- Shared across interpreters: immortal singletons (`None`, `True`, `False`, small ints; [PEP 683](https://peps.python.org/pep-0683/), 3.12), and static builtin types and exceptions (`PyLong_Type`, `PyExc_TypeError`, ...). Since 3.12 these types keep per-interpreter state for their dict and subclasses. So the FFM jpy's cached `Py_None`, `PyExc_*` and `Py*_Type` addresses are valid in every interpreter.
- Per interpreter: everything else. That covers modules, `sys.modules`, heap types, and objects created in that interpreter. With `use_main_obmalloc=0`, each interpreter also has its own allocator. An object must never be used or decref'd from another interpreter.
- Static types defined by an extension (the JNI jpy's `JType_Type` and others) are process-global objects. PEP 630 and PEP 684 require heap types for isolation.

### Free-threaded builds

Sub-interpreters work on 3.13t and 3.14t (tested). There is no GIL, so "own GIL" adds nothing for parallelism. Each interpreter keeps its own modules and objects. The legacy config refuses single-phase modules there.

### Security

Sub-interpreters are not a security boundary. The `concurrent.interpreters` docs say interpreters "can technically never be strictly isolated", and "do not use multiple interpreters in security-sensitive situations". The C API docs give `os.close()` on another interpreter's files as an example. Concretely:

- All interpreters share one address space. `ctypes` imports and works in isolated sub-interpreters on 3.13+ (tested), and it can read and write any memory.
- With jpy there is one JVM per process, so every interpreter can reach every Java class and static field. That includes reflection, `Runtime.exec` (which bypasses `allow_exec=False`), and Deephaven's own engine objects.
- They share the same file descriptors, environment, cwd, signals and process limits.

They do give namespace isolation: separate `sys.modules`, separate module globals, and separate monkeypatching.

## 2. Why the JNI jpy cannot support them

- **Single-phase init with global state.** `src/main/c/jpy_module.c:87-98` declares `PyModuleDef` with `m_size = -1`, which the code's own comment calls state in global variables. `PyInit_jpy` uses `PyModule_Create` (`jpy_module.c:312`). An isolated or own-GIL interpreter refuses it (`check_multi_interp_extensions`). A legacy sub-interpreter gets a shallow copy of the first interpreter's module dict, so it shares the first interpreter's objects.
- **Static types.** `JType_Type` (`jpy_jtype.c:2678`), `JField_Type` (`jpy_jfield.c:97`), `Diag_Type` (`jpy_diag.c:99`) and the others are static `PyTypeObject`s readied with `PyType_Ready` (`jpy_module.c:322`). Every Java type is an instance of the static `JType_Type` (`jpy_jtype.c:321-328`).
- **Python objects in C globals.** `JPy_Module`, `JPy_Types`, `JPy_Type_Callbacks`, `JPy_Type_Translations` (`jpy_module.c:100-103`) and `JException_Type` (`jpy_module.c:104, 354`) are globals. They hold objects of whichever interpreter imported jpy first. `JType_GetType` looks types up in that global dict (`jpy_jtype.c:211`).
- **GIL layer.** `JPy_BEGIN_GIL_STATE` uses `PyGILState_Ensure` (`jni/org_jpy_PyLib.c:70-85`). That always means the main interpreter on a new Java thread. `startPython` keeps one saved main thread state (`org_jpy_PyLib.c:246-253`).
- **Java API.** `PyObject` holds a bare pointer. This is the same as in the FFM jpy (see 3).

Fixing the JNI jpy needs everything in section 3 plus multi-phase init, module state, heap types and a rewrite of the globals. That means editing C across about 15 files.

## 3. FFM jpy blockers

"Easier?" compares the work with what the same change needs in the JNI jpy.

| # | Blocker | Where | Easier than C? |
|---|---|---|---|
| 1 | The `jpy` module itself | `ffm/python/jpy.py` | **Already solved.** It is pure Python, so it imports in isolated and legacy sub-interpreters on all five builds (E1). No PEP 489 conversion is needed. The JNI jpy needs a rewrite to multi-phase init. |
| 2 | Global `installed` flag. A second interpreter's `install` returns without doing anything | `Bootstrap.java:12, 19-22, 41-43`. `uninstall` resets everything (`:61-71`) | Easy. Becomes a set of interpreter IDs. |
| 3 | Type registry `Class -> JavaType`, one Python type per Java class per process | `JavaTypeRegistry.java:29` (`BY_CLASS`), `:33` (`OVERLOADS`), `:36-38` (`rootType`, `objectType`, `classType`), lookups `:59-91`, creation writes into `JpyModule.types` `:109-111` | Moderate. Move into a per-interpreter `Bridge` object. `JavaType` already holds `pyType`, so each interpreter gets its own `JavaType` set. `BY_PYTYPE` (`:30`) is keyed by type address, which is unique in the process, so it can stay global and map a type back to its interpreter. Heap types are already used (`JavaTypeRegistry.java:227-260`). The JNI jpy uses static types. |
| 4 | Module types `jpy.JTypeMeta/JType/JOverloadedMethod/JMethod/JField` in static fields | `PyTypeSlotUpcalls.java:79-87`, created at `PyTypeSlotUpcalls.java:124-182` | Easy. They are heap types from `PyType_FromSpec`/`FromMetaclass`, so calling `createModuleTypes` once per interpreter yields per-interpreter types. Move the four fields into `Bridge`. |
| 5 | Upcall stubs | `PyTypeSlotUpcalls.java:28-77`, `JpyModule.java:33-40`. Def arrays in `Arena.global()` (`PyTypeSlotUpcalls.java:91-121`) | **No change needed.** Stubs and `PyMethodDef`/`PyGetSetDef` arrays are plain native memory and can be shared by all interpreters. Each slot must find its interpreter's state. It can use `BY_PYTYPE(Py_TYPE(self))` or a `PyInterpreterState_Get()` downcall. |
| 6 | Module dict refs `module`, `types`, `type_callbacks`, `type_translations` | `JpyModule.java:19-23`, set at `:46-50`. Read by `JavaObjectRegistry.translate` (`JavaObjectRegistry.java:59-71`) | Easy. Move into `Bridge`. |
| 7 | Address-keyed side tables | `JavaObjectRegistry.java:14`, `OverloadSet.java:25, 32`, `JFieldInfo.java:15`, `ArrayExports.java:52`, `JpyModule.java:304` | **Mostly fine as is.** An address is unique in the process while the object lives, even with separate obmalloc. They need per-interpreter clearing on `Py_EndInterpreter`, the same as `Bootstrap.uninstall` does today. |
| 8 | Cached constants `Py_None`, `Py_True`, `PyExc_*`, `Py*_Type` | `CPython.java:102-122`, `PyLibImpl.java:92-98` | **No change needed.** These are immortal or static builtin objects, shared by design (3.12+). |
| 9 | GIL layer uses `PyGILState_Ensure/Release` | `Gil.java:50-56, 24-30`. `CPython.java:129-132`. `PyLibImpl.gil()` `:136-141` | **The core blocker. Same difficulty as in the JNI jpy, but the code is easier to write in Java.** Replace it with explicit thread states: for each (Java thread, interpreter) pair, `PyThreadState_New(interp)` plus `PyEval_RestoreThread`/`SaveThread`, and swap when a thread moves between interpreters. Track it in a Java `ThreadLocal`. Use PEP 788 `PyThreadState_Ensure` on 3.15+. `Gil.release` (`:59-65`) uses `PyEval_SaveThread`, which already returns the current interpreter's state, so it is fine. `Gil.PyAwareLock` (`:72-87`) is fine if the lock is per interpreter. |
| 10 | Java threads must choose an interpreter | Every `PyLib` entry point, e.g. `PyLibImpl.getMainGlobals` `:650-660`, `execScript`, `decRefs` `:790-798` | New API needed. Callers must pass an interpreter handle, or set a current interpreter per thread (a `ThreadLocal` scope such as `try (PyInterp.Scope s = interp.enter())`). E3 shows that today a fresh Java thread always runs in interpreter 0. |
| 11 | `org.jpy.PyObject` has no interpreter identity | `src/main/java/org/jpy/PyObject.java:102-110`, `PyObjectState.java:16` (bare `long pointer`) | Same as the JNI jpy. Add an interpreter id to `PyObjectState`. Every call through a `PyObject` attaches to that interpreter. `Convert` (`Convert.java:67, 130, 156`) must reject or copy a `PyObject` passed into a different interpreter. |
| 12 | Cleanup thread decrefs into the wrong interpreter | `PyObject.java:49-57`, `PyObjectReferences.java:98-122` call `PyLib.decRefs`, which runs under `PyGILState` (main interpreter) | Same as the JNI jpy. Group pointers by interpreter and attach to each one before decref. Decref'ing an own-GIL interpreter's object while holding the main GIL is a data race. |
| 13 | Java-first lifecycle: `startPython` runs `Py_Initialize` and keeps one `savedThreadState`. `stopPython` finalizes | `PyLibImpl.java:103, 303-374, 377-392` | Moderate. Add `newInterpreter(config)` with `Py_NewInterpreterFromConfig` (the config is a small struct, easy to lay out with FFM) and `endInterpreter` with `Py_EndInterpreter`. `endInterpreter` must first drop that interpreter's `Bridge`, its thread states and its live `PyObject`s. A `PyObject` that outlives its interpreter is a dangling pointer. |
| 14 | One JVM per process. `create_jvm` in a second interpreter calls `JNI_CreateJavaVM` again and fails | `jpy.py:267-294` (`has_jvm` reads module-level `_jvm`, `:93, 127-129`) | Easy. Use `JNI_GetCreatedJavaVMs` plus `GetEnv`/`AttachCurrentThread`, then `Bootstrap.install(id(module))` for this interpreter. In E3 this fails today with "jpy: failed to create Java VM". |
| 15 | `jpy.py` uses ctypes in a sub-interpreter | `jpy.py:113-203, 297-321` | Fine on 3.13+. **Broken on 3.12**: `_ctypes` is not sub-interpreter safe there (E4). Java-first does not need ctypes (`jpy.py:10-12`). |
| 16 | Process-wide flags `diag` and `VerboseExceptions` | `JavaErrors.java:11`, `PyLibImpl.java:105` | Can stay process-wide. They are debug flags. |
| 17 | Java-side state is shared | All Java statics, including Deephaven's | Not fixable in jpy. Each interpreter sees the same JVM. |

In short, FFM removes items 1, 4, 5 and 8. Item 1 is the JNI jpy's biggest isolation problem: module init, static types and global dicts. Items 9 to 13 are the real work and are about the same size in either jpy. Java makes them easier to write and test because they need `ThreadLocal`s and maps, not C.

## 4. Experiments

Scripts are in the scratchpad under `si/`. They run on macOS arm64, CPython 3.12.12, 3.13.11, 3.13.9t, 3.14.2 and 3.14.0t, with JDK 25.0.3. Every run used a 60 s timeout, and no process hung. The scratchpad venvs had lost their `pyvenv.cfg` and parts of numpy, so I put site-packages and unpacked wheels from the local uv cache on `PYTHONPATH`. Nothing was downloaded.

**E1. Imports without a JVM** (`e1_imports.py`, one process per config). `import ctypes`, `import jpy` (FFM) and the stdlib extensions are OK in isolated and legacy sub-interpreters on all five builds. In the sub-interpreter, `jpy.has_jvm()` is False and `jpy.get_type` is missing.

**E4. ctypes load order and configs** (`e4_ctypes_cfg.py`). On 3.12, if the main interpreter imported ctypes first, an isolated sub-interpreter fails with `ImportError: module _ctypes does not support loading in subinterpreters`. If the sub-interpreter imported it first, a later main-interpreter `import ctypes` gives `Fatal Python error: Aborted` in `ctypes/_endian.py`. A legacy sub-interpreter importing ctypes after an isolated one also aborted (in `PYFUNCTYPE`). On 3.13 and later, both orders work. The config table in section 1 comes from this run.

**E3. FFM jpy with a JVM** (`e3_jvm.py`, helper `java/SubProbe.java`). The results were the same on all five builds unless noted.

- *Main interpreter creates the JVM first.* In the sub-interpreter, `jpy.get_type` gives `AttributeError: module 'jpy' has no attribute 'get_type'`. `jpy.create_jvm` and `jpyutil.init_jvm` give `RuntimeError: jpy: failed to create Java VM`, because `JNI_CreateJavaVM` cannot run twice. On 3.12 isolated, the ctypes `ImportError` above comes first.
- *Sub-interpreter creates the JVM first*, legacy and own-GIL. The bridge installs into the sub-interpreter's `jpy`, and `String.valueOf(42)` returns `42` there. `PyLib.getMainGlobals()` called on the sub-interpreter's own thread returns the sub-interpreter's `__main__` dict. On that thread `PyGILState` finds the active thread state. **A fresh Java thread running `PyLib.execScript` ran in interpreter 0 (main)**, although the bridge lives in the sub-interpreter. That is blocker 9 shown live. The main interpreter's `jpy` stays empty, and its `create_jvm` fails. The own-GIL interpreter refused nothing during install or calls. Destroying the sub-interpreter left `Bootstrap.installed = true` with dangling registries. On 3.12 isolated, the run aborted when main later imported ctypes (E4).

**E2/E5. Data libraries** (`e2_numpy.py`, `e5_libs.py`, nothing imported in main unless noted).

| Library | Isolated (own GIL) | Legacy (shared GIL) |
|---|---|---|
| numpy 2.4.3 / 2.5.3 (3.14, 3.14t) | `ImportError: module numpy._core._multiarray_umath does not support loading in subinterpreters` | 3.14: works with a `UserWarning: NumPy ... does not properly support sub-interpreters`. Fails with `cannot load module more than once per process` if main imported numpy first. 3.14t: same ImportError as isolated. |
| numpy 2.2.6 / 2.3.2 (3.12, 3.13) | ImportError. On 3.13 with nothing in main, the process aborted. | Works with the warning. On 3.13 with nothing in main: `RuntimeError: CPU dispatcher tracer already initlized` |
| pyarrow 25.0.0 (3.14) | `ImportError: module pyarrow.lib does not support loading in subinterpreters` | works, with the numpy warning |
| pandas 2.3.3 (3.14) | fails (numpy) | `ImportError: numpy._core.multiarray failed to import` |

## 5. Design options

| Option | Effort | Risk | Security | Parallel Python | Scope isolation |
|---|---|---|---|---|---|
| (a) Legacy shared-GIL sub-interpreters | 4-6 weeks: items 2-4, 6, 9-14 plus tests on 5 builds | Medium. numpy works with a warning and only in narrow conditions. pandas failed. Not available on free-threaded builds for single-phase modules. | No | No (one GIL) | Yes: separate `sys.modules` and globals |
| (b) Full isolation, own GIL | (a) plus 2-4 weeks: own-GIL thread-state switching, cross-interpreter `PyObject` checks, per-interpreter locks, teardown | High. numpy, pyarrow and pandas refuse to load (E2/E5), so Deephaven's Python cannot run. That is outside jpy's control. | No | Yes, but only for pure-Python code | Yes |
| (c1) Separate Python processes, each with its own JVM bridge or with RPC to the server | Large in Deephaven, small in jpy | Low for jpy. Data moves by IPC or Arrow Flight. | **Yes**, with OS sandboxing | Yes | Yes |
| (c2) Free-threaded Python (3.14t) in one interpreter | Already supported by the FFM jpy (all builds tested) | Medium. Needs thread-safe user code and free-threaded wheels. | No | **Yes**, including numpy and pandas on free-threaded wheels | No |
| (c3) Separate globals dicts per session (exists today) | Small | Low | No | No | Partial: separate variables, but modules and their state are shared |

If sub-interpreters are pursued, do (a) first. Build a per-interpreter `Bridge` behind a Java API like `PyInterpreter.create(config)` and `interp.enter()`, and keep interpreter 0 as the default so the current API is unchanged. Own GIL (b) becomes useful only when Deephaven's dependencies declare `Py_MOD_PER_INTERPRETER_GIL_SUPPORTED`.

## 6. What Deephaven would gain and would have to change

What it has today: one Python interpreter and one Python script session per server. `ScriptSessionModule.provideScriptSession` is `@Singleton` (`server/src/main/java/io/deephaven/server/session/ScriptSessionModule.java:21-23`). Scoping is done with dicts. `PythonScopeJpyImpl` keeps a per-thread stack of globals dicts (`engine/table/src/main/java/io/deephaven/engine/util/PythonScopeJpyImpl.java:29, 124-139`). `PythonEvaluatorJpy` can start from a copy of main globals (`PythonEvaluatorJpy.java:36`). I found no use of sub-interpreters anywhere in deephaven-core.

Possible gains:

- Per-user or per-session `sys.modules`, so a monkeypatch or a module-level global in one session does not leak into another.
- With (b) only, parallel pure-Python UDFs.

Neither gives security. Every interpreter still reaches the whole JVM through jpy, and the whole process through ctypes.

What Deephaven would have to change:

- `import deephaven` pulls in numpy and pandas (`py/server/deephaven/dtypes.py:17-18`), and `arrow.py` pulls in pyarrow. Those fail in own-GIL interpreters today (E2/E5). numpy's own warning says full support "is not on the NumPy roadmap". Unverified: any plans by pandas or pyarrow. Their Cython extensions would need module state and multi-phase init.
- Every Java-to-Python call site would need to say which interpreter it targets. That includes update-graph and worker threads running UDFs, `PythonScopeJpyImpl`, table listeners, and the `PyObject` cleanup. Python objects (UDFs, dicts) cannot be shared between interpreters, so per-session objects must stay in their own interpreter.
- Deephaven's Python plugins and their native dependencies need the same audit.

**Recommendation:** do not start sub-interpreter work in jpy for Deephaven now. Answer the question with three points:

- The FFM jpy removes the module and type obstacles, which are the JNI jpy's hard part. The thread-state, `PyObject` and lifecycle work remains, at an estimated 4-6 weeks for shared-GIL support.
- For security, use separate processes.
- For parallelism, use free-threaded Python, which the FFM jpy already runs on.

Revisit when numpy, pandas and pyarrow support own-GIL interpreters and PEP 788's `PyThreadState_Ensure` is available (3.15). That API would make blocker 9 a small change.
