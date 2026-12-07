# Shipping the JNI jpy and the FFM jpy side by side in Deephaven Core

Research note, 2026-10-07. Not committed. Code references are to this worktree
(`ffm-prototype`, commit 78bb283), Deephaven Core `~/git/deephaven-core` at
3e0f755b1a, and `~/git/deephaven-server-docker`. Experiments live in the session
scratchpad under `dual/` (paths below are relative to it).

## Short answer

Yes, one Deephaven distribution can carry both jpys and pick one at startup. It
works if jpy 3.x ships one `jpy` dist whose per-CPython wheels hold both backends
in subdirectories, with three tiny shim modules (`jpy`, `jpyutil`, `jdl`) that put
the chosen backend's directory first on `sys.path`. The Java side cannot choose
after the JVM starts, so the Deephaven start script must pick the jar (JDK version
from `$JAVA_HOME/release`, Python version from the configured Python) and export
`JPY_BACKEND`. A prototype of exactly this passed every case in this note:
Python-first and Java-first, JNI and FFM, 3.11, 3.12 and 3.13t, JDK 21 and 25.
Publishing the FFM-only wheel as PyPI `jpy` 3.x is risky. Every existing
`jpy>=2.1.0` requirement, Deephaven 43's included, would pull it on Python 3.12+
and break users on JDK 17 or 21.

## 1. Where the two jpys collide

| What | JNI jpy (2.1.0) | FFM jpy (3.0.0.dev0) | Collides? |
|---|---|---|---|
| PyPI dist name | `jpy` | `jpy` (`ffm/package.py:51-53`) | yes: one version per env |
| Top-level module `jpy` | `jpy.cpython-3XX-*.so` | `jpy.py` | yes |
| Top-level module `jpyutil` | `jpyutil.py` | `jpyutil.py`, different `init_jvm` | yes, same file path |
| Top-level module `jdl` | `jdl.cpython-3XX-*.so` | `jdl.py` placeholder (`ffm/package.py:21-24`) | yes |
| Extra file in site-packages | none | `jpy-ffm.jar` | no |
| Wheel tags | `cp39`..`cp314` per platform, `Requires-Python >=3.9` | `py3-none-any`, `Requires-Python >=3.12` | – |
| Maven | `org.jpyconsortium:jpy:2.1.0`, class files v55 (Java 11) | proposed `org.jpyconsortium:jpy:3.x`, class files v69 (Java 25) | yes: same coordinates |
| Java packages | `org.jpy` | `org.jpy` + `org.jpy.ffm` | yes: `org.jpy`, first jar wins |
| System properties | `jpy.pythonLib`, `jpy.jpyLib` (= `jpy.so`), `jpy.jdlLib` | same names; `jpy.jpyLib` = `jpy.py`; `jdlLib` ignored; `jpy.pythonLib` may be `process` | same names, different meaning |
| Env vars | `JPY_*` config | adds `JPY_FFM_CLASSPATH`, `JPY_PYTHON_LIB` | no |
| Native files | `jpy.so` (Python extension + JNI library), `jdl.so` | none | – |
| Python type names | `jpy.JType`, ... | same (`ffm/java/org/jpy/ffm/PyTypeSlotUpcalls.java:129-160`, named `Slots.java` at 78bb283) | only one jpy per process anyway |

The two jpys can never both be active in one process. A process has one JVM and
one `org.jpy.PyLib`. The question is only about installing both and picking one.

What breaks with a naive install (`naive.sh`, output in `naive.out`):

- Same dist name. `uv pip install jpy==2.1.0 <ffm wheel>` has no solution. pip
  and uv keep one `jpy` per environment.
- Different dist names, same files. I repacked the JNI wheel as dist `jpy-c` and
  installed it next to the FFM `jpy`. uv 0.9.22 installed both and printed no
  warning. `import jpy` loads `jpy.cpython-312-darwin.so`, because CPython's
  path finder tries extension modules before `.py` sources. `jdl` also resolves
  to the `.so`. `jpyutil.py` is whichever wheel was written last, and the order
  changed between two runs. Uninstalling `jpy-c` then deleted the shared
  `jpyutil.py`, and `import jpyutil` failed for the FFM install that remained.
- Mixed `jpyutil`. The FFM `jpyutil.init_jvm` calls `jpy._libpython_path()`
  (`ffm/python/jpyutil.py:520-523`), which the C `jpy` does not have. The C
  `jpyutil` passes the `jdl` path, which the FFM `PyLib` ignores. So the C
  `jpyutil` with the FFM `jpy` mostly works, and the reverse fails.
- Java. With both jars on a class path, the first one supplies every `org.jpy`
  class. If the Python side and the jar disagree, Java-first breaks. C `PyLib`
  `System.load`s `jpy.jpyLib` (`src/main/java/org/jpy/PyLib.java:539`), which
  fails on `jpy.py`. The reverse case (FFM jar, C `.so` as `jpyLib`) was not
  tried. It would import the C extension inside an FFM-run Python.
- Gradle. Two versions of `org.jpyconsortium:jpy` in one configuration resolve
  to the higher one. Shipping both needs either different coordinates or a
  separate, non-resolved configuration.
- Compile. JDK 21's `javac` cannot read the FFM jar: "bad class file ...
  PyObject.class" (`apidiff.sh`). Deephaven builds with `compilerVersion` 21
  and `languageLevel` 17
  (`buildSrc/src/main/groovy/io.deephaven.java-toolchain-conventions.gradle:15-18`),
  so it must keep compiling against the JNI jar.

The public `org.jpy` API is binary compatible. `javap -public` of every
`org.jpy` class gives 238 lines for the JNI jar and 242 for the FFM jar. The JNI jar
has nothing the FFM jar lacks except `package-info`. The FFM-only lines are the
package-private `PyLib$1` hooks class (`apidiff.out`). Code compiled against the
JNI jar links against the FFM jar. The Deephaven 43 Python-first run in
`FFM_JPY_PLAN.md:209-221` confirms it.

## 2. Python packaging

**Can pip/uv install both?** Not as two `jpy` versions. As two dist names they
install, but they overwrite each other's files (above).

**Markers.** PEP 508 markers cover the Python version, implementation, platform
and so on ([PEP 508](https://peps.python.org/pep-0508/#environment-markers)).
They say nothing about the JVM, so the JVM version cannot select a dist. No
standard marker covers free-threading either. PEP 780 proposes one
([PEP 780](https://peps.python.org/pep-0780/)); its status is unverified. JNI jpy
does build free-threaded wheels: 3.13t, 3.14t and, since 2.2.0, 3.15t
(`.github/workflows/build.yml`, `RELEASE.md`). So wheel tags alone give a
free-threaded Python the JNI backend, and only a Python that the JNI jpy does not build
for yet falls back to the FFM-only `py3-none-any` wheel.

**Wheel tags do the Python split for free.** One `jpy` release can hold
per-CPython wheels (both backends inside) plus one `py3-none-any` wheel (FFM
only). Installers prefer the most specific tag. Checked with dummy wheels and uv
(`tags2.sh`, `tags.out`). The wheels failed to install because my dummy RECORD
had no hashes, but uv's error names the wheel it picked:

```
3.10   -> py3-none-any   (cp310 wheel removed on purpose)
3.11   -> cp311-cp311-macosx_11_0_arm64
3.12   -> cp312-cp312-macosx_11_0_arm64
3.13   -> cp313-cp313-macosx_11_0_arm64
3.13t  -> py3-none-any
3.14t  -> py3-none-any
```

Gotcha: give every wheel of a release the same `Requires-Python`. When the
`py3-none-any` wheel said `>=3.12` and the cp wheels said `>=3.9`, uv refused
3.10 with "jpy==3.0.0 requires Python >=3.12" (`tags.sh`). It took the metadata
from one wheel for the whole version.

**Layouts considered:**

- (a) **`jpy` dispatcher + backends in subdirectories** (prototyped). Put
  `jpy.py`, `jpyutil.py`, `jdl.py` shims and `_jpy_select.py` at the top level.
  Put unchanged backends in `_jpy_backends/jni/` (the JNI wheel's `jpy.so`,
  `jdl.so`, `jpyutil.py`) and `_jpy_backends/ffm/` (`jpy.py`, `jpyutil.py`,
  `jdl.py`, `jpy-ffm.jar`). On the first import of any of the three names, the
  shim picks a backend, inserts its directory at `sys.path[0]`, and swaps itself
  for the real module in `sys.modules` (`dual/shim/_jpy_select.py`). The backends
  keep their real module names, so the following work unchanged:
  `PyInit_jpy` in the C `.so`; `id(_sys.modules[__name__])` in
  `ffm/python/jpy.py:320`; the Java-first `PyImport_ImportModule("jpy")` in both
  (`src/main/c/jni/org_jpy_PyLib.c:320`,
  `ffm/java/org/jpy/ffm/PyLibImpl.java:346`); `jpyutil._get_module_path`
  (`find_spec`); and Deephaven's `introspect.py`, which reports the real
  backend files.
- (b) **Dist split `jpy` (dispatcher) + `jpy-c` + `jpy-ffm`.** Same runtime
  layout, but the backends are separate dists. Each backend must install into
  its own subdirectory, never at the top level, or (a)'s shims lose to the
  `.so` as shown in section 1. The dependency markers are the hard part: JNI on
  `python_version < "3.12"` is easy, but 3.12-3.14 need both, and free-threaded
  builds need FFM only with no marker for it. This brings back the resolution
  failures that (a) avoids through wheel tags.
- (c) **FFM under another import name (`jpy_ffm`) with a `jpy` shim that
  re-exports it.** Worse than (a). The FFM Java-first path imports `"jpy"` by
  name and installs the bridge into that module object
  (`PyLibImpl.java:346-357`). `jpyutil._get_module_path('jpy')` would return the
  shim's path, not the `.so` the C `PyLib` must `System.load`. A shim that
  imports a C `.so` under another name also needs a custom loader, because the
  init symbol is `PyInit_jpy`.
- (d) **A `.pth` file** that picks the backend at interpreter startup. It avoids
  shims, but it runs before Deephaven knows `java_home`, it is skipped with
  `-S`, and executable `.pth` lines may be deprecated in future CPython
  (unverified). Not recommended.

**How the importers behave under (a):**

- `import jpy` and `import jpyutil` give the backend module (`pyfirst.out`).
- JNI jpy still needs libjvm loaded before `import jpy`. `jpyutil.init_jvm` does
  that (`jpyutil.py:502-508`). My first test imported `jpy` too early and got
  "symbol not found ... `_JNI_CreateJavaVM`". Deephaven imports `jpy` only after
  `init_jvm`, so it is not affected.
- `introspect.py` (`py/jpy-config/src/main/resources/io/deephaven/jpy/introspect.py:1-10`)
  imports `jpyutil` (the shim picks), then `find_spec('jpy')` and
  `find_spec('jdl')` find the backend's files. `jpyLib` and `jdlLib` are
  siblings, so `JpyConfig`'s sibling check passes
  (`py/jpy-config/src/main/java/io/deephaven/jpy/JpyConfig.java:126-131`).
  Verified Java-first (`javafirst.out`).
- Java-first, both `PyLib`s put `dirname(jpy.jpyLib)` first on `sys.path`
  (`src/main/java/org/jpy/PyLib.java:186`, `ffm/java/org/jpy/PyLib.java:200`).
  So the embedded Python imports the backend directly and never runs the shims.

## 3. Java side: one `org.jpy` on the class path

Deephaven references `org.jpy` types directly in 97 source files: `PyObject`
in 87, `PyModule` and `PyLib` in 16 each, plus `PyInputMode`, `CreateModule`,
`PyDictWrapper`, `IdentityModule`, `PyLibInitializer` and others. They are in
`py/jpy-integration`, `engine/table`, `py/jpy-ext`, `Integrations` and more
(`grep -rl "import org.jpy." --include='*.java'`). These are the jpy-api types
in Deephaven's own public APIs.

Options:

- **Two jars, the launcher picks one (recommended).** Compile against the JNI jar
  (Java 11 class files; JDK 21 `javac` can read them). Ship the FFM jar in the
  application distribution, outside the generated class path, for example
  `lib/jpy-ffm/`. Ship the JNI jar the same way under `lib/jpy-c/`. The start
  script appends one of them. Today the class path is a fixed list baked into
  the script (`buildSrc/src/main/resources/unixStartScript.txt:170`), so the
  template needs a small edit and Gradle needs a detached configuration for the
  FFM jar (see the Gradle gotcha in section 1).
- **Shading or relocating one jar.** The JNI jar cannot be relocated: its JNI
  symbols are `Java_org_jpy_PyLib_*` and the C code looks up `org/jpy/...` by
  name. The FFM jar can be relocated technically (pure Java). But Deephaven's 97
  files compile against `org.jpy` names, so a relocated FFM would need a second
  build of all of them. That is the "two builds" option in disguise. Rejected.
- **A Java-side selector in `JpyInit`.** Too late. By the time `JpyInit.init()`
  runs (`engine/table/src/main/java/io/deephaven/engine/util/jpy/JpyInit.java:37-48`),
  `JpyInit` has already linked `org.jpy.PyLibInitializer` from the class path.
  A bootstrap main with a child `URLClassLoader` could pick the jar, but
  Deephaven's formula compiler reads `java.class.path`
  (`engine/table/src/main/java/io/deephaven/engine/context/QueryCompilerImpl.java:954`),
  and the bootstrap would have to keep the two in sync. Re-exec'ing the JVM
  doubles startup. Rejected.
- **A hybrid multi-release jar (future option).** Base `org/jpy/*` = JNI classes
  (v55). `META-INF/versions/25/org/jpy/*` = FFM classes plus a `PyLib`/`DL` that
  dispatch on the kind of `jpy.jpyLib` (`.so` = JNI natives, `.py` = FFM). JNI
  natives bind lazily by name, so one `PyLib` class can declare them and only
  call them in JNI mode. One jar, any JDK, JDK 21 `javac` still reads the base
  classes, and no launcher class path logic. It needs real jpy work, and
  multi-release jars on Deephaven's class path, in its shading and in IDEs are
  untested here.

Whatever Java does, `JpyInit` should tell Python which jar won. It can check
`Class.forName("org.jpy.ffm.Bootstrap")` and set `JPY_BACKEND` in the
`introspect.py` subprocess environment. Today `ProcessBuilder` gets no env
changes
(`py/jpy-config/src/main/java/io/deephaven/jpy/JpyConfigFromSubprocess.java:87`).
The prototype `dual/JavaFirst.java` does this. It removes any chance of the
Python side guessing differently from the jar.

## 4. Selection logic

**Inputs, and when each is fixed:**

| Input | Python-first (`deephaven_server`) | Java-first (start script / docker) |
|---|---|---|
| Python version | `sys.version_info`, `sysconfig.get_config_var('Py_GIL_DISABLED')`, known at once | Not known to the shell. Must run the configured Python: `deephaven.python.name`, else `$VIRTUAL_ENV/bin/python`, else `python3` (`JpyConfigFromSubprocess.java:21-44`). The system property is hard to read from shell, because it sits inside `JAVA_OPTS`/`START_OPTS`. |
| JDK version | `java_home` argument or `JAVA_HOME` (`start_jvm.py:88`); read `<java_home>/release` (`JAVA_VERSION="25.0.3"`), no subprocess | `$JAVA_HOME/release`, or `java -version` if only `java` on `PATH` |
| Fixed at | first `import jpyutil`/`jpy`, inside `deephaven_internal.jvm.init_jvm` (`py/server/deephaven_internal/jvm/__init__.py:62-77`) | `exec java` (class path); the Python side follows `JPY_BACKEND` |
| Overrides | `JPY_BACKEND=jni\|ffm` | `JPY_BACKEND=jni\|ffm`, exported to the JVM and so to `introspect.py` and the embedded Python |

**Rule (prototype `choose()` in `dual/shim/_jpy_select.py`):**

1. `JPY_BACKEND=jni` or `ffm` wins.
2. Use FFM if CPython >= 3.12 and the FFM backend is installed and one of these
   holds: the JDK is >= 25, or the Python is free-threaded, or no JNI backend is
   installed (for example Python 3.15 before JNI wheels exist).
3. Otherwise use JNI.

On free-threaded Python with JDK < 25, neither backend works. FFM fails with a
clear `UnsupportedClassVersionError` (see the forced case in section 6).

**Python-first, what Deephaven changes:** `start_jvm` resolves `java_home`, reads
its `release` file, and either sets `JPY_BACKEND` or calls the selector, all
before `deephaven_internal.jvm.init_jvm` imports `jpyutil`. The same JDK number
should pick the vmoptions file. Today `start_jvm.py:52` always uses
`dh-default.vmoptions`, which holds `-XX:GCLockerRetryAllocationCount=128`, and
the embedded-server jars only get `createVmOptions`, not `createVmOptions25`
(`py/embedded-server/java-runtime/build.gradle:36-41`). The jars directory must
hold only the JNI jar, or none. With the FFM backend, `create_jvm` puts its
bundled jar first unless the first jpy jar is already FFM
(`ffm/python/jpy.py:232-265`). With the JNI backend, an FFM jar earlier on the
class path would shadow the C `PyLib`. `deephaven_server/jars` is globbed in
filesystem order (`start_jvm.py:29-30,109`), so with both jars there the result
would depend on order.

**Java-first, what Deephaven changes:** the start script runs the rule before
`exec java` and appends the chosen jar to `CLASSPATH`. It exports
`JPY_BACKEND`. It also picks `etc/dh-default-25.vmoptions` on JDK 25. Today it
always uses `dh-default.vmoptions` (`unixStartScript.txt:139-140`), even though
the distribution already ships both files
(`io.deephaven.java-toolchain-conventions.gradle:297-301`). The FFM jar also
needs `--enable-native-access=ALL-UNNAMED`. `JpyInit` passes `JPY_BACKEND` to
the `introspect.py` subprocess, as described in section 3. The cost is one
extra Python start (tens of ms) before the JVM.

**Docker:** both versions are build arguments (`OPENJDK_VERSION` default 21,
`PYTHON_VERSION` default 3.12; `deephaven-server-docker/server.hcl:49-55`).
The image can set `ENV JPY_BACKEND=...` at build time and label it, the way it
already labels `io.deephaven.server.java.version`
(`contexts/server/Dockerfile:141-143`). The start script logic then only
confirms it. The pins that must change are
`docker/server-jetty/src/main/server-jetty/requirements.txt:9` (`jpy==2.1.0`)
and `deephaven-server-docker/contexts/server-base/requirements.txt:7`
(`jpy>=2.1.0`).

## 5. Design options

| | A. Two builds/images | B. Dual-backend `jpy` 3.x + launcher selection | C. B plus a hybrid multi-release jar |
|---|---|---|---|
| jpy work | none beyond FFM; FFM wheel under its own dist name | per-CPython wheels that also carry the JNI build in `_jpy_backends/jni`; `py3-none-any` FFM wheel; shims + selector (~80 lines, prototyped) | B plus a `PyLib`/`DL` that dispatch JNI vs FFM, a multi-release jar build, both CI matrices on one artifact |
| Deephaven work | second server tarball, second image tag, second embedded-server wheel or extra, release + test matrix x2 | start script picks jar + vmoptions + exports `JPY_BACKEND`; `start_jvm` picks before `jpyutil`; `JpyInit` passes `JPY_BACKEND` to the subprocess; Gradle ships two jars outside the generated class path; requirements `jpy>=3` | `start_jvm`/`JpyInit` changes only; jar ships as today |
| User experience | must pick the right artifact; wrong pick fails at start | one artifact; auto with `JPY_BACKEND` override | one artifact; auto |
| Risk | low code risk, high support cost; dist naming still needed | moderate: shell logic in the start script; shims must stay small | higher: multi-release jars in shading/IDEs/javac untested; JNI and FFM release cadences tied together |
| Effort | S in code, L in release ops | M (jpy S-M, Deephaven M) | L |

Option A still has to solve the PyPI name problem. If the FFM wheel is
published as `jpy` 3.x, every `jpy>=2.1.0` requirement picks it on Python 3.12+:
`py/server/setup.py:63`, `py/embedded-server/setup.py:64`, the server-base
image's requirements, and every released Deephaven. Users on JDK 17 or 21 then
fail at JVM start. Option A therefore needs the FFM wheel under its own dist
name, or Deephaven pins `jpy<3` and users switch by hand.

The plan's "dual-track release" decision (`FFM_JPY_PLAN.md:28`) still holds
under B. The JNI line stays maintained, and its JNI build goes into the
`_jpy_backends/jni` part of the 3.x cp wheels.

**Recommendation: B.** It keeps the selection in one place on each side, Python
by `_jpy_select` and Java by the start script plus `JpyInit`. The prototype
proves it, and it keeps PyPI `jpy` 3.x safe for older Deephaven releases on
JDK < 25. Those keep getting the JNI backend automatically, with one exception
(below). Treat C as a follow-up if the start-script logic proves fragile. Do not
publish the FFM-only wheel as PyPI `jpy` 3.x.

One gap in B for old Deephaven releases: Java-first on JDK 25 with Python 3.12+.
Their class path has the C 2.1.0 jar, but an unprompted dispatcher would pick
FFM from `JAVA_HOME` and report `jpy.py` as `jpyLib`. Those releases already
fail on JDK 25 because of the GCLocker flag unless the user overrides
`JAVA_OPTS`. If that matters, the dispatcher's auto rule could prefer JNI when it
runs as a non-interactive `introspect.py` subprocess with no `JPY_BACKEND`. Not
prototyped.

## 6. Experiment

Everything is in the scratchpad's `dual/` directory: new uv venvs `v311`,
`v312`, `v313t` (and `naive`, `t*` for packaging checks). No existing venv was
touched. Inputs: the JNI jpy 2.1.0 cp311/cp312 wheels from the uv cache, the
FFM wheel and jar from `ffm/build/dist`, the JNI jar
`~/.gradle/caches/.../org.jpyconsortium/jpy/2.1.0/.../jpy-2.1.0.jar`, and JDKs
21.0.11 and 25.0.3 (Temurin, sdkman).

The prototype named the JNI backend `c`, as a `JPY_BACKEND` value and as the
`_jpy_backends/c` folder. The plan now uses `jni` for both. The commands and
outputs below are kept as they were recorded.

Commands:

```
bash dual/setup.sh          # shims + _jpy_backends/{c,ffm} into v312 (both), v311 (C only), v313t (FFM only)
bash dual/run_pyfirst.sh    # Python-first matrix -> pyfirst.out
bash dual/run_javafirst.sh  # Java-first matrix   -> javafirst.out
bash dual/naive.sh          # naive coexistence   -> naive.out
bash dual/apidiff.sh        # org.jpy API diff, javac 21 vs FFM jar -> apidiff.out
bash dual/tags2.sh          # wheel tag selection -> tags.out
```

Python-first (`pyfirst.py`: `import jpyutil`, `jpyutil.init_jvm()`,
`import jpy`, `jpy.get_type('java.lang.String')('hello').length()`):

```
auto,  3.12 + JDK 25   backend ffm  jpy -> ffm/jpy.py                   5  java 25.0.3
auto,  3.12 + JDK 21   backend c    jpy -> c/jpy.cpython-312-darwin.so  5  java 21.0.11
c,     3.12 + JDK 25   backend c    jpy -> c/jpy.cpython-312-darwin.so  5  java 25.0.3
ffm,   3.12 + JDK 21   UnsupportedClassVersionError: org/jpy/ffm/Bootstrap ... class file version 69.0
auto,  3.11 + JDK 25   backend c    jpy -> c/jpy.cpython-311-darwin.so  5  java 25.0.3
auto,  3.13t + JDK 25  backend ffm  jpy -> ffm/jpy.py                   5  java 25.0.3
```

For the forced FFM-on-JDK-21 case, the JVM prints the true cause. The FFM
`jpy.py` then raises "org.jpy.ffm.Bootstrap not found on the class path"
(`ffm/python/jpy.py:316` in the source; line 269 in the older built wheel), which is misleading. A check of the JDK version
before `JNI_CreateJavaVM` would give a better message.

Java-first (`JavaFirst.java`, run as `java --enable-native-access=ALL-UNNAMED
-cp <one jar> JavaFirst.java <venv python>`). It mirrors `JpyInit` and
`JpyConfigExt`: it runs Deephaven's own `introspect.py` in a subprocess with
`JPY_BACKEND` taken from the jar that won, then calls
`PyLibInitializer.initPyLib`, `PyLib.setProgramName` and `PyLib.startPython`,
then evaluates jpy from Python:

```
3.12 + JDK 25, auto   launcher ffm  jar jpy-ffm-3.0.0.dev0.jar  jpyLib .../ffm/jpy.py                  python 3.12.12  jpy .../ffm/jpy.py                  -> 5
3.12 + JDK 21, auto   launcher c    jar jpy-2.1.0.jar           jpyLib .../c/jpy.cpython-312-darwin.so python 3.12.12  jpy .../c/jpy.cpython-312-darwin.so -> 5
3.12 + JDK 25, c      launcher c    jar jpy-2.1.0.jar           jpyLib .../c/jpy.cpython-312-darwin.so python 3.12.12  jpy .../c/...                       -> 5
3.11 + JDK 25, auto   launcher c    jar jpy-2.1.0.jar           jpyLib .../c/jpy.cpython-311-darwin.so python 3.11.14  jpy .../c/...                       -> 5
3.13t + JDK 25, auto  launcher ffm  jar jpy-ffm-3.0.0.dev0.jar  jpyLib .../ffm/jpy.py                  python 3.13.9   jpy .../ffm/jpy.py                  -> 5
```

Without `PyLib.setProgramName(jpy.programName)`, the embedded uv Python could
not find its standard library ("No module named 'encodings'"). Deephaven sets
it (`py/jpy-ext/src/main/java/io/deephaven/jpy/JpyConfigExt.java:78`), so this
is not new. Any launcher or test must keep that call.

Not covered: Linux and Windows, Deephaven itself running on the dispatcher
(only `jpyutil`/`jpy` and Deephaven's `introspect.py` were used), the old C
`jpy` 2.x wheel installed next to the dispatcher (its top-level `.so` would
shadow the shim; the dispatcher's metadata should conflict with it, which it
does when both are named `jpy`), and the multi-release jar.

## 7. Second prototype, in the branch (2026-12-04)

The §6 prototype is gone. This one is in `ffm/dual/`, built from this branch:
the JNI jar from `mvn package` (`target/jpy-2.3.0-SNAPSHOT.jar`), the JNI modules
from `python setup.py build_ext` (3.11 and 3.12), and the FFM classes from
`ffm/build.sh`. `ffm/dual/package.py` makes one wheel per CPython, for
example `jpy-3.0.0.dev0-cp312-cp312-macosx_11_0_arm64.whl`, installed with uv
into fresh venvs. macOS arm64, Temurin JDK 21.0.11 and 25.0.3.

Changes from §2 and §6:

- The backend names are `jni` and `ffm`, and the folders `_jpy_backends/jni/`
  and `_jpy_backends/ffm/`.
- One `jpyutil.py` with a `backend=` argument replaces the `jpyutil` shim.
  The JNI and FFM `jpyutil.py` differ only in the `initPyLib` arguments.
- The choice happens in `jpyutil.init_jvm` or `write_config_files`, or on the
  first `import jpy`, not on `import jpyutil`.
- Both jars map `jpy.jpyLib` and `jpy.jdlLib` to their own backend
  (`org.jpy.BackendPaths`). So Java-first no longer needs `JPY_BACKEND` to
  match the jar: §5's gap for old Deephaven releases on JDK 25 closes once
  they use a 3.x jar.
- The auto rule no longer prefers FFM on free-threaded Python. Open question.

Python-first (`ffm/dual/experiment.sh`, which runs `ffm/dual/pyfirst.py`):

```
3.12 JDK25 auto                    backend ffm  jpy -> _jpy_backends/ffm/jpy.py                  5  java 25.0.3
3.12 JDK21 auto                    backend jni  jpy -> _jpy_backends/jni/jpy.cpython-312-darwin.so  5  java 21.0.11
3.12 JDK25 backend='jni'           backend jni  jpy -> _jpy_backends/jni/jpy.cpython-312-darwin.so  5  java 25.0.3
3.12 JDK25 JPY_BACKEND=jni         backend jni  jpy -> _jpy_backends/jni/jpy.cpython-312-darwin.so  5  java 25.0.3
3.12 JDK21 backend='ffm'           ERROR ImportError: jpy: the 'ffm' backend needs JDK 25 or newer; this JDK is 21
3.12 JDK25 import jpy, then jni    ERROR RuntimeError: jpy: the 'ffm' backend is already in use in this process; the 'jni' backend cannot be loaded as well
3.12 JDK25 import jpy, then auto   backend ffm  jpy -> _jpy_backends/ffm/jpy.py                  5  java 25.0.3
3.12 JDK25 backend='bogus'         ERROR ValueError: jpy: unknown backend 'bogus'; use 'jni', 'ffm' or 'auto'
3.11 JDK25 auto                    backend jni  jpy -> _jpy_backends/jni/jpy.cpython-311-darwin.so  5  java 25.0.3
3.11 JDK25 backend='ffm'           ERROR ImportError: jpy: the 'ffm' backend is not installed for Python 3.11
```

Java-first (`ffm/dual/JavaFirst.java`, one jar on the class path, config
written by `python -m jpyutil` on JDK 25, run on JDK 25):

```
C jar, config auto (JDK25)         config jpyLib _jpy_backends/ffm/jpy.py                    python jpy _jpy_backends/jni/jpy.cpython-312-darwin.so  -> 5
C jar, config --backend jni        config jpyLib _jpy_backends/jni/jpy.cpython-312-darwin.so python jpy _jpy_backends/jni/jpy.cpython-312-darwin.so  -> 5
FFM jar, config auto (JDK25)       config jpyLib _jpy_backends/ffm/jpy.py                    python jpy _jpy_backends/ffm/jpy.py  -> 5
FFM jar, config --backend jni      config jpyLib _jpy_backends/jni/jpy.cpython-312-darwin.so python jpy _jpy_backends/ffm/jpy.py  -> 5
```

jpy's own Python suite through the installed wheel (`ffm/dual/suite.sh`, the 22
files `setup.py` runs): 154/154 in each of 3.12 JDK 25 `jni`, 3.12 JDK 25
`ffm`, 3.12 JDK 21 auto (picked `jni`) and 3.11 JDK 25 auto (picked `jni`).
The FFM JUnit tests (`ffm/junit.sh`, 3.12) still pass 81/81 after the
`PyLib` change. The C JUnit tests (`mvn test`, JDK 25, through the installed
wheel with a config that names `_jpy_backends/ffm/jpy.py` and `jdl.py`) pass
80 of 81 with `LifeCycleTest` skipped, as in jpy's own CI. So the JNI jar mapped
both paths to its own modules.

Not covered: Linux and Windows, free-threaded and 3.13+ builds of the wheel,
Deephaven, CI, a `py3-none-any` FFM-only
wheel next to these, and upgrading from an installed JNI jpy 2.x wheel.
