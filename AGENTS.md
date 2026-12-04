# Livery

A server-side Pony library for building interactive LiveView UIs over WebSocket. It renders in one of two modes: full HTML on each state change (the default), or split rendering that sends the static template parts once and then only the changed dynamic values. The JavaScript client (in `client/`) patches the DOM with morphdom.

<!-- contributor-only -->
## Contributing with an AI assistant

Load the `pony-skills` skill when you start work on this project (see [ponylang/llm-skills](https://github.com/ponylang/llm-skills) to install or update it). Use the Pony skills it identifies for your task.

Read [CONTRIBUTING.md](CONTRIBUTING.md).
<!-- /contributor-only -->

## Linting

Run `make lint` before considering any work done. Fix all issues it reports. `make lint` runs pony-lint, which checks for style and correctness problems in Pony source files. A clean lint run is part of "done" — don't open a PR or report completion with lint issues outstanding.

## Building and testing

```bash
make test ssl=3.0.x                # build + run tests + build examples (test is default)
make unit-tests ssl=3.0.x          # tests only
make test-one t=TestName ssl=3.0.x # run a single test by name
make examples ssl=3.0.x            # examples only
make clean
make client-test                   # JS client tests (Docker, no local Node needed)
make client-build                  # JS client bundles (Docker)
```

`ssl=` is required because the ponyc `net` package needs an SSL version selected at compile time: `3.0.x`, `1.1.x`, or `libressl`. The JS client can also be built directly: `cd client && npm install && npm test`, then `npm run build`.

## Wire protocol

The server and the JS client talk JSON over WebSocket. `client/src/wire.js` mirrors `_wire_protocol.pony` — a change to the wire format has to land in both.

## Conventions

- Prefer qualified imports in library code: `use json = "json"`, `use mare = "mare"`, and so on.
- Add new tests to the single runner `livery/_test.pony`; don't create a second `TestList`.
