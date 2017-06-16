Runup separates the development and build process as the two have very different concerns.
 
During development, you want to have fast feedback of what you're working on.
Fast feedback means less friction when trying out different things, more focus on things that matter, like the creative process, more efficiency, and ultimately more enjoyment.
Tools that take many seconds to respond to small code changes get in the way of that and quickly become frustrating. Especially because you depend on those tools _all the time_.
Especially also when you realise that many of those seconds are actually not even needed.
Runup makes the development process as efficient as possible by only doing the very least amount of work needed to show/run/debug your app in your browser (e.g. bundle JS files, compile SASS files,...).
 
By builds we mean release builds, or "dist" builds as they’re sometimes called.
In contrast to development, builds happen relatively rarely so it's ok if they take a bit more time.
The focus there is on producing optimized and quality assets rather than build speed.
That's why Runup moves all work that's not essential during development to a separate **build mode**.


## Dev

Dev mode does the following:
 
* Starts a web server that servers your assets so you can see/use/test/debug your app in your browser.
* Processes assets on the fly only if and when they are requested by the browser.
* Does the minimum amount of processing needed to make your assets work and allow them to be debugged.
* Watches for changes of your source files, checks the correctness of changed files (lint, test...), figures out what assets are impacted and refreshes them in your browser.
* Never writes anything to disk. Assets only exist in memory, when needed.
 
In dev mode, the process keeps running until you kill (`CTRL-C`) it.
 

## Build
 
Build mode first checks the correctness of all source files.
If that's successful it processes all entry files for **prd**,
which in turn triggers processing of all [_soft_ dependencies](Assets.md#soft-dependencies).
 
In build mode, the process finishes as soon as it's done.
