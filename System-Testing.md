# System Testing

Our system testing framework allows developers to develop on sourceror with confidence.

To start, run 
`yarn test` 

To run just the tests that are affected based on files that were changed, 
`yarn test-watch`

### Why ava?
The first iteration of the testing framework was built on jest. However there were some issues faced with this implementation - including bugs and missing features in experimental support features. Ava aims to solve some the issues faced with jest in these discussions. Compared to other frameworks like mocha, ava is also highly opinionated, and runs tests concurrently. It's a pretty neat tool that we'd like to introduce to sourceror. 

### Test Environment
We provide two kinds of testing facilities:
1. NodeJS CLI: 
- Tests are executed with the NodeJS CLI and 

2. Execution of tests in browser environment with headless puppeteer

### Writing tests 
Tests in both environments are executed with ava. For more details on the specifics, it might be helpful to checkout [ava's documentation](https://github.com/avajs/ava).

### Test Options
Tests can be directly ported from the _js-slang_ test suite with minimal revision 


### Continuous Integration 


[ x ] Github workflow integration
[ x ] Test Cases are directly taken from js-slang, but some of the error messages need to be changed accordingly
[ x ] Testing with compileAndRun
[ x ] Compatibility opts for experimental wasm
[ x ] Parallel CI runs