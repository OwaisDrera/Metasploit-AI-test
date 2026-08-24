# Data Model: Metasploit Web GUI

The GUI is a view and control surface over live RPC state plus a small local settings document. It does not own a second operational database.

## Environment Connection

- **Fields**: host, port, SSL enabled, username, RPC URI, connected status, cached version.
- **Relationships**: owns the authenticated context for jobs, sessions, modules, database records, payloads, listeners, plugins, and console operations.
- **States**: disconnected -> connecting -> connected; connection failure returns to disconnected; explicit disconnect clears token, config, and cached version.
- **Validation**: username and password are required to connect; password is never returned as connection information.

## Module and Module Task

- **Fields**: type, name/full name, rank/disclosure metadata, detailed information, options, compatible payloads, selected execution options.
- **Relationships**: a selected module can produce a job/result and may be associated with compatible payloads.
- **States**: discoverable -> selected -> checked or executable -> running/completed/failed.
- **Validation**: module type/name and required execution values are supplied before live RPC calls.

## Job

- **Fields**: job identifier, state, description/module context, result/output, completion or failure information.
- **States**: running -> completed, failed, or stopped.
- **Relationships**: created by module execution; visible independently in the jobs area.

## Session

- **Fields**: session identifier, type, name, status, host/context, readable output.
- **States**: active -> closed/ended; reads and writes can fail if the session changes state.
- **Relationships**: created by Metasploit operations and interacted with through the sessions area or terminal workflows.

## Payload and Listener

- **Payload fields**: payload name, format, LHOST/LPORT, encoder, iterations, extra options, generation metadata and output availability.
- **Listener fields**: handler configuration, global listener values, name/value inspection.
- **States**: configured -> generated/started -> available or failed; listener values can be created or inspected.
- **Validation**: defaults come from local settings, while high-impact actions require explicit submission.

## Environment Record and Workspace

- **Workspace fields**: name, current/selected status.
- **Record fields**: hosts, services, vulnerabilities, credentials, loot, and the fields returned by Metasploit.
- **Relationships**: records belong to the selected live Metasploit database workspace.
- **States**: available -> selected/queried; unavailable or permission-limited states are shown as errors or empty results.

## Plugin

- **Fields**: plugin name and load status.
- **States**: available -> loaded -> unloaded.
- **Validation**: load/unload actions require explicit user submission and a connected RPC client.

## Console

- **Fields**: console identifier, prompt, buffered output, busy/status state.
- **States**: created -> readable/writable -> closed.
- **Relationships**: belongs to the active RPC connection and can be refreshed or closed by the user.

## User Preference

- **Fields**: Metasploit host/port/SSL/username/URI, default LHOST/LPORT, AI enabled, provider base URL, model, transcription model, extra instructions, masked API-key presence.
- **Storage**: local `~/.msf-gui/settings.json`.
- **Validation**: partial updates merge with defaults; an existing API key can be retained without resubmitting its value; public responses expose only whether a key is set.

## Assistant Request and Recommendation

- **Fields**: conversation turns, assistant response, suggested actions, tool trace, file-change summaries, voice mode/error state.
- **Relationships**: may read current settings, query live Metasploit modules, generate payload plans, and perform permitted workspace operations.
- **States**: idle -> processing/listening/recording/transcribing -> completed or failed.
- **Validation**: AI configuration is required for chat; live Metasploit tools require connection; workspace paths and file types are policy checked.
