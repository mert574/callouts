# Decisions

Newest at the bottom. When one changes, edit it in place and say why.

## No peer to peer

Peer to peer shows every player's IP address to the others. All media goes
through the voice server. Players only ever see the server's address.

## The game server owns hearing rules

The game's netcode already knows positions, rooms and walls. It moves players
between channels and sends positions. We take neither from players, so a
hacked client can't listen in from across the map.

## Forward packets without decoding

The server forwards Opus packets and never decodes them. Mixing on the server
needs a decode and a jitter buffer per speaker and an encode per listener. It
adds latency and rules out end to end encryption. A client mixes 5 to 10
voices easily. Server mixing stays an option for weak mobile devices later.

## Fixed slots with header rewriting

Adding a track per speaker means renegotiation, which takes hundreds of
milliseconds. A fixed set of N receive tracks, filled by the server, switches
instantly. Jitsi does the same and calls it last N. The speaker id goes in the
CSRC because browsers don't show custom RTP header extensions to encoded
transforms, but they do show CSRCs.

## Rounded, world relative slot params

Clients get a direction and a volume per slot, not positions. The direction is
world relative so the client turns it by its own camera without a round trip.

## Our code in TypeScript

One language for server, SDKs and dashboard, and one package manager. The
server can also run inside a Node game server. Go with Pion was the other
option. It's more proven for packet work, but it adds a second language, and
the dev environment can't fetch Go modules.

## node-datachannel for transport, werift as the fallback

node-datachannel wraps libdatachannel (C++). Its binaries come as per
platform npm packages, so it installs from npm alone. werift is pure
TypeScript and easier to debug, but everything runs through JS. mediasoup was
ruled out. Its install downloads from GitHub or builds C++, and its model
doesn't let us swap which speaker feeds a slot. The transport sits behind our
own interface. The first milestone measures both with the same load test.

node-datachannel is MPL-2.0. The copyleft covers its own files only, so using
it from Apache-2.0 code is fine.

## Protobuf over WebSocket for signaling

One schema gives types for TS now and for C#, C++ and Godot later. Old clients
keep working when we add fields. Speed is a small part of it. Signaling is
light even at 20 slot updates a second. The runtime library
`@bufbuild/protobuf` is a normal dependency. Generated code is committed and
CI checks it matches the schema.

## Apache-2.0

AGPL on the server scares game studios away. Adoption matters more here.
