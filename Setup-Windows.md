**Recommended setup**
* __Visual Studio 2013__
* __Qt >=5.4 64-bit with OpenGL__

**1)** Install development software and libraries

* Visual Studio (2008, 2012, and 2013 is frequently tested)
* [CMake 3.* or 2.8](http://www.cmake.org/cmake/resources/software.html) (=> 2.8.11) (Install and choose to add CMake to your PATH)  
* [Qt binaries](http://download.qt.io/archive/qt/) for the installed Visual Studio version (Qt5 recommended)
* Any Git client, [SourceTree](http://www.sourcetreeapp.com/) or [TortoiseGit](https://code.google.com/p/tortoisegit/) is recommended.

**2)** Clone inviwo-dev to your computer. Remember that you choose the parent directory of the repo, such that choosing _C:/Inviwo_ for inviwo-dev will put your files in _C:/Inviwo/inviwo-dev_

**3)** Start CMake, select desired modules (IVW_MODULE_*) and run configure using the inviwo-dev directory as your source, and a build directory of your choice outside of the source code.

**4)** Add path to modules outside of inviwo-dev in **IVW_EXTERNAL_MODULES** in the format of _C:/Inviwo/otherrepo/modules;C:/mysite/myrepo/mymodules;_. Note use of front slash and no space between modules. Run configure.

**5)** Generate and start up your development environment!!!