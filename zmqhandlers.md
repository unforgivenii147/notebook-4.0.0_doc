# Module `notebook.base.zmqhandlers`

## Module Doc

Tornado handlers for WebSocket <-> ZMQ sockets.

## Functions

### `serialize_binary_message()`

serialize a message as a binary blob

Header:

4 bytes: number of msg parts (nbufs) as 32b int
4 * nbufs bytes: offset for each buffer as integer as 32b int

Offsets are from the start of the buffer, including the header.

Returns
-------

The message serialized to bytes.

### `deserialize_binary_message()`

deserialize a message from a binary blog

Header:

4 bytes: number of msg parts (nbufs) as 32b int
4 * nbufs bytes: offset for each buffer as integer as 32b int

Offsets are from the start of the buffer, including the header.

Returns
-------

message dictionary

### `check_origin()`

Check Origin == Host or Access-Control-Allow-Origin.

Tornado >= 4 calls this method automatically, raising 403 if it returns False.

### `clear_cookie()`

meaningless for websockets

### `_reserialize_reply()`

Reserialize a reply message using JSON.

This takes the msg list from the ZMQ socket, deserializes it using
self.session and then serializes the result using JSON. This method
should be used by self._on_zmq_reply to build messages that can
be sent back to the browser.

### `ping_interval()`

The interval for websocket keep-alive pings.

Set ws_ping_interval = 0 to disable pings.

### `ping_timeout()`

If no ping is received in this many milliseconds,
close the websocket connection (VPNs, etc. can fail to cleanly close ws connections).
Default is max of 3 pings or 30 seconds.

### `set_default_headers()`

Undo the set_default_headers in IPythonHandler

which doesn't make sense for websockets

### `pre_get()`

Run before finishing the GET request

Extend this method to add logic that should fire before
the websocket finishes completing.

### `send_ping()`

send a ping to keep the websocket alive
