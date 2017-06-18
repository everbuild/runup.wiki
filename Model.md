In Runup, config is done through a **project model**, a description of the structure of your project, it's assets and how to process them.
Runup includes a [standard model](lib/std/model.js) with basic settings that can be overridden by merging it with your own model(s).
Typically, you would specify a single model for you project that is merged with the standard one,
but it's also possible to merge multiple additional models.


## Model files

A model is defined in a plain JS file that exports an object with the settings you want to override.
The advantage over other file types is that you could use logic to calculate certain settings.
Just make sure to export a single model object.
Factory functions, promises,... are currently not supported.

You can specify which model files to use via several ways: 

* By passing the `--model` option to the [[CLI]].
  The CLI defaults to "?./project", so you would usually just have a `project.js` file in the base dir of your project
  (next to your `package.json`) and not need to pass `--model`.
* Via the [[API|API#main-api]].
* Models can also extend other models, see below.

In all cases, the builtin standard model is loaded first, before merging any custom models.

If the path of a model file starts with "." or "..", it's resolved relative to CWD.
Otherwise it's resolved using the Node require mechanism (meaning it could point to any Node module).
If a path starts with "?" it's considered optional and Runup won't fail if it doesn't exist. 


## Available settings
 
```ecmascript 6
 module.exports = {
    // Base path for other relative paths in your model (in, out, flows).
    base: __dirname, // = default = the path to the dir containing this file
 
    // Name of your project
    name: 'MyProject', // defaults to the name of the base dir
    
    // One (string) or more (array of strings) models to extend from.
    // These are merged in before merging in the current model, so that the current model can still override them.
    extend: 'company-base-model', // default: undefined

    // Path to the directory containing your source files (relative to base or absolute).
    in: 'src', // = default
 
    // Path to the output directory where prd assets will be saved (relative to base or absolute).
    out: 'dist', // defaults to '<OS temp dir>/<project name>' 
 
    // One (string) or more (array of strings) glob expressions that define your entry assets.
    entry: ['*.html', 'images/**/*', 'fonts/**/*'], // default: 'index.html'
 
    // Path to dir containing your flow files (relative to base or absolute).
    flows: 'flows', // = default
 
    // Array of asset categories, see below
    assets: [
        {
            filter: '**/*.js', // See below - default: **/* (all assets)
            dev: 'js/dev', // -> flows/js/dev.js
            prd: 'js/prd', // -> flows/js/prd.js
            check: 'js/check', // -> flows/js/check.js
            update: 'js/update'  // -> flows/js/update.js
        }
    ],
    
    // web server options
    server: {
        port: 3000 // = default
    },
    
    // prd build options
    prd: {
        hash: { // asset hashing options, set to falsy to disable hashing altogether
            algo: 'sha1', // = default
            size: 6 // = default
        }
    },
    
    // the below settings are overridden by the CLI, but can be useful when using the API
    mode: 'dev', // = default
    verbose: false // = default
}
```


## More about asset categories

Each asset category contains a filter and the flows that should be applied to assets matching that filter.
When processing an asset, the list of categories is traversed to find the first matching flow.
This means that not all flows need to be defined in each category, if not found Runup will fall back to the next matching category.
The standard model contains basic flows for all scenarios (dev, prd, update and check), so a flow will always be found.
The standard check flow however does exactly nothing.

When merging models, new categories are prepended to the list, so they take precedence over previously defined ones.

Filters can be a string or an array of strings.
Each string can be an asset path with [glob patterns][glob], relative to `model.in`.
Asset categories without a filter apply to all assets.

Note that since check flows operate on source files in stead of assets, all filters are assumed to refer to source files in these cases.
It is therefore sometimes useful to create a separate asset category for check flows so that the filter can more correctly represent source files.
 

[glob]: https://github.com/micromatch/micromatch#matching-features