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

## How to work

- Understand the problem before you build. Read the code, the docs and earlier
  decisions first. If you can't say what the problem is in one sentence, you
  aren't ready to write code for it.
- Keep a change small enough to review in one sitting. Delete before you add.
  If it grows big, stop and propose a split.
- Fix the cause. No workaround on top of a workaround. If the real fix is out
  of scope, say so and suggest a follow-up.
- Quality is not negotiable. Never hack around a failing test or a type error.
  Fix the reason. Avoid ugly ternaries and nested nullable chains.
- When a mistake shows up a second time, fix the system with a lint rule, a
  type, a test or a hook. A note only helps if someone reads it at the right
  moment.
- Push back when something looks wrong, incomplete or unclear. Tell questions
  apart from instructions, and ask when unsure.
- When the same point gets pushed back on twice, stop making fixes and ask what
  was missed.
- Capture enough test output on the first run, about 100 lines or more. Don't
  grep it down to one line and then run the suite again.

## Show the work

Put these checks in the reply, before the answer, so skipping one is visible.

- **Architecture or storage advice.** Give at least two options with concrete
  trade-offs, each citing code in this repo by `path:line`. If only one works,
  say why the others don't, with citations.
- **"Check", "verify", "does this match".** Quote the source pattern with
  `path:line`, put the new code next to it and name each difference. If the
  text doesn't match exactly, the answer is "doesn't match".
- **Claims about how something works.** Trace the code path and cite it before
  saying it runs in a worker, is cached or is the slow part. For profiling,
  confirm the hook is on the real function in the live path. A hook that
  records zero calls is on the wrong function.
- **What you checked.** Say which parts you verified and which you didn't.
- **Outcomes.** Report what changed for the user or the system. Lines, files or
  agent counts are not progress.

## Writing style

Docs, code comments and commit messages all follow this.

- Plain English, as an engineer who learned it as a second language would
  write. Simple words, short sentences, no idioms. Drop any word picked to
  sound clever.
- No em-dashes. No Oxford comma (no comma before "and" or "or").
- No "claim: elaboration" colon and no semicolon doing the same job. Use two
  sentences, or fold the detail in with "that" or "where".
- No "X, not Y" and no "not just X but Y". State the positive fact and stop.
- No trailing tags like "..., the demo included". Start a new sentence.
- Vary sentence length. Mix short ones in. Fragments are fine.
- Describe what the code does, not an abstract model of it. "We add the key to
  `failedKeys`" beats "the key is marked as failed".
- No private jargon, no restating what the reader already has, and numbers only
  when the claim needs them. Name a value once, then refer to it.
- Cut the first draft. It is usually about twice as long as it needs to be.
- No marketing words.

## Where to read more

- `docs/architecture.md` how audio and messages flow
- `docs/decisions.md` what we chose and why
- `docs/roadmap.md` what comes next
