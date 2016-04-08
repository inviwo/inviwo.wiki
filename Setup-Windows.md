**Recommended setup**
* __Visual Studio 2015__
* __Qt >=5.6 64-bit__

**1)** Install development software and libraries

* Visual Studio (>=2013 is required) (The next release (0.9.7) will be the last one that will support Visual Studio 2013. After 0.9.7 we will require Visual Studio 2015. The switch will happen in the beginning of May. The latest Visual Studio version is available at https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
* [CMake 3.* or 2.8](http://www.cmake.org/cmake/resources/software.html) (=> 2.8.11) (Install and choose to add CMake to your PATH)  
* [Qt binaries](http://download.qt.io/archive/qt/) for the installed Visual Studio version (Qt5.3+ recommended)
    Select a binary of this sort:  __`qt-opensource-windows-x86-msvc2013_64_opengl-5.4.1.exe`__
    Make sure that you get one for the __Visual Studio__ version that you are using. And if you plan to build Inviwo in 64-bits (recommended) make sure you have __'64'__ in the name. Older version of Qt also comes without OpenGL by default so make sure you have __'opengl'__ in the name if there are several to choose from. After installing make sure that the Qt bin folder is in the system path. Then CMake will have a much easier time finding the dependencies, and Inviwo will be able to find any lib files.
* Any Git client, [SourceTree](http://www.sourcetreeapp.com/) or [TortoiseGit](https://code.google.com/p/tortoisegit/) is recommended.

**2)** Clone inviwo-dev to your computer. Remember that you choose the parent directory of the repo, such that choosing _C:/Inviwo_ for inviwo-dev will put your files in _C:/Inviwo/inviwo-dev_

**3)** Start CMake, select desired modules (IVW_MODULE_*) and run configure using the inviwo-dev directory as your source, and a build directory of your choice outside of the source code. When selecting compiler, make sure that you select the version of __Visual Studio__ that you have installed. Also if you plan to build using 64-bits make sure to select the __win64__ version of the compiler.

**4)** Add path to modules outside of inviwo-dev in **IVW_EXTERNAL_MODULES** in the format of _C:/Inviwo/otherrepo/modules;C:/mysite/myrepo/mymodules;_. Note use of front slash and no space between modules. Run configure.

**5)** Generate and start up your development environment!!!

***

**Recommended Visual studio setup (Optional)**

* Keep computer responsive during compiling. 

Make sure that multiplying the two following options does not exceed the number of cores your computer has. Recommended on an 8-core machine: 1) 2-4,  2) 4.

**1)** Visual Studio: Tools->OptionsProjects and Solutions->Build and Run->maximum number of parallel project builds 

**2)** CMake: Set IVW_MULTIPROCESSOR_COUNT.

