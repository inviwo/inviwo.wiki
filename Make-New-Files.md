Adding a new file to inviwo:

* Create a pair of .h and .cpp file at appropriate locations
* Add them to the appropriate CMakeLists.txt file
* Add them to the svn tree
* Set the svn file ending property to native
* rerun cmake

Or use the pythonscript make-new-files in inviwo/tools.

usage: 
```python
make-new-files.py [-h] [--dummy] [--svn] [--cmake BUILDDIR] names [names ...]
```
Typical usage:
```python
python.exe ./make-new-files.py --svn --cmake ../build ../include/inviwo/path/to/h-file/MyNewClass
```

positional arguments:
  names ::             Classes to add, form: path/to/h-file/NewClassName

optional arguments:
  -h, --help ::       show this help message and exit
  --dummy    ::       Write local testfiles instead (default: False)
  --svn      ::       Add files to svn, and set file ending to native (default: False)
  --cmake BUILDDIR ::  Rerun cmake in the specified build directory (default: None)