VSL relies pretty heavily on LLVM for most targets. This is a quick guide with the _recommended_ way to install LLVM so it works with VSL. Any errors you encounter during this process would be an issue with LLVM so we recommend you leave an issue with them.

These instructions are for macOS/Linux but shouldn't be too much different for you Windows users. 

## Dependencies

 - CMake
 - [dependencies LLVM specifies](https://llvm.org/docs/GettingStarted.html#requirements)

## Installation Process
Hopefully this isn't out of date by the time you are reading this:

 1. Download the [LLVM source code](http://releases.llvm.org/download.html). VSL should support the latest LLVM version at all times but 7.0.0 is what was tested on when this was written. Untar it however you want.
    ```bash
    svn co http://llvm.org/svn/llvm-project/llvm/trunk llvm
    ```
 2. Navigate to the source directory
 3. Navigate to the `tools` directory 
 4. Run the following steps:
    ```bash
    mkdir build
    cd build
    cmake .. -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=WebAssembly
    ```
     - macOS users: add `-GXcode` flag for parallel builds with Xcode installed
 5. To build run:
    ```bash
    cmake --build .
    ```
     - note: this will take long time and lots of CPU
 6. To install, then run the following:
    ```bash
    cmake --build . --target install
    ```