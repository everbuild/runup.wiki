In Runup, config is done through a **project model**, a description of the structure of your project, it's assets and how to process them.
Runup includes a [standard model](lib/std/model.js) with basic settings that can be overridden by merging it with your own model(s).
Typically, you would specify a single model for you project that is merged with the standard one,
but it's also possible to merge multiple additional models.
 
To define your model, put a `project.js` file in the base dir of your project (next to your `package.json`).
The file should export a model object containing the settings you want to override.
Since the model is defined in a plain JS file, you could use logic to calculate certain settings, just make sure to export the appropriate model object.
Factory functions, promises,... are currently not supported.


## Model
 
```ecmascript 6
// file: project.js
 
module.exports = {
    // Base path for other relative paths in your model (in, out, flows).
    base: __dirname, // = default = the path to the dir containing this file
 
    // Name of your project
    name: 'MyProject', // defaults to the name of the base dir
    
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
     server: { // web server options
         port: 3000 // = default
     },
     prd: { // prd build options
         hash: { // asset hashing options, set to falsy to disable hashing altogether
             algo: 'sha1', // = default
             size: 6 // = default
         }
     }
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