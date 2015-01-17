To build from source, use [homebrew](http://brew.sh/) to install packages.

**Required packages**
* __XCode__ 
* __CMake => 2.8.4__ brew install cmake
* __Qt5__ brew install qt5

**Optional packages**
* __Python3__ brew install python3

**Setup Instructions**

1. Clone all repos to your computer. Remember that you choose the parent directory of the repo, such that choosing _~/Inviwo_ for inviwo-dev will put your files in _~/Inviwo/inviwo-dev_

2. Run CMake (terminal or gui) and run configure using the inviwo-dev directory as your source, and a build directory of your choice outside of the source code.

3. Add path to modules outside of inviwo-dev in **IVW_EXTERNAL_MODULES** in the format of "_~/Inviwo/otherrepo/modules;~/mysite/myrepo/mymodules_". Run configure.

4. Then run "make" on your build directory and you will find the application in build/bin/inviwo.

5. DONE!