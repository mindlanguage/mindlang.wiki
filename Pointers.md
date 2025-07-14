# Pointers

Mindlang supports pointers in the typical C fashion with int* etc.

However all pointer types are syntactic sugar for a template called `ptr`.

So basically `int*` becomes `ptr!int` behind the scene.

```
&value // takes the address
*address // takes the value
```