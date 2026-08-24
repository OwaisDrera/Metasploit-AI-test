# Implementation Plan: Metasploit Web GUI

**Branch**: `001-metasploit-gui` | **Date**: 2026-08-24 | **Spec**: [spec.md](spec.md)

## Summary

The existing product is a local browser GUI and bridge for an authorized Metasploit RPC service. The implementation uses the current React 19/Vite client and Express/TypeScript server, with JSON-backed local preferences, MessagePack RPC calls, and a WebSocket terminal channel. This plan documents and validates the already-established product surfaces rather than introducing a replacement architecture.

## Technical Context

**Language/Version**: TypeScript 5.8; React 19; Node.js types 22

**Primary Dependencies**: React DOM, React Router, Vite, Express, `@msgpack/msgpack`, `ws`, `multer`, `cors`, `tsx`

**Storage**: Local JSON at `~/.msf-gui/settings.json`; live operational data remains in the connected Metasploit environment; no application database

**Testing**: TypeScript compilation and production builds via the existing root, client, and server npm scripts; no test runner is currently defined

**Target Platform**: Local Windows development/runtime with a browser, Node.js, and an authorized Metasploit RPC service

**Project Type**: Full-stack local web application

**Performance Goals**: Connection confirmation under 2 minutes for standard authorized use; live job/session changes visible within seconds; bounded request timeouts and assistant requests limited to the existing 180-second client timeout

**Constraints**: Bind the bridge to `127.0.0.1` by default; require a live RPC connection for protected operations; do not expose passwords or API keys in responses or source; preserve workspace path and file-type restrictions for assistant tools

**Scale/Scope**: Single local user; one active RPC connection; eleven primary UI areas; operational records, jobs, sessions, artifacts, and assistant activity are limited by the connected Metasploit environment and local workspace

## Constitution Check

*GATE: PASS*

- **Authorized-Use First**: The product assumes a user-controlled authorized Metasploit RPC service and keeps the bridge local by default.
- **User-Centered Operations**: The routed pages cover connection, discovery, execution, monitoring, records, artifacts, console, preferences, and guidance.
- **Single Source of Truth**: Status is read from the live RPC client; unavailable or disconnected states are surfaced rather than fabricated.
- **Secure by Default**: Passwords are used for connection only, API keys are masked in public settings, protected routes require connection, and assistant workspace paths are constrained.
- **Simple, Verifiable Delivery**: Existing scripts provide build validation, and each external surface is documented in contracts and quickstart scenarios.

No gate violations require complexity tracking.

## Project Structure

### Documentation (this feature)

```text
specs/001-metasploit-gui/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
└── contracts/
    ├── http-api.md
    └── terminal-websocket.md
```

### Source Code (repository root)

```text
client/
├── src/App.tsx
├── src/api/client.ts
├── src/components/
├── src/pages/
├── src/state/
└── src/lib/voiceInput.ts
server/
├── src/index.ts
├── src/middleware/requireAuth.ts
├── src/msf/rpcClient.ts
├── src/routes/
├── src/settings/store.ts
├── src/ai/
└── src/ws/terminalHub.ts
```

**Structure Decision**: Preserve the existing two-workspace application. The client owns routes, forms, tables, session/connection state, voice input, and rendering. The server owns the local HTTP bridge, authorization gate, RPC adapter, settings persistence, AI orchestration, workspace safety policy, and terminal WebSocket. No new top-level application or persistence layer is needed for this baseline.

## Design Phases

### Phase 0: Research

- Confirm current package scripts and dependency choices from the root, client, and server manifests.
- Trace the route registration, connection gate, settings masking, RPC token lifecycle, AI tool restrictions, and WebSocket terminal boundary.
- Record decisions and rejected alternatives in [research.md](research.md).

### Phase 1: Design

- Capture the entities and state transitions in [data-model.md](data-model.md).
- Capture browser/server contracts in [contracts/http-api.md](contracts/http-api.md) and [contracts/terminal-websocket.md](contracts/terminal-websocket.md).
- Provide build and authorized-environment validation scenarios in [quickstart.md](quickstart.md).

## Complexity Tracking

None. The existing client/server split and local JSON settings store satisfy the scope without additional services or abstractions.
