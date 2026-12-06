---
name: node-minecraft-protocol-workflow
description: Develop, test, lint, and submit clean upstream PRs for PrismarineJS/node-minecraft-protocol (minecraft-protocol). Use when editing packet parsing/serialization, client/server states, plugin channels, chat signing, compression, datatypes, or Mocha tests in node-minecraft-protocol.
---

# Node-Minecraft-Protocol Development & PR Workflow

`node-minecraft-protocol` (npm package `minecraft-protocol`) parses and serializes Minecraft packets and implements client/server connection, authentication, encryption, compression, and plugin channels (`engines.node >= 22`, CI runs Node 24 + Java 25).

## Key Entrypoints & Layout

- `src/index.js`, `src/index.d.ts`: Package entrypoint and TypeScript declarations.
- `src/client.js`, `src/createClient.js`, `src/client/`: Client state machine and plugins (`pluginChannels.js`, `chat.js`, `encrypt.js`, `compress.js`, `autoVersion.js`, etc.).
- `src/server.js`, `src/createServer.js`, `src/server/`: Server state machine and login/chat/keepalive handlers.
- `src/transforms/`: Framing, serialization, and `compression.js`.
- `src/datatypes/`: Custom ProtoDef datatypes.
- `src/version.js`: `supportedVersions` list used to generate the CI test matrix.
- `test/`: Mocha test suite (`pluginChannelsTest.js`, `packetTest.js`, `compressionTest.js`, `chatAcknowledgementTest.js`, `clientTest.js`, `serverTest.js`, etc.).

## Test & Lint Commands

Run lint and targeted Mocha tests before committing:

```bash
npm run lint
npm run fix
npx mocha test/pluginChannelsTest.js --exit
npm run mochaTest -- -g "1.20.4v"
npm test
```

- `npm test` triggers `pretest` (`npm run lint`, which runs `standard`) before `npm run mochaTest` (`mocha --recursive --reporter spec --exit`).
- Filter versioned integration/packet tests with `-g "<mcVersion>v"` (matching CI's `npm run mochaTest -- -g ${{ matrix.mcVersion }}v`).

## Upstream Sync & PR Branch Workflow

1. Branch from upstream `master`:

```bash
git fetch upstream
git checkout -b fix/<short-slug> upstream/master
```

2. Keep changes surgical and backward-compatible across supported protocol versions; avoid unnecessary `supportFeature` branches when ProtoDef ignores extra fields on older schemas.
3. Prefer fast isolated unit tests (e.g., `EventEmitter` client stubs or loopback client/server tests) over full vanilla JAR downloads when testing protocol logic.
4. Push to `origin` (`Kizuno18/node-minecraft-protocol`) and open a PR against `PrismarineJS/node-minecraft-protocol` `master`.

## Repo-Specific Gotchas

- **Plugin channel registry indexing**: In `src/client/pluginChannels.js`, `channels` stores channel name strings. Always use `channels.indexOf(channel)` and check `index !== -1` before calling `channels.splice(index, 1)`. Using `channels.find(...)` returns a string that `splice` coerces to `0`, accidentally deleting index `0` (`minecraft:register` or `REGISTER`) instead of the requested channel.
- **Full suite vs targeted runs**: Running the entire `npm test` downloads and boots vanilla Minecraft servers across `src/version.js` `supportedVersions`, which is slow and sensitive to network/server-download timeouts. Run targeted test files and specific `-g "<ver>v"` slices locally.
- **New ProtoDef datatypes in `packetTest.js`**: When newer Minecraft versions add datatypes (e.g., `ItemStackTemplate` in 26.1+), `test/packetTest.js` requires sample values or the fuzzer fails with `No value for type ...`.
- **Compression bounds**: `src/transforms/compression.js` enforces the protocol maximum uncompressed packet size (`2^23` bytes) via zlib `maxOutputLength`; preserve this cap on any framing/compression change.
- **StandardJS in tests**: Include `/* eslint-env mocha */` at the top of new test files so `npm run lint` passes.
