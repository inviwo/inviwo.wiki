# Dependenices
## Required packages
* __GCC >= 8 or Clang >= 7__
* __CMake >= 3.12__ 
* __Qt >= 5.12__ (Latest Recommended) 
* (git) 
* freeglut3-dev
* xorg-dev

```
sudo apt-get install build-essential cmake cmake-qt-gui git freeglut3-dev xorg-dev
```

# Getting the source and building inviwo
1. Clone the source: ```git clone --recurse-submodules https://github.com/inviwo/inviwo.git```
1. Start the CMake gui: ```cmake-gui &```
1. 1. Specify the path to the source code and where you want the build directories
1. 1. Hit configure, select Unix Makefiles (repeat until no read options are available) 
1. 1. Hit Generate
1. In a terminal, go to the build folder and run make: ```make -j8``` (where 8 is the number of threads you want to use for building) 
1. When done, start inviwo ```./bin/inviwo```
