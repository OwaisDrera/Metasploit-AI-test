# Terminal WebSocket Contract

Endpoint: `/ws/terminal`

The terminal channel is attached to the same local HTTP server and is used for interactive terminal/session behavior. The connection must not be interpreted as a bypass around the HTTP connection gate or workspace safety rules.

## Lifecycle

1. Client opens a WebSocket connection to `/ws/terminal`.
2. Client sends the terminal/session action expected by `server/src/ws/terminalHub.ts`.
3. Server emits output and status messages as the underlying operation progresses.
4. Client renders output and connection/error state.
5. Client closes the socket when the terminal/session is closed or the page is left.

The client must tolerate disconnects, ended sessions, malformed/unavailable output, and server-side errors. Sensitive command output remains visible only to the authorized local user and must not be copied into settings or source artifacts.
