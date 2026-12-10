# callouts

Open source voice chat for web games. Players hear each other in 3D, and the
server only sends each player the voices they can hear.

Early work. Only the protocol schema exists so far.

## How it works

- The game server decides who can hear whom. It puts players in channels and
  sends their positions. Clients never send positions or pick channels.
- All audio goes through the voice server. Players never connect to each
  other, so nobody sees another player's IP address.
- For each listener the server picks the closest speakers, up to a limit the
  game sets, and forwards only those. It never decodes audio.
- Each client has a fixed number of audio slots. The server tells it which
  speaker is in each slot and a rounded direction and volume. The client
  places the voice in 3D. Clients never learn exact positions.

Details are in [docs/architecture.md](docs/architecture.md).

## Packages

| Package | What |
|---|---|
| `packages/protocol` | Protobuf schema for both sockets and the generated TS types |

What comes next is in [docs/roadmap.md](docs/roadmap.md).

## License

Apache-2.0
