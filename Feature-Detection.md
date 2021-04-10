# Feature Detection 

While the initial MVP for WebAssembly's API was completed in 2017, the new features being proposed have to undergo WASM's [Standardization Process](https://github.com/WebAssembly/meetings/blob/master/process/phases.md). The proposals will have to go through several stages which takes time. While some features we intend to use are not yet supported by browsers, it would be good to develop these features ahead of time (perhaps using experimental flags in the Node.js cli), while keeping these features disabled in the browser. Feature detection is accomplished using the `wasm-feature-detect` `npm` library, and can be passed as a compilation flag to sourceror.

![Feature Detection](https://github.com/nus-cs4215/sourceror/blob/master/wiki_files/feature_detect_table.png)

Refer to the [WASM Roadmap](https://webassembly.org/roadmap/) for the updated feature support.

## Implementation Details

### Flags
The following compilation flags are currently included:
```rs
Options {
    wasm_multi_value,
    wasm_bulk_memory,
    wasm_tail_call
}
```

### Shimming
The `wasm-feature-detect` library attempts to detect `worker_threads`, which is a Node.JS module. In order to run it in a browser environment such as `cadet-frontend`, we will have to shim a no-op using `module-replace-webpack-plugin`:
```js
webpackConfig.plugins.push(
     new ModuleReplaceWebpackPlugin({
       modules: [{
         test: /^worker_threads$/,
         replace: './shims/Worker.js'
       }]
     })
)
```

### Async
Feature detection is async by default, and best to be called using `await`.