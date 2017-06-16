# Why no plugins?

Many other build tools use a plugin mechanism to integrate with other tools.
In Runup, we use [[flows]] to integrate directly.

Sharing integration recipes, code examples or entire [[models|Config]] is encouraged as an alternative to plugins.

Why avoid plugins?
 
* They usually don’t add much on top of the original tool’s API (except more glue code to make it work with a particular framework = overhead).
* It's usually straightforward to integrate directly.
* It's better to retain full control of an API and be more aware of what's going on under the hood.
* Less packages = less confusion = less dependencies = less liabilities! 

That's not to say there will never be any plugins.
Perhaps they might still be useful for more complex cases.
