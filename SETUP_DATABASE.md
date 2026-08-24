# Set Up the Metasploit Database

This project does not connect directly to PostgreSQL. The GUI connects to `msfrpcd`, and Metasploit uses its configured database behind the RPC service. Set up and verify the Metasploit database first, then connect the GUI to the RPC daemon.

## Prerequisites

- Metasploit Framework installed and available as `msfconsole` and `msfdb`.
- Node.js and npm installed for the GUI.
- Permission to run the local Metasploit database service.
- An authorized lab or test environment.

## Initialize the Database

Run these commands from a Metasploit Framework terminal.

### Linux

```bash
sudo msfdb init
msfconsole
```

### macOS

```bash
msfdb init
msfconsole
```

### Windows or WSL

Use the Metasploit or WSL terminal that provides `msfconsole` and `msfdb`:

```bash
msfdb init
msfconsole
```

If `msfdb init` reports that the database is already initialized, continue with the verification steps. Do not recreate the database unless you intend to remove the existing Metasploit data.

## Verify Database Connectivity

Inside `msfconsole`, run:

```text
db_status
```

The result should report an active PostgreSQL connection. Then inspect the available workspaces:

```text
workspace
```

Create a dedicated workspace for this GUI session if needed:

```text
workspace -a msf-gui
workspace msf-gui
```

The GUI Database page uses the same Metasploit workspaces. It can also list, create, select, and delete them through the RPC connection.

Optional verification commands:

```text
hosts
services
vulns
creds
loot
```

These commands may return empty results on a new database. An empty result is different from a database connection failure.

## Start the Metasploit RPC Daemon

Keep the database service available, then start `msfrpcd` in a separate terminal. The GUI defaults match the following local RPC configuration:

### Windows

```powershell
C:\metasploit-framework\bin\msfrpcd.bat -U msf -P yourpassword -a 127.0.0.1 -p 55553
```

Adjust the executable path to match the installation. If your installation uses a different RPC username or password, use those values in both the daemon command and the GUI.

### Linux, macOS, or WSL

```bash
msfrpcd -U msf -P yourpassword -a 127.0.0.1 -p 55553
```

The project defaults to SSL enabled. If you start the daemon without SSL, disable **Use SSL** on the GUI Connect page or set the corresponding setting before connecting.

If you use the RPC plugin from inside `msfconsole` instead of `msfrpcd`, the plugin name is `msgrpc`:

```text
load msgrpc ServerHost=127.0.0.1 ServerPort=55553 User=msf Pass=yourpassword
```

Verify that the RPC port is listening:

```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 55553
```

On Linux, macOS, or WSL:

```bash
ss -tuln | grep 55553
```

## Connect the Project

From the project root:

```powershell
npm install
npm run dev
```

Open `http://127.0.0.1:5173`, then open **Connect** and enter:

| Field | Value |
|---|---|
| Host | `127.0.0.1` |
| Port | `55553` |
| Use SSL | Match the `msfrpcd` configuration |
| Username | The value passed to `msfrpcd -U` |
| Password | The value passed to `msfrpcd -P` |

A successful connection displays the Metasploit version. Open **Database** and select the workspace to inspect hosts, services, vulnerabilities, credentials, or loot.

## Troubleshooting

### The GUI says it cannot connect

1. Confirm the RPC daemon is running, not the `msfrpc` client.
2. Confirm port `55553` is listening.
3. Confirm the GUI host, port, username, and password match `msfrpcd`.
4. Toggle **Use SSL** to match the daemon.
5. Check that the daemon is bound to `127.0.0.1` and that local firewall rules allow the port.

### The GUI connects but Database is unavailable

Open `msfconsole` and run:

```text
db_status
```

If PostgreSQL is not connected, start or repair the Metasploit database with `msfdb` and restart the RPC daemon. The GUI can authenticate to RPC while Metasploit's database remains unavailable.

### The Database page is empty

A newly initialized database has no imported records. Run authorized discovery/import workflows or use Metasploit commands such as `hosts` and `services` to confirm what data exists in the selected workspace.

### The workspace is missing

Create it from `msfconsole` with:

```text
workspace -a msf-gui
workspace msf-gui
```

Then refresh the Database page in the GUI.

## Security Notes

- Use this project only with Metasploit environments you are authorized to operate.
- Keep `msfrpcd` bound to `127.0.0.1` for local use.
- Do not commit RPC passwords, database credentials, or `~/.msf-gui/settings.json`.
- The GUI stores connection defaults locally, but the RPC password is entered for connection and is not returned by the API.
