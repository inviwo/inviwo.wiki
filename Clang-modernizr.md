http://llvm.org/docs/GettingStarted.html

* Checkout LLVM:
```
cd where-you-want-llvm-to-live
svn co http://llvm.org/svn/llvm-project/llvm/trunk llvm
```

* Checkout Clang:
```
cd where-you-want-llvm-to-live
cd llvm/tools
svn co http://llvm.org/svn/llvm-project/cfe/trunk clang
```

* Checkout Compiler-RT:
```
cd where-you-want-llvm-to-live
cd llvm/projects
svn co http://llvm.org/svn/llvm-project/compiler-rt/trunk compiler-rt
```

* Get the Test Suite Source Code [Optional]
```
cd where-you-want-llvm-to-live
cd llvm/projects
svn co http://llvm.org/svn/llvm-project/test-suite/trunk test-suite
```
* Get libstd
```
cd where-you-want-llvm-to-live
cd llvm/projects
svn co http://llvm.org/svn/llvm-project/libcxx/trunk libcxx
```
* Make out of source build dir
```
cd where-you-want-to-build-llvm
mkdir build (for building without polluting the source dir)
cd build
```
* run CMake ``` cmake path/to/llvm/source/root ``` Set the __CMAKE_INSTALL_PREFIX__

* Build CMake for inviwo with __CMAKE_EXPORT_COMPILE_COMMANDS__ to generate a compilation database (compile_commands.json)

* Run the modenizr
```
clang-modernize -p <compilation database directory> 
                -style=file     
                -format 
                -add-override 
                -loop-convert 
                -use-nullptr 
                file1.cpp file2.cpp
```