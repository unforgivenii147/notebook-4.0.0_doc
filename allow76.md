# Module `notebook.allow76`

## Module Doc

WebsocketProtocol76 from tornado 3.2.2 for tornado >= 4.0

The contents of this file are Copyright (c) Tornado
Used under the Apache 2.0 license

## Functions

### `allow_draft76()`

Using this class allows draft76 connections by default

### `get_websocket_scheme()`

Return the url scheme used for this request, either "ws" or "wss".
This is normally decided by HTTPServer, but applications
may wish to override this if they are using an SSL proxy
that does not provide the X-Scheme header as understood
by HTTPServer.
Note that this is only used by the draft76 protocol.

### `async_callback()`

Wrap callbacks with this if they are used on asynchronous requests.

Catches exceptions properly and closes this WebSocket if an exception
is uncaught.

### `_abort()`

Instantly aborts the WebSocket connection by closing the socket

### `challenge_response()`

Generates the challenge response that's needed in the handshake

The challenge parameter should be the raw bytes as sent from the
client.

### `_handle_websocket_headers()`

Verifies all invariant- and required headers

If a header is missing or have an incorrect value ValueError will be
raised

### `_calculate_part()`

Processes the key headers and calculates their key value.

Raises ValueError when feed invalid key.

### `write_message()`

Sends the given message to the client of this Web Socket.

### `write_ping()`

Send ping frame.

### `close()`

Closes the WebSocket connection.

## Classes

### `AllowDraftWebSocketHandler`

Restore Draft76 support for tornado 4

Remove when we can run tests without phantomjs + qt4

### `WebSocketProtocol`

Base class for WebSocket protocol versions.

### `WebSocketProtocol76`

Implementation of the WebSockets protocol, version hixie-76.

This class provides basic functionality to process WebSockets requests as
specified in
http://tools.ietf.org/html/draft-hixie-thewebsocketprotocol-76
