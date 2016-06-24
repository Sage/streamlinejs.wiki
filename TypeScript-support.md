TypeScript support has been added in 2.0.9. It allows you to take advantage of TypeScript's type annotations and related tooling (vscode is awesome 👍) with streamline code.

## Enabling streamline in a TypeScript project

To enable `streamline` in a TypeScript project, just run:

```sh
npm install --save streamline-runtime
````

Streamline does not introduce a different file extension because vscode only supports type annotations in `.ts` files. Instead, it uses the presence of a `streamline-runtime` dependency in the project's `package.json` file to decide if the `.ts` files should go through the `streamline.js` transpilation or not. 

## Compiling files

A first option is to compile files with `_node`, as usual. There is no special command line option, just the `package.json` auto-detection described just above.

A second option is to use node.js require hooks, with `.ts` in the extensions list. This is achieved, as usual, with a call to the `register` API. For example:
```js
require("streamline").register({
	cache: true,
	runtime: "fibers",
	sourceMaps: true,
	extensions: ["._js", ".ts"],
});
```

## Special APIs and types

Streamline needs a special type for the magic `_` callback marker. No surprise, the type is also `_`. You import it with:

```js
import { _ } from 'streamline-runtime';
```

And then you use it to type your functions and methods:
```js
function archiveOrders(date: Date, _: _) {
  ...
}
```

`_` is also the entry door to a small library of runtime support functions. This library covers the API that was previously exposed in the `flows` and `globals` runtime module, and it also includes a few helpers for interop with callback and promise APIs. See details below.

## Interop with Promise APIs

You can consume any Promise API with `promise.then(_, _)`, as before. Of course, the returned value will be properly typed. For example, you can use the mongodb API as follows:
```js
var myOrders = db.collection('Orders').find({ date: { $gt: d } }).toArray().then(_, _);
```

In the other direction, you can obtain a promise from any streamline function with `_.promise`:
```js
var promise = _.promise(_ => archiveOrders(date, _);

// later:
promise.then(orders => { ... }, error => { ... });
```

This feature will become the de-facto standard to interoperate with 3rd-party code, as promises are now part of the language, and are spreading in the eco-system.

## Interop with node.js callbacks

Some libraries don't expose a Promise API, only a callback API; the main one being node.js itself. You have several options to use them with streamline:

The first one is to use _ambient type definitions_. You do not need to write any special wrapper, just add the ambient type definitions file to your `typings` directory and you can start using the API as usual. For example, you can get ambient type definitions for the whole node.js API by installing [streamline-node](https://www.npmjs.com/package/streamline-node), and they you can use node.js APIs as usual:

```js
import * as fs from 'fs';

export function countLines(filename: string, _: _) {
  return fs.readFile(filename, 'utf8', _).split('\n').length;
}
```

If you do not have ambient definitions for your APIs you should create one. There is no risk as you won't need to change anything in your implementation.

If you really want to do without ambient definitions, you can cast to `any` and call the function directly:

```js
// assumes you did not install streamline-node.d.ts (why wouldn't you?)
import * as fs from 'fs';

export function countLines(filename: string, _: _) {
  // heavier, but works
  const text: string = fs.readFile(filename, 'utf8', _ as any) as any;
  return text.split('\n').length;
}
```

You can also expose your streamline functions as callback-based functions. Usually these functions will be consumed by regular `.js` modules. So you don't need to anything special as streamline functions are actually transpiled to regular node.js callback APIs. For example, the above `countLines` function can be consumed as:
```js
// assuming countLines was defined in myfs.ts, I can consume it in JavaScript as:
var myfs = require('./myfs');

myfs.countLines(__filename, (count, err) => {
  if (err) throw err;
  console.log(`${__filename}: ${count} lines`);
});
```

## Futures

Streamline's futures (aka. thunks) will probably become less and less attractive, as promises are gaining more and more traction. But you can still use them. You just cannot use the `!_` syntax directly in typescript code. Instead, you have to use a simple API. 

To create a future:

```js
var fut = _.future(_ => archiveOrders(date, _);
```

Then you can await its result as usual:

```
var result = fut(_);
```

## Global context

The global context is also exposed via the `_` token:

```js
// setting state into the context
_.context.myState = ...;

// retrieving it elsewhere
var myState = _.context.myState;
```

## Flows API

The flows API is also exposed by the `_` token. For example:

```js
const funnel = _.funnel(1);

function computeExclusive(_, x) {
  return funnel(_, _ => compute(_, x);
}
```
