# Native host setup: `host-wrapper` and the native host manifest

If the connector works on one computer but not on another, the cause is
almost always one of the two **per-machine files** described here. They are
not in this repository on purpose: each one contains absolute paths that are
different on every computer, so every computer has to generate its own.

| File | What it is | Who creates it |
|---|---|---|
| `host/host-wrapper.cmd` (Windows) or `host/host-wrapper.sh` (macOS/Linux) | A tiny launcher that starts `host/native-host.js` with Node | `install.ps1` / `install.sh` |
| `com.anthropic.claude_in_firefox.json` | The **native messaging host manifest**: it tells Firefox which program to launch when the extension asks for `com.anthropic.claude_in_firefox` | `install.ps1` / `install.sh` |

The quickest fix is to run the installer **on that computer**, from the
folder where you cloned this repository (see [Quick path](#quick-path)). The
rest of this guide explains what the installer does, so you can build or
repair the files by hand when it doesn't work.

In all examples below, replace `<REPO>` with the full path to *your* clone of
this repository, for example `C:\Tools\Claude-in-Firefox` or
`/home/you/Claude-in-Firefox`.

---

## How the pieces connect

```
Firefox extension (background.js)
   | browser.runtime.connectNative("com.anthropic.claude_in_firefox")
   v
Firefox looks up the manifest for that name        <-- Windows: registry key
   |                                                    macOS/Linux: fixed folder
   v
Manifest "path" --> host-wrapper.cmd / .sh          <-- launcher
   |
   v
node <REPO>/host/native-host.js                     <-- talks to Firefox over stdin/stdout
   |                                                    and listens on 127.0.0.1:8765
   v
mcp-server.js (started by Claude) calls http://127.0.0.1:8765/call
```

Each arrow is a place where a wrong name or path breaks the chain. Three
values must match **exactly**, everywhere:

| Value | Where it must appear |
|---|---|
| `com.anthropic.claude_in_firefox` | `NATIVE_HOST_ID` in `extension/background.js`, `"name"` in the manifest, the manifest's file name, and (Windows) the registry key name |
| `claude-in-firefox@local.connector` | `gecko.id` in `extension/manifest.json` and `"allowed_extensions"` in the native host manifest |
| `8765` | The bridge port used by both `native-host.js` and `mcp-server.js` (override with `CLAUDE_FIREFOX_BRIDGE_PORT`, see [Changing the port](#changing-the-port)) |

---

## Quick path

1. Install [Node.js](https://nodejs.org/) 18 or newer, and check it from a
   **new** terminal: `node --version`.
2. Clone this repository and install the host's dependencies:
   ```
   cd <REPO>/host
   npm install
   ```
   Without this step `native-host.js` still starts, but `mcp-server.js`
   fails with `Cannot find package '@modelcontextprotocol/sdk'`.
3. Run the installer from `<REPO>`:
   - Windows (PowerShell): `powershell -ExecutionPolicy Bypass -File .\install.ps1`
   - macOS/Linux: `./install.sh`
4. **Fully quit and restart Firefox** (Firefox reads native host
   registrations at startup), then load the extension.
5. Check the toolbar badge (see [Checking that it works](#checking-that-it-works)).

If you move or rename the repository folder, run the installer again: both
files contain the old path.

---

## Windows

### 1. `host\host-wrapper.cmd`

Firefox on Windows cannot launch a `.js` file directly, so the manifest
points at a batch file that does it:

```bat
@echo off
node "<REPO>\host\native-host.js"
```

Rules for this file:

- **`@echo off` must be the first line.** Standard output is the data
  channel between the host and Firefox. Anything else printed there (an
  echoed command, `pause`, a banner) corrupts the protocol and Firefox
  disconnects immediately.
- **Use the full absolute path** to `native-host.js`, in double quotes
  (paths with spaces break otherwise). Firefox starts the wrapper from its
  own working directory, so relative paths do not work.
- **`node` must be findable by Firefox.** Firefox inherits the `PATH` it had
  when it was started. If Node was installed after Firefox was opened,
  restart Firefox. If it still can't be found (common with nvm-windows,
  Volta or a portable Node), replace `node` with the full path to
  `node.exe`, which you can find with `where.exe node`:
  ```bat
  @echo off
  "C:\Program Files\nodejs\node.exe" "<REPO>\host\native-host.js"
  ```
- Save it as plain ASCII/UTF-8 text with a `.cmd` extension (not
  `.cmd.txt`; turn on "File name extensions" in Explorer to check).

### 2. The manifest: `host\com.anthropic.claude_in_firefox.json`

```json
{
  "name": "com.anthropic.claude_in_firefox",
  "description": "Claude in Firefox native messaging host",
  "path": "<REPO>\\host\\host-wrapper.cmd",
  "type": "stdio",
  "allowed_extensions": [
    "claude-in-firefox@local.connector"
  ]
}
```

Rules for this file:

- **`"path"` is the absolute path to `host-wrapper.cmd`**, not to
  `native-host.js` and not to `node.exe`.
- **Backslashes must be doubled** inside JSON strings (`C:\\Tools\\...`).
  A single backslash makes the JSON invalid and Firefox silently ignores
  the file. Forward slashes (`C:/Tools/...`) also work.
- **Save it as UTF-8 *without* a BOM.** Firefox rejects a manifest that
  starts with a byte-order mark, and the only symptom is that the connection
  fails. Windows PowerShell 5.1's `Set-Content -Encoding UTF8` and older
  Notepad "UTF-8" both add a BOM. `install.ps1` writes the bytes without
  one; if you edit by hand, use VS Code and pick "UTF-8" (not "UTF-8 with
  BOM") in the status bar.
- `"name"` and `"allowed_extensions"` must match the table in
  [How the pieces connect](#how-the-pieces-connect) exactly.

### 3. The registry key

On Windows, Firefox finds the manifest through the registry, not a folder.
Create this key, and set its **(Default)** value to the full path of the
manifest file:

```
HKEY_CURRENT_USER\Software\Mozilla\NativeMessagingHosts\com.anthropic.claude_in_firefox
    (Default) = <REPO>\host\com.anthropic.claude_in_firefox.json
```

PowerShell equivalent (this is what `install.ps1` does):

```powershell
$Manifest = "<REPO>\host\com.anthropic.claude_in_firefox.json"
New-Item -Path "HKCU:\Software\Mozilla\NativeMessagingHosts\com.anthropic.claude_in_firefox" -Force | Out-Null
Set-ItemProperty -Path "HKCU:\Software\Mozilla\NativeMessagingHosts\com.anthropic.claude_in_firefox" -Name "(Default)" -Value $Manifest
```

Check it:

```powershell
Get-ItemProperty "HKCU:\Software\Mozilla\NativeMessagingHosts\com.anthropic.claude_in_firefox"
```

The key is per Windows user. If a different Windows account runs Firefox,
run the installer while signed in as that account.

---

## macOS and Linux

### 1. `host/host-wrapper.sh`

```bash
#!/usr/bin/env bash
exec node "<REPO>/host/native-host.js"
```

- Make it executable: `chmod +x <REPO>/host/host-wrapper.sh`.
- It must print nothing else to standard output (same reason as on Windows).
- **Firefox started from the Dock, Finder or an app launcher does not get
  your shell's `PATH`**, so a Node installed with nvm, Homebrew, Volta or
  asdf is often not found. If the connection fails, use the full path from
  `which node`:
  ```bash
  #!/usr/bin/env bash
  exec /opt/homebrew/bin/node "<REPO>/host/native-host.js"
  ```
  (With nvm the path includes a version number, so rerun this step after
  switching Node versions.)

### 2. The manifest

Same content as on Windows, with forward slashes and pointing at the `.sh`
wrapper:

```json
{
  "name": "com.anthropic.claude_in_firefox",
  "description": "Claude in Firefox native messaging host",
  "path": "<REPO>/host/host-wrapper.sh",
  "type": "stdio",
  "allowed_extensions": ["claude-in-firefox@local.connector"]
}
```

There is no registry: Firefox looks for the file by name in a fixed folder.
The file **must** be named `com.anthropic.claude_in_firefox.json` and saved
in:

| OS | Folder |
|---|---|
| macOS | `~/Library/Application Support/Mozilla/NativeMessagingHosts/` |
| Linux | `~/.mozilla/native-messaging-hosts/` |

**Linux Snap or Flatpak Firefox** (the default on recent Ubuntu) is
sandboxed and often cannot launch native hosts from your home folder. If
everything above checks out and it still fails, install Firefox from
Mozilla's `.deb`/tarball instead of the Snap/Flatpak.

---

## Checking that it works

1. **Test the wrapper by itself.** Run it from a terminal:
   - Windows: `<REPO>\host\host-wrapper.cmd`
   - macOS/Linux: `<REPO>/host/host-wrapper.sh`

   It should sit silently waiting for input (press Ctrl+C to stop it). An
   error such as `'node' is not recognized`, `command not found` or
   `Cannot find module` means the wrapper itself is wrong; fix that first.
   While it is running, Firefox's copy cannot use port 8765, so stop it
   before testing in Firefox.
2. **Restart Firefox completely**, then load the extension
   (`about:debugging#/runtime/this-firefox` → **Load Temporary Add-on** →
   `extension/manifest.json`, or install the signed `.xpi`).
3. **Read the toolbar badge:**
   - **ON** (green) and stays ON: Firefox launched the host. Continue to
     step 4.
   - **OFF** (grey), possibly right after a brief ON: Firefox found
     something but the host exited. The extension retries every few
     seconds.
   - **ERR** (red): Firefox could not start the connection at all.
4. **Ask Claude to use a browser tool** (for example `firefox_tab_info`). If
   Claude reports *"Could not reach the Firefox native host bridge"*, the
   host is not running or is not listening on the port `mcp-server.js` is
   using.

For details on any failure, open the extension's console:
`about:debugging#/runtime/this-firefox` → the connector → **Inspect** →
**Console**. Firefox also logs native messaging errors in the Browser
Console (Ctrl+Shift+J, or Cmd+Shift+J on macOS).

---

## Troubleshooting by error message

| Message or symptom | Cause | Fix |
|---|---|---|
| `No such native application com.anthropic.claude_in_firefox` | Firefox cannot find the manifest | Windows: check the registry key exists and its (Default) value is the exact manifest path. macOS/Linux: check the file name and folder. Then restart Firefox |
| `Error reading native manifest file` or the manifest is ignored | Invalid JSON, single backslashes, or a BOM | Validate the JSON, double the backslashes, re-save as UTF-8 without BOM (or re-run the installer) |
| `This extension does not have permission to use native application ...` | `allowed_extensions` does not match the extension's id | Set it to `claude-in-firefox@local.connector`, exactly as in `extension/manifest.json` |
| `File at path ... does not exist, or is not executable` | `"path"` in the manifest is wrong, or the `.sh` is not executable | Point `"path"` at the wrapper's real absolute location; `chmod +x` on macOS/Linux |
| Badge flips ON then OFF repeatedly | The wrapper started but `node` or `native-host.js` failed | Run the wrapper by hand (Checking step 1); use the full path to Node; check the path to `native-host.js` |
| `Could not reach the Firefox native host bridge on http://127.0.0.1:8765/call` | Firefox is closed, the extension is not loaded, the host crashed, or the ports differ | Open Firefox with the extension loaded and the badge ON; make sure nothing else uses port 8765 |
| `Timed out waiting for the Firefox extension` | The host is running but the extension is not answering | Reload the extension in `about:debugging`, or restart Firefox |
| `Cannot find package '@modelcontextprotocol/sdk'` when Claude starts the MCP server | Host dependencies not installed on this computer | `cd <REPO>/host` then `npm install` |
| It worked, then stopped after moving the folder | Both generated files still point at the old location | Run the installer again and restart Firefox |

To see whether something else is using port 8765:

- Windows: `netstat -ano | findstr :8765`
- macOS/Linux: `lsof -i :8765`

---

## Changing the port

Both processes read `CLAUDE_FIREFOX_BRIDGE_PORT` and default to `8765`. If
you change it, **set the same value in both places**:

- **Native host:** set it in the wrapper, because Firefox does not pass your
  terminal's environment variables:
  - Windows `host-wrapper.cmd`: add `set CLAUDE_FIREFOX_BRIDGE_PORT=8799`
    on the line after `@echo off`.
  - macOS/Linux `host-wrapper.sh`: add
    `export CLAUDE_FIREFOX_BRIDGE_PORT=8799` before the `exec` line.
- **MCP server:** add it to the server's `env` when you register it, for
  example `claude mcp add claude-in-firefox -e CLAUDE_FIREFOX_BRIDGE_PORT=8799 -- node "<REPO>/host/mcp-server.js"`,
  or an `"env"` entry in Claude Desktop's MCP config.

---

## Registering the MCP server on each computer

The MCP server is a separate step from the native host, and its path is
per-machine too:

```
claude mcp add claude-in-firefox -- node "<REPO>/host/mcp-server.js"
```

For Claude Desktop, add this to its `claude_desktop_config.json` (on
Windows, use doubled backslashes or forward slashes in the path):

```json
{
  "mcpServers": {
    "claude-in-firefox": {
      "command": "node",
      "args": ["<REPO>/host/mcp-server.js"]
    }
  }
}
```

Restart Claude Code or Claude Desktop afterwards.
