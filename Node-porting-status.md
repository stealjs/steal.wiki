# Node bits

## Links

* Builder for [pluginify](https://github.com/bitovi/steal-build) - Need to incorporate this some how
* Node [branch](https://github.com/bitovi/steal/tree/node)
* [My working branch](https://github.com/matthewp/steal/tree/newnode).

# Requirements

* `steal build` using not-rhino - **in progress**
   * Page's steal is loaded from jsdom.
   * The "main" script is loaded, and it's dependencies are fetched.
   * Steal isn't firing it's `done` event, possibly because not all of the resources loading.
      * It's because `less` files aren't finishing. The reason is that jsdom has a noop for XMLHttpRequest. See [issue](https://github.com/coolaj86/node-jquery/issues/21). I'm investigating using a Node xhr shim, otherwise can handle manually.
* var steal = require('steal'); - **complete**
   * Already [working](https://github.com/bitovi/steal/blob/node/node/test/steal.js).
* npm install steal
* `steal` global command. - **in progress**
   * Needs subcommands for `build`, `generate`, `get`, and `clean`.
* `steal.js` as a separate GitHub project. - **in progress**
   * [Created](https://github.com/bitovi/steal.js), need to use it in this project.
* a way to bring `steal.js` along with steal. - **planning**
   * Possibly as a [postinstall script](https://npmjs.org/doc/scripts.html).
   * Possibly with `steal.js` as its own npm module.
* Get tests to run and pass
   * Use rhino for now.