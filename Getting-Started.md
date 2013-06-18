# Steal

__Steal__ provides infrastructure for managing dependencies in your projects. It allows you to code modularly, with development being as easy as refreshing the browser. Steal's build tools will package all of your app's dependencies together to limit the number of requests in your production environment. Steal is unopinionated on the flavor of module syntax you choose with support for **AMD**, **CommonJS**, **Steal**, and **[Harmony](http://wiki.ecmascript.org/doku.php?id=harmony:modules)**.

# Installation

    npm install -g steal

Installing steal gives you [steal.js](https://github.com/bitovi/steal.js) and the steal build tools.

# Start using Steal

To get Steal setup simply type the following command within the root folder of your project:

    steal install

Which will create the files `stealconfig.js` and `stealjs/steal.js`.

then add a script tag to your page:

```html
<script src="stealjs/steal.js?app/app.js"></script>
```

# Building an app

Your app can be structured to fit your needs, but roughly speaking you might have something like:

    stealconfig.js
    stealjs/steal.js
    app.html
    app.js
    my_module/my_module.js
    my_module/my_module.css

In order to make teh creation of your application's skeleton easier you can use a [Yeoman](http://yeoman.io/) [generator](https://github.com/bitovi/steal-yeoman).

Walk through of building an app. Using generators, adding a new JavaScript file.

## app.js

### Steal

```javascript
steal('my_module', function(myModule){
  // Use myModule
});
```

### AMD

```javascript
define(['my_module'], function(myModule){
  // Use myModule
});
```

### CommonJS

```javascript
var myModule = require('my_module');
// Use myModule
```

# Switching to Steal

Explain how to switch from Require.Js, Browserify.

## Convert project

Explain how to use pluginify to convert projects to other types.

## Create standalone

Explain how to use pluginify to create a standalone.