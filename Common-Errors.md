This page contains a list of various errors emitted by the VSL compiler you may get. Some of these don't have a specific solution. 


## CRT Not Found
VSL links with the ['C runtime'](https://en.wikipedia.org/wiki/Crt0) which simply allows a VSL program to start correctly across various platforms. The C-runtime is generally at `/usr/lib/crt{0,1,i}` however if this is not found you will get this error. Your options are:

 1. Instead, you can compile to an object file using `vsl build -t obj` 
    1. If you have `clang` run: `clang <object file> -o myexe.out`
    2. If you have `gcc` run: `gcc <object file> -o myexe.out`
 2. Locate your C-runtime and post an [issue](https://github.com/vsl-lang/VSL/issues/new) specifying your OS, OS version, and the location of the C-runtime you have found for your OS
 3. Post an [issue](https://github.com/vsl-lang/VSL/issues/new) with your OS, and the version of the OS, and maybe in a future version, support will be added.