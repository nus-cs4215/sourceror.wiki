# Tail Call Optimization

### Why Proper Tail Calls? (PTC)

First, PTC reduces stack space. We can do this by reusing the stack space of the earlier frame instead of pushing another frame onto the call stack. This removes the problem of a stack overflow with deep recursive calls. 

Next, being able to return directly from the tail called function is efficient. This eliminates return processing of the intermediate functions.

Last, it might help with garbage collection for locally allocated objects because there are no more stack references to the object.

### Tail Calls with WASM proposal

In the [WASM tail call proposal](https://github.com/WebAssembly/tail-call/blob/master/proposals/tail-call/Overview.md) outlined, opcodes `0x12` and `0x13` are reserved for tail calling convention. When WASM tail call is enabled, we can simply utilize the proposal by encoding the appropriate opcodes. Browsers would then be able to retrieve from the protected stack. However, currently this is only supported with experimental wasm features on Chrome V8. In other cases, we will have to utilize our PTC implementation. 

### The Proper Tail Calls (PTC) implementation 

Our changes are in line with what we see in SICPJS. Changes are made throughout the frontend-estree, ir, as well as backend-wasm. In the frontend-estree, we’re identifying functions and return statements to mark them as tail callable. IR functions now keep a `tail_call` property, as with expression kinds for function applications and direct function applications. 

```
pub struct Func {
    pub params: Box<[VarType]>, // list of function parameters (including closure)
    pub result: Option<VarType>, // if `None`, it means that this function never returns (e.g. it guarantees to trap or infinite loop, see the generated runtime error function)
    pub expr: Expr, // body of the function, must either return Void or return the correct result type
    pub tail_call: bool, // whether the fn is tail-callable or not
    pub signature_filter: Vec<(Box<[VarType]>, VarType, FuncIdx)>, // list of possibly acceptable signatures (param_types, return_type, constrained_func).
                                                                   // If a signature is not in this list, then it will be guaranteed to error;
                                                                   // but converse need not be true.  All entries must be a subtype of `params`.
                                                                   // `constrained_func` (funcidx) is a version of this function that has the specified param_types and return_type of this entry.
                                                                   // (i.e. if the caller can guarantee to have the correct types,
                                                                   // then it can emit code to call the constrained_func instead of the current one)
                                                                   // this list should not contain the entry where all the param types and return type are identical to the current one
                                                                   // (because there is no use for a self-reference)
}

Appl {
        func: Box<Expr>,
        args: Box<[Expr]>,
        location: SourceLocation, // will be displayed in the error message if the signature mismatches
        tail_call: bool,
    }, // function application (operators are functions too).  Closure parameter is implicitly prepended to the argument list.  Called using Source indirect calling convention (closure, length, and callerid as i32 params; others are Any and on unprotected stack). Static type of func must be func.

    DirectAppl {
        funcidx: FuncIdx,
        args: Box<[Expr]>,
        tail_call: bool,
    }, // direct function application (operators are functions too).  No closure will be prepended.
```

Proper tail calls should not only be performed in usual return statements but in conditionals, calls, and with various operators. Backend-wasm is where most of the logic resides in, specifically with regards to encoding function bodies – which will be explained below.   


### Trampolining 

Trampolining is a technique for tail-call elimination. The idea is to convert the tail recursive function into it into an iterative form, such that no additional stack frames need to be set up. Rather, we can perform the equivalent of a “jump”.

We can’t do much with the protected stack – hence, the general idea behind this implementation is the manipulation of the unprotected stack to keep track of tail calls. 

In tail call elimination, functions either produce a return value or it returns the result of calling another function (but without doing anything with that result). In our implementation, functions will return an i32 tag (either 0 or 1) denoting if the tail call can be continued or not.

Encoding of the tail call will be performed during trampolining. While the function is tagged as a tail call, we can pop from the unprotected stack, and keep making indirect calls. This will also place `tail_call` on the stack. Once the function is not marked as a tail call, we can simply obtain the return value from the unprotected stack and perform the post application calling convention.


### Testing 

By default, the backend is run with all wasm options set to `false`. 

This should be overwritten by our wasm feature detection library if it detects that the browser environment supports any of the 3 listed options. If you would like to test it with the wasm experimental return instead, pass in the following options: 
```
            backend_wasm::Options {
                wasm_bulk_memory: false,
                wasm_multi_value: false,
                wasm_tail_call: true,
            },
```

Tests on tail calls have been done, but there might be bugs as not all test cases have been covered. We’ve constructed some tests based on programs whose recursion depth should normally cause a stack overflow, and transformed them into tail calls to confirm the results. You can either test this out with our ava test suite, or as a user on cadet-frontend. 

[PTC-Cadet](https://github.com/nus-cs4215/sourceror/blob/master/wiki_files/ptc-source.png)

In terms of performance, it seems to be consistent with current implementations of our Source-to-WASM compiler. The above function returns in over 8s with Source3, but in 612ms with Source3 WebAssembly - a ~15x improvement! 

