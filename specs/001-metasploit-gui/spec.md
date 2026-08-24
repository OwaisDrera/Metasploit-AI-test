# Feature Specification: Metasploit Web GUI

**Feature Branch**: `001-metasploit-gui`

**Created**: 2026-08-20

**Updated**: 2026-08-24

**Status**: Reverse-engineered implementation baseline

**Source of truth**: The current files under `client/src` and `server/src`. This document records existing behavior and implementation contracts; it does not propose a new product.

## Product Scope

The product is a single-user local browser application and HTTP bridge for an authorized Metasploit RPC service. Vite serves the client during development; Express serves the built client in production. The bridge listens on `127.0.0.1` and forwards live requests to one process-global authenticated RPC client.

The client exposes these routes:

| Browser path | Current behavior |
|---|---|
| `/` | Connect, disconnect, status, and cached `core.version` |
| `/assistant` | AI chat, tool traces, actions, file-change summaries, browser speech, and Whisper fallback |
| `/modules` | Search modules and open a selected module |
| `/modules/run?type=...&name=...` | Load module info/options/payloads; check, execute, and poll results |
| `/jobs` | List, inspect, refresh, and stop jobs |
| `/sessions` | List, inspect, read/write, run commands, and stop sessions |
| `/database` | Workspaces and hosts, services, vulnerabilities, credentials, and loot |
| `/payloads` | Generate and encode payloads |
| `/listeners` | Start `multi/handler` and inspect/set global listener values |
| `/plugins` | List, load, and unload loaded plugins |
| `/console` | Create and use an embedded console, with cleanup on page exit |
| `/settings` | Edit local Metasploit, listener, and AI defaults |

The UI remains navigable while disconnected. Operational pages show an unavailable/error state and protected API calls return HTTP 401 until a connection exists. AI chat requires an enabled assistant and API key. Workspace coding/planning tools can run without MSF; MSF-specific assistant tools require a connection.

## User Scenarios & Testing

### User Story 1 - Connect to Metasploit

A user enters host, port, SSL, username, and password on the Connect page. The server authenticates through `auth.login`, retrieves `core.version`, shows the connected endpoint and version, and makes protected workflows usable. Invalid credentials or missing username/password produce an error while remaining disconnected.

**Independent Test**: Submit invalid details, confirm an error, then connect to an authorized `msfrpcd` instance and confirm status/version.

### User Story 2 - Find and run modules

A connected user searches with a Metasploit query, opens a result, sees module information and options, chooses a compatible payload when supported, and invokes check or execute. A returned UUID can be polled for results.

**Independent Test**: Search, open, inspect, check or execute, and display the returned result or error.

### User Story 3 - Manage jobs, sessions, consoles, and artifacts

A connected user lists and stops jobs, lists and interacts with sessions, creates and uses a console, generates or encodes payloads, starts a handler, and loads or unloads plugins. Stale or ended resources show the returned error rather than fabricated state.

**Independent Test**: Exercise each live workflow against an authorized RPC service and verify result/error rendering.

### User Story 4 - Inspect database data and save defaults

A connected user lists, creates, selects, and deletes database workspaces and queries hosts, services, vulnerabilities, credentials, and loot. The user can save MSF connection defaults, listener defaults, and AI settings to the local settings file.

**Independent Test**: Save settings, reload them, and query each database area when permitted by MSF.

### User Story 5 - Use the assistant

A user with AI configured submits text or voice. The assistant can search modules, inspect module options, plan or generate payloads, read/list/edit/write/delete permitted workspace text files, and run bounded commands. The UI shows the response, suggested links, tool trace, and file-change summaries.

**Independent Test**: Verify configured, disabled, missing-key, provider-error, blocked-operation, and successful tool scenarios.

## Functional Requirements

- **FR-001**: The system MUST expose the browser routes listed in Product Scope and redirect unknown routes to `/`.
- **FR-002**: The system MUST bind the server to `127.0.0.1` on `PORT` or port `3001`, and the Vite development server to `127.0.0.1:5173`.
- **FR-003**: The system MUST provide health, status, connect, disconnect, version, settings, AI, module, job, session, database, payload, listener, plugin, and console HTTP routes described below.
- **FR-004**: The system MUST reject protected API routes with HTTP 401 while the global RPC client is disconnected.
- **FR-005**: The system MUST authenticate Metasploit using MessagePack RPC, retain the token in memory, cache `core.version`, reconnect once on an invalid-token error, and clear all connection state on disconnect.
- **FR-006**: The system MUST never return the RPC password and MUST expose a saved AI key only as `********` with an `apiKeySet` boolean.
- **FR-007**: The system MUST preserve live Metasploit data as the operational source of truth; it MUST NOT create an application database or operational cache.
- **FR-008**: The system MUST support module search, metadata, information, options, compatible payloads, check, execute, and result lookup.
- **FR-009**: The system MUST support job listing/info/stop and session listing/stop/read/write/run for shell, meterpreter, and interactive session types.
- **FR-010**: The system MUST support database workspace and record operations, payload generation/encoding, listener handler/global operations, plugin operations, and console lifecycle operations.
- **FR-011**: The system MUST support the assistant chat/transcription flows, tool activity reporting, action links, file-change reporting, and current workspace/shell safety policies.
- **FR-012**: The system MUST report RPC, provider, validation, timeout, stale-resource, unavailable-voice, blocked-path, blocked-command, and unsupported-file errors as visible error messages.

## Exact HTTP Contract

All paths are relative to `/api`. JSON is used except transcription multipart upload. `GET /health`, `GET /status`, `POST /connect`, `POST /disconnect`, `/settings`, and `/ai` are available while disconnected. Every other route is protected by the connection gate.

| Method | Path | Request and current behavior |
|---|---|---|
| GET | `/health` | Returns `{ status: "ok", service: "msf-gui-bridge" }`. |
| GET | `/status` | Returns `connected`, non-secret `connection`, and cached `version`. |
| POST | `/connect` | Body `host`, `port`, `ssl`, `username`, `password`, optional `uri`; defaults `127.0.0.1`, `55553`, `true`, `/api/`. Calls `auth.login`, then `core.version`. |
| POST | `/disconnect` | Clears token/config/version and returns `{ ok: true }`. |
| GET | `/version` | Calls `core.version` while connected. |
| GET/PUT | `/settings` | Reads or deep-merges local settings. A masked key is retained. |
| GET | `/ai/status` | Returns enabled/configured state, model, base URL, transcription model, and public AI settings. |
| POST | `/ai/chat` | Requires a non-empty `messages` array; returns message, actions, tool trace, file changes, and raw assistant data. |
| POST | `/ai/transcribe` | Multipart field `audio`, maximum 25 MiB; calls configured `/audio/transcriptions`. |
| GET | `/modules/search` | Query `q`; calls `module.search`. |
| GET | `/modules/info`, `/modules/options`, `/modules/payloads` | Query `type` and `name`; compatibility applies to exploit/evasion. |
| POST | `/modules/execute`, `/modules/check` | Body `type`, `name`, optional `options`. |
| GET | `/modules/results/:uuid` | Calls `module.results`. |
| GET | `/modules/meta/platforms`, `/architectures`, `/executable-formats`, `/encode-formats`, `/payload-list` | Calls module metadata; payload-list optionally accepts `arch`. |
| GET/DELETE | `/jobs`, `/jobs/:jid` | Calls `job.list`, `job.info`, and `job.stop`. |
| GET/DELETE/POST | `/sessions`, `/sessions/:sid`, `/sessions/:sid/read`, `/write`, `/run` | Dispatches to shell, meterpreter, or interactive RPC methods based on type. |
| GET/POST/DELETE | `/db/workspaces`, `/db/workspace`, `/db/workspace/set`, `/db/workspace/:name` | Lists, creates, selects, and deletes workspaces. |
| GET | `/db/hosts`, `/services`, `/vulns`, `/creds`, `/loots` | Optional `workspace` and numeric `limit`; returns live records. |
| POST | `/payloads/generate` | Requires `payload`; supports format/options/encoder/iterations/badchars/datastore. Binary output is base64 encoded. |
| POST | `/payloads/encode` | Requires `data` and `encoder`; accepts options. |
| POST | `/listeners/handler` | Requires `lhost`; defaults payload `windows/x64/meterpreter/reverse_tcp`, port `4444`, and `ExitOnSession: false`. |
| GET/POST | `/listeners/globals/:name`, `/listeners/globals` | Reads or sets global LHOST/LPORT values. |
| GET/POST | `/plugins`, `/plugins/load`, `/plugins/unload` | Lists loaded plugins and loads/unloads a named plugin. |
| GET/POST/DELETE | `/console`, `/console/:cid`, `/console/:cid/read`, `/console/:cid/write` | Creates, lists, reads, writes, and destroys consoles. |

The browser fetch wrapper has an 8-second default timeout, 3-second status/settings timeout, 5-second disconnect timeout, 25-second connect timeout, and 180-second chat timeout. RPC requests have a 20-second transport timeout. Errors use `{ error: message }` and status 400, 401, 502, 504, or the valid RPC HTTP status where applicable.

## Exact Terminal Contract

The server exposes `/ws/terminal`. It sends `{ type: "ready", message: "Send attach message to begin." }` on connection. The client sends `{ type: "attach", kind: "session" | "console", id, sessionType? }`, `{ type: "write", data }`, and `{ type: "detach" }`. The server sends `attached`, `data`, `error`, and `detached` messages. It polls reads every 400 ms. Console attachments use `console.read/write`; session attachments use the selected shell, meterpreter, or interactive read/write methods.

## Settings Data

The file is `~/.msf-gui/settings.json` and is created on demand. Defaults are:

```json
{
  "msf": { "host": "127.0.0.1", "port": 55553, "ssl": true, "username": "msf", "uri": "/api/" },
  "defaults": { "lhost": "127.0.0.1", "lport": 4444 },
  "ai": { "enabled": true, "baseUrl": "https://api.openai.com/v1", "apiKey": "", "model": "gpt-4o-mini", "transcriptionModel": "whisper-1", "systemExtra": "" }
}
```

Updates deep-merge into these defaults. The UI edits all fields except the stored RPC URI; it submits `********` when retaining an existing key.

## Assistant and Workspace Policy

The assistant uses an OpenAI-compatible `/chat/completions` endpoint with temperature `0.2`, automatic tool selection, and at most 12 tool rounds. Its tools include module search/info/options/payload compatibility, payload planning/generation, defaults, directory listing, text file read/write/edit/delete, and bounded shell commands. MSF tools require a connection; workspace tools do not.

Workspace paths must remain under the resolved workspace root and cannot escape through `..` or symlinks. `node_modules`, `.git`, `dist`, `.cursor`, `__pycache__`, `.venv`, and `venv` are denied. Binary extensions and NUL-containing files are rejected. Reads are limited to 200 KiB; writes to 500 KiB. Shell commands use the workspace as the working directory, default to 30 seconds, cap at 120 seconds, truncate combined output to 32 KiB, and reject the existing destructive/download-to-shell deny patterns.

## Current Boundaries and Non-Goals

- There is no server-side user identity, multi-user tenancy, remote deployment model, application database, background job store, or independent browser connection state.
- CORS currently uses `origin: true` despite local binding.
- HTTPS RPC requests currently set `rejectUnauthorized: false`; certificate verification is not part of the current behavior.
- No automated test runner exists. Verification is TypeScript compilation, Vite bundling, and manual authorized-environment validation.

## Assumptions

- Users operate only against environments they are authorized to access.
- Metasploit permissions determine which records, modules, plugins, sessions, and operations are available.
- This document describes the current implementation, including its security-sensitive compatibility behaviors, rather than silently correcting them.
