The `streamline/lib/streams` module contains wrappers around node streams.

These wrappers implement a _pull style_ API. Instead of having the stream _push_ the data to its consumer by emitting `data` and `end` events, these wrappers let the consumer _pull_ the data from the stream by calling asynchronous `read` methods.

For a bit more background on this design, you can read this: [[http://bjouhier.wordpress.com/2011/04/25/asynchronous-episode-3-adventures-in-event-land/]]

For a simple example of this API in action, see [[https://github.com/Sage/streamlinejs/blob/master/examples/googleClient_.js]]

## Readable stream

All readable stream wrappers derive from the wrapper. The readable stream wrapper has the following API:

* `stream = new stream.ReadableStream(stream, [options])` creates a readable stream wrapper.
* `data = stream.read(_, [len])` reads asynchronously from the stream and returns a `string` or a `Buffer` depending on the encoding. If a `len` argument is passed, the `read` call returns when `len` characters or bytes (depending on encoding) have been read, or when the underlying stream has emitted its `end` event. Without `len`, the read calls returns the data chunks as they have been emitted by the underlying stream. Once the end of stream has been reached, the `read` call returns `null`.
* `data = stream.readAll(_)` reads till the end of stream. Equivalent to `stream.read(_, -1)`.
* `emitter = stream.emitter` returns the underlying emitter stream. The emitter stream can be used to attach additional observers, for example.
* `emitter = stream.unwrap()` unwraps the stream and returns the underlying stream. The stream wrapper is unusable after this call.

## Writable stream

All writable stream wrappers derive from the wrapper. The writable stream wrapper has the following API:

* `stream = new stream.WritableStream(stream, [options])` creates a writable stream wrapper.
* `request.write(_, data)` sends data to the server (POST or PUT method). Returns `this` for chaining.
* `request.end()` signals the end of the send operation. Returns `this` for chaining.
* `emitter = stream.emitter` returns the underlying emitter stream. The emitter stream can be used to attach additional observers, for example.
* `emitter = stream.unwrap()` unwraps the stream and returns the underlying stream. The stream wrapper is unusable after this call.

The `write` operation is asynchronous because it _drains_ the stream if necessary. If you have a lot of small write operations to perform and you don't want the overhead of draining at every step, you can write to the underlying stream with `stream.emitter.write(data)` most of the time and call `stream.write(_, data)` once in a while to drain.

## HTTP Client Request

This is a wrapper around node's `http.ClientRequest`.

This stream is writable (see Writable Stream above).

* `request = streams.httpRequest(options)` creates the wrapper. The options are the following:  
  * `method`: the HTTP method, `'GET'` by default.  
  * `headers`:  the HTTP headers.  
  * `url`: the requested URL (with query string if necessary).   
  * `proxy.url`: the proxy URL.  
  * `lowMark` and `highMark`: low and high water mark values for buffering (in bytes or characters depending 
  on encoding). Note that these values are only hints as the data is received in chunks.  

## HTTP Client Response

This is a wrapper around node's `http.ClientResponse`

This stream is readable (see Readable Stream above).

* `response = request.response(_)` returns the response stream.
* `status = response.statusCode` returns the HTTP status code.
* `headers = response.headers` returns the HTTP response headers.
* `response.checkStatus(statuses)` throws an error if the status is not in the `statuses` array. If only one status is expected, it may be passed directly as an integer rather than as an array. Returns `this` for chaining.

## HTTP Server Request

This is a wrapper around node's `http.ServerRequest`:

This stream is readable (see Readable Stream above).

* `request = new HttpServerRequest(req, [options])` returns a wrapper around `req`, an `http.ServerRequest` object. The `options` parameter can be used to pass `lowMark` and `highMark` values.
* `method = request.method` (same as `http.ServerRequest`)
* `url = request.url` (same as `http.ServerRequest`)
* `headers = request.headers` (same as `http.ServerRequest`)
* `trailers = request.trailers` (same as `http.ServerRequest`)
* `httpVersion = request.httpVersion` (same as `http.ServerRequest`)
* `connection = request.connection` (same as `http.ServerRequest`)
* `socket = request.socket` (same as `http.ServerRequest`)

## HTTP Server Response

This is a wrapper around node's `http.ServerResponse`:

This stream is writable (see Readable Stream above).

* `response = new HttpServerResponse(resp, [options])` returns a wrapper around `resp`, an `http.ServerResponse` object.
* `response.writeContinue()` (same as `http.ServerResponse`)
* `response.writeHead(head)` (same as `http.ServerResponse`)
* `response.setHeader(name, value)` (same as `http.ServerResponse`)
* `value = response.writeHead(head)` (same as `http.ServerResponse`)
* `response.removeHeader(name)` (same as `http.ServerResponse`)
* `response.addTrailers(trailers)` (same as `http.ServerResponse`)

Note: the methods that don't return any value return `this` instead, for chaining.

## HTTP Server

This is a wrapper around node's `http.Server` object:

* `server = stream.httpServer(requestListener, [options])` creates the wrapper. `requestListener` is called as `requestListener(request, response, _)` where `request` and `response` are wrappers around `http.ServerRequest` and `http.ServerResponse`.
* `emitter = server.emitter` returns the underlying emitter object.

Note: the methods that don't return any value return `this` instead, for chaining.

## TCP and Socket clients

These are wrappers around node's `net.createConnection`:

* `client = streams.tcpClient(port, host, [options])` returns a TCP connection client. 
* `client = streams.socketClient(path, [options])` returns a socket client. 
* `stream = client.connect(_)` connects the client and returns a network stream.

The `options` parameter of the constructor provide options for the stream (`lowMark` and `highMark`). If you want different options for `read` and `write` operations, you can specify them by creating `options.read` and `options.write` sub-objects inside `options`.

## Network Stream

This is a wrapper around streams returned by TCP and socket clients:

These streams is both readable and writable (see Readable Stream and Writable Stream above).
