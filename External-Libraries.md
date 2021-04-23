### External Libraries

Currently, MISC and MATH libraries are supported by Source §1 WASM. We would like to extend it for [external libraries](https://sicp.comp.nus.edu.sg/source/External%20libraries/) as well.

To do that, we will have to work with the Foreign Function Interface (FFI). Our current FFI is able to work with strings, numbers, booleans & undefined. In theory RUNES and CURVES should be implementable via the current FFI, but that wouldn’t be optimal. We can extend the FFI to support passing opaque object handles, which allows us to marshall a reference to an object representing the rune or the curve. This allows perform functions like such in the future:

```
turn_upside_down(Handle) -> Handle
```

Complex objects are stored on the JavaScript side, in an array. This way, we can map simple array indexes to complex objects to be passed to WASM.

```
setObject(o: any): number {
  this.object_store.push(o);
  return this.object_store.length - 1;
}
```

When the function is called again to obtain the object handle, we simply need to pass in the array index to retrieve the object. 

```
getObject(index: number): any {
  return this.object_store[index];
}
```

Here is a list of functions which are to be supported by the [RUNES](https://source-academy.github.io/source/RUNES/) library. 


