# Rally

**Version:** preview (subprotocol `rally.preview`), 2026-12-13.
**Status:** a draft. It changes as Ame, its first user, is built; nothing here is stable yet, and a preview peer talks only to a peer of the same preview.
**Licence:** [CC BY 4.0](LICENSE).

Rally is a way for two programs to call each other's methods over one WebSocket.
One side opens the connection and proves who it is; after that both sides are equal: each serves the methods it has announced, and each may call the methods the other has announced.
The methods are protobuf `service` definitions; requests and responses are packed as in gRPC.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be read as described in RFC 2119.

## 1. Terms

- **client** - the side that opens the connection
- **server** - the side that accepts it
- **peer** - either of them; after the handshake the two differ only in who may reconnect (section 9)
- **caller**, **callee** - the peer that sends a request, the peer that answers it. Both peers are callers and callees at the same time
- **contract** - the `.proto` files with the services of both sides and their messages
- **frame** - one WebSocket message: a serialized `rally.preview.Frame`

## 2. Overview

```
client                                          server
  | TLS, authentication, HTTP Upgrade             |
  | Sec-WebSocket-Protocol: rally.preview ------> |
  | <------------------------------ 101, the same |
  | Hello: services the client serves ----------> |
  | <------------- Hello: services the server serves
  | Request /notes.v1.NoteService/Share --------> |
  | <------------- Request /notes.v1.DeviceService/Confirm
  | Response to Confirm ------------------------> |
  | <------------------------ Response to Share   |
```

The whole connection of this app, frame by frame, with queries, commands, a cancel, a deadline and a retry: [example.md](example.md).

## 3. Contract

Every method is a `rpc` of a protobuf `service` in proto3.

- a method has one argument and one result. Streaming methods (`stream` in the argument or the result) are not part of the preview: a contract with one is refused by generators, and a peer answers a call of one with `UNIMPLEMENTED`
- a method is named by its gRPC path: `/` + the fully qualified service name + `/` + the method name, e.g. `/notes.v1.NoteService/Save`. gRPC allows a service without a package; Rally does not: every service of a contract MUST have a package
- which side serves which service is declared in the contract with the option `rally.preview.side` on the service (schema in section 12). It tells generators which end to write; what a peer really serves is what it announces in `Hello` (section 5)
- a service MAY be served by both sides, each then announces it
- `idempotency_level` of a method (the standard option of `google/protobuf/descriptor.proto`) says how it is retried after a lost connection (section 7.4). A method without it is a command

## 4. Connection

### 4.1 Transport

- WebSocket (RFC 6455) over TLS, the scheme `wss`. Plain `ws` MAY be used only on a loopback interface or inside one machine
- WebSocket over HTTP/2 (RFC 8441, one stream of an HTTP/2 connection) MAY be used instead of the HTTP/1.1 Upgrade
- TLS 1.3. Peers SHOULD offer a hybrid post-quantum key exchange (for example `X25519MLKEM768` or `SecP384r1MLKEM1024`); data recorded today must not be readable by a quantum computer later
- the client MUST NOT connect to an address it got from the server over Rally: the server never makes the client open other connections

### 4.2 Authentication

The client is authenticated before the connection becomes a WebSocket; Rally does not define how.

- any scheme of the server: a TLS client certificate, an `Authorization` header, a cookie, a signed token
- a failure is an ordinary HTTP response (401, 403) and no switch to WebSocket
- the identity proven at the handshake holds for the whole connection. Rally frames carry no credentials and never change who the client is
- a secret SHOULD NOT be put into the URL: URLs end up in logs
- when the identity stops being valid (a certificate is revoked, a session ends), the server closes the connection with `4002` or `1008` (section 9)
- a server that accepts browsers checks the `Origin` header of the handshake
- the client authenticates the server by TLS

### 4.3 Subprotocol

- the client sends `Sec-WebSocket-Protocol: rally.preview`; it MAY offer other versions of Rally as well
- the server selects one and echoes it, as RFC 6455 says. A client that gets no subprotocol or another one closes the connection with `1002`
- a later stable version will be `rally.v1`; a preview and `rally.v1` are not compatible

### 4.4 Frames

- every frame is one binary WebSocket message holding one serialized `rally.preview.Frame` (section 12)
- a text message is a protocol error: close with `1003`
- a frame larger than the receiver's `max_frame_bytes` (section 5): close with `1009`
- a frame that cannot be read as `Frame`: close with `1002`
- a frame whose `kind` the receiver does not know (it is newer) MUST be ignored. Unknown fields inside a known frame are ignored as protobuf ignores them
- WebSocket extensions (compression of messages) are not used in the preview

## 5. Handshake

1. right after the switch to WebSocket the client sends a frame `hello`
2. the server reads it and answers with its own `hello`
3. a peer MUST NOT send a request before it has received the other's `hello`. Any frame other than `hello` that comes first: close with `1002`

`Hello` says:
- `services` - the fully qualified names of the services this peer serves on this connection, e.g. `notes.v1.DeviceService`. A peer that serves nothing sends an empty list
- `max_frame_bytes` - the largest frame this peer accepts; 0 means the default, 16 MiB
- `max_concurrent_calls` - how many requests from the other peer may wait for a response at once; 0 means the default, 64
- `metadata` - anything the application needs at the start, as metadata (section 6.3): a version of the program, a cursor to resume from. Rally does not read it

A peer calls only methods of services the other has announced. A call of another service is answered with `UNIMPLEMENTED`.

## 6. Messages

### 6.1 Request

`Request`:
- `call_id` - chosen by the caller, unique within the connection and the direction: each peer numbers its own requests, so both may use `1`. It MUST NOT be reused while its request waits for a response, and SHOULD NOT be reused at all within a connection
- `method` - the gRPC path (section 3)
- `metadata` - gRPC request metadata (section 6.3)
- `message` - the argument, as one gRPC Length-Prefixed-Message (section 6.2)

### 6.2 Length-Prefixed-Message

`message` holds exactly the bytes gRPC puts on the wire for one message:

```
Compressed-Flag   1 byte, unsigned: 0 or 1
Message-Length    4 bytes, unsigned, big endian
Message           the serialized protobuf message, Message-Length bytes
```

- Message-Length MUST equal the number of bytes that follow; otherwise the frame is broken: close with `1002`
- in the preview messages are not compressed: Compressed-Flag MUST be 0 (in gRPC it is 0 whenever `grpc-encoding` is not set)
- an empty message (all fields at their defaults) is five bytes: the flag and a length of 0
- the prefix repeats what the frame already knows, and is kept so that the bytes are those of gRPC: a gRPC codec reads them as they are, and compression can be added later with the flag

### 6.3 Metadata

Metadata is gRPC custom metadata, a list of `key` and `value`:

- a key is lowercase: `0-9`, `a-z`, `_`, `-`, `.`, as in gRPC
- a key that ends with `-bin` holds bytes; any other key holds printable ASCII text. As the field is already bytes, `-bin` values are not base64 encoded, unlike in HTTP/2 headers
- keys may repeat; their order is kept
- `grpc-` keys are reserved by gRPC; Rally uses only `grpc-timeout`. `rally-` keys are reserved for this specification
- a key the receiver does not know is ignored

Keys Rally uses:

| Key | In | Meaning |
|---|---|---|
| `grpc-timeout` | Request | how long the caller waits, from the moment the request is sent: a positive number of at most 8 digits and a unit, `H`, `M`, `S`, `m` (milliseconds), `u`, `n`, as in gRPC. A duration, not a point in time, because the clocks of the two peers differ |
| `rally-idempotency-key` | Request | the key of a command (section 7.4) |

### 6.4 Response

`Response`:
- `call_id` - of the request it answers; a response always answers a request of the peer that receives it
- `headers` - response metadata sent before the result, the gRPC initial metadata. MAY be empty
- `message` - the result as a Length-Prefixed-Message; present only when the status is `OK`
- `status` - the gRPC status: `code` (section 8), `message` - a text for logs, `details` - a serialized `google.rpc.Status`, as gRPC carries it in `grpc-status-details-bin`, only when the code is not `OK`
- `trailers` - response metadata sent after the result, the gRPC trailing metadata. MAY be empty

The status is always present, also on success, as gRPC always sends it in its trailers.

### 6.5 Cancel

`Cancel` with a `call_id`: the caller does not need the result any more. The callee stops if it still can and answers as always: with the result, or with `CANCELLED`. A cancel of a request that is already answered is ignored.

## 7. Calls

### 7.1 Rules

- every request gets exactly one response, also a cancelled one and one that ran out of time, unless the connection is lost first
- calls do not wait for each other: responses come in any order. A caller that needs an order sends the next request after the response to the previous one
- frames are delivered in the order they were sent (one WebSocket); a response may overtake requests sent before it in the other direction
- a caller has at most `max_concurrent_calls` of the other peer waiting; with more it waits. A peer that gets more closes the connection with `1008`
- a peer may call while it is serving a call of the other: a callee may call the caller back before it answers. Implementations MUST NOT block reading frames while a handler waits, or two peers calling each other would stop

### 7.2 Deadline

- without `grpc-timeout` the callee applies its own limit
- when the time is over, the callee stops and answers `DEADLINE_EXCEEDED`; the caller stops waiting at the same moment and treats the call as failed with `DEADLINE_EXCEEDED`, even if a response comes later. Such a response is ignored
- the work may have been done anyway: the result of a command that timed out is unknown (section 7.4)

### 7.3 Unknown methods

A request for a method the callee does not serve, because it is older, its service is not announced, or the method is a stream, is answered with `UNIMPLEMENTED`; the connection stays open.

### 7.4 Retries and idempotency

After a lost connection a caller does not know whether a request without a response was carried out. What it may do depends on `idempotency_level` of the method:

- `NO_SIDE_EFFECTS` - a query. Sent again freely
- `IDEMPOTENT` - carrying it out twice does the same as once. Sent again as it is
- no option - a command. The request MUST carry `rally-idempotency-key`: chosen by the caller, unique (a ULID, or 128 random bits). After a lost connection the caller sends it again with the same key; the callee does not carry it out a second time and answers with the first result. How long the callee keeps keys is up to the contract and SHOULD be written there; a command without a key is answered with `INVALID_ARGUMENT`

A retry is a new request on a new connection, with a new `call_id`.

## 8. Status codes

The codes and their numbers are those of gRPC:

| Code | Name | Rally uses it for |
|---|---|---|
| 0 | OK | success |
| 1 | CANCELLED | the caller sent `Cancel` |
| 2 | UNKNOWN | |
| 3 | INVALID_ARGUMENT | a command without `rally-idempotency-key`; a broken argument |
| 4 | DEADLINE_EXCEEDED | the time of `grpc-timeout` ran out |
| 5 | NOT_FOUND | |
| 6 | ALREADY_EXISTS | |
| 7 | PERMISSION_DENIED | |
| 8 | RESOURCE_EXHAUSTED | |
| 9 | FAILED_PRECONDITION | |
| 10 | ABORTED | |
| 11 | OUT_OF_RANGE | |
| 12 | UNIMPLEMENTED | an unknown method, a service that is not announced, a stream |
| 13 | INTERNAL | |
| 14 | UNAVAILABLE | |
| 15 | DATA_LOSS | |
| 16 | UNAUTHENTICATED | |

Codes without a use in the table are for the methods themselves, with the meaning gRPC gives them.

## 9. Liveness and closing

- each peer sends a WebSocket ping every 10 seconds and gives the connection up when no pong comes within 20 (RECOMMENDED values)
- only the client reconnects; the server cannot reach the client. A client reconnects after a close with any code but `1000`, `4001` and `4002`, waiting longer each time
- requests without a response when the connection is lost have an unknown result (section 7.4); responses never cross connections

Close codes:

| Code | When |
|---|---|
| 1000 | the client is done; it does not reconnect by itself |
| 1001 | the server stops or restarts: reconnect |
| 1002 | the other peer broke this specification: a broken frame, a first frame that is not `hello`, a wrong subprotocol. A program error: the reason goes to the log |
| 1003 | a text message |
| 1008 | a rule of the connection: more calls than `max_concurrent_calls`; the identity is no longer valid |
| 1009 | a frame larger than `max_frame_bytes` |
| 1011 | the peer that closes cannot go on |
| 4001 | the same identity connected again, the old connection is closed: do not reconnect by yourself, or two copies of a program push each other out forever |
| 4002 | the identity was revoked: do not reconnect |

Codes 4003-4099 are reserved for Rally, 4100-4999 are for applications.

## 10. Versions

- the subprotocol names the version of Rally: `rally.preview` now, `rally.v1` when it is stable
- the contract is versioned as protobuf contracts are: fields and methods are only added, never renumbered or reused; an incompatible change is a new package, `v2` next to `v1`, and both may be served at once
- a peer that is older than the contract answers new methods with `UNIMPLEMENTED` and skips unknown fields, so a newer peer can talk to it

## 11. Security considerations

- authentication happens once, before the WebSocket; every frame of a connection comes from the identity proven then. A server that needs to know who calls takes it from the connection, never from metadata
- limits protect a peer from the other: `max_frame_bytes`, `max_concurrent_calls`, deadlines, and the depth of nested messages when they are read. A peer that breaks them is disconnected
- idempotency keys are not guessable, and a callee keeps them per identity, so one client cannot read the result of another's command by its key
- a callee does not trust the order of the other's frames beyond what section 7.1 promises, and a handler of a call from the server is as careful as a handler of a call from the client: both sides are network input

## 12. Schema

The frames, in the file `rally/preview/rally.proto`:

```proto
syntax = "proto3";

package rally.preview;

import "google/protobuf/descriptor.proto";

// Which side of a connection serves a service. For generators: what a peer
// really serves is what it announces in Hello.services.
enum Side {
  SIDE_UNSPECIFIED = 0;
  // The side that accepts the connection.
  SIDE_SERVER = 1;
  // The side that opens it.
  SIDE_CLIENT = 2;
  // Either side may serve it.
  SIDE_BOTH = 3;
}

extend google.protobuf.ServiceOptions {
  // In the range descriptor.proto leaves for experimental options; a stable
  // version will have a number from the global registry.
  Side side = 50601;
}

// Frame is one binary WebSocket message.
message Frame {
  oneof kind {
    Hello hello = 1;
    Request request = 2;
    Response response = 3;
    Cancel cancel = 4;
  }
}

// Hello is the first frame of each peer: the client sends it first, the server
// answers with its own.
message Hello {
  // Fully qualified names of the services this peer serves.
  repeated string services = 1;
  // The largest frame this peer accepts; 0 = 16 MiB.
  uint32 max_frame_bytes = 2;
  // How many requests of the other peer may wait for a response at once; 0 = 64.
  uint32 max_concurrent_calls = 3;
  // For the application; Rally does not read it.
  repeated Metadata metadata = 4;
}

message Request {
  // Unique within the connection and the direction.
  uint64 call_id = 1;
  // The gRPC path: /package.Service/Method.
  string method = 2;
  repeated Metadata metadata = 3;
  // The argument: one gRPC Length-Prefixed-Message.
  bytes message = 4;
}

message Response {
  // Of the request this answers.
  uint64 call_id = 1;
  // The gRPC initial metadata.
  repeated Metadata headers = 2;
  // The result: one gRPC Length-Prefixed-Message; only when status.code is 0.
  bytes message = 3;
  Status status = 4;
  // The gRPC trailing metadata.
  repeated Metadata trailers = 5;
}

// Status is the gRPC status of a call.
message Status {
  // A gRPC status code; 0 = OK.
  uint32 code = 1;
  // For logs.
  string message = 2;
  // A serialized google.rpc.Status, as in grpc-status-details-bin; only when
  // code is not 0.
  bytes details = 3;
}

// Cancel: the caller does not need the result of call_id any more.
message Cancel {
  uint64 call_id = 1;
}

// Metadata is one gRPC custom metadata entry.
message Metadata {
  // Lowercase: 0-9 a-z _ - .
  string key = 1;
  // Bytes when the key ends with "-bin", printable ASCII otherwise.
  bytes value = 2;
}
```

## 13. Relation to gRPC

The same as in gRPC: the method path, the message bytes (Length-Prefixed-Message), metadata, status codes and status details, the timeout format, `idempotency_level`. So the services, the generated message types and their codecs of gRPC fit Rally as they are.

Different:
- one WebSocket instead of an HTTP/2 stream per call; calls go both ways
- request and response metadata are fields of the frames, not HTTP headers; `-bin` values are bytes, not base64
- the end of a response is the frame `Response` with its `status`, not HTTP trailers (gRPC-Web marks a trailer by the highest bit of the flag byte; Rally does not need that)
- unary methods only, for now
- authentication once per connection, not per call

## 14. Not in the preview

Open, to be decided while Ame is built:

1. **Streaming methods** - server, client and bidirectional streams with flow control
2. **Events** - Ame sends numbered events that a receiver catches up on after a break, at the pace of its confirmations. In Rally that could be a pattern of calls from the server to the client, or a part of the specification
3. **Compression** - `grpc-encoding` and the Compressed-Flag 1
4. **Close codes** - whether to register codes in the 3000-3999 range, which is for libraries and frameworks, instead of the private 4000-4999
5. **A registry number** for the option `side`
6. **Conformance tests** - a set of frames and expected answers that any implementation can run

## 15. Implementations

- **Ame** (the messenger for a family and its agents) is the first user. Its connections between the apps, the server and the gateways of agents work in this way, but do not follow this text yet: requests are fields of a typed envelope per protocol instead of a gRPC path, error codes have Ame's own numbers, the deadline is `timeout_ms`, and events are frames of their own. Moving Ame to this specification is open

## 16. References

- RFC 6455, The WebSocket Protocol: https://www.rfc-editor.org/rfc/rfc6455
- RFC 8441, Bootstrapping WebSockets with HTTP/2: https://www.rfc-editor.org/rfc/rfc8441
- gRPC over HTTP2: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md
- gRPC status codes: https://github.com/grpc/grpc/blob/master/doc/statuscodes.md
- gRPC-Web: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md
- `google/protobuf/descriptor.proto` (`MethodOptions.IdempotencyLevel`, option numbers 50000-99999): https://github.com/protocolbuffers/protobuf/blob/main/src/google/protobuf/descriptor.proto
- RFC 2119, key words: https://www.rfc-editor.org/rfc/rfc2119
