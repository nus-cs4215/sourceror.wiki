# Arrays
Arrays follow the spec of Source 3. Arrays in sourceror have the following properties:

* Arrays here are higher order types that are able to contain a mix of all other types in source (including arrays, which means we have support for nested arrays). 
* Arrays are also heap allocated at runtime, meaning that we are not able to statically allocate heap memory during compilation and we also need to handle the garbage collection for arrays once they are no longer in use. 
* Arrays are growable as more elements can be appended to the array at runtime (`arr[i] = newElement`). We need to handle the case where the required space for the array exceeds the allocated space.

## Implementation Details
The following techniques were used for support and optimization

### Boxing
As Source arrays are poly-typed in the sense that a single array is able to hold multiple variable types. In order to support this feature, arrays are treated like the equivalent Typescript `Array<Any>`. 

### String Pool

