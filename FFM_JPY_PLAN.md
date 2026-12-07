# Plan: FFM-based jpy (drop-in successor to JNI jpy)

Status (2026-10-05): all nine sessions done; the definition of done is met on
Linux, Windows and macOS. Now trying the FFM jpy with Deephaven Core. Code on
branch `worktree-ffm-prototype`, pushed as `ffm-jpy` on `jmao-denver/jpy`.
Design: `ffm/DESIGN.md`. Companion document: `FFM_REWRITE_RESEARCH.md` (the
original analysis and prototype results).

## Goal

A rewrite of jpy on the Java FFM API (java.lang.foreign; final since JDK 22, targeted at JDK 25 LTS)
that is a drop-in for the current JNI jpy:

- same `jpy` module API in Python, same `org.jpy` API in Java
- definition of done: **jpy's own test suites pass unmodified** against the
  FFM build: the 22 Python test files jpy's `setup.py` runs and the 8 JUnit
  classes Maven runs

## Scope decisions (made, with rationale)

| decision | rationale |
|---|---|
| CPython 3.12+ only | 3.12 added buffer slots to `PyType_FromSpec` and `PyType_FromMetaclass`; a 3.12 floor keeps the implementation functions-only — no version-specific struct layouts anywhere |
| JDK 25+ (LTS) | decided 2026-10-01: JDK 25 is the first LTS with FFM final (FFM is final since 22, which is not LTS); a single LTS floor keeps the support matrix small |
| any libpython, Python-first | decided 2026-10-05, reversing the 2026-10-02 "shared libpython required" call after finding that Deephaven's Python test CI runs Python-first on Ubuntu's `python3`, which has libpython built into the executable. On such a Python the FFM jpy finds the Python API in the running process (`dlsym(RTLD_DEFAULT)`), as the JNI jpy's extension does. Java-first still needs a libpython file, as with the JNI jpy. CI covers it on Ubuntu's `/usr/bin/python3`, x64 and arm64 |
| quirks replicated, not fixed | drop-in means bug-for-bug: smallest-box untyped ints (5 -> Byte), char <-> int, truthiness bools, silent narrowing truncation, string-flattened exceptions |
| hand-written downcalls, jextract as a check | decided 2026-11-30, after reviewing Devin Smith's jextract prototype (github.com/devinrsmith/ffm-libpython). Generated bindings would need hand edits redone after every regeneration (the fixed `loaderLookup().or(defaultLookup())` cannot see a libpython built into the executable), a second generated set for Windows (C `long` is 32-bit), and full-API bindings for 7 non-Stable-ABI functions anyway. Speed and packaging are the same either way. `ffm/jextract_check.py` compares every hand-written handle with jextract's descriptors from each version's headers; all 88 matched on 3.12-3.14t (`ffm/DESIGN.md` §16) |
| deprecate unused API, remove later | decided 2026-10-05: `org.jpy.annotations` (`Mutable`, `Output`, `Return`, never read by any jpy) and `org.jpy.jsr223` (not functional, not registered) are used only by jpy's own tests. They are marked `@Deprecated(forRemoval = true)` in 3.0 and removed in a later release, so 3.0 stays a drop-in replacement and jpy's tests run unmodified |
| dual-track release | Deephaven drives this, but jpy has other users (ESA SNAP et al.) on older stacks. FFM jpy ships as a new major version beside a maintained JNI line; the old build matrix retires only when the JNI line does |

## Improvements over the JNI jpy

Additive changes: code that works on the JNI jpy keeps working the same way.
Details and rules in `ffm/DESIGN.md` §11.

1. **Public static non-final fields are visible and writable from Python,
   live**, through the class and through instances (decided 2026-10-01).
   The JNI jpy skips them because its metatype hook crashed the interpreter.
   The FFM jpy adds a real metaclass, `jpy.JTypeMeta`; `jpy.JType` stays the
   base class of every Java class. Only `type(T)` changes, from `type` to
   `jpy.JTypeMeta`.
2. **Class-level access to a Java member resolves an unresolved type.** The
   JNI jpy raises `AttributeError` until an instance attribute was touched.
3. **A Java holder that outlives a `jpy.byte_buffer` wrapper gets an
   exception instead of reading freed memory** (decided 2026-10-01). The
   documented rule is unchanged. Data races on shared memory stay the
   application's job.
4. **No compiled code at all.** One universal wheel plus a jar, instead of
   ~38 binary wheels.

## Architecture

All Java and Python, with no compiled code. One piece still goes through
JNI, reached from Python with ctypes:

1. **Python-first bootstrap**: a pure-Python loader calls
   `JNI_CreateJavaVM` through ctypes. Java then adds the bridge to the
   running `jpy` module through FFM. No compiled Python extension.

Java-first needs no JNI at all: `org.jpy.PyLib` loads libpython, calls
`Py_Initialize` and imports `jpy` through FFM (session 6).

**Correction (2026-10-01, session 5): the buffer protocol needs no
pinning.** Earlier versions of this plan said jpy exposes Java primitive
arrays zero-copy, that every `np.frombuffer(java_array)` user relies on
write-through, and that Deephaven's vectorized UDFs write results back
through numpy. All three were wrong, found by measuring instead of reading:

- The current JNI jpy does not pin. `GetPrimitiveArrayCritical` is disabled
  in `jpy_jarray.c`; it uses `Get<Type>ArrayElements`, which copies on
  HotSpot. Measured on the JNI jpy: a view is a snapshot taken at the first
  export; Python writes are invisible to Java and Java writes are invisible
  to the view; the copy is written back only when the Python wrapper is
  deallocated, and only if some export was writable. `memoryview()` and
  `np.frombuffer()` get read-only views.
- Deephaven's vectorized UDF wrapper (`deephaven/_udf.py`) does not use the
  buffer protocol at all: it reads arguments with `zip(*args[2:])` and writes
  results with `chunk_result[i] = ret`, both through jpy's element-wise
  sequence protocol. `np.frombuffer` is used elsewhere, read-only.

So the FFM jpy ports the copy semantics directly, in pure FFM (native
memory plus `MemorySegment.copy`), and `ffm/tests/ffm_buffer_test.py`
passes identically on both the JNI jpy and the FFM jpy. The FFM-to-JNI
pinning technique (`ffm-prototype/src/ffm/M10.java`) still works, but is not
needed for parity.

**Decided 2026-10-01: no pinning feature**, neither opt-in nor scoped. A
`with jpy.pinned(arr)` block cannot bound the lifetime of what Python
derives from the view (`result = np.frombuffer(view)` outlives the block).
At the end of the block that leaves two choices: unpin anyway, which turns a
surviving numpy array into silent memory corruption, or keep the pin until
the last view dies, which is an unbounded pin released on an arbitrary
thread, the same risk as a global switch. Copy semantics stay.

**Distribution**: one pure-Python `py3-none-any` wheel (loader + jar as
package data) instead of today's ~38 binary wheels. Zero compiled code of
any kind: no Python extensions, no per-platform JNI libraries.

**Publishing (proposed 2026-10-05):** same coordinates as today, new major
version. The jar goes to Maven as `org.jpyconsortium:jpy` 3.x and the wheel to
PyPI as `jpy` 3.x, so Deephaven changes two version numbers. The jar holds
both `org.jpy` and `org.jpy.ffm`, and the wheel bundles the same jar. When an
application's class path already starts its jpy jars with an FFM jpy jar,
`jpy.create_jvm` uses that one and does not add the bundled copy, so the JVM
sees one copy (`ffm/DESIGN.md` §5). Unlike the JNI jpy, the jar is needed even for
Python-to-Java use, because the bridge is Java code. Deephaven must also run
on JDK 25, drop `-XX:GCLockerRetryAllocationCount=128` from
`dh-default.vmoptions`, and pass `--enable-native-access=ALL-UNNAMED` when
Java starts first.

## Evidence so far (all committed, all green)

Prototype on macOS arm64, JDK 25, CPython 3.12.12:

- CPython embedded from pure Java; both bootstrap directions work
- Upcall stubs as Python builtins and as `PyType_FromSpec` type slots;
  40,000 calls from 4 Python threads (JVM auto-attach); 10/10 clean teardowns
- Exception translation both ways; GIL as a try-with-resources guard
- Conversion parity suite (M8): 39 checks replicating jpy's rules and quirks,
  under the real `org.jpy` names

Benchmarks (trivial bodies, per call):

| path | JNI jpy | FFM prototype |
|---|---|---|
| Python -> Java | ~409 ns | ~106 ns |
| Java -> Python | ~1447 ns | ~71-93 ns |

Real-engine measurement (embedded Deephaven 43.0-snapshot, `update` on
static tables): scalar Python UDF costs 1916 ns/row of which ~1878 ns
(98%) is bridge+boxing; the Python body itself is 36 ns. Auto-vectorized:
305 ns/row, almost no per-row crossings.

Free-threaded comparison (same 3.13.9t interpreter, GIL off): single-thread
deltas match the GIL-build ratios (P->J 333 ns JNI vs 99 ns FFM; J->P 1310
vs 79). At 4 Python threads both bridges hit the identical ~5.6 Mcalls/s
ceiling — free-threaded CPython's own refcount contention, not the bridge —
so bridge choice is irrelevant to FT scalability. 4 Java threads calling
Python scaled ~1.7x, which a GIL build cannot do. The FFM prototype ran on
3.13t with zero code changes.

## Measured on the full port (2026-10-01, after session 7)

`ffm/bench/run.sh`: the same script on the JNI jpy and the FFM jpy, CPython
3.12.12, JDK 25, macOS arm64, ns per call, median of 5 runs, two runs
agreeing within ~10%. No performance work done yet (no caching, plain
reflection, no `critical` downcalls).

| case | JNI jpy | FFM jpy |
|---|---|---|
| Python baseline: call a Python function | 25 | 25 |
| static, no args | 365 | 230-250 |
| instance, 1 int | 410 | 335 |
| `String.length()` | 385 | 300 |
| 5 overloads, int / str / float arg | 390-570 | 265-430 |
| `Math.max(3, 4)` | 405 | 295 |
| 3 `Object` args (boxing) | 1130 | 505 |
| returns a Java object (`lst.get(0)`) | 1075 | 430 |
| constructor `Integer(5)` | 595 | 470 |
| attribute only, `s.length` (bind, no call) | 80 | 165 |
| Java -> Python, `PyObject` result | 1375 | 490-535 |
| Java -> Python, `Integer` result | 2050-2320 | 280-300 |

Python to Java is 1.2-2.6x faster, Java to Python 2.6-8x. The one
regression is attribute lookup on a Java object (`s.length` without the
call): about 85 ns slower, because the JNI jpy's `tp_getattro` is C and ours
is an upcall into Java doing several downcalls. Calls are faster overall
despite it. The prototype's ~106 ns per Python-to-Java call is not reached:
the full port does overload scoring and many small CPython downcalls per
call. Those are the levers if more speed is wanted.

## Performance ROI (honest version, measured)

- Scalar per-row Python UDFs in Deephaven: **about 2x** (2015 -> 1040 ns per
  row). The prototype projected 4-6x; the full port makes many small CPython
  calls per crossing and scores overloads on every call.
- Auto-vectorized Python UDFs in Deephaven: **about 25% slower** (314 -> 398
  ns per row), from per-element Java array access through Java. Fixable;
  the top performance item.
- Listeners, Barrage, interactive use: not measured.
- The GIL remains the ceiling for Python-heavy work; FFM does not address it

**Performance alone does not justify the project.** The case is: delete
~18k lines of C, collapse ~38 wheels to 1, turn segfault-class bugs into
Java exceptions, and move off JNI while the JDK progressively restricts it.
Speedups are a bonus concentrated in the scalar-UDF path.

## Status

| session | result |
|---|---|
| 1. Type system | **done 2026-09-30**: `jpy_gettype_test.py` 8/8 on 3.12, 3.13, 3.14, 3.13t, 3.14t; design note `ffm/DESIGN.md` approved 2026-10-01 |
| 2. Objects, methods, fields | **done 2026-10-01**: `jpy_obj_test.py` 2/2, `jpy_field_test.py` 3/3 (already green after session 1) |
| 3. Overload resolution | **done 2026-10-01**: `jpy_overload_test.py` 18/18, `jpy_typeres_test.py` 3/3; added `jpy.cast`, `jpy.array` |
| 4. Conversions wired into calls | **done 2026-10-01**: `jpy_typeconv_test.py` 11/11, `jpy_retval_test.py` 12/12, `jpy_modretparam_test.py` 7/7; added `jpy.convert`, `jpy.type_callbacks`, `jpy.JMethod`, Python buffers as primitive-array arguments with write-back, return-parameter identity. All green on 3.12, 3.13, 3.14, 3.13t, 3.14t |
| 5. Arrays + buffer protocol | **done 2026-10-01**: `jpy_array_test.py` 23/23 on 3.12, 3.13, 3.14, 3.13t, 3.14t; copy semantics measured on the JNI jpy and ported in pure FFM (no pinning, no JNI); added `jpy.byte_buffer`; `ffm/tests/ffm_buffer_test.py` parity tests pass on both the JNI and FFM jpy |
| 6. Java-side lifecycle | **done 2026-10-01**: all 81 of jpy's JUnit tests (the 8 classes Maven runs, `PyProxyTest` included) and every Python test that crosses back into Java (`eval_exec`, `mt_eval_exec`, `reachability_fence`, `cleanup_thread`, `typeconv_test_pyobj`, `java_embeddable`) pass on 3.12, 3.13, 3.14, 3.13t, 3.14t. `org.jpy.PyLib` ported to FFM (`PyLibImpl`), Java-first startup without JNI |
| 7. Diagnostics + exception translation | **done 2026-10-01**: `jpy_diag_test.py` 2/2, `jpy_exception_test.py` 5/5, FFM extra `ffm_exceptions_test.py` 7/7 (the JNI jpy's exact verbose format, line by line), all on 3.12, 3.13, 3.14, 3.13t, 3.14t. Added `jpy.diag`, `jpy.VerboseExceptions`, Java cause chains. Not ported: the JNI jpy's diagnostic trace printouts |
| 8. Full sweep | **done 2026-10-01**: `ffm/sweep.sh`. On 3.12, 3.13, 3.14, 3.13t and 3.14t, each in a venv with numpy 2.5.3: jpy's Python suite **154/154**, FFM extras 49/49, jpy's JUnit tests 81/81. On 3.13t and 3.14t the GIL stays off with jpy and numpy loaded, and 3 more full runs each were green. New FFM extra `ffm_threads_test.py`: 16 threads at once create and resolve Java types, call overloads, convert values and call back from Java into Python; 10/10 runs green on each free-threaded build |

Full suite after session 7 (2026-10-01): **154/154 pass** on 3.12, all 22
files green. FFM extras 44/44. JUnit 81/81 on all five interpreters.

| 9. Linux and Windows | **done 2026-10-02**: `.github/workflows/ffm.yml` on `jmao-denver/jpy` branch `ffm-jpy`, run 37058526470: all 20 jobs green, Linux x64, Linux arm64, Windows x64 and macOS arm64 × 3.12, 3.13, 3.14, 3.13t, 3.14t, JDK 25. Each runs `ffm/ci.py`: jpy's Python suite 154/154, FFM extras 49/49, jpy's JUnit tests 81/81, except on Windows two JUnit tests of jpy's own that assume lowercase hex in Python's default repr (`PyObjectTest.strNotDefined`, `PyProxyTest.doesNotHaveStrToString`); JNI jpy's CI never runs JUnit on Windows. Fixed for Windows: `PyBool_FromLong` (C `long` is 32-bit there), finding `jvm.dll`. Linux is also scripted in Docker (`ffm/docker/run.sh`) |

The definition of done is met: jpy's own test suites pass unmodified on
Linux, Windows and macOS, on every supported interpreter, except the two
Windows-only test bugs above.

Deephaven Core, first try (2026-10-02), Python-first with the embedded
Deephaven 43.0 server, the FFM jpy wheel (`ffm/package.py`) swapped for the
JNI jpy in a copy of the same venv, JDK 25:
- A 21-check smoke test (tables, Python UDFs, pandas/numpy with nulls,
  joins, errors) gives identical results on both jpys.
- Scalar Python UDF: about 2x faster (1040 vs 2015 ns per row).
- Auto-vectorized Python UDF: about 25% slower (398 vs 314 ns per row).
  Deephaven reads and writes Java arrays one element at a time from Python
  there, and each element access is an upcall into Java that also does
  type lookups and boxing. Top performance item.
- Deephaven 43's default JVM options include
  `-XX:GCLockerRetryAllocationCount`, which JDK 25 no longer accepts, so
  Deephaven needs that removed to run on JDK 25 with either jpy.

Introspection parity (2026-10-01): about 800 facts about types, methods and
fields compared with the JNI jpy on all five interpreters
(`ffm/tests/ffm_introspection_test.py`; replaced 2026-12-07 by a live JNI-vs-FFM
comparison in the `dual-backend` CI job). Five differences fixed; five kept,
all from heap types and the metaclass (`ffm/DESIGN.md` §15). FFM extras
45/45.

Full suite after session 6 (2026-10-01): **151/154 pass, 0 failures**, 3
errors, 0 crashes; 20 of 22 files fully green. FFM extras 37/37. JUnit:
81/81 on all five interpreters, run as jpy's CI runs them, with
`-Djpy.stopIsNoOp=true` (Python is never restarted; restarting is the
application's responsibility, bcdev/jpy#70). The 3 errors are `jpy.diag`
(2) and `jpy.VerboseExceptions` (1), both session 7.
`EmbeddableTestJunit` is not counted: Maven does not run it, and it fails on
the JNI jpy too (`EmbeddableTest.assertFalse` asserts the opposite).

Full suite after session 5 (2026-10-01): **108/154 pass, 0 failures**, 46
errors, 0 crashes; 13 of 22 files fully green. FFM extras 37/37 (byte_buffer late-access check added). Remaining
errors: the Java-to-Python half, `org.jpy.PyLib`/`PyObject` (session 6),
and `jpy.diag`/`VerboseExceptions` (session 7).

Full suite after session 4 (2026-10-01): **99/154 pass, 0 failures**, 55
errors, 0 crashes; 12 of 22 files fully green. FFM extras 27/27. The
remaining errors: the buffer protocol on Java arrays (9, session 5) and the
Java-to-Python half, `org.jpy.PyLib`/`PyObject` (most of the rest, session
6), plus `jpy.diag` and `VerboseExceptions` (session 7).

Full-suite baseline after session 1 (2026-10-01, CPython 3.12 + numpy,
`ffm/suite.py`): all 22 Python test files from setup.py, 154 tests: **70
pass**, 6 fail, 78 error, **0 crashes, 0 timeouts**. Files fully green:
gettype, field, retval, typeres, translation, obj, mt. Every failure traces
to a feature a later session owns: Java-side `org.jpy.PyObject`/`PyLib`/
`PyInputMode` (43, session 6), `jpy.array` (25, session 5), `jpy.convert`/
`cast` (9), `diag`/`VerboseExceptions` (3, session 7), return/mutable
parameters via `type_callbacks` (6, session 4). None is a type-creation bug.
The Java JUnit tests (Java to Python) do not compile yet: they need
`org.jpy.PyLib`, `PyObject`, `PyModule`, `PyInputMode` (session 6).

## Execution plan: 9 hands-off agent sessions

Each session ends with committed code and a pass/fail verdict defined by the
named test files (never by judgment), plus a short report; tests that resist
two focused attempts are skipped and listed, not hidden.

1. **Type system** — `jpy_gettype_test.py`. Ends with a design note for
   reviewer veto before session 2 (the one decision with a long shadow: how
   Java-class metadata maps onto Python type objects)
2. **Objects, methods, fields** — `jpy_obj_test.py`, `jpy_field_test.py`
3. **Overload resolution** — `jpy_overload_test.py`, `jpy_typeres_test.py`
4. **Conversions wired into calls** — `jpy_typeconv_test.py`, `jpy_retval_test.py`
5. **Arrays + buffer protocol** — `jpy_array_test.py`
6. **Java-side lifecycle** — `PyObjectTest`, `PyModuleTest`, cleanup/reachability
7. **Diagnostics + exception translation** — `jpy_diag_test.py`, `jpy.VerboseExceptions` in `jpy_exception_test.py`, Java cause chains (`PyProxyTest` already passed in session 6)
8. **Full sweep** — both suites on 3.12, then 3.13/3.14, then 3.13t/3.14t
9. **Linux and Windows** — CI (`.github/workflows/ffm.yml`) on Linux x64/arm64, Windows and macOS, plus Linux in Docker (`ffm/docker`)

All nine are done; see Status.

## Cost and risks

- **Effort**: estimated at 15-19 engineer-weeks equivalent. Actual: the nine
  sessions took about a week (2026-09-30 to 2026-10-02) plus review rounds.
- **Front-loaded risk: retired.** The type system and overloads held no
  surprises the design note did not cover.
- **Free-threaded Python: retired.** Everything passes on 3.13t and 3.14t
  with the GIL off, and a 16-thread stress test passes 10 of 10 runs on each.
- **Static Python, Python-first: retired 2026-10-05.** Supported through a
  process-wide symbol lookup. Verified on Ubuntu 24.04's `python3` in Docker.
- **Vectorized UDF regression (open):** about 25% slower in Deephaven until
  array element access is tuned.
- **Dual-track overhead**: maintaining both implementations during the
  overlap raises total burden before the matrix savings cash in.
- **Pinning risk: retired.** Session 5 showed the JNI jpy copies rather than
  pins, so the FFM jpy needs no pinning and no JNI beyond the bootstrap. A
  pinning feature was considered and rejected (see Architecture); the
  FFM-to-JNI technique stays documented in the research doc for the record.

## Decision requested

None open. Static Python, Python-first was decided on 2026-10-05: supported.

Next: run Deephaven's Python test suite on both jpys and compare, and fix the
vectorized UDF regression. Add a version check at `Bootstrap.install`: when an
application's FFM jar wins over the bundled one, nothing checks that it matches
the wheel's `jpy.py`. JNI jpy has no such check either; a mismatch there fails
later with a missing JNI method.

**Two-backend wheel: prototyped 2026-12-04 in `ffm/dual/`, not yet in CI.**
Results and gaps are in `FFM_DUAL_DEPLOYMENT_RESEARCH.md` §7. A per-CPython
wheel holds `jpy.py` and `jdl.py` stand-ins, a `jpyutil.py` with the backend
switch, `_jpy_select.py`, and the real modules in `_jpy_backends/jni/` (C
extension modules and JNI jar) and `_jpy_backends/ffm/` (FFM `jpy.py` and jar).
`ffm/dual/package.py` builds it.

- **The jar decides, Python follows.** Java-first, `jpy.jpyLib` and
  `jpy.jdlLib` come from `jpyconfig.properties`, which `python -m jpyutil`
  writes for whichever backend it picked. Both `PyLib`s and the C `DL` pass
  the path through `org.jpy.BackendPaths.resolve`, which maps a stand-in or
  the other backend's file to the jar's own backend's file. Without it, a C
  jar given the FFM `jpy.py` calls `System.load` on a `.py` file and fails
  with `UnsatisfiedLinkError` (`src/main/java/org/jpy/PyLib.java:532-539`).
- **Switch:** `jpyutil.init_jvm(..., backend='jni' | 'ffm' | 'auto')` and
  `write_config_files(..., backend=...)`, default None, meaning `JPY_BACKEND`,
  else `'auto'`. `python -m jpyutil --backend jni` for config files. Auto
  picks `ffm` when it is installed and the JDK is 25 or newer (from the JDK's
  `release` file) or no `jni` backend is installed, else `jni`. Forcing
  `ffm` on an older JDK raises a clear error. Once `jpy` is loaded,
  asking for the other backend raises.
- **One `jpyutil`, no `jpyutil` stand-in.** The JNI and FFM `jpyutil.py` differ
  only in the `initPyLib` arguments, so the wheel ships one `jpyutil.py` that
  branches on the backend. Nothing is forwarded through `__getattr__`. In the
  prototype it is a copy (`ffm/dual/jpyutil.py`); the real change goes into
  the repository's `jpyutil.py`.
- **Open:** the auto rule ignores free-threading, because the JNI jpy ships
  free-threaded wheels. The research doc's rule preferred FFM there.

**JNI line after the FFM jpy ships (proposed, to confirm).** The JNI line gets bug
fixes when reported and a port to each new CPython, but no new features. New
features go to FFM only. Without the ports, a user on a new CPython and a JDK
below 25 has no working jpy: FFM needs JDK 25, and the JNI jpy would not build. A port is
small, about once a year: the 3.15 port (`14c1576`) was about 40 lines of C
plus CI changes. The JNI line ends when Deephaven and other known users, such as
ESA SNAP, make JDK 25 their floor and run Python 3.12 or newer. The end date
follows Java, not Python. After that, a new major version drops the JNI backend,
and `backend='jni'` and `JPY_BACKEND=jni` raise a clear error.
