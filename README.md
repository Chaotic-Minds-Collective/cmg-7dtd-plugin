# CMG 7DTD Plugin

Game-specific integration for 7 Days to Die within Chaotic Minds Gaming (CMG). The adapter communicates with Chaotic Gaming Core through authenticated APIs and must not access Core's PostgreSQL database directly.

## Capabilities

Implemented:

- Health heartbeats: `src/core/heartbeat.js`, `src/core/heartbeat-cycle.js` and `src/run-heartbeat.js` publish server health to Core on a fixed interval.
- Player identity resolution: the event bridge resolves a configured provider and external player ID through Core's server-scoped endpoint and attaches the linked account when Core verifies it. Unlinked players are published without an account link; the bridge never creates accounts or links identities.
- Validated server events: `plugins/server-bridge` streams the server's SSE endpoint, maps only explicitly configured event names, requires provider event IDs for deduplication, spools events to local JSONL before delivery and publishes through a server-scoped service credential.

Planned:

- Server registration: the operator supplies an existing Core server ID; the adapter does not create or register servers.
- Session lifecycle tracking and world/server status reporting.
- Configuration and administrative operations behind scoped permissions.
- Purchase entitlement delivery only after server-side payment confirmation.

## Existing integration foundation

The `plugins/server-bridge` module is the primary integration path. It provides a dependency-free client for the dedicated server's Web API and a Server-Sent Events parser. Endpoint paths are deliberately supplied by the operator from the OpenAPI/RapiDoc documentation exposed by the exact running server build. The adapter does not assume endpoint paths or event names from another version.

## Core integration

The root adapter package adds a Core heartbeat process and a restricted Telnet health-check client. Telnet is optional and is not the preferred integration path for game data. Keep it bound to loopback or a private management network, set a strong password, and never expose it publicly. Only a short allowlist of read-only commands is enabled.

## Development

- Node.js 22+
- `npm install`
- `npm test`
- `npm run check`

The nested `plugins/server-bridge` module can also be tested independently with `npm --prefix plugins/server-bridge test`.

## Compatibility

Do not assume a particular 7DTD version, server manager, mod loader, Web API endpoint, SSE event name, or RCON/Telnet command set. Record exact versions and validate against a disposable server before claiming support.

## Status

The Web API/SSE event bridge, the Core health heartbeat process, verified player identity resolution and the optional Telnet health-check helper are committed with automated tests; 61 tests pass. No live server has been connected, configured, or modified.
