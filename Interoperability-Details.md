As mentioned in the README, streamline interoperates seamlessly with standard node.js code: you can call node.js APIs from streamline code, and you can call functions written with streamline from normal node.js code. 

## Compatibility with underscore.js

`underscore.js` is a popular library and you will have a problem if you use try to use it with `streamline.js` because `streamline` will interpret the `_` identifier as its _special callback_. 

You can avoid the problem by using a different identifier for `underscore.js`. For example:

```javascript
var __ = require("underscore");
```

