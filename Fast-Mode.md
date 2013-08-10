The _fast_ mode allows streamline to generate leaner and faster code but it requires a few more keystrokes and a bit of extra care when writing the code.

The _fast_ mode is designed to optimize function calls between streamlined functions: one streamlined function calling another streamlined function. So you need to tell the compiler if you are calling a streamlined function or a normal callback-based function so that it can optimize the streamline-to-streamline case. This is achieved with a small variation on the original syntax.

## Calling asynchronous functions

To call a streamlined function from another streamlined functions, just use the usual `_` syntax:
``` javascript
var result = f(_);
```

To call a normal callback-based function, just use `~_` instead of `_`. For example:
``` javascript
var stat = require('fs').stat(filename, ~_);
```

## Wrappers

The mix of `_` and `~_` can be annoying and error prone. You can avoid this by writing wrappers around callback APIs. Streamline comes with several companion packages:

* [`streamline-fs`](https://github.com/Sage/streamline-fs): a wrapper around node's `fs` module.
* [`streamline-streams`](https://github.com/Sage/streamline-streams): a wrapper for streams (which also gives you a simpler API)
* [`streamline-mongodb`](https://github.com/Sage/streamline-mongodb): wrapper classes for the `mongodb` package.

The previous `stat` example can be rewritten as:

``` javascript
var stat = require('streamline-fs').stat(filename, _);
```

## Futures

The fast mode also requires a syntax element to distinguish calls that create futures from other calls. Instead of omitting the `_` parameter or passing `null` you have to pass `void _` (think of it as _undefined underscore_). For example:

``` javascript
var statFuture = require('streamline-fs').stat(filename, void _);
// ...
var stat = statFuture(_);
```

## 
