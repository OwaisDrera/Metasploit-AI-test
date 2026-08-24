# Research: Metasploit Web GUI

## Decision: Preserve the existing React/Vite client and Express/TypeScript server

**Rationale**: The repository already has a working route tree, shared API client, page components, server routers, and matching package scripts. Replacing the framework would add risk without improving the current user workflows.

**Alternatives considered**: A single server-rendered application or a new frontend framework. Both would duplicate the existing UI and bridge behavior.

## Decision: Keep Metasploit RPC as the operational source of truth

**Rationale**: `server/src/msf/rpcClient.ts` owns the authenticated token, connection information, version cache, reconnect-on-invalid-token behavior, and RPC calls. Route handlers already delegate live operations to it.

**Alternatives considered**: Mirroring operational data into an application database. That would create stale state and conflict with the constitution's single-source-of-truth principle.

## Decision: Keep settings in the existing per-user local JSON file

**Rationale**: `server/src/settings/store.ts` already merges defaults, persists connection/listener/AI preferences under `~/.msf-gui/settings.json`, and masks API keys in public responses.

**Alternatives considered**: Repository configuration, browser-only storage, or a database. Repository storage risks secrets; browser-only storage cannot serve the bridge; a database is unnecessary for the single-user local scope.

## Decision: Retain the current connection gate and local binding

**Rationale**: `server/src/index.ts` binds to `127.0.0.1`, leaves only health/status/connect/disconnect/settings/AI entry points outside the live RPC gate, and protects operational routers through `requireAuth`.

**Alternatives considered**: Public network binding or independent route credentials. Those would enlarge exposure and are outside the authorized local-use scope.

## Decision: Treat assistant workspace operations as bounded, reviewable actions

**Rationale**: The existing workspace service resolves paths under the workspace root, blocks denied segments and binary files, prevents settings-secret writes, and returns file-change summaries. The assistant UI displays tool traces and file changes.

**Alternatives considered**: Unrestricted shell and filesystem access. That would violate least exposure and make assistant changes difficult to review.

## Decision: Use build validation as the current automated check

**Rationale**: The package manifests define client and server TypeScript/build commands but no test runner. The quickstart therefore validates compilation, production bundling, local binding, connection/error states, and representative workflows using the running app.

**Alternatives considered**: Adding a test framework during planning. That expands this reverse-engineering task beyond the current codebase and should be a separately scoped improvement.
