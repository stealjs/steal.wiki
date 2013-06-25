# Node bits

## Links

* Builder for [pluginify](https://github.com/bitovi/steal-build) - Need to incorporate this some how
* Node [branch](https://github.com/bitovi/steal/tree/node)

# Requirements

* `steal build` using not-rhino - **complete**
   * Page's steal is loaded from jsdom.
   * The "main" script is loaded, and it's dependencies are fetched.
   * Finally packing into production.js and production.css works.
* `var steal = require('steal');` - **complete**
   * Already [working](https://github.com/bitovi/steal/blob/node/node/test/steal.js).
* npm install steal
* `steal` global command. - **complete**
   * Needs subcommands for `build`, `install`.
      * `build` is **complete**. You can see the api by typing `steal build --help` or `steal help build`
      * `install` is **complete**. Running `steal install` will create `stealconfig.js` and `stealjs/steal.js`
* `steal.js` as a separate GitHub project. - **complete**
   * [Created](https://github.com/bitovi/steal.js), need to use it in this project.
* a way to bring `steal.js` along with steal. - **complete**
   * Possibly as a [postinstall script](https://npmjs.org/doc/scripts.html).
   * Possibly with `steal.js` as its own npm module.
* Get tests to run and pass - **complete**
   * Uses rhino for now.
* Multi-build - **planning**