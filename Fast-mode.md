The _fast_ mode allows streamline to generate leaner and faster code but it requires a few more keystrokes and a bit of extra care when writing the code.

The _fast_ mode is designed to optimize function calls between streamlined functions: one streamlined function calling another streamlined function. To enable this you need to tell the compiler if you are calling a streamlined function or a normal callback-based function so that it can optimize the streamline-to-streamline case. This is achieved with small variations on the original syntax.

## Calling asynchronous functions

To call a streamlined function from another streamlined function, just use the usual `_` syntax:
``` javascript
var result = f(_);
```

To call a normal callback-based function, just replace `_` by `~_`. For example:
``` javascript
var stat = require('fs').stat(filename, ~_);
```

You can also convert a callback-based function into a function that you can then call with `_`. You can do this with `_(fn, idx)` where `fn` is the callback-based function and `idx` is the index of the callback in its parameter list:
``` javascript
var mystat = _(require('fs').stat, 1);
var stat = mystat(filename, _); // no ~ here!
```
Note that this syntax does not work too well with functions that have optional parameters before the `_`. The `idx` value _must_ match the `_` that you will be passing in your calls.

## Wrappers

The mix of `_` and `~_` can be annoying and error prone. You can avoid this by writing wrappers around callback APIs. Streamline comes with several companion packages:

* [`streamline-fs`](https://github.com/Sage/streamline-fs): a wrapper around node's `fs` module.
* [`streamline-streams`](https://github.com/Sage/streamline-streams): a wrapper for streams (which also gives you a simpler API)
* [`streamline-mongodb`](https://github.com/Sage/streamline-mongodb): wrapper classes for the `mongodb` package.

The previous `stat` example can be rewritten as:

``` javascript
var stat = require('streamline-fs').stat(filename, _);
```

Note: `streamline-fs` fixes the odd callback signature of `fs.exists`.

## Futures

The fast mode also requires a syntax element to distinguish calls that create futures from other calls. Instead of omitting the `_` parameter or passing `null` you have to pass `!_` (think of it as _not wait_). For example:

``` javascript
var statFuture = require('streamline-fs').stat(filename, !_);
// ...
var stat = statFuture(_);
```

## Calling a streamlined function with a callback

When you use streamline in fast mode your streamlined functions are _not_ transformed into regular async functions with the usual node.js callback signature. So you cannot call them directly with a callback; you have to use the special `_ >> callback` syntax.

For example, in non-fast mode, you can write:
```
function f(_) { ... }

f(function(err, result) {
  // ...
});
```
In fast mode, you have to write:
``` javascript
function f(_) { ... }

f(_ >> function(err, result) {
  // ...
});
```
Think of `>>` as meaning _leaving_ streamline-fast. 

## Calling a streamlined function from an event handler

As streamlined functions are not transformed into regular async functions you cannot call them directly from event handlers either; you need a special syntax: `_ << function(_) { ... }`

For example, in non-fast mode you can write (see [FAQ](https://github.com/Sage/streamlinejs/blob/master/FAQ.md)):
``` javascript
server.on('eventA', function(arg, _) {
    // function has an _ parameter, you can use streamline
}).on('eventB', function(arg, _) {
    // streamline code
});
```

In fast mode, you would write this as:
``` javascript
server.on('eventA', _ << function(arg, _) {
    // function has an _ parameter, you can use streamline
}).on('eventB', _ << function(arg, _) {
    // streamline code
});
```
Think of `<<` as meaning _entering_ streamline-fast.

# Syntax Summary

The fast mode does not impact streamline-to-streamline calls, except for futures but it impacts _boundary_ calls: 

* streamlined functions calling callback-based functions
* event or callback-based code calling streamlined functions. 

The following table gives a summary of the _fast_ syntax:

<table class="wikitable">
<tr>
<td>result = f(_);</td>
<td>streamline calling streamlined function f</td>
</tr>
<tr>
<td>result = f(~_);</td>
<td>streamline calling callback-based function f</td>
</tr>
<tr>
<td>future = f(!_);</td>
<td>calling streamlined function f as a future</td>
</tr>
<tr>
<td>_(f, idx)</td>
<td>converts a callback-based function f to a streamlined function</td>
</tr>
<tr>
<td>f(_ &gt;&gt; cb);</td>
<td>calling streamlined function f with a regular callback cb</td>
</tr>
<tr>
<td>emitter.on('event', _ &lt;&lt; function(arg, _) { ... }</td>
<td>registering a streamlined function as an event handler</td>
</tr>
</table>
## Enabling fast mode
If you run your program with `_node` you can enable the fast mode by passing the `--fast` flag:
``` javascript
_node --fibers --fast myModule
```
If you run it with your own loader, just set the `fast` option when registering streamline:
``` javascript
require('streamline').register({
  fibers: true,
  fast: true,
  cache: true
});
```
## Miscellaneous

The fast mode produces faster code in _fibers_ and _generators_ but it does not have any impact in _callbacks_ mode. It would be possible to take advantage of the additional directives to generate more efficient code in this case too but this has not yet been implemented.

The fast syntax is accepted in non-fast mode. It is just ignored. This is useful if you are upgrading existing code to take advantage of the fast mode. It is likely that you won't get all the directives right the first time. But they won't break your code. So you can turn the `fast` option on to test the fast mode and still keep working code in non-fast mode.