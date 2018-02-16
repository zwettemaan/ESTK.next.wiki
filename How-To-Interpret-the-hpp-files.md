The .hpp files are in a continuous state of flux.

For a bunch of classes, I've not guessed anything yet. Those are listed in 

ScCore/OpaqueTypes.hpp
ScScript/OpaqueTypes.hpp

There are essentially, placeholders.

For some classes I've created a .hpp file but not 'fleshed them out' just yet. You'll find a barren class definition. 

For fleshing out a class, I rely on 

https://github.com/zwettemaan/ESTK.next/wiki/Entry-Points-in-AdobeScCore-AdobeExtendScript-Frameworks

This is stuff I got from dumping the framework entry points. 

What is missing from this info is whether these calls return anything and if they do, what they return. 

Also missing is any class hierarchy: I don't know what derives from what.

When I flesh out a .hpp file with this info, I do know the signature of the parameters going into the method call, and whether the method is const or not. 

All the rest is guesswork.

E.g. I need to guess, if I suspect some object is returned, whether I get a pointer, a reference or copy of the object and I need to guess whether this is a const pointer or reference or not.

Things I don't know: if/when a pointer is returned, who owns the pointer? Should it be freed after use or not? 

Should/can I use 'auto_ptr' wrappers? 

What is the InterfacePtr<> about. Is this an InDesign InterfacePtr, or an 'ExtendScript system look-alike'? 

What about the container wrappers? ScCore::THashTable and ScCore::TSimpleArray I suspect these are some template wrappers similar to the C++ std classes, and I made something up that might or might not work.

Stepping through the assembly code in Xcode is useful.
