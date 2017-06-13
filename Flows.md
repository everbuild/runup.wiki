If you expected Runup to also magically compile your Sass/less/stylus/... files, lint, bundle, transpile your JS files, 
optimize/minify/uglify/mangle them... you might be in for a small disappointment.
 
Runup is only a platform.
It merely allows running such tasks in an efficient way.
Defining them is still up to you.
Luckily, Runup helps you out with a powerful and flexible extension mechanism, called flows.
 
You can define a flow for each of the following **scenarios**:
 
* **dev**: process an asset for development use: do the absolute minimum amount of work needed to show/run/debug it in your browser (bundle JS files, compile SASS files,...).
* **prd**: process an asset for production use: optimize as much as possible and take all the time needed for that (transpile, minify,...).
* **check**: verify the correctness of a source file (lint, test,...)
* **update**: runs in your browser when an asset is modified and determines how to respond to that.

You can define each scenario separately for different asset categories (e.g. JS files, CSS files,...).
See [Config](Config.md).

More or less useful defaults are provided for all flows, so you only need to worry about those you care about.


# Flow files
 
Flows are defined in standard Node.js files that export a single flow function.
The signature of that function is slightly different for the different flow scenarios, see below.
Each flow is like a small program in which you perform all tasks you need for the given scenario and asset category.
They can be as simple or as complex as you require.
You’re free (encouraged actually) to split your code into separate files to improve readability and reuse, as you would with any program.

Flow files sit in a `flows` directory, which can be configured.
They are referred to by their file name/path, relative to the `flows` directory.
The `.js` extension is optional, as with any Node require.

For example:
 
```ecmascript 6
{
    assets: [
        {
            filter: '**/*.js',
            dev: 'js/dev' // -> flows/js/dev.js
        }
    ]
}
```


# dev & prd flows

These types of flows both produce data for a given asset and have the same signature:

```ecmascript 6
module.exports = (asset, engine) => { // export a flow function
    asset.type = 'text/plain' // mime type
    asset.data = `Hi there! I'm ${asset.path}.` // data returned to the browser (dev) or saved as output (prd)
    return new Promise() // optionally return a promise if your flow does asynchronous work
}
```

The [engine object](Api.md#engine) exposes the API of the Runup engine.

The [asset object](Api.md#asset) contains properties pertaining to the asset being processed.
In dev mode, asset objects are cached, so you will get the same object for each processing of the same asset.
You're free to add properties to it and reuse them in subsequent executions.
This can be useful for some optimizations.
For example, Rollup allows you to pass in a previous bundle so that it doesn't have to reprocess unchanged files.

The contents of the asset is expected to be assigned to the `data` property of the asset object.

It's usually also a good idea to set the mimetype of the asset via the `type` property of the asset object.
If unspecified, browsers will usually default to "application/octet-stream" and download the asset rather than show it.

If the return value of your flow function is a promise, Runup will wait until it is resolved before considering the asset as ready.
The actual value the promise resolves with, or any return value other than a promise, is ignored.

If the promise is rejected, or your function throws an error, the error value will be recorded/reported.
If it's a dev flow and the asset was successfully processed before, the existing data will be returned to the browser.
This can be very useful in order to not constantly break your app while you're editing.

Prd flows are run when performing a build.
Often they start with exactly the same tasks as dev, then do further tasks that are only needed for prd.
That's why it's often useful to simply require the dev flow from a prd flow and execute it before doing additional tasks.


# check flows

Check flows are used to verify the correctness of source files (lint, test,...) and don't produce any data.
It's important to note the subtle but important nuance that check flows operate on source files rather than on assets.

```ecmascript 6
module.exports = (patterns, engine) => {
    // optionally return a promise, just like dev/prd flows
    return engine.search(patterns).then(files => files.forEach(file => {
        // ...
    }))
}
```

`patterns` is an array of strings representing source file glob patterns.
We pass in patterns rather than individual source files because some tools accept glob patterns,
so you could pass the patterns to them directly in those cases.
If you need individual files anyhow, you can use the Engine.search API as shown in the example above. 

In dev, check flows are only run whenever a source file is modified.
The patterns array will then contain a single entry with the path to the modified source file (without any actual glob patterns).

In prd, a single check flows is run _before_ continuing with the rest of the build.
In this case, the patterns array will be the concatenation of all filters of all asset categories containing a check flow (see Config).

The `engine` argument, the return value or promise, error handling, are all the same as with dev/prd flows.


# update flows

Update flows are a bit magical, as they run in your browser!
This is accomplished by compiling them into the client script that gets injected into your HTML files in dev mode.

They are responsible for responding to asset changes so that those changes get reflected on the pages you're viewing in your browser.

For example, the default update flow for JS assets looks somewhat like:

```ecmascript 6
module.exports = (change, engine) => {
    console.log(`source file: ${change.path} - change type: ${change.type} - asset to refresh: ${change.entry}`)
    const el = document.querySelectorAll(`script[src^="${change.entry}"]`)[0]
    if(el) {
        const newEl = document.createElement('script')
        newEl.src = change.entry + '?' + new Date().valueOf()
        el.parentNode.replaceChild(newEl, el)
    } else {
        // no script element found, fallback to page reload
        location.reload()
    }
}
```

Obviously, the goal is to adapt the page as efficiently as possible, with a full page reload as the very last resort.

The `change` object describes the change that occurred:

* `entry`: path of affected aset
* `path`: path of changed source file
* `type`: type of change: `add, addDir, change, unlink, unlinkDir` (= events produced by [Chokidar](https://github.com/paulmillr/chokidar#methods--events))

The `engine` object is a client stub exposing a similar API as the engine used in other flows, but dispatching all method calls via WebSocket to the real engine running in the Runup process. 


# Guidelines

Keep flows as efficient as possible, except maybe for prd where that is less a priority.
 
Don't block! Use async APIs whenever possible.
 
Try to do as much preparation work as possible/convenient outside of the flow function itself.
For example, put requires at the top of the flow file, never inside the flow function itself.
Even though requires are cached, there'd still be a performance hit the first time the flow is run.
 
Don't write intermediary data to disk.


# About plugins

Many other build tools use a plugin mechanism to integrate with other tools.
In Runup, we use flows to integrate directly.

Sharing integration recipes or code examples is encouraged as an alternative to plugins.

Why avoid plugins?
 
* They usually don’t add much on top of the original tool’s API (except more glue code to make it work with a particular framework = overhead).
* It's usually straightforward to integrate directly.
* It's better to retain full control of an API and be more aware of what's going on under the hood.
* Less packages = less confusion = less dependencies = less liabilities! 

That's not to say there will never be any plugins.
Perhaps they might still be useful for more complex cases.
