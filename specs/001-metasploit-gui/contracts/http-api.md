# HTTP API Contract

Base URL: `/api`. JSON is used for request and response bodies unless noted. Operational routes require an active Metasploit RPC connection and return an error when disconnected. Health, status, connect, disconnect, settings, and AI routes are available without that operational connection gate.

## Connection

- `GET /health` -> bridge health status.
- `GET /status` -> connected flag, non-secret connection info, cached Metasploit version.
- `POST /connect` -> accepts host, port, SSL, username, password, and optional URI; returns connection/version information or an actionable error. Password is never returned.
- `POST /disconnect` -> clears the active connection.
- `GET /version` -> retrieves the connected Metasploit version.

## Settings and AI

- `GET /settings` -> local preferences with API key masked and `apiKeySet` status.
- `PUT /settings` -> partial preference update; preserving a saved key is supported without resubmitting the secret.
- `GET /ai/status` -> assistant readiness.
- `POST /ai/chat` -> conversation turns; returns message, optional actions, tool trace, and file changes.
- `POST /ai/transcribe` -> multipart audio upload; returns transcription or an error.

## Metasploit Workflows

- `/modules`: search, module info/options, compatible payloads, execute, check, result lookup, and metadata lists.
- `/jobs`: list, inspect, and stop jobs.
- `/sessions`: list, close, read, write, and run session commands.
- `/db`: list/create/select/delete workspaces and query hosts, services, vulnerabilities, credentials, and loot.
- `/payloads`: generate and encode payloads.
- `/listeners`: create handlers and get/set global listener values.
- `/plugins`: list, load, and unload plugins.
- `/console`: create, list/read, write, and close console instances.

Route-specific request fields and response shapes are defined by the corresponding server router and the shared client types. Errors use an `error` message and an appropriate HTTP status where available. Clients must treat records as live state and handle stale/ended resources.

## Security Contract

- The server binds to `127.0.0.1` by default.
- Connection credentials and API keys are never displayed in public status/settings data.
- Protected routes must not be treated as usable merely because the page is reachable; the live connection gate is authoritative.
- Client and assistant errors must be shown without logging or echoing secrets.
