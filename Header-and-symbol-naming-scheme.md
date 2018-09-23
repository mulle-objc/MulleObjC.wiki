MulleObjC is the point where we move from the C compiler to the Objective-C compiler, coming up from mulle-objc-runtime. But there are C functions, that can be callable from C only. So it is two-facing in more than only the inclusion part.

## Symbol Naming

The Apple ObjC Functions are written in camel-case like `NSExtraRefCount`. Picking up on this, 
functions that deal with id/Class as types are also camel-cased.

> The mulle-objc-runtime doesn't really deal with id/Class, that's part of MulleObjC. 

Functions dealing with structs and other scalars use lowercase and underscores, except if they are 
part of a family of functions that need to be camel-cased.

## Source Name case

So Objective-C is always camel-cased for historical reasons. C files are always underscore with 'hyphen' (instead of underscore), except when they contain camel-case functions (s.a.)

## Source Name prefix

Apple compatible classes/protocol need to keep the `NS` prefix, but non compatible classes should not use the `NS` prefix to make them distinct. That where the 'MulleObjC' prefix comes into play.

Apple structs like `NSRange` also keep the camel-case in their C files, though these are C only. Now what prefix does MulleObjC use for non-compatible C files. `mulle-objc` is unfortunately somewhat tainted by the mulle-objc-runtime already, but alas it is the logical choice.


## Header Naming

What would be great to provide for C is:

* headers that are compilable with C (no #import f.e.) that are not tied to the runtime
* headers that are compilable with C (no #import f.e.) that **are** tied to the runtime (i.e. `mulle_objc_get_universe`, -lmulle-objc-runtime)

What would be great to provide for ObjC is:

* set of headers, that do not include the full runtime headers and dependents, because of the pollution of namespace and downstream sources getting too many implicit definitions (e.g. mulle-buffer could be exchanged in the future for something else)

But that doesn't work at the moment.


## Header Provisioning

Header                  | Description
------------------------|--------------------------------------------------------------------------
`include.h`             | All C libraries MulleObjC depends on and that must be exposed upwards
`MulleObjC.h            | Combines `include.h` with all public headers for Objective-C only
`mulle-objc-minimal.h`  | Does not include `include.h` all C headers with minimal runtime tie in
`mulle-objc.h`          | Combines `include.h` with all C headers 




 
