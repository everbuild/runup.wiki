## Main API

```ecmascript 6
    const runup = require('runup')
    
    const model = {
        mode: 'dev', // or 'build'
        extend: ['my-companies-base-model', './project'], // can also be a single string
        verbose: true // false by default
        // ...
    }

    runup(model).then(
        engine => console.log('runup started successfully'),
        error => console.error('runup failed miserably', error)
    )
```
The model object you pass to `runup` is treated as a [[normal model as described here|Model]].
You can use `extend` to load specific model files.
In fact, this is exactly how the [[CLI]] does it.


## Engine

The Engine object exposes useful internal Runup functionality.
It's mainly used in dev/prd/check flows.
Update flows use a [special variant](#engine-stub).

Common:
 
* `list()`: returns a promise of an array of all source files in your project, relative to `model.in`.
* `search(patterns, [files])`: returns promise of a subset of `files` that matches `patterns` ([glob pattern][glob] or array of patterns).
    If `files` is omitted `list()` is used. 
* `match(file, patterns)`: returns true if `file` matches `patterns` ([glob pattern][glob] or array of patterns), false otherwise.
* `resolveIn(path)`: concatenates `model.in` with the given path and normalizes it according to the platform.
* `resolveOut(path)`: concatenates `model.out` with the given path and normalizes it according to the platform.
* `process(path, [scenario])`:  process an asset for the given scenario (dev, prd or check; defaults to dev in dev mode, prd in prd mode).
* `translateIn(path, from)`: get a path relative to `model.in` from a `path` that is relative to `from`,
    where `from` should be an absolute path to a file (not a directory!).
* `unixify(path)`: on Windows, replaces '\' by '/', on other platforms returns path as is.
* `promise(fn)`: convenience function that translates a function call using a [Node style callback](node-cb) to a promise.
  `fn` should be a function that accepts a single callback.
  The returned promise resolves when the callback is called without error, and is rejected when the callback is called with error.

Dev only:

* `get(path)`: returns promise to dev asset, which may be from cache if available or freshly processed otherwise.
* `getCached(path)`: returns cached promise to asset, or `undefined` if not yet cached.
* `getAllCached()`: return promise to array of all cached assets.

Prd only:

* `hash(data, path)`:  hashes `data` and returns a new `path` with added hash value.


## Engine Stub

A client stub exposing a similar API as the [engine used in other flows](#engine) for update flows. 
All method calls are dispatched via WebSocket to the real engine running in the Runup process.
This means all methods are asynchronous and return promises.
Other than that, results are the same as before.

Available methods:

* `list()`
* `search(patterns, [files])`
* `match(file, patterns)`
* `resolveIn(path)`
* `resolveOut(path)`
* `process(path, [scenario], [includeContent])`
* `get(path, [includeContent])`
* `getCached(path, [includeContent])`
* `getAllCached([includeContent])`

Note that methods that yield assets have an additional includeContent argument.
By default, Runup filters out the `data` property from returned assets to avoid sending unnecessary data over the network (although it's usually only local).
If you need data, set the argument to true.


## Asset object
 
The Asset object exposes asset (meta-) data and related functionality:

* `path`: relative path of the asset.
    E.g. if "http://localhost:3000/styles/main.css" is the request URI, path will be "styles/main.css".
* `in`: path resolved against model.in = "<model.in>/<asset.path>".
    This usually corresponds to the path of your source file.
* `out`: path resolved against model.out = "<model.out>/<asset.path>"
* `type`: [mime type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types).
* `data`: generated content - string or [Buffer](https://nodejs.org/api/buffer.html).
* `addDependency(...files)`: add asset dependencies; `files` should be paths to source files, absolute or relative to `model.in`.
* `addWarning(...warnings)`: register any encountered warnings.
* `addError(...errors)`: register errors. Errors can be any value, but standard [Error objects](https://nodejs.org/api/errors.html#errors_class_error) are usually more useful.
 

[glob]: https://github.com/micromatch/micromatch#matching-features
[node-cb]: https://nodejs.org/api/errors.html#errors_node_js_style_callbacks