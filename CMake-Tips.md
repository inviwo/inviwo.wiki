Before starting CMake give it some hints, 

###Export the following environment variables for different packages
* __QT__ CMAKE_PREFIX_PATH=/path/to/qt/;
* __HDF5__ HDF5_ROOT="/path/to/hdf5"

#### PowerShell

$env:PATH="[other paths];C:\Qt\Qt5.13.0-VS2019-64Bit\5.5\msvc2019_64\bin"

$env:HDF5_ROOT="C:\Program Files\HDF_Group\HDF5\1.8.13-VS2012-64Bit"

#### Bash
export CMAKE_PREFIX_PATH=/usr/local/Cellar/qt5/5.13.0/;