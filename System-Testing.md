# System Testing

Our system testing framework allows developers to develop on sourceror with confidence. It is built on avajs. 

To start, run
```
yarn test
``` 

To run just the tests that are affected based on files that were changed
```
yarn test-watch
```

Tests can be found in the `sourceror-driver/testing` dir.

### Why ava
The first iteration of the testing framework was built on jest. However there were some issues faced with this implementation - including bugs and missing features in experimental support features. Ava aims to solve some the issues faced with jest in these discussions. Compared to other frameworks like mocha, ava is also highly opinionated, and runs tests concurrently. It's a pretty neat tool that we'd like to introduce to sourceror. 

### Test Environment
We provide two kinds of testing facilities. The format of test inputs and outputs are based on `compileAndRunTest`, and are similar across both environments. Hence, tests can simply be ported over from the js-slang test suite with minimal revisions, and reused across our tests.

1. Node CLI: 
Tests are executed with the Node CLI and their output is checked against a set of assertions. We also provide a mocked browser environment (though, this may not be necessary anymore since we introduced browser testing).

2. Browser Testing: 
End to end Tests can be executed in a browser environment with the help of [puppeteer](https://github.com/puppeteer/puppeteer). Essentially, puppeteer launches a headless Chrome for the tests. We expose our execution function `compileAndRunTest` to the page, and evaluate it with actual parameters passed in (source code, source chapter). 

### Writing tests 
Tests in both environments are executed with ava. Its testing features are quite extensive - for more details on the specifics, it might be helpful to checkout [ava's documentation](https://github.com/avajs/ava). Do note that the 'ava' import must be found at the top of every test file.

Here's an example of a simple test: 
```
test('Check that stack is at most 10k in size', async t => {
    const code: string = stripIndent`
    function f(x) {
      if (x <= 0) {
        return 0;
      } else {
        return 1 + f(x-1);
      }
    }
    f(10000);
    `;
    const chapter: number = 1;
    const res = (await compileAndRunTest(code, chapter));
    t.timeout(10000);
    t.is(res.resultStatus, "error");
    t.is(res.result, '');
    t.regex(res.errors.message, RegExp("^Maximum call stack size exceeded"));
});
```

### Test Options
Our tests are compatible with experimental WASM opts.

### Continuous Integration
Test executions are directly integrated into our CI workflow. There is a github workflow setup that runs appropriate test commands whenever a new change is pushed to the repository. 
