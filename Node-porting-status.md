# Node bits

## Links

* Builder for [pluginify](https://github.com/bitovi/steal-build) - Need to incorporate this some how
* Node [branch](https://github.com/bitovi/steal/tree/node)
* [My working branch](https://github.com/matthewp/steal/tree/newnode).

# Requirements

* `steal build` using not-rhino - **in progress**
   * Current issue: jsdom doesn't load the scripts that Steal is appending to the dom. Need to figure out if this is a jsdom issue or mine.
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