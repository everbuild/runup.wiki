This tutorial shows you the Runup basics via a few simple steps.


## Setup

We'll start from a very basic project that you can just copy from [this simple example](https://github.com/everbuild/runup/tree/dev/example).

It contains an `index.html` that includes a `main.css` with some basic styling and a `main.js` with a script that just inserts a paragraph into the DOM.
This is indeed a very limited example of things that a typical web app do!
The goal is not to create a fancy app, but to show some typical aspects in action.
As you cans see, this project also contains absolutely nothing specific to Runup (yet).

CD into the project dir and execute:

```
$ npm init --yes
$ npm install --save-dev runup
```

Open the generated `package.json` and add a dev and build script like so:
 
```
"scripts": {
    "dev": "runup",
    "build": "runup build",
    // ...
}
```


## Development

Start [[dev mode|Mode#dev]]:

```
$ npm run dev
```

Open the [[URI at which the server is listening|http://localhost:3000/]] (printed in the output) in your browser and observe our magnificent app in action!

Make some small changes (let's say a more manly background color in `main.css`) and see how your browser reacts as you save.

Did you also make some changes to `main.js`?
Did you notice how it gets executed each time it's modified, causing a new paragraph to be added each time? It's not a bug.

By default, Runup updates scripts by inserting a new script tag (same for styles by the way), thereby re-executing it.
Some webapp frameworks tolerate this, some just re-execute...
You can tweak this by writing [[your own custom update scripts|Flows#update-flows]], to improve the behaviour for your particular framework/tech/situation/taste.

Once you've had enough, kill Runup by hitting `CTRL-C` and move on to the next section.


## Release

Our app is now perfect, let's ship it!
Make a release build by running:

```
$ npm run build
```

Runup optimizes your files for production use and saves them to the output directory that is mentioned in the output.
By default, this is in your OS's temp dir (e.g. `C:\Users\John\AppData\Local\Temp\example` on Windows) because it should usually not be part of your project files.
This can off course be [[changed|Model#available-settings]].

You should be able to open the generated index.html file in your browser and see your PRD app in action (e.g. by browsing to `file:///C:/Users/John/AppData/Local/Temp/example/index.html`).

Have a look at the output directory.
See that hashes have been added to your JS and CSS files to ensure browsers use the new files in stead of old cached files.
That's pretty much it though, as the default [[prd flow|Flows#dev--prd-flows]] just loads files as is.
 

## Adding tools

Let's make things a bit more interesting by adding, for example [[Sass|http://sass-lang.com/]] support.

Make sure you're in the project root dir (where your `package.json` is) and run

```
$ npm install --save-dev node-sass
```

Now, create a `flows` dir and add a `sass.js` file to it, containing:

```ecmascript 6
// file: flows/sass.js

const sass = require('node-sass')

module.exports = (asset, engine) => {

    asset.in = asset.in.replace(/\.css$/, '.scss') // SASS files usually have a .scss extension, so adapt the source file path 
    asset.addDependency(asset.in) // .. and add that path as a new dependency of the CSS asset we're generating
    asset.type = 'text/css' // set the correct mime-type (so your browser shows it correctly in stead of downloading it)

    const opts = { // Sass options...
        file: asset.in,
        outputStyle: 'expanded',
        includePaths: ['node_modules'],
        sourceMapContents: true,
        sourceMapEmbed: true,
        sourceMap: engine.model.in // source files root dir
    }

    // node-sass uses a standard Node callback to signal when it's done
    // we need to translate this to a Promise
    return new Promise((resolve, reject) => sass.render(opts, (err, result) => {
        if(err) {
            reject(err)
        } else {
            asset.addDependency(result.stats.includedFiles) // also add included files as dependencies
            asset.data = result.css
            resolve()
        }
    }))
}
```

Add a `project.js` file to the root dir, containing:

```ecmascript 6
// file: project.js

module.exports = {
    assets: [
        {
            filter: '**/*.css',
            dev: 'sass', // -> flows/sass.js
            prd: 'sass'
        }
    ]
}
```

This will cause the sass flow to be run in both dev and prd scenarios for all assets with a `.css` extension.

Rename `main.css` to `main.scss` in the `src` dir and start Runup again (`npm run dev`).

Everything should still work as before, but we can now add Sass syntax to our `main.scss`!

For example, add a new `_colors.scss` file:

```scss
// file: src/_colors.scss
$theme-color: #9fb;
$text-color: darken($theme-color, 50%);
```

And use it in your `main.scss`:

```scss
@import "colors";

body {
  background: $theme-color;
  color: $text-color;
  // ...
}
```

As you can see, our Sass flow really works!
And because we registered all files included by Sass as dependencies,
Runup even knows it has to refresh `main.css` when we modify `_colors.scss`.

The same approach can be used to add support for any tool you want, or even define custom assets operations.
For more info, read [[Flows]].