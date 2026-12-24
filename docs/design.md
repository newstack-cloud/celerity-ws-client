# Design: `@celerity-sdk/ws-client` WebSocket Client SDK

**Spec Version:** `v2026-02-27-draft`
**Date:** 2026-03-18

## Context

The Celerity framework needs a TypeScript WebSocket client SDK for browsers and Node.js that implements the client-side of the WebSocket Runtime Protocol (spec `v2026-02-27-draft`). The client must work across different deployment environments — including managed WebSocket gateways that only support text frames — without leaking backend implementation details to client-side code. The package will be published as `@celerity-sdk/ws-client` and follow the same conventions as `celerity-node-sdk`.

---

## Decision: Single Package (No Monorepo)

The only platform-specific code is the WebSocket constructor (browser native vs `ws` library). This is handled with conditional exports in `package.json` and two thin entry files. No monorepo needed.

---

## Project Structure

```
celerity-ws-client/
  .githooks/
    pre-commit              # lint + format check
    commit-msg              # commitlint
  src/
    index.ts                # Node.js barrel (default WebSocket factory = ws)
    index.browser.ts        # Browser barrel (default WebSocket factory = globalThis.WebSocket)
    client.ts               # CelerityWsClient class - public API facade
    types.ts                # All type aliases (config, messages, state, callbacks)
    interfaces.ts           # Behavioral contracts (WebSocketLike, WebSocketFactory)
    config.ts               # Config validation, defaults, capability constraint enforcement
    state/
      machine.ts            # ConnectionStateMachine
      transitions.ts        # Valid transition map + event types
    transport/
      browser-factory.ts    # BrowserWebSocketFactory (wraps globalThis.WebSocket)
      node-factory.ts       # NodeWebSocketFactory (wraps `ws`)
    protocol/
      constants.ts          # Reserved keys, binary prefixes, default values
      json-codec.ts         # encodeJsonMessage / decodeJsonMessage
      binary-codec.ts       # Celerity Binary Message Format encode/decode
      heartbeat.ts          # HeartbeatManager (ping interval, pong timeout, reconnect trigger)
      auth.ts               # AuthManager (authMessage + connect flows)
      ack.ts                # AckManager (pending ack tracking, timeout, retry, resolve/reject)
      capabilities.ts       # ServerCapabilities type, defaults, binary signal detection
      dedup.ts              # DeduplicationStore (in-memory Set with TTL expiry)
    reconnect/
      backoff.ts            # Exponential backoff with jitter
      manager.ts            # ReconnectManager (attempt tracking, retry orchestration)
    events/
      emitter.ts            # TypedEventEmitter<EventMap> (no deps)
      router.ts             # MessageRouter (route key -> handler dispatch)
  tests/
    unit/                   # Unit tests for each module
    helpers/
      mock-ws.ts            # Mock WebSocket for testing
  package.json
  tsconfig.json
  tsup.config.ts
  vitest.config.ts
  eslint.config.mjs
  prettier.config.mjs
  commitlint.config.js
  .gitignore
  .npmrc
  .node-version
  CLAUDE.md
  LICENSE
  README.md
```

---

## Public API

### `CelerityWsClient`

```typescript
const client = new CelerityWsClient({
  url: "wss://example.com/ws",
  auth: {
    strategy: "authMessage",       // | "connect" (v1 only, requires customCloseCodes capability)
    token: "jwt-token",            // or () => Promise<string> for refresh
    tokenPath: "$.data.token",     // where the token sits in the auth message (default)
  },
  routeKey: "event",               // default "event"
  heartbeat: {
    interval: 10_000,              // default 10s
    timeout: 5_000,                // default 5s
    format: "json",                // | "binary", default "json"
  },
  reconnect: {
    enabled: true,                 // default true
    maxRetries: Infinity,          // default Infinity
    baseDelay: 1_000,              // default 1s. Minimum wait before any retry attempt
    backoffFactor: 1.5,            // default 1.5. Multiplier applied to baseDelay each attempt
    maxDelay: 30_000,              // default 30s
    maxElapsedTime: 0,             // default 0 (no limit). ms since first retry; 0 = unlimited
    connectionTimeout: 10_000,     // default 10s. Abort upgrade if not completed
    bufferSize: 100,               // default 100. Max messages queued during reconnection
  },
  ack: {
    timeout: 10_000,               // default 10s
    maxRetries: 3,                 // default 3
  },
  deduplication: {
    enabled: true,                 // default true
    ttl: 300_000,                  // default 5 min
    maxEntries: 10_000,            // default 10k. Evicts oldest when full
  },
  handshakeTimeout: 2_000,         // default 2s, ms to wait for server capabilities signal
  messageId: "uuid",               // "uuid" (crypto.randomUUID) | MessageIdGenerator fn
  protocols: [],                   // WebSocket sub-protocols
  WebSocket: undefined,            // DI escape hatch: provide your own factory
});

// Lifecycle
client.connect(): Promise<void>;
client.disconnect(code?, reason?): Promise<void>;
client.destroy(): void;
readonly client.state: ConnectionState;
readonly client.capabilities: ServerCapabilities | undefined;

// Send JSON
client.send(route, data, options?): string;              // returns messageId
client.sendWithAck(route, data, options?): Promise<AckResponse>;

// Send Binary (throws CelerityCapabilityError if server lacks binary capability)
client.sendBinary(routeKey, payload, options?): string;
client.sendBinaryWithAck(routeKey, payload, options?): Promise<AckResponse>;

// Receive - route-based handlers
client.on(route, handler): Unsubscribe;
client.on("*", handler): Unsubscribe;               // wildcard — receives all messages regardless of route
client.onBinary(routeKey, handler): Unsubscribe;
client.onBinary("*", handler): Unsubscribe;          // wildcard — receives all binary messages regardless of route

// Lifecycle events
client.on("connected", handler): Unsubscribe;
client.on("disconnected", handler): Unsubscribe;
client.on("reconnecting", handler): Unsubscribe;
client.on("authenticated", handler): Unsubscribe;
client.on("authFailed", handler): Unsubscribe;
client.on("error", handler): Unsubscribe;
client.on("lostMessage", handler): Unsubscribe;
client.on("messageDropped", handler): Unsubscribe;
client.on("debug", handler): Unsubscribe;
```

### Key Types

```typescript
type ConnectionState =
  | "disconnected"
  | "connecting"
  | "handshaking"
  | "authenticating"
  | "connected"
  | "reconnecting"
  | "disconnecting";

interface ServerCapabilities {
  binary: boolean; // server supports binary frames
  customCloseCodes: boolean; // server supports 4000-4999 close codes
  ackFormat: "binary" | "json"; // format for ack/lost-message control frames
}

class CelerityCapabilityError extends Error {
  capability: string; // which capability was missing (e.g. "binary")
}

type SendOptions = { messageId?: string; ack?: boolean };
type AckResponse = { messageId: string; timestamp: string };
type DisconnectInfo = { code: number; reason: string; wasClean: boolean; willReconnect: boolean };
type LostMessageInfo = { messageId: string; caller: string };
type MessageHandler = (data: unknown, metadata: MessageMetadata) => void;
type BinaryMessageHandler = (payload: Uint8Array, metadata: MessageMetadata) => void;
type MessageMetadata = { messageId: string; route: string; raw: unknown };
type Unsubscribe = () => void;
```

### Key Interfaces

```typescript
// Abstraction over browser WebSocket and Node.js `ws`
interface WebSocketLike {
  readonly readyState: number;
  readonly CONNECTING: number;
  readonly OPEN: number;
  readonly CLOSING: number;
  readonly CLOSED: number;
  onopen: ((event: unknown) => void) | null;
  onclose: ((event: unknown) => void) | null;
  onmessage: ((event: unknown) => void) | null;
  onerror: ((event: unknown) => void) | null;
  send(data: string | ArrayBuffer | Uint8Array): void;
  close(code?: number, reason?: string): void;
}

interface WebSocketFactory {
  create(url: string, protocols?: string[]): WebSocketLike;
}
```

---

## State Machine

```
disconnected -> connecting     (connect())
connecting -> handshaking      (ws open -> start capabilities timer)
handshaking -> authenticating  (capabilities determined + auth configured)
handshaking -> connected       (capabilities determined + no auth)
authenticating -> connected    (auth success)
authenticating -> disconnected (auth failure, no reconnect)
connected -> disconnecting     (disconnect())
connected -> reconnecting      (heartbeat timeout / unexpected close)
reconnecting -> connecting     (retry attempt)
reconnecting -> disconnected   (max retries or max elapsed time exceeded)
disconnecting -> disconnected  (ws closed)
```

States: `disconnected`, `connecting`, `handshaking`, `authenticating`, `connected`, `reconnecting`, `disconnecting`.

The `handshaking` state waits for the server's binary capabilities signal (`[0x1, 0x5, 0x0, 0x0]`). If received within `handshakeTimeout`, the server supports full capabilities. If the timer fires first, the client assumes constrained capabilities (text-only). This state is typically short-lived — the binary frame arrives in milliseconds from capable servers.

The state machine is a simple discriminated union with a `transition(event)` function that validates transitions and emits state change events. No external library needed.

---

## Protocol Details

### Authentication

Authentication always occurs after the capabilities handshake. The client waits for the binary capabilities signal (or timeout) before initiating any auth flow.

#### `authMessage` (v0 / works in all environments)

1. Client connects → enters `handshaking` state (waits for capabilities signal)
2. Capabilities determined → enters `authenticating` state
3. Client sends: `{ "<routeKey>": "authenticate", "data": { "token": "..." } }`
4. Server responds: `{ "event": "authenticated", "data": { "success": true/false, ... } }`
5. On failure: server closes connection after sending failure message

Note: The `event` field in the response is always `"event"` regardless of the configured route key.

#### `connect` (v1 only, requires `customCloseCodes` capability)

1. Token sent as HTTP header during WebSocket upgrade
2. Client enters `handshaking` state (waits for capabilities signal)
3. If capabilities indicate `customCloseCodes: false`, client emits a warning via the `error` event
4. Server closes with custom status code `4001` (Unauthorized) or `4002` (Forbidden) on failure
5. Server sends `authenticated` event on success after upgrade

### Heartbeat (client-driven)

- Client sends ping at configurable interval (default 10s)
- Server responds with pong
- If no pong within timeout (default 5s), trigger reconnect

JSON format:

- Ping: `{"ping": true}`
- Pong: `{"pong": true}`

Binary format:

- Ping: `[0x1, 0x1, 0x0, 0x0]`
- Pong: `[0x1, 0x2, 0x0, 0x0]`

### Celerity Binary Message Format

```
[route_key_length: 1 byte] [route_key: N bytes] [ack_flag: 1 byte] [messageId_length: 1 byte] [messageId: N bytes] [payload: remaining bytes]
```

Reserved binary prefixes (first 4 bytes):

- `[0x1, 0x1, 0x0, 0x0]` - Ping
- `[0x1, 0x2, 0x0, 0x0]` - Pong
- `[0x1, 0x3, 0x0, 0x0]` - Lost message notification
- `[0x1, 0x4, 0x0, 0x0]` - Acknowledgement
- `[0x1, 0x5, 0x0, 0x0]` - Server capabilities (full protocol support)

### Acknowledgements

- Client opts in by setting `ack: true` and providing a `messageId`
- Without a message ID, the ack flag is ignored
- Server sends ack in one of two formats depending on capabilities:
  - Binary (full capabilities): `[0x1, 0x4, 0x0, 0x0, utf8(JSON{messageId, timestamp})]`
  - JSON (constrained capabilities): `{ "event": "ack", "data": { "messageId": "...", "timestamp": "..." } }`
- Client tracks pending acks, retries on timeout (default 10s), max 3 retries
- Client should wait for heartbeat pong before resending unacknowledged messages

### Lost Messages

- Server sends notification in one of two formats depending on capabilities:
  - Binary (full capabilities): `[0x1, 0x3, 0x0, 0x0, utf8(JSON{messageId, caller})]`
  - JSON (constrained capabilities): `{ "event": "lostMessage", "data": { "messageId": "...", "caller": "..." } }`
- Client emits `lostMessage` event for application to handle
- Application decides retry/recovery action

### Deduplication

- In-memory store of received message IDs with configurable TTL (default 5min)
- Only applies when messages have a `messageId`
- Duplicate messages are skipped silently

### Reconnection Strategy

#### Jitter Algorithm

The client uses **full jitter** (as described in [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)) with a configurable backoff factor instead of a hardcoded doubling:

```
backoff = min(maxDelay, baseDelay * backoffFactor ^ attempt)
delay = random(0, backoff)
```

- `baseDelay` — the initial backoff ceiling on the first attempt. Serves as the base unit for exponential growth.
- `backoffFactor` — multiplier applied each attempt. Controls how aggressively the backoff ceiling grows (e.g., 1.5 = 50% growth per attempt, 2.0 = doubling, matching the AWS article exactly).
- `attempt` starts at 0 and increments on each consecutive failed reconnect.

The random jitter spreads retry attempts uniformly across the backoff window, preventing thundering herd when many clients reconnect simultaneously after a server restart or network outage.

Example with `baseDelay: 1000, backoffFactor: 1.5, maxDelay: 30000`:

| Attempt | Backoff ceiling   | Delay range |
| ------- | ----------------- | ----------- |
| 0       | 1,000ms           | 0–1,000ms   |
| 1       | 1,500ms           | 0–1,500ms   |
| 2       | 2,250ms           | 0–2,250ms   |
| 3       | 3,375ms           | 0–3,375ms   |
| 4       | 5,063ms           | 0–5,063ms   |
| 5       | 7,594ms           | 0–7,594ms   |
| 10      | 30,000ms (capped) | 0–30,000ms  |

#### Connection Stability Reset

After a successful reconnection, if the connection survives one full heartbeat cycle (a ping is sent and a pong is received), the backoff attempt counter resets to 0. This ensures the next failure gets fast initial retry rather than carrying penalty from a previous outage.

#### Connection Attempt Timeout

Each WebSocket upgrade attempt has a `connectionTimeout` (default 10s). If the upgrade does not complete (no `open` event) within this window, the attempt is aborted (socket closed) and counted as a failed retry. This prevents hanging connections from blocking the reconnection flow.

#### Max Elapsed Time

When `maxElapsedTime` is set (non-zero), the client tracks the timestamp of the first retry attempt. If the total elapsed time since first retry exceeds `maxElapsedTime`, the client transitions to `disconnected` and emits a `disconnected` event with `willReconnect: false`, even if `maxRetries` has not been reached.

#### Server-Initiated Backoff

If the server sends a close frame with the reason containing a JSON object with `retryAfter`, the client uses `max(retryAfter, calculatedDelay)` as the delay for the next reconnect attempt. This allows the server to signal overload and force clients to back off further than their local backoff would suggest.

```json
{ "retryAfter": 5000 }
```

The client should add its own jitter on top of `retryAfter` to avoid synchronized retries.

#### Message Buffering During Reconnection

When the client is in `reconnecting` state (or `connecting`/`handshaking`/`authenticating` during a reconnect cycle), calls to `send()` and `sendBinary()` are queued in an in-memory buffer rather than throwing or dropping silently. The buffer is flushed in order once the client reaches `connected` state.

- `sendWithAck()` and `sendBinaryWithAck()` return promises that remain pending until the message is sent and acked after reconnection.
- The buffer has a configurable maximum size (`reconnect.bufferSize`, default `100`). When the buffer is full, the oldest message is dropped and a `messageDropped` event is emitted with `{ messageId, route, reason: "bufferOverflow" }`.
- On `disconnect()` (explicit user-initiated disconnect) or when reconnection gives up (`maxRetries` / `maxElapsedTime` exceeded), the buffer is cleared, remaining messages are emitted as `messageDropped` events with `reason: "disconnected"`, and any pending `sendWithAck` promises are rejected.

### Observability

The client exposes a `debug` lifecycle event for structured observability. This provides a single hook for logging, metrics, and tracing without requiring a logging framework dependency:

```typescript
client.on("debug", handler): Unsubscribe;
// handler receives: { event: string; detail: Record<string, unknown> }
```

Events emitted include:

| `event`                    | When                                   | Key `detail` fields             |
| -------------------------- | -------------------------------------- | ------------------------------- |
| `reconnect:attempt`        | Each retry attempt                     | `attempt`, `delay`, `elapsed`   |
| `reconnect:backoff`        | Backoff delay calculated               | `attempt`, `backoff`, `delay`   |
| `reconnect:serverBackoff`  | Server sent `retryAfter`               | `retryAfter`, `finalDelay`      |
| `reconnect:giveUp`         | Max retries/elapsed time hit           | `attempts`, `elapsed`, `reason` |
| `capabilities:full`        | Binary signal received                 | `elapsed`                       |
| `capabilities:constrained` | Timeout, no signal                     | `timeout`                       |
| `ack:timeout`              | Ack not received in time               | `messageId`, `attempt`          |
| `ack:giveUp`               | Max ack retries exceeded               | `messageId`, `attempts`         |
| `buffer:overflow`          | Reconnect buffer full, message dropped | `messageId`, `bufferSize`       |
| `heartbeat:timeout`        | Pong not received                      | `elapsed`                       |

This event is purely informational and has no effect on client behaviour. If no `debug` handler is registered, these events are no-ops with zero overhead.

### Memory Bounds

The deduplication store and ack tracking store are bounded to prevent unbounded memory growth under sustained high throughput:

- **Deduplication store**: bounded by both TTL (default 5min) and a maximum entry count (`deduplication.maxEntries`, default `10_000`). When the max is reached, the oldest entries are evicted regardless of TTL.
- **Ack tracking store**: naturally bounded by `ack.maxRetries` (default 3) and `ack.timeout` (default 10s). Failed acks are evicted after max retries. The maximum number of concurrent pending acks is unbounded by default, but the combination of timeout + retry limit prevents indefinite growth.
- **Reconnect message buffer**: bounded by `reconnect.bufferSize` (default `100`).

### Good Defaults

| Parameter                  | Default      |
| -------------------------- | ------------ |
| Heartbeat interval         | 10 seconds   |
| Heartbeat timeout          | 5 seconds    |
| Ack timeout                | 10 seconds   |
| Max ack retries            | 3            |
| Dedup TTL                  | 5 minutes    |
| Handshake timeout          | 2 seconds    |
| Reconnect base delay       | 1 second     |
| Reconnect backoff factor   | 1.5          |
| Reconnect max delay        | 30 seconds   |
| Reconnect max elapsed time | 0 (no limit) |
| Connection timeout         | 10 seconds   |
| Reconnect buffer size      | 100 messages |
| Dedup max entries          | 10,000       |

---

## Browser vs Node.js

Two entry files with conditional exports:

- `src/index.ts` — imports `NodeWebSocketFactory` (uses `ws` package), sets as default
- `src/index.browser.ts` — imports `BrowserWebSocketFactory` (uses `globalThis.WebSocket`), sets as default

Both re-export the same `CelerityWsClient` from `client.ts` — all logic is shared. Only the default WebSocket factory differs.

Browser factory sets `binaryType = "arraybuffer"` on the WebSocket to ensure binary data arrives as `ArrayBuffer` rather than `Blob`.

`package.json` exports use conditional resolution:

```json
{
  ".": {
    "browser": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.browser.js",
      "require": "./dist/index.browser.cjs"
    },
    "import": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    },
    "require": {
      "types": "./dist/index.d.cts",
      "default": "./dist/index.cjs"
    }
  }
}
```

Modern bundlers (webpack 5, Vite, esbuild) resolve the `"browser"` condition automatically. Node.js resolves the default `"import"`/`"require"` conditions. The `"browser"` top-level field provides fallback for older bundlers.

`ws` is an optional peer dependency — only needed for Node.js consumers. Users can also provide their own `WebSocketFactory` via the config DI escape hatch.

---

## Server Capabilities

The client discovers server capabilities automatically via a binary signal — no backend-specific configuration is needed.

### Capabilities Detection

Immediately after a WebSocket connection opens, the server sends a binary capabilities frame: `[0x1, 0x5, 0x0, 0x0]`. The client waits up to `handshakeTimeout` (default 2s) for this frame during the `handshaking` state:

- **Frame received** → full capabilities: binary messages, custom close codes (4000-4999), binary ack/lost-message format
- **Frame not received (timeout)** → constrained capabilities: text-only, no custom close codes, JSON ack/lost-message format

This mechanism is self-proving: in environments where binary frames are not supported (e.g., managed WebSocket gateways that only support text), the binary capabilities signal physically cannot reach the client. The absence of the signal is the signal.

### Capability Effects

| Capability         | Full                               | Constrained                                               |
| ------------------ | ---------------------------------- | --------------------------------------------------------- |
| `binary`           | `true` — binary send/receive works | `false` — `sendBinary()` throws `CelerityCapabilityError` |
| `customCloseCodes` | `true` — `connect` auth works      | `false` — `connect` auth emits warning                    |
| `ackFormat`        | `"binary"` — binary control frames | `"json"` — JSON text control frames                       |

When constrained:

- `sendBinary()` and `sendBinaryWithAck()` throw `CelerityCapabilityError`
- Heartbeat format forced to `"json"` regardless of config (silent downgrade)
- `onBinary()` handlers will never fire
- Acks arrive as `{ "event": "ack", "data": { ... } }` instead of binary prefix `[0x1, 0x4, ...]`
- Lost messages arrive as `{ "event": "lostMessage", "data": { ... } }` instead of binary prefix `[0x1, 0x3, ...]`

### Format Handling

The client must always be able to parse both binary and JSON formats for control messages (acks, lost messages, heartbeat pong) regardless of negotiated capabilities. The capabilities signal indicates what the transport _supports_, not what the server will exclusively use — a full-capability server may still send a JSON-format ack or lost message. The `ackFormat` capability tells the client what to _expect by default_, but both parsers must always be active.

### Reconnection

On reconnect, capabilities are retained from the first successful handshake for the lifetime of the client instance. The handshake timer runs again on each reconnect to complete the protocol, but the result is not expected to change — these are infrastructure-level properties of the endpoint.

---

## Dependencies

| Category            | Packages                                                                                                                                                                                                                          |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Runtime**         | None (zero runtime deps)                                                                                                                                                                                                          |
| **Peer (optional)** | `ws: ^8.0.0`                                                                                                                                                                                                                      |
| **Dev**             | typescript, tsup, vitest, @vitest/coverage-v8, @swc/core, unplugin-swc, eslint (9), @eslint/js, typescript-eslint, eslint-config-prettier, prettier, @commitlint/cli, @commitlint/config-conventional, @types/node, @types/ws, ws |

**Message IDs:** `crypto.randomUUID()` — native in browsers and Node.js 19+. Custom generator function accepted via config.

---

## Tooling Configuration

All configs match celerity-node-sdk conventions:

| Tool           | Configuration                                                                              |
| -------------- | ------------------------------------------------------------------------------------------ |
| **tsup**       | Dual ESM/CJS, dts, sourcemap, `splitting: false`, two build entries (node + browser)       |
| **TypeScript** | `ES2024` target, `ESNext` module, `bundler` resolution, `strict`, `lib: ["ES2024", "DOM"]` |
| **Vitest**     | globals, SWC plugin, v8 coverage                                                           |
| **Prettier**   | semi, double quotes, trailing commas, printWidth 100, tabWidth 2                           |
| **ESLint**     | ESLint 9 flat config, typescript-eslint, prettier compat                                   |
| **Commitlint** | Conventional commits, scopes: `ws-client`, `repo`, `ci`, `deps`                            |
| **Git hooks**  | pre-commit (lint + format:check), commit-msg (commitlint)                                  |

---

## Implementation Sequence

### Phase 1: Scaffolding

Create all config files (package.json, tsconfig, tsup, vitest, eslint, prettier, commitlint, git hooks, .gitignore, .npmrc, .node-version, CLAUDE.md), `pnpm install`

### Phase 2: Foundation

1. `src/types.ts` — all type definitions (including `ServerCapabilities`, `CelerityCapabilityError`)
2. `src/interfaces.ts` — WebSocketLike, WebSocketFactory
3. `src/protocol/constants.ts` — reserved keys, binary prefixes (including capabilities signal), defaults
4. `src/protocol/capabilities.ts` — `ServerCapabilities` defaults, binary signal detection, timeout logic
5. `src/events/emitter.ts` — TypedEventEmitter
6. `src/state/transitions.ts` + `src/state/machine.ts` (including `handshaking` state)
7. `src/config.ts` — config resolution + validation

### Phase 3: Transport

8. `src/transport/browser-factory.ts`
9. `src/transport/node-factory.ts`

### Phase 4: Protocol

10. `src/protocol/json-codec.ts`
11. `src/protocol/binary-codec.ts`
12. `src/protocol/heartbeat.ts` — respect `binary` capability for format selection
13. `src/protocol/auth.ts`
14. `src/protocol/ack.ts` — accept `ackFormat` from capabilities for binary/JSON parsing
15. `src/protocol/dedup.ts`

### Phase 5: Reconnection

16. `src/reconnect/backoff.ts`
17. `src/reconnect/manager.ts`

### Phase 6: Client + Entry Points

18. `src/events/router.ts`
19. `src/client.ts` — main class wiring everything together, handshake in `onopen`, capability guards on `sendBinary`/`sendBinaryWithAck`
20. `src/index.ts` + `src/index.browser.ts`

### Phase 7: Tests

21. `tests/helpers/mock-ws.ts`
22. Unit tests for each module (including capabilities signal detection, timeout fallback, capability error on `sendBinary`)

---

## Verification

1. `pnpm run build` — verify dual ESM/CJS output with browser + node entries
2. `pnpm run typecheck` — zero errors
3. `pnpm run lint` — zero errors
4. `pnpm run format:check` — passes
5. `pnpm test` — all unit tests pass
6. Manual: import in a Node.js script, connect to a local Celerity WebSocket server, verify capabilities signal → full capabilities, auth + send/receive + heartbeat + reconnection
7. Manual: import in a browser app (Vite), verify the browser conditional export resolves correctly
8. Manual: verify `sendBinary()` throws `CelerityCapabilityError` when connected to a server that does not send the binary capabilities signal
9. Manual: verify heartbeat silently downgrades to JSON when capabilities are constrained
10. Manual: verify JSON-format acks and lost-message notifications are handled correctly under constrained capabilities
