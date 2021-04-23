# Arrays
Arrays follow the spec of Source 3. Arrays in sourceror have the following properties:

* Arrays here are higher order types that are able to contain a mix of all other types in source (including arrays, which means we have support for nested arrays). 
* Arrays are also heap allocated at runtime, meaning that we are not able to statically allocate heap memory during compilation and we also need to handle the garbage collection for arrays once they are no longer in use. 
* Arrays are not growable in the sense that more elements can be appended to the array at runtime (`arr[i] = newElement`). We need to handle the case where the required space for the array exceeds the allocated space.

## Implementation Details
The following techniques were used for support and optimization

### Boxing
As Source arrays are heterogeneously-typed in the sense that a single array is able to hold multiple variable types. In order to support this feature, arrays are treated like the equivalent Typescript `Array<Any>`. 

![Memory Layout](https://github.com/nus-cs4215/sourceror/blob/master/wiki_files/array_mem_layout.png)

Each entry is prefixed with an `i32` tag which contains its type ID. This allows raw bytes in the linear memory to be interpreted as the correct type by `sourceror-driver`.

Theoretically, a homogeneously-typed `Array<T>` in Typed-Source would be more space efficient, as such an array would only contain a single type of element. We would be able to remove the `i32` tag for each element and have a single tag for the entire array.

### Variable Widening
All elements are optionally widened to `i64` for easier implementation. `boolean`, `string` pointers and `array` pointers are originally represented as `i32` but are widened to `i64` when being written to arrays. `number` and `function` are left as is (hence _optional_ widening). This trade off was made to make it easier for `sourceror-driver` to deal with uniformly sized variables when reading from the linear memory.

### String Pool
The string pool is also used as another optimisation. String entries in arrays are de-duplicated and placed in a common string pool. Pointers are used to represent occurrences of strings; if an array has multiple similar string entries (`["abc", "abc", "abc"]`), it will be encoded to hold the same addresses. Scanning is done in `lib-frontend` for occurrences of strings. 

![String Pool](https://github.com/nus-cs4215/sourceror/blob/master/wiki_files/string_pool.png)

This optimisation is possible because Source `string`s are immutable; operations such as concatenation create new copies of strings in memory, rather than modifying the existing string.

### Nested Arrays
Nested arrays are supported as `i32` pointers in the parent array. They can be read recursively from `sourceror-driver`.

### Appending Elements (WIP)
When appending elements, there might be a need to call something like `reallocate()` if the number of elements exceed the allocated space for the array. 
