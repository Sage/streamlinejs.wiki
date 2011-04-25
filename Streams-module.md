The `streamline/lib/streams` module contains wrappers around node streams.

These wrappers implement a _pull style_ API. Instead of having the stream _push_ the data to its consumer by emitting `data` and `end` events, these wrappers let the consumer _pull_ the data from the stream by calling asynchronous `read` methods.

For a bit more background on this design, you can read this: [[http://bjouhier.wordpress.com/2011/04/25/asynchronous-episode-3-adventures-in-event-land/]]

## Core stream wrapper

All the input stream wrappers derive from the core wrapper. The core wrapper is not exposed directly but it provides the following properties and methods:

* `stream.read(_, [len])` reads asynchronously from the stream and returns a `string` or a `Buffer` depending on the encoding. If a `len` argument is passed, the `read` call returns when `len` characters or bytes (depending on encoding) have been read, or when the underlying stream has emitted its `end` event. Without `len`, the read calls returns the data chunks as they have been emitted by the underlying stream. Once the end of stream has been reached, the `read` call returns `null`.
* `stream.readAll(_)` reads till the end of stream. Equivalent to `stream.read(_, -1)`.

Note: the `len` parameter is not implemented yet. Coming soon...

## HTTP Client Request

TBD

## HTTP Server Request

TBD