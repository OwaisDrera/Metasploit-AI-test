# Reverse-Engineering Plan: Metasploit Web GUI

**Branch**: `001-metasploit-gui` | **Date**: 2026-08-24 | **Spec**: [spec.md](spec.md)

## Purpose

This plan reconstructs the existing repository. It is not a proposed redesign. A conforming rebuild must preserve the routes, API and WebSocket contracts, defaults, limits, state boundaries, and current compatibility behaviors documented in `spec.md`. It can use different source text, but it must be behaviorally equivalent.

## Technical Context

**Languages and runtime**: TypeScript 5.8, React 19, Node.js runtime with Node 22 type definitions, ECMAScript 2022 target.

**Client**: React DOM, React Router 7, Vite 6, `@vitejs/plugin-react`, strict TypeScript, JSX automatic runtime.

**Server**: Express 4, `@msgpack/msgpack`, `ws`, `multer`, `cors`, `uuid`, `tsx`, strict NodeNext TypeScript.

**Storage**: `~/.msf-gui/settings.json`, created on demand. Operational data stays in Metasploit RPC.

**Validation**: Root `npm run build` runs client `tsc -b` and Vite production build, then server `tsc -p tsconfig.json`. No test framework is defined.

**Development runtime**: Root `npm run dev` runs server watch mode and Vite concurrently. Vite binds `127.0.0.1:5173`, proxies `/api` to `http://127.0.0.1:3001`, proxies `/ws` to `ws://127.0.0.1:3001`, and emits `client/dist`. The server uses `PORT || 3001`, binds `127.0.0.1`, and serves `client/dist` in production.

**Limits**: RPC 20 seconds; browser default 8 seconds; status/settings 3 seconds; connect 25 seconds; disconnect 5 seconds; assistant chat 180 seconds; shell default 30 seconds and hard cap 120 seconds; terminal polling 400 ms; transcription 25 MiB; workspace read/write 200/500 KiB; shell output 32 KiB.

## Architecture Mapping

1. `client/src/main.tsx` mounts `ConnectionProvider`, `SettingsProvider`, and the router.
2. `client/src/App.tsx` maps `/`, `/assistant`, `/modules`, `/modules/run`, `/jobs`, `/sessions`, `/database`, `/payloads`, `/listeners`, `/plugins`, `/console`, and `/settings`.
3. `client/src/components/Layout.tsx` renders navigation and connection/version status.
4. `client/src/api/client.ts` provides JSON fetch, timeout, and `ApiError` handling.
5. `client/src/state` owns connection polling/state and settings load/save state.
6. `client/src/pages` owns each workflow; shared forms, tables, output, terminal, and error boundary live under `client/src/components`.
7. `client/src/lib/voiceInput.ts` uses browser speech recognition when available and MediaRecorder plus server transcription otherwise.
8. `server/src/index.ts` creates Express, 10 MiB JSON parsing, CORS, public routes, the connection gate, static serving, and WebSocket hosting.
9. `server/src/msf/rpcClient.ts` owns one in-memory MSF config/token/version and MessagePack HTTP(S) calls.
10. `server/src/routes` owns all HTTP-to-RPC mappings in `spec.md`.
11. `server/src/settings/store.ts` owns defaults, deep merge, persistence, and API-key masking.
12. `server/src/ai` owns provider calls, tool definitions/execution, workspace policy, shell policy, traces, actions, and file changes.
13. `server/src/ws/terminalHub.ts` owns console/session attachment and polling.

## Reconstruction Phases

### Phase 0: Workspace setup

- Recreate the root package with `server` and `client` npm workspaces and the existing `dev`, `build`, `start`, and `install:all` scripts.
- Recreate the client and server manifests, TypeScript options, Vite config, and output paths from the Technical Context.

### Phase 1: RPC and server foundation

- Implement MessagePack encoding and decoding with Ruby binary map-key/scalar normalization.
- Implement MSF `auth.login`, token storage, `core.version` caching, invalid-token reconnect, 20-second transport timeout, and current error/status handling.
- Implement local settings defaults, on-demand directory/file creation, deep merge, and public API-key masking.
- Implement Express middleware, route registration, local binding, JSON/CORS/static behavior, and the exact connected/disconnected gate.
- Implement every route-to-RPC mapping and request validation in the exact HTTP table from `spec.md`.

### Phase 2: Assistant and terminal

- Implement the OpenAI-compatible chat request, tool loop, temperature, automatic tool selection, 12-round limit, action collection, tool summaries, and file-change results.
- Implement the MSF assistant tools and enforce the connection check for them.
- Implement workspace root discovery, path and symlink containment, denied segments, binary extension/NUL checks, file size caps, and file operations.
- Implement Windows/POSIX shell selection, deny patterns, workspace cwd, timeout caps, process termination, and output truncation.
- Implement multipart transcription and the browser voice recognition/MediaRecorder fallback.
- Implement `/ws/terminal`, including `ready`, attach/write/detach input, attached/data/error/detached output, console/session dispatch, and 400 ms polling.

### Phase 3: Client workflows

- Implement providers, route tree, layout navigation, 30-second connection status refresh, and centralized API timeout/error behavior.
- Implement connection form defaults and status/version output.
- Implement modules search, module runner query parameters, option defaults, compatible payload selection, check/execute actions, and result polling.
- Implement jobs, sessions, database, payloads, listeners, plugins, console, and settings pages against the exact API contract.
- Implement console creation/cleanup, session/console terminal attachment, loading/error states, and disconnected-state presentation.
- Implement assistant suggestions, action links, trace/file-change panels, AI readiness checks, and voice UI states.

### Phase 4: Verification

- Run `npm install` and `npm run build` from the root.
- Start `npm run dev`; verify both local URLs and the Vite API/WebSocket proxies.
- Verify public health/status/settings/AI behavior while disconnected and HTTP 401 for protected routes.
- Verify connect, version, reconnect-on-invalid-token, disconnect, and representative live workflows against an authorized `msfrpcd` service.
- Verify AI missing-key/disabled/provider-error/tool-limit states and blocked workspace/file/shell/timeout/voice cases.

## Compatibility Constraints

- Preserve the single process-global RPC connection and in-memory token; do not add a database or multi-user identity layer.
- Preserve local binding, permissive `origin: true` CORS, and `rejectUnauthorized: false` for exact compatibility, while documenting these as current security behavior.
- Preserve settings field defaults and the masked-key placeholder behavior.
- Preserve the current UI route names, query-string conventions, route-to-RPC method names, response normalization, timeout values, polling interval, and error messages where documented.
- The repository currently has no `tasks.md`; this plan is phase-ordered rather than task-ID-ordered.
