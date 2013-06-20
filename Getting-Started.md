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
<script src="stealjs/steal.js?app"></script>
```

# Building an app

Your app can be structured to fit your needs, but roughly speaking you might have something like:

    stealconfig.js
    stealjs/steal.js
    app/app.html
    app/app.js
    app/my_module/my_module.js
    app/my_module/my_module.css

In order to make the creation of your application's skeleton easier you can use a [Yeoman](http://yeoman.io/) [generator](https://github.com/bitovi/steal-yeoman).

In the script tag you set up earlier there is a parameter being passed to steal, `app`. This tells steal that the starting point for your application (the main file) is at `app/app.js`. So now let's open up that file and become coding.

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

## Building for production

Once you are ready to release your app you should bundle up all of your apps resources by using steal's `build` command. Building is as simple as:

    steal build app.js

Which will produce `production.js` with all of your JavaScript dependencies and `production.css` with all of your css (if you have any).

Alternative, if you use [Grunt](http://gruntjs.com/), there is a [grunt task](https://github.com/bitovi/grunt-steal) that you can use into your `Gruntfile`.

# Switching to Steal

Explain how to switch from Require.Js, Browserify.

## Convert project

Explain how to use pluginify to convert projects to other types.

## Create standalone

Explain how to use pluginify to create a standalone.

# Packages

Explain what packages are, how they can benefit your project, and how to use them.