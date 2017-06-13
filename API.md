## Main API

```ecmascript 6
    const runup = require('runup')
    const mode = 'dev' // or 'build'
    const modelFiles = ['my-companies-base-model', './project']

    runup(mode, modelFiles).then(
        engine => console.log('runup started successfully'),
        error => console.error('runup failed miserably', error)
    )
```


## Engine

The Engine object exposes useful internal Runup functionality.
It's mainly used in dev/prd/check flows.
Update flows use a [special variant](#engine-stub).

Common:
 
* `list()`: returns a promise of an array of all source files in your project, relative to `model.in`.
* `search(patterns, files)`: returns promise of a subset of `files` that matches `patterns` ([glob pattern][glob] or array of patterns).
    If `files` is omitted `list()` is used. 
* `match(file, patterns)`: returns true if `file` matches `patterns` ([glob pattern][glob] or array of patterns), false otherwise.
* `resolveIn(path)`: concatenates `model.in` with the given path and normalizes it according to the platform.
* `resolveOut(path)`: concatenates `model.out` with the given path and normalizes it according to the platform.
* `process(path, flowName)`:  process an asset with the given flow (this is not the name of a flow file but rather dev, prd, check...).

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
* `search(patterns, files)`
* `match(file, patterns)`
* `resolveIn(path)`
* `resolveOut(path)`
* `process(path, flowName, includeContent)`
* `get(path, includeContent)`
* `getCached(path, includeContent)`
* `getAllCached(includeContent)`

Note that methods that yield assets have an additional includeContent argument.
By default, Runup filters out the `data` property from returned assets to avoid sending unnecessary data over the network (although it's usually only local).
If you need data, set the argument to true.


## Asset object
 
The Asset object exposes asset (meta-) data and related functionality:

* `path`: relative path of the asset.
    E.g. if "http://localhost:3000/styles/main.css" is rthe request URI, path will be "styles/main.css".
* `in`: path resolved against model.in = "<model.in>/<asset.path>".
    This usually corresponds to the path of your source file.
* `out`: path resolved against model.out = "<model.out>/<asset.path>"
* `type`: [mime type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types).
* `data`: anything accepted as body by [Express 4's `response.send()`](http://expressjs.com/en/4x/api.html#res.send):
    Buffer, string, object, or array.
* `addDependency(...files)`: add asset dependencies; `files` should be paths to source files, absolute or relative to `model.in`.
* `addWarning(...warnings)`: register any encountered warnings.
* `addError(...errors)`: register errors. Errors can be any value, but standard [Error objects](https://nodejs.org/api/errors.html#errors_class_error) are usually more useful.
 

[glob]: https://github.com/micromatch/micromatch#matching-features
