# Roadmap

## 1. Transport load test

Pick node-datachannel or werift with numbers. Same routing code, both
transports behind our interface. Bots join one room with up to 10 speakers per
listener. Measure CPU per user, forwarding latency and GC pauses as rooms
grow. Bots run in Node, so this works without a browser.

## 2. Voice server core

Channels, the hearing rules, top N, slots with header rewriting, slot params,
the game server socket and token checks.

## 3. Browser SDK

Workers, the `AudioWorklet`, encoded transforms, HRTF placement, voice
activation and push to talk. A demo page with bots to talk to.

## 4. Game server SDK for Node

Works with any Node game server. Example with Colyseus.

## 5. JS engine adapters

three.js, PixiJS, Phaser and m2d-engine. Each keeps the listener on the
camera.

## 6. Dashboard

Web UI with live rooms, who hears whom and metrics.

## 7. Web exports of native engines

Unity WebGL through a `.jslib` bridge and Godot web exports through
`JavaScriptBridge`. Both use the browser SDK.

## 8. Native client

Unity desktop and mobile, Godot GDExtension and Unreal. Unreal has no web
export, so it starts here. This can't be TypeScript. Open question:
libdatachannel itself, or LiveKit's Rust SDK.

## Later

- End to end encryption through encoded transforms
- Several voice servers with rooms spread across them
- Server mixing for weak devices
- Game server SDKs for Go, C# and C++
