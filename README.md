# Rally

Two programs call each other's methods over one WebSocket.

- one side opens the connection and authenticates in any way it likes, then switches to WebSocket
- both sides announce the protobuf services they serve and may then call each other's methods
- requests and responses are packed as in gRPC: the method path, Length-Prefixed-Message, metadata, status codes

**Status: preview.** It changes while Ame, its first user, is built.

| File | What |
|---|---|
| [spec.md](spec.md) | the specification, with the schema of the frames |
| [example.md](example.md) | one connection of a notes app, frame by frame: queries, commands, a call from the server to the client, a cancel, a deadline, a retry |
| [LICENSE](LICENSE) | the licence |

Licence: [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0).
