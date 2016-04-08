# Introduction

Inviwo is an extendable C++ framework for easy prototyping of interactive applications. 
It provides a network editor for the designing of data flow networks, which are automatically
evaluated and executed to produce output on one or more output processors (typically a canvas).
The data flow in such a network runs from top to bottom, and the nodes are referred to as 
processors. Besides these processors two more first class objects exist. Ports, which are 
used to exchange data in between processors, and properties, which define the state of a processor.

# Network

Ownership hierarchy of inviwo network components
```
                                                      
                   ┌─────────────┐                    
                   │             │                    
                   │   Network   │                    
                   │             │                    
                   └──────┬──────┘                    
        ┌─────────────────┼─────────────────┐         
 ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐  
 │             ├┐  │             ├┐  │             ├┐ 
 │    Link     │├┐ │  Processor  │├┐ │ Connection  │├┐
 │             │││ │             │││ │             │││
 └─┬────┬──────┘││ └─┬────┬──────┘││ └─┬────┬──────┘││
   └─┬──────────┘│   └─┬──┼───────┘│   └─┬──────────┘│
     └──┼────────┘     └──┼────────┘     └──┼────────┘
         ─       ┌────────┴────────┐       ─          
          ▼──────▼──────┐   ┌──────▼──────▼           
          │             ├┐  │             ├┐          
        ┌─▶  Property   │├┐ │    Port     │├┐         
        │ │             │││ │             │││         
        │ └─┬────┬──────┘││ └─┬───────────┘││         
        │   └─┬──┼───────┘│   └─┬──────────┘│         
        │     └──┼────────┘     └───────────┘         
        └────────┘                                    
```
Solid line represent ownership, dashed lines represents references.  

## Processor

Processors are the primary objects the user interacts with inside the network editor. 
Usually, they are dragged from the processor list on the left onto the network editor,
before they are connected. Processors receive input data and generate output data through 
ports, whereby the ports on the top boundary are referred to as inports, and the ports on 
the bottom boundary are referred to as outports. Each processor has a set of properties, 
which define its current state. Upon selection of a processor in the network editor, 
its properties are shown in the property list on the right, where they can be edited.

Processors can exchange information in two ways. First, they can exchange data through 
their ports, whereby equally colored ports are of same type and can thus exchange data. 
Port connections can be established by connecting two ports via drag-and-drop. Besides the 
ports, the properties of a processor can be linked in order to synchronize their values. 
Links can be established by connecting two processors via drag-and-drop while pressing 
the ALT key.

To distinguish processors in a network, they have unique identifiers which can be edited 
by the user. Initially the identifier will be equal to the type of the processor, which 
is shown in italic below the identifier. Furthermore, the processor shows whether it is 
correctly connected through the status light.

### Property
### Port

#### ImagePorts
Resizing options for image ports
```
                                                ImageOutport                              
                                          isHandlingResizeEvents()                        
                                                                                          
                              True (default)                          False               
                   ┌──────────────────────────────────┬──────────────────────────────────┐
                   │ Outport::Size = max(Inports      │ Outport::Size = Outport::size    │
                   │ requested sizes)                 │ (no resize of data)              │
                   │ (resize the data in the outport  │                                  │
            False  │ if needed)                       │                                  │
          (default)│                                  │                                  │
                   │ Inport::Size = Inport requested  │ Inport::Size = Inport requested  │
                   │ size                             │ size                             │
 ImageInport       │ (return a resized copy if        │ (return a resized copy if        │
                   │ needed)                          │ needed)                          │
  isOutport-       │                                  │                                  │
 Determining-      ├──────────────────────────────────┼──────────────────────────────────┤
    Size()         │ Outport::Size = max(all inports  │ Outport::Size = Outport::Size    │
                   │ requested sizes)                 │ (no resize of data)              │
                   │ (resize the data in the outport  │                                  │
             True  │ if needed)                       │                                  │
                   │                                  │                                  │
                   │ Inport::Size = Outport::size     │ Inport::Size = Outport::size     │
                   │ (no copy)                        │ (no copy)                        │
                   │                                  │                                  │
                   │                                  │                                  │
                   └──────────────────────────────────┴──────────────────────────────────┘
```

## Connections
## Links

# Evaluation
## Invalidate
## Process

# Modules
In Inviwo most functionality comes from modules. The core framework defines a collection of extension 
points where modules can add functionality. For example a module can supply [Processors](#processor), 
DataReaders, [Properties](#property), Ports, Widgets, etc. 

## Structure
The physical structure of a Inviwo module is as follows

```                                                                                                        
                                                                                                        
File / Folder                 Type   Description                                                        
                                                                                                        
└──▶examplemodule              M     <lowercase name>module                                             
    │                                                                                                   
    ├──▶CMakeLists.txt         M     CMake project definition                                           
    │                                                                                                   
    ├──▶examplemodule.h        M     <lowercase name>module.h for module registration                   
    │                                                                                                   
    ├──▶examplemodule.cpp      M     <lowercase name>module.cpp for module registration                 
    │                                                                                                   
    ├──▶examplemoduledefine.h  S     <lowercase name>moduledefine.h declspec defines                    
    │                                                                                                   
    ├──▶depends.cmake          P     List of dependencies to other modules / cmake packages             
    │                                                                                                   
    ├──▶readme.md              P     Description of the module, used by CMake             
    │                                                                                                   
    ├──▶data                   P     Folder for non code stuff                                          
    │   │                                                                                               
    │   ├──▶images             S     Image resources                                                    
    │   │                                                                                               
    │   ├──▶portinspectors     S     Port Inspectors                                                    
    │   │                                                                                               
    │   ├──▶scripts            S     Script resources                                                   
    │   │                                                                                               
    │   ├──▶volumes            S     Volume resources                                                   
    │   │                                                                                               
    │   └──▶workspaces         P     Workspaces, listed in File::Examples::ExampleModule                
    │                                                                                                   
    ├──▶docs                   P     Put documentation here.                                                                   
    │   │                                                                                               
    │   └──▶images             P     Put images that should show up in doxygen here                     
    │                                                                                                   
    ├──▶ext                    P     Put all external lib under ext. So they can easily be excluded     
    │   │                                                                                               
    │   ├──▶externallib1       S     External lib 1                                                     
    │   │                                                                                               
    │   └──▶externallib2       S     External lib 2                                                     
    │                                                                                                   
    ├──▶datastructures         S     Put data structures here                                           
    │                                                                                                   
    ├──▶processors             S     Put processors here                                                
    │                                                                                                   
    ├──▶properties             S     Put properties here                                                
    │                                                                                                   
    ├──▶glsl                   S     If using OpenGL, put shaders here                                  
    │                                                                                                   
    ├──▶cl                     S     If using OpenCL, put kernels here                                  
    │                                                                                                   
    └──▶tests                  P     Test related things               
        │                                                                                               
        ├──▶images             S     Image test resources                                               
        │                                                                                               
        ├──▶volumes            S     Volume resources                                                   
        │                                                                                               
        ├──▶unittests          S     Put unittests here
        │                                                                                               
        └──▶regression         P     Regression Test workspaces, listed in File::Test::ExampleModule.   
                                     Automatically Run in regression tests on jenkins                   
                                                                                                        
  Type   Explanation                                                                                    
───────────────────────────────────────────────────────────────────────────────────                     
    M    Mandatory, these are needed for the module to work.                                            
    P    Programmatically used, these are files and folders that the framework                          
         will look for or take advantage of in some way.                                                
    S    Suggested, these a just suggestions to keep modules looking                                    
```

A new module can easily be create by using [make-new-module](#module-creation) script.


# Testing

## Unittest

## Regression tests
The regression.py script in the tools folder it use to generate regression reports.
```
usage: regression.py [-h] -i INVIWO [-c CONFIG] [-o OUTPUT]
                     [-r [REPOS [REPOS ...]]] [-m [MODULES [MODULES ...]]]
                     [-s [SLICE]] [--include [INCLUDE]] [--exclude [EXCLUDE]]
                     [-l] [--imagetolerance IMAGETOLERANCE]

Run regression tests

optional arguments:
  -h, --help            show this help message and exit
  -i INVIWO, --inviwo INVIWO
                        Paths to inviwo executable (default: None)
  -c CONFIG, --config CONFIG
                        A configure file (default: )
  -o OUTPUT, --output OUTPUT
                        Path to output (default: None)
  -r [REPOS [REPOS ...]], --repos [REPOS [REPOS ...]]
                        Paths to inviwo repos (default: None)
  -m [MODULES [MODULES ...]], --modules [MODULES [MODULES ...]]
                        Paths to folders with modules (default: [])
  -s [SLICE], --slice [SLICE]
                        Specifiy a specific slice of tests to run (default: )
  --include [INCLUDE]   Include filter (default: )
  --exclude [EXCLUDE]   Exclude filter (default: )
  -l, --list            List all tests (default: False)
  --imagetolerance IMAGETOLERANCE
                        Tolerance when comparing images (default: 0.0)
```

The most basic usage is by running
```
python3 regression.py -i <path/to/inviwo.exe>
```
the script will the automatically try and find a configfile called pyconfig.ini somewhere in that path
and that file is automatically generated there by CMake by default.

After the script has run it will by default generete a html report in the ```<buildfolder>/regress/report.html```

The regression script will by default look for regression test at the ```<module>/test/regression```
where it will assume a folder structure like this. The script will use the first ".ivw" file as is finds as workspace 
and the first "*.py" file as a script file. The script file is optional. All "*.png" will be assumed to be reference files
and will be compare to the genrerated images from the workspace/script.
```
────▶regression               
     │                        
     ├───▶test1               
     │    │                   
     │    ├──▶test1.inv   
     │    │                   
     │    └──▶canvas1.png     
     │                        
     └───▶test2               
          │                   
          ├──▶test2.inv   
          │                   
          ├──▶script.py          
          │                   
          ├──▶config.json          
          │                   
          ├──▶canvas1.png     
          │                   
          └──▶canvas2.png     
```
Aditionally a "config.json" file can optionally be added, where one can specify a toloerance per reference image 
```
{
  "image_test" :  {
    "differenceTolerance" : {
       "canvas1.png"   : 0.00001
    }
  }
}
```

# Developer Utils

## Module creation
To create a new module there is a utility python script available in the tools folders.
The script will create all the files for you and fill them in with the needed information.

```
usage: make-new-module.py [-h] [-d] [-v] [-i IVWPATH] [-c BUILDDIR]
                          modules [modules ...]

Add new modules to inviwo

positional arguments:
  modules               Modules to add, form: path/name1 path/name2 ...

optional arguments:
  -h, --help            show this help message and exit
  -d, --dummy           Don't write actual files (default: False)
  -v, --verbose         Print extra information (default: False)
  -i IVWPATH, --inviwo IVWPATH
                        Path to the inviwo repository. Tries to find it in the
                        current path (default: )
  -c BUILDDIR, --cmake BUILDDIR
                        Rerun CMake in the specified build directory (default:
                        None)
```


## File/Processor creation
```
usage: make-new-files.py [-h] [-p] [-i IVWPATH] [-c BUILDDIR] [-nh] [-ns] [-f]
                         [-v] [-g] [-d] [--force]
                         names [names ...]

Add new files to Inviwo. typical usage: python.exe ./make-new-files.py --cmake
../build ../modules/mymodule/path/to/h-file/MyNewClass

positional arguments:
  names                 Classes to add, form: path/to/h-file/NewClassName
                        Note: the path should be to where the header should be
                        even if you do not genereate a header

optional arguments:
  -h, --help            show this help message and exit
  -p, --processor       Make a skeleton inviwo processor (default: False)
  -i IVWPATH, --inviwo IVWPATH
                        Path to the inviwo repository. If now given the script
                        tries to find it in the current path (default: None)
  -c BUILDDIR, --cmake BUILDDIR
                        Rerun CMake in the specified build directory (default:
                        None)
  -nh, --no-header      Don't add header file (default: False)
  -ns, --no-source      Don't add source file (default: False)
  -f, --frag            Add fragment shader file (default: False)
  -v, --vert            Add vertex shader file (default: False)
  -g, --geom            Add geometry shader file (default: False)
  -d, --dummy           Write local testfiles instead (default: False)
  --force               Overwrite exsting files (default: False)
```


## Pythons Settings
The python scripts take advantage of a settings file __tools/pyconfig.ini__ where the path to _CMake__ can be defined
```
[CMake]
path = C:\Program Files (x86)\CMake\bin\cmake.exe
``` 