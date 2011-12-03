As mentioned in the README, streamline interoperates seamlessly with standard node.js code: you can call node.js APIs from streamline code, and you can call functions written with streamline from normal node.js code. 

## Compatibility with underscore.js

`underscore.js` is a popular library and you will have a problem if you use try to use it with `streamline.js` because `streamline` will interpret the `_` identifier as its _special callback_. 

One way to avoid the problem it to use a different identifier for `underscore.js`. For example:

```javascript
var __ = require("underscore");
```

But you can solve the problem the other way around. You can keep `_` for `underscore.js` and tell `streamline.js` to use a different identifier for callbacks. This is done by setting the `callback` option, as follows:

``` javascript
if (!require('streamline/module')(module, { "callback": "__" })) return;
```

If you use the old style setup (myModule_.js files), you specify the options differently, with a special comment:

```javascript
// streamline.options = { "callback" : "__" }
```
