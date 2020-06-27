VSL relies pretty heavily on LLVM for most targets. This is a quick guide with the _recommended_ way to install LLVM so it works with VSL. Any errors you encounter during this process would be an issue with LLVM so we recommend you leave an issue with them.

These instructions are for macOS/Linux but shouldn't be too much different for you Windows users. 

## Dependencies

 - CMake (needed to build LLVM and the VSL executable itself)
 - [dependencies LLVM specifies](https://llvm.org/docs/GettingStarted.html#software)

## Installation Process
Hopefully this isn't out of date by the time you are reading this:

 1. Download the [LLVM source code](http://releases.llvm.org/download.html). VSL should support the latest LLVM version at all times (last tested on v9.0.0). You can also clone the latest from SVN. Navigate inside the directory
    ```bash
    git clone --depth 1 https://github.com/llvm/llvm-project.git
    cd llvm-project
    ```
 1. <strong>(Optional</strong>, recommended for WASM<strong>)</strong> Clone the lld linker ([[svn link]](http://llvm.org/svn/llvm-project/lld/trunk)) in the `tools` directory
    ```
    cd tools
    svn co http://llvm.org/svn/llvm-project/lld/trunk lld
    cd ..
    ```
 1. Create a build directory and inside of it run cmake with the LLVM build flags to generate the build files.
    ```bash
    mkdir build
    cd build
    cmake ../llvm -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=WebAssembly
    ```
     - **Recommended** (for WASM): compile with the `lld` linker using: `-DLLVM_ENABLE_PROJECTS=lld`
     - macOS users: add `-GXcode` flag for parallel builds with Xcode installed
     - consider: adding `-DCMAKE_BUILD_TYPE=Release` to do a 'release' build of LLVM which may provide better errors in case of internal compiler errors.
 1. To build run:
    ```bash
    cmake --build .
    ```
     - note: this will take long time and lots of CPU
 6. To install, then run the following:
    ```bash
    cmake --build . --target install
    ```
     - You may need to add `sudo` depending on OS and user permissions