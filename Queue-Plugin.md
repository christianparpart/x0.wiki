- think of a Redis queue replacement

Basic idea is to implement a queue server. A queue item can be anything that can be represented as a (binary) string.

### HTTP API

Uses the x0 standard HTTP request chain.

    PUT /myqueue/post_async (async push)
    PUT /myqueue/post_sync  (sync push)
    GET /myqueue/pop        (pop if something is in there)
    GET /myqueue/blpop      (blocking pop)

The payload is passed as message body and can be any arbitrary data.

### FFP API

Exposes a custom TCP listener to accept FFP requests and send FFP responses.


### Questions

- how to specify priorities? (in HTTP API, a request header will do)
