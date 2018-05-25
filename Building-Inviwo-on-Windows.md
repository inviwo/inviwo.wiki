**Recommended setup**
* __Visual Studio 2017 (latest update)__
* __Qt >=5.6 64-bit__

**1)** Install development software and libraries

* [Visual Studio](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx) >=2015 Update 3 is required 
* [CMake](https://cmake.org/download/) >= 3.2.0 is required. Install and choose to add CMake to your PATH  
* [Qt binaries](https://www.qt.io/download-open-source/) >= 5.6 is recommended, >= 5.3 is supported. During the installation, in the components list, make sure that the 64 bit version of your visual studio version is selected (`Qt/Qt 5.9.1/msvc2017 64-bit` as of writing), as the default would only install the Qt Creator. Add the Qt binary directory (`Qt/5.9.1/msvc2017_64/bin`) to your PATH. 
* Any Git client, [SourceTree](http://www.sourcetreeapp.com/) or [TortoiseGit](https://code.google.com/p/tortoisegit/) is recommended.

**2)** Clone inviwo to your computer. Remember that you choose the parent directory of the repo, such that choosing _C:/Inviwo_ for inviwo will put your files in _C:/Inviwo/inviwo_

**3)** Start CMake-gui, enter the path to the source and your preferred build folder and hit configure. Select desired modules (IVW_MODULE_*) and run configure again. When selecting the compiler, make sure that you select the version of __Visual Studio__ that you have installed. Note: That only 64-bit is supported, 32-bit will not compile correctly. 

**4)** Add path to modules outside of inviwo in **IVW_EXTERNAL_MODULES** in the format of _C:/Inviwo/otherrepo/modules;C:/mysite/myrepo/mymodules;_. Note use of front slash and no space between modules. Run configure.

**5)** Generate and start up your development environment!!!

## Common errors
### Everything compiles but at runtime you get "failed to load QT symbols dll load errors"
Make sure that the same Qt version used for building is found when running the application. A common source of this error is that Anaconda is installed, which includes another Qt version and has added itself to the PATH environment variable. Make sure that the Qt version used for building is **before** the Anaconda path in the PATH.

### Everything compiles but at runtime you get "failed to load python.dll"
Add the path to the Python bin folder to your PATH environment variable.
You can find the path to the Python binary in Visual Studio by right clicking on the inviwo-module-python3 project and go to "Properties->Linker->Input->Additional dependencies".

## Recommended Visual studio setup (Optional)

* Keep computer responsive during compiling. 

Make sure that multiplying the two following options does not exceed the number of cores your computer has. Recommended on an 8-core machine: 1) 2-4,  2) 4.

**1)** Visual Studio: Tools->Options->Projects and Solutions->Build and Run->maximum number of parallel project builds 

**2)** CMake: Set IVW_MULTIPROCESSOR_COUNT