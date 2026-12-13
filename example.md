# Example: a notes app

This file is informative: it shows one connection from start to end. The rules are in [spec.md](spec.md); where the two differ, spec.md wins.

A notes app: the server keeps the notes, the app on a phone shows them, and the server asks the person at the phone when it needs a decision.

## Contract

| Service | Served by | Method | Argument - result | Kind (section 7.4) |
|---|---|---|---|---|
| `notes.v1.NoteService` | server | `List` | nothing - the notes | query, `NO_SIDE_EFFECTS` |
| | | `Save` | `title` - `note_id` | command |
| | | `Share` | `note_id`, `to` - nothing | command |
| `notes.v1.DeviceService` | client | `Confirm` | `question` - `yes` | command |

Step 7 adds a method `Archive` that only a newer client knows.

In the tables below a frame is written by its fields; on the wire each one is a serialized `rally.preview.Frame` in one binary WebSocket message. "#" numbers the frames in the order they are sent.

## 1. Opening the connection

1. The client connects to `wss://notes.example/rally` over TLS 1.3.
2. It sends the HTTP Upgrade request with `Authorization: Bearer <token>` and `Sec-WebSocket-Protocol: rally.preview`. The token is the server's own way of authentication; Rally does not care which way it is.
3. The server checks the token and answers `101 Switching Protocols` with `Sec-WebSocket-Protocol: rally.preview`. From now on the server knows who the client is for the whole connection.

With a bad token the server answers `401`, and the connection never becomes a WebSocket.

## 2. Hello

| # | From | Frame | Fields |
|---|---|---|---|
| 1 | client | hello | services: `notes.v1.DeviceService`; max_frame_bytes: 0; max_concurrent_calls: 0; metadata: `app-version` = `2.3.0` |
| 2 | server | hello | services: `notes.v1.NoteService`; max_frame_bytes: 4194304; max_concurrent_calls: 16 |

- the client takes the defaults: frames up to 16 MiB, up to 64 requests of the server waiting at once
- the server is stricter: the client sends it frames up to 4 MiB and keeps at most 16 requests waiting
- `app-version` is for the server's application; Rally does not read it
- until frame 2 has come, the client sends nothing else

## 3. A query

| # | From | Frame | Fields |
|---|---|---|---|
| 3 | client | request | call_id: 1; method: `/notes.v1.NoteService/List`; metadata: `grpc-timeout` = `5S`; message: an empty `ListRequest` |
| 4 | server | response | call_id: 1; status: 0 OK; message: a `ListResponse` with the notes |

- `5S` - the client waits 5 seconds from the moment it sends the request
- an empty message is five bytes: `00 00 00 00 00` - not compressed, length 0
- `List` has no side effects, so it needs no idempotency key

## 4. A command, byte by byte

| # | From | Frame | Fields |
|---|---|---|---|
| 5 | client | request | call_id: 2; method: `/notes.v1.NoteService/Save`; metadata: `rally-idempotency-key` = `01JF6Q4ZJ8N3V5K7M9P2R4T6W8`, `grpc-timeout` = `10S`; message: `SaveRequest` with title "Milk" |
| 6 | server | response | call_id: 2; status: 0 OK; message: `SaveResponse` with note_id "n-17" |

The field `message` of frame 5 holds 11 bytes, a gRPC Length-Prefixed-Message:

```
00             Compressed-Flag: not compressed
00 00 00 06    Message-Length: 6, big endian
0a             protobuf: field 1 (title), wire type 2 (length-delimited)
04             length of the string: 4
4d 69 6c 6b    "Milk"
```

The key is a ULID chosen by the client. `Save` is a command, so a request without a key would be answered with `INVALID_ARGUMENT`.

## 5. The server calls the client in the middle of a call

Sharing a note needs the person's consent. The server asks the phone before it answers.

| # | From | Frame | Fields |
|---|---|---|---|
| 7 | client | request | call_id: 3; method: `/notes.v1.NoteService/Share`; metadata: `rally-idempotency-key` = `01JF6Q5B2C4D6E8F0G1H3J5K7M`; message: note_id "n-17", to "alice" |
| 8 | server | request | call_id: 1; method: `/notes.v1.DeviceService/Confirm`; metadata: `rally-idempotency-key` = `01JF6Q5C9D1E3F5G7H9J1K3M5N`, `grpc-timeout` = `60S`; message: question "Share Milk with alice?" |
| 9 | client | response | call_id: 1; status: 0 OK; message: yes = true |
| 10 | server | response | call_id: 3; status: 0 OK; message: an empty `ShareResponse` |

- frame 8 has call_id 1, as frame 3 had: each side numbers its own requests. A response answers a request of the peer that receives it, so frame 9 answers the server's call 1, not the client's
- `Confirm` lives on the client because only the client has the screen; the server knows it may call it because the client announced `notes.v1.DeviceService` in frame 1
- while the client waits for `Share`, it keeps reading frames and serves `Confirm`. A client that stopped reading until `Share` is answered would never see frame 8, and both sides would wait until the time runs out
- the server's command carries a key too: if the connection drops after the person has answered, the server asks again with the same key and gets the first answer, without a second dialog

## 6. Cancel

The person opens the list and leaves the screen at once.

| # | From | Frame | Fields |
|---|---|---|---|
| 11 | client | request | call_id: 4; method: `/notes.v1.NoteService/List` |
| 12 | client | cancel | call_id: 4 |
| 13 | server | response | call_id: 4; status: 1 CANCELLED |

Had the server finished before frame 12 came, frame 13 would carry the list with status 0, and the cancel would be ignored. Either way there is exactly one response.

## 7. A method the server does not know

A newer client has "Archive"; this server is older.

| # | From | Frame | Fields |
|---|---|---|---|
| 14 | client | request | call_id: 5; method: `/notes.v1.NoteService/Archive`; metadata: `rally-idempotency-key` = `01JF6Q6A8B0C2D4E6F8G0H2J4K` |
| 15 | server | response | call_id: 5; status: 12 UNIMPLEMENTED |

The connection stays open. The client hides "Archive" until the server is updated.

## 8. A deadline

| # | From | Frame | Fields |
|---|---|---|---|
| 16 | client | request | call_id: 6; method: `/notes.v1.NoteService/List`; metadata: `grpc-timeout` = `200m` |
| 17 | server | response | call_id: 6; status: 4 DEADLINE_EXCEEDED |

- `200m` is 200 milliseconds (a lowercase `m`; `M` would be minutes)
- after 200 ms by its own clock the client stops waiting and treats the call as failed with `DEADLINE_EXCEEDED`; it does not wait for frame 17
- the server measures the same 200 ms from the moment the request came, stops and answers. Had it answered with a list a moment later instead, the client would ignore that response

## 9. A lost connection and a retry

| # | From | Frame | Fields |
|---|---|---|---|
| 18 | client | request | call_id: 7; method: `/notes.v1.NoteService/Save`; metadata: `rally-idempotency-key` = `01JF6Q7D3E5F7G9H1J3K5M7N9P`; message: title "Bread" |

The Wi-Fi drops before a response comes. The client does not know whether "Bread" was saved. It connects again: steps 1 and 2 on a new connection, with new hello frames. Then it sends the command again:

| # | From | Frame | Fields |
|---|---|---|---|
| 19 | client | request | call_id: 1; method: `/notes.v1.NoteService/Save`; metadata: `rally-idempotency-key` = `01JF6Q7D3E5F7G9H1J3K5M7N9P`; message: title "Bread" |
| 20 | server | response | call_id: 1; status: 0 OK; message: note_id "n-18" |

- call_id starts anew: it is unique within a connection, and responses never cross connections
- the key is the same as in frame 18. The server had saved "Bread" before the connection dropped; it finds the key and answers with the first result, so there is one note "Bread", not two
- a `List` left without a response would simply be sent again, with no key: a query changes nothing

## 10. Closing

- the app goes to the background: the client closes the WebSocket with `1000` and does not connect again until the app is opened
- the server restarts: it closes with `1001`, and the client connects again, waiting longer after each failed attempt
- the person signs out on another device and the token is revoked: the server closes with `4002`, and the client does not connect again by itself
