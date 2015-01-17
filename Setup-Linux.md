### Recommended setup

* __KDevelop 4__ (includes cmake)
* __Qt 5 (=> 5.2)__ (Google for installation guide for your linux version)

### Required packages

* __CMake 2.8 (=> 2.8.4)__ apt-get install cmake
* __Qt 4 or 5 (=> 4.8)__ apt-get install libqt4-dev
(May require run: apt-get install libicu48)

### Setup Instructions

1. Clone all repos to your computer. Remember that you choose the parent directory of the repo, such that choosing _C:/Inviwo_ for inviwo-dev will put your files in _C:/Inviwo/inviwo-dev_

2. Run CMake (terminal or gui) and run configure using the inviwo-dev directory as your source, and a build directory of your choice outside of the source code.

3. Add path to modules outside of inviwo-dev in **IVW_EXTERNAL_MODULES** in the format of "_C:/Inviwo/otherrepo/modules;C:/mysite/myrepo/mymodules_". Run configure.

4. Then run "make" on your build directory and you will find the application in build/bin/inviwo.

5. DONE!

### Troubleshooting

For Ubuntu [12.04]

* May require install of:
  
  libicu48