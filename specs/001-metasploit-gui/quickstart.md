# Quickstart Validation: Metasploit Web GUI

## Prerequisites

- Node.js and npm installed.
- Repository dependencies installed with `npm install`.
- An authorized Metasploit RPC service available when validating live workflows.
- An AI-compatible API key only for assistant and voice transcription scenarios.

## Build Validation

From the repository root:

```powershell
npm install
npm run build
```

Expected result: the client TypeScript/Vite build and server TypeScript build complete without errors.

## Local UI Validation

Start the application:

```powershell
npm run dev
```

Open the client URL printed by Vite. Confirm the navigation exposes Assistant, Modules, Jobs, Sessions, Database, Payloads, Listeners, Plugins, Console, and Settings, and that the connection status is visible in the layout.

## Connection and Protection Scenarios

1. Open the connection page and submit incomplete credentials. Confirm a clear validation/error message.
2. Submit incorrect authorized-environment credentials. Confirm the failure is shown and the UI remains disconnected.
3. Connect to the authorized RPC service. Confirm connected status and the reported Metasploit version.
4. Before connecting, request a protected operational view or action. Confirm the app reports that a live connection is required.
5. Disconnect and confirm the status clears and protected operations are unavailable again.

## Operational Scenarios

After connecting:

1. Search modules, open a module, inspect options, and execute or check it. Confirm the result or job is visible.
2. Open Jobs, refresh status, and stop a job where supported. Confirm state changes are reflected.
3. Open Sessions, read/write an active session, then handle an ended session with a visible error.
4. Open Database, inspect workspaces and records such as hosts/services/vulnerabilities/credentials/loot.
5. Generate or encode a payload and review the returned metadata; verify failures are displayed without presenting unavailable binary output as complete.
6. List plugins and explicitly load/unload one in the authorized environment.
7. Create a console, read output, write a command, and close the console.

## Settings and Assistant Scenarios

1. Open Settings, change listener or connection defaults, save, reload, and confirm values persist.
2. Set or update the AI provider key and confirm the UI shows only saved/missing state, never the secret.
3. With AI configured, send an assistant request. Confirm the response, suggested actions, tool trace, and any file-change summary are visible.
4. Try assistant workspace access outside the permitted workspace or against a binary file. Confirm the action is rejected and reported.
5. Exercise browser speech input or recording/transcription where supported, and confirm unsupported-browser errors are understandable.

## Contract References

- HTTP routes and protection rules: [contracts/http-api.md](contracts/http-api.md)
- Terminal WebSocket lifecycle: [contracts/terminal-websocket.md](contracts/terminal-websocket.md)
- Entity fields and states: [data-model.md](data-model.md)
