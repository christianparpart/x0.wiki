- think of a Redis queue replacement

Basic idea is to implement a queue server. A queue item can be anything that can be represented as a (binary) string.

### HTTP API

Uses the x0 standard HTTP request chain.

    PUT /myqueue/post_async (async push)
    PUT /myqueue/post_sync  (sync push)
    GET /myqueue/pop        (pop if something is in there)
    GET /myqueue/blpop      (blocking pop)

The payload is passed as message body and can be any arbitrary data.

When posting a new payload, the HTTP request may specify a custom priority as HTTP request header to implement priorities. Priorities are numbers. The higher to more irrelevant.

### FastRPC Worker API

Workers may connect via a custom FastRPC (TCP/IP) API to the queuing server.

The worker will then get new work items pushed as they arrive.
