### OpenGL context switches
Debugging context switches can be hard. When using Qt and having the qt sources available one can put a break point at the end of ```void QGLContext::makeCurrent()``` in qgl.cpp to see when ever the context switches. Additionally one can add an action to the break point printing ```Active Context: {QGLContext::currentContext()}``` to see which context that gets activated. This will be the same value as one will get from the Inviwo's ``` RenderContext::activeContext()```. 


### Visual Studio breakpoint condition for std::string
Some times you only want to break when a function is called on a specific object, not for all objects. For this one can add conditions to the break point in VS. But to be able to compare a object identifier which is often a string one has to do some fiddly stuff to implement the comparison, here we are checking ```mystring``` for "MyIdentifier": 
```{.cpp}
strcmp(mystring._Mypair._Myval2._Bx._Ptr, "MyIdentifier")==0
``` 