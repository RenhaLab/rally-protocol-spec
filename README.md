# Rally

Two programs call each other's methods over one WebSocket.

- one side opens the connection and authenticates in any way it likes, then switches to WebSocket
- both sides announce the protobuf services they serve and may then call each other's methods
- requests and responses are packed as in gRPC: the method path, Length-Prefixed-Message, metadata, status codes

**Status: preview.** It changes while Ame, its first user, is built.

| File | What |
|---|---|
| [spec.md](spec.md) | the specification, with the schema of the frames |

Licence: not chosen yet.
