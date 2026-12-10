# callouts

Voice chat for web games with 3D placement. A TypeScript voice server that
forwards audio, a browser SDK and SDKs for game servers.

## Layout

| Path | What |
|---|---|
| `packages/protocol` | Protobuf schema (`proto/`) and generated TS types (`src/gen`, committed) |
| `docs/` | Design, decisions and roadmap, for people and agents working on this repo |

Planned packages are listed in `docs/roadmap.md`.

## Commands

```sh
pnpm install
pnpm lint        # buf lint on the schema
pnpm generate    # regenerate src/gen after changing a .proto file
pnpm typecheck
pnpm test
```

Run lint, generate, typecheck and test before calling a change done. CI fails
when `src/gen` doesn't match the schema.

## Dev environment

The environment this is built in has no internet except the npm registry.
Every dependency must install from npm alone. No postinstall downloads from
GitHub or elsewhere, no Go modules, no Playwright browser downloads. Check this
before adding a dependency.

## Rules

- Our code is TypeScript. Dependencies can be native if their binaries come
  from npm.
- The browser SDK keeps its work off the main thread. See "Client" in
  `docs/architecture.md`.
- Players never connect to each other. Every media and signaling connection
  goes to the voice server.
- Players never send positions or choose channels. Only the game server does.
- Don't change a field number or reuse one in a `.proto` file. Add new fields
  instead.
- When a decision changes, update `docs/decisions.md` in the same change.

## Writing style

Docs, comments and commit messages use plain short sentences. No em-dashes.
No marketing words. Say what the code does.

## Where to read more

- `docs/architecture.md` how audio and messages flow
- `docs/decisions.md` what we chose and why
- `docs/roadmap.md` what comes next
