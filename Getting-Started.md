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

* app/
   * stealconfig.js
   * stealjs/
      * steal.js
   * app.html
   * app.js
   * adder/
      * adder.js
   * my_module/
      * my_module.js
      * my_module.less

In order to make the creation of your application's skeleton easier you can use a [Yeoman](http://yeoman.io/) [generator](https://github.com/bitovi/steal-yeoman).

In the script tag you set up earlier there is a parameter being passed to steal, `app`. This tells steal that the starting point for your application (the main file) is at `app/app.js`. So now let's open up that file and become coding.

## app.js

Steal lets you chose from several popular module loading syntaxes. If you've used [node.js](http://nodejs.org/) before you're probably already familiar with CommonJS. A goal of the steal project is to allow you to code in another style you like, as well as import code that uses other syntaxes into your project.

Here's a quick overview of each style. Let's say you defined a steal module called `adder`.

**adder.js**
```javascript
steal(function(){
  function adder(a){
    return function(b){
      return a + b;
    };
  }

  return adder;
});
```

### Steal

Steal comes with it's own syntax using the global `steal` command. Steal will load JavaScript, CoffeeScript, CSs and Less, as well as a variety of templates. When stealing modules, you can point to a folder, say `adder` and steal will fetch the file `adder.js` by default. You can, of course, also point to specific files.

Since steal is able to fetch non-code files like css, whose contents are simply inserted into the dom, those values will be set to `undefined` in the callback. For this reason, it's better to put your JavaScript dependencies in the front.

```javascript
steal('adder', 'my_module', 'app.css', function(adder, myModule){
  // Use adder, myModule

  var addFive = adder(5);
  addFive(2); // -> 7
});
```

### AMD

Superficially AMD looks similar to Steal, with the biggest differences being the use of the global function `define` which takes an array as the first argument (as opposed to listing the dependencies as separate arguments. Actually with AMD you can use either `define` or `require` to load modules.

Listing all of the features of AMD is beyond the scope of this guide, however steal supports the full [AMD spec](https://github.com/amdjs/amdjs-api/wiki/AMD), including [loader plugins](https://github.com/amdjs/amdjs-api/wiki/Loader-Plugins).

```javascript
define(['adder', 'my_module'], function(adder, myModule){
  // Use adder, myModule
  var addFive = adder(5);
  addFive(10); // -> 15
});
```

### CommonJS

CommonJS is different from steal and AMD in that it is ***flat***; no wrapper function is needed. This presents a challenge for module loaders; you can't simply inject the scripts into the page. Some other loaders work around this by requiring a wrapper function that includes the arguments `module`, `exports`, and `require`. However this means you can't bring in dependencies from Node.js (which doesn't require a wrapper script) without modifying them. Other module loaders work around this problem by asking you to build your app every time you make a modification, so you lose the live reload capability.

Steal gives you the best of both works. CommonJS modules are flat, just like in Node, and you can develop your app simply by refreshing the browser.

Building on our `adder` module, you can use it in your main `app.js` CommonJS file like so:

```javascript
var adder = require('adder')
  , addFive = adder(5);

addFive(3); // -> 8
```

### Harmony

The upcoming version of EMCAScript (the standardized version of JavaScript), ES6, [defines](http://wiki.ecmascript.org/doku.php?id=harmony:modules) a [new syntax](https://gist.github.com/wycats/51c96e3adcdb3a68cbc3) for modules. This new syntax is incompatible with ES5, and therefore will not run in any current browser environment. To get around this Steal does source translation, turning `import` into the function `__import`. For example, this Harmony module:

```javascript
import { adder } from "adder/adder";

var addFive = adder(5);
export addFive;
```

Will be translated to:

```javascript
var adder = __import("adder/adder");

var addFive = adder(5);
__export = addFive;
```

### Defining syntax

Syntax can be defined as a plugin to Steal. In fact all syntaxes are defined this way. Let's define the Harmony syntax as an example:

```javascript
steal.syntax('harmony', {
  types: {
    "js": function(options, success){
      // Define an alternative fetching strategy for this type.
    }
  },

  resolve: function(options){
    var txt = this.translate(options.text);
    var fn = new Function('__import', '__export', txt);
    var exports = {};
    fn.call(null, steal.require, exports);
  },

  translate: function(input){
    // Translate
  }
});
```

## Building for production

Once you are ready to release your app you should bundle up all of your apps resources by using steal's `build` command. Building is as simple as:

    steal build app.js

Which will produce `production.js` with all of your JavaScript dependencies and `production.css` with all of your css (if you have any).

Alternative, if you use [Grunt](http://gruntjs.com/), there is a [grunt task](https://github.com/bitovi/grunt-steal) that you can use into your `Gruntfile`.

# Switching to Steal

Since Steal supports CommonJS and AMD, switching from other module loaders requires minimal effort. Steal supports the `data-main` attribute that RequireJS uses so you can switch your script from:

```html
<script data-main="scripts/main" src="scripts/require.js"></script>
```

to:

```html
<script data-main="scripts/main" src="scripts/steal.js"></script>
```

## Convert project

Using `steal-convert` you can convert your projects to use a different syntax. For example, say you had a steal script that you wanted to convert to CommonJS:

**main.js**
```javascript
steal('module1', 'module2', function(module1, module2){ ... })
```

Syntax is defined in your `stealconfig.js` file. You can change syntax at any time:

```javascript
steal.config({
      syntax: "commonjs"
      ...
});
```

Then to convert simply run `steal convert` and your complete dependency tree will be converted. The `main.js` you defined above will now look like:

```javascript
var module1 = require('module1')
  , module2 = require('module2');
```

Alternatively conversion can be defined from the command line (for scripting purposes) like so: `steal convert --to commonjs`.

## Create standalone

Explain how to use pluginify to create a standalone.

# Packages

Explain what packages are, how they can benefit your project, and how to use them.