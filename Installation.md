VSL is can range from easy to install to more difficult depending on your OS. You _must_ have the following installed:

 - Node.js >= 6.11
 - LLVM >= 7.0 [see recommended LLVM build instructions](https://github.com/vsl-lang/VSL/wiki/building-LLVM). LLVM binaries should be exposed in PATH. Earlier versions _may_ work but they are untested.
 - Any linker (like `ld`) or C toolchain (preferred, like `clang` or `gcc`)
 - CMake >= 3.0

For WebAssembly support, you must have:

 - Binaryen (https://github.com/WebAssembly/binaryen). binaries exposed to PATH

## Easy Install from NPM
The easiest way to install VSL is using:

```bash
$ npm i -g vsl
```

### NPM Installation Help

#### I get Error: Could not locate the bindings file.
Make sure you have `llvm` installed and related libraries including. Check your LLVM installation by checking if the following commands work: `llc`, `lli`, `llvm-config`, `llvm-as`. Run `llc -version` and see if you see `x86-64`/`x86` under "Registered Targets". If not all of these work, check your LLVM installation.

If the above works, try building from source (below).

#### I get nan.h: no such file or directory
If you cannot locate `nan.h`, run:

```bash
$ npm i -g nan
```

and then install using:

```bash
$ NODE_PATH=$(npm config get prefix)/lib/node_modules CMAKE_LIBRARY_PATH=$(node -e "require('nan')") npm i -g vsl
```

#### "There is no Visual C++ compiler installed. Install Visual C++ Build Toolset or Visual Studio."
Update your CMake to the latest version. Specifically 3.x

## Build from source
If you have problems from NPM or just want to build from source follow these steps.

 1. Locate your VSL source
 2. `npm install`
 3. If there is no `lib` directory, run `npm build`

### Source Installation Help

#### llvm-node-related errors
Assuming you have a `lib` directory, run:

```bash
$ rm -rf node_modules
$ npm install
```

#### Could not find a package configuration file provided by LLVM
If when building you get a message similar to:

```
CMake Error at CMakeLists.txt:6 (find_package):
  Could not find a package configuration file provided by "LLVM"
```

that means CMake cannot find the LLVM cmake files. If you have LLVM properly installed this can be fixed using:

```bash
export LLVM_DIR=$(llvm-config --cmakedir)
```

if this does _not_ fix it, check if the LLVM CMake directory exists:

```bash
type $(llvm-config --cmakedir)
```

if it does not exist then you probably should rebuild LLVM. Recommended to reference the [LLVM build guide for VSL](https://github.com/vsl-lang/VSL/wiki/building-LLVM).

#### I get nan.h: no such file or directory
If you cannot locate `nan.h`, run:

```bash
$ rm -rf node_modules
$ npm i --ignore-scripts
$ npm i nan
```

and then install using:

```bash
$ CMAKE_LIBRARY_PATH=$(node -e "require('nan')") npm i -g .
```

#### "There is no Visual C++ compiler installed. Install Visual C++ Build Toolset or Visual Studio."
Update your CMake to the latest version. Specifically 3.x

---

If you need help installing VSL, don't hesitate to leave an issue.