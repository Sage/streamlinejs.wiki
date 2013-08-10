The _fast_ mode allows streamline to generate leaner and faster code but it requires a few more keystrokes and a bit of extra care when writing the code.

The _fast_ mode is designed to optimize function calls between streamlined functions: one streamlined function calling another streamlined function. So you need to tell the compiler if you are calling a streamlined function or a normal callback-based function so that it can optimize the streamline-to-streamline case. This is achieved with a small variation on the original syntax.

## Calling asynchronous functions

To call a streamlined function from another streamlined functions, just use the usual `_` syntax:
```
var result = f(_);
```

To call a normal callback-based function, just use `~_` instead of `_`. For example:
```
var stat = require('fs').stat(filename, ~_);
```

## Wrappers

The mix of `_` and `~_` can be annoying and error prone. You can avoid this by writing wrappers around callback APIs. Streamline comes with several companion wrapper packages:

* [`streamline-streams`](https://github.com/Sage/streamline-streams): a wrapper for streams (which also gives you a simpler API)
* `streamline-fs`: a wrapper around node's `fs` module.
* `streamline-mongodb`: wrapper classes for the `mongodb` package.

