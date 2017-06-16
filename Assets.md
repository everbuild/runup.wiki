In runup, assets are the final output files that are served to the browser to make your web app work.
They are not the same as source files, although they are usually generated from them in some way.
Source files are actual files on your file system, while assets are a virtual concept representing generated files and associated meta-data.
They only become actual output files in prd mode.
In dev mode, they exist only in memory.


## Dependencies

Runup tracks dependencies from assets to source files.
It uses this information to figure out which assets to refresh in the browser when source files are modified.
 
Source files together with all other files they include/import/require are considered dependencies.
 
For example, let's assume your app needs a CSS file called `main.css` and you use Sass to compile it from `main.scss`, which imports `_colors.scss`.
Here `main.css` is an asset and  `main.scss` and `_colors.scss` are its dependencies.
 
Dependency information is collected in several ways:

* Primarily via flows: they should report all dependencies they encounter (see below).
* The asset path gets added automatically, because there’s usually a source file with the same path.
  It’s ok if no actual source file exists with that path.
* If a flow returns an error, Runup tries to infer a path from it (most Errors contain some form of file location) and if successful also adds that as a dependency.
  This way, the asset will automatically get reprocessed and refreshed in the browser as soon as the offending file gets modified (and hopefully fixed).
 
_Why does runup leave it (mostly) up to flows to list dependencies?_
 
Runup doesn’t parse any source files (except for HTML, but [that has another purpose](#entry-assets)), as it’s a slow and complex process.
Most 3rd party tools already do and provide dependency info for free in one way or another, so it’s much more efficient to reuse that. This however requires some extra care from you to extract the required info and report it via Asset.addDependency().
 
_What files should you add?_
 
At least all files you're 100% sure of are dependencies.
It's also ok to add files that are likely to be dependencies but you're not 100% sure and making sure is not straightforward.
The worst thing that could happen is an unnecessary asset refresh, which is unlikely and should have little effect anyway.
Adding too little files however is slightly worse, as this might cause changes to not trigger the proper refresh.


## Soft dependencies

Let's say you have an `index.html` page that includes a `main.js` script and links a `main.css` stylesheet.

Assets such as these that are linked to from an HTML page are not considered as dependencies of that page!
Why? Because these dependencies only exists in the browser and the linked assets can be generated completely independently from one another.
Let's call them _soft_ dependencies to distinguish them from _real_ dependencies.
 

## On demand processing

In dev mode, Runup processes whatever assets are requested by the browser, on the fly.
 
Let's say you navigate to the `index.html` page from the example above.
Runup processes and serves that file as soon as the browser requests it.
The browser parses the `index.html` it received and discovers it also needs `main.js` and `main.css`.
Again, Runup processes and serves those files as soon as the browser requests them.
 
In other words, the browser is the driver for what files get processed and when.
This is great because we don't waste time processing assets that are currently not needed.
Once generated, assets are cached, so they don't need to be regenerated until one if their dependencies are modified.


## Entry assets
 
When you build your project however, things are different: there's no browser to tell Runup what files are needed.
That's where the concept of entry assets comes in: they tell Runup what assets to start with.
Runup will then emulate a browser and scan your entry assets for linked assets, the so called [soft dependencies](#soft-dependencies), and also process them.
 
Note that runup will only consider script and style tags it encounters in HTML files. 
If your app needs any additional assets (images, fonts, assets loaded via Ajax calls,...) these also need to be explicitly added to the list of entry assets.
Luckily you can use [glob expressions][glob], so it shouldn't be too much hassle.
For example:
 
```ecmascript 6
{
  entry: ['index.html', 'pages/*.html', 'images/**/*', 'fonts/**/*.{otf,woff}']
}
```
