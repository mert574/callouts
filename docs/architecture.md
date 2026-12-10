# Architecture

Three parts talk to the voice server.

```
game server ──(WebSocket, protobuf)──┐
                                      ├── voice server
player client ──(WebSocket, protobuf)─┤
player client ══(WebRTC audio)════════┘
```

## Game server

The game already knows where everyone is and which areas are separate. So it
owns all hearing rules. Over its socket it:

- creates channels. A spatial channel has an enter radius and a larger leave
  radius. A flat channel is team radio, everyone hears everyone.
- puts players in channels. Moving a player between rooms, teams or layers is
  a channel change.
- sends player positions.
- signs a short lived token for each player. The player sends it to the voice
  server to join.

Players can't send positions or join channels. A hacked client can't move
itself next to the enemy team to listen in.

## Voice server

An SFU. It receives one Opus stream from each player and forwards packets. It
never decodes audio.

For every listener it finds the speakers it can hear:

1. Shares a flat channel with the listener, or shares a spatial channel and is
   inside the enter radius. Stays heard until the leave radius.
2. Ranks them by distance and by the audio level header (RFC 6464) on their
   packets.
3. Keeps the top N. N is the slot count the game sets.

Server side mute and "can't talk here" rules drop packets here. Client side
push to talk is only for convenience.

### Slots

Each client negotiates one send track and N receive tracks once, when it
joins. The server decides which speaker's packets go into which slot. When a
slot changes speaker, the server rewrites the RTP header so the browser sees
one continuous stream: SSRC, sequence number and timestamp. It also writes
the speaker's id as the CSRC. No renegotiation, so a switch is instant.

A speaker who enters the radius gets a slot at volume 0 and fades in.
Leaving has a cooldown, so voices don't flap.

### Slot params

For each slot the server sends the direction from the listener to the speaker
in world space and a volume from the channel's falloff. Both are rounded. The
direction is world relative, so the client turns it by its own camera angle
locally and panning doesn't lag when the player turns. Clients learn about as
much as they could hear anyway.

### Transport

Our code is TypeScript. WebRTC itself (ICE, DTLS, SRTP) comes from
node-datachannel, which wraps libdatachannel. Our code gets decrypted RTP
packets, rewrites headers and sends them on. The transport sits behind our
own interface so werift can replace it. See `docs/decisions.md`.

libdatachannel's ICE is UDP only. Players behind strict firewalls go through a
TURN server (coturn) with TLS on port 443.

## Client

Unity WebGL and Godot web exports run the whole game on the main thread, so
the SDK stays off it.

| Work | Where |
|---|---|
| WebRTC receive, jitter buffer, Opus decode, echo cancellation | Browser internals |
| `RTCPeerConnection`, `getUserMedia` setup | Main thread, once |
| Signaling socket | Worker |
| Slot params to audio | Worker writes a `SharedArrayBuffer`, an `AudioWorklet` reads it. `MessagePort` when the page isn't cross origin isolated |
| Matching params to the right packet | Encoded transform worker reads the CSRC from `getMetadata().contributingSources` |
| 3D placement | Web Audio HRTF panner on the audio thread |
| Voice activation | `AudioWorklet` on the mic, energy and noise floor or WebRTC's VAD in Wasm, with a hold time |
| Push to talk | The game calls `setTalking()`, which flips a shared bit. The send side encoded transform drops frames while it's off |

## Engines

The browser SDK is the base. JS engines get thin adapters that keep the
listener on the camera. Unity WebGL and Godot web exports bridge to the same
SDK. Native builds and Unreal need a native client, see `docs/roadmap.md`.
