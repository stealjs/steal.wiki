# Node bits

* Builder for [pluginify](https://github.com/bitovi/steal-build)
* Node [branch](https://github.com/bitovi/steal/tree/node)

# Requirements

* `steal build` using not-rhino
* var steal = require('steal');
   * Appears to be [working](https://github.com/bitovi/steal/blob/node/node/test/steal.js).
* npm install steal
* a way to bring `steal.js` along with steal.
   * Possibly as a [postinstall script](https://npmjs.org/doc/scripts.html).
   * Possibly with `steal.js` as its own npm module.