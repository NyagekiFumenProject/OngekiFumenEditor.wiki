## What Is The MCP Server

The editor ships with a built-in MCP Server that exposes the currently running `Ongeki Fumen Editor` instance to external MCP clients.

It mainly provides two kinds of capabilities:

* read the current editor state
* execute controlled runtime scripts against the current chart

The server only listens on loopback and is not exposed to the LAN. The default endpoint format is:

`http://127.0.0.1:39281/mcp`

If the configured port is already occupied, the editor will probe the next available port automatically. In practice, use the URL copied from the editor menu instead of typing the port manually.

## How To Enable It

1. Open `Settings` -> `Program`
2. Enable `MCP Server`
3. Configure these options if needed:
   * `MCP Listen Port`
   * `Allow Anonymous MCP Client Usage`
4. Restart the editor

Notes:

* the visibility of the `MCP` menu and auto-start behavior take effect after restart
* port changes take effect on the next server start
* if anonymous client usage is disabled, the client must provide `clientId` or `requestedBy`

## MCP Menu

After enabling it, the main menu will show an `MCP` entry.

Common items:

* `Server URL`
  * shows and copies the current MCP server URL
  * also indicates whether the server is stopped
* `Start MCP Server`
  * starts the server manually
* `Stop MCP Server`
  * stops the server manually
* `Connected Clients`
  * lists clients that used MCP tools during the current app session
  * lets you revoke authorization for a client

## How External Clients Should Connect

In your MCP client, add a new HTTP MCP server and use the URL copied from `MCP` -> `Server URL`.

Recommended:

* copy the URL from the menu
* provide both `requestedBy` and `clientId` when possible
* if the client supports MCP resources, read `skill://index` first

## First Authorization Flow

On the first tool call, the editor shows a confirmation dialog.

You can review:

* tool name
* `requestedBy`
* `clientId`
* request preview

You can also choose:

* remember approval for later requests during the current app session
* back up the fumen file before each script execution

If you need to revoke approval later, use the `MCP` menu.

## Available Tools

### Read-only editor tools

* `editor.get_current`
* `editor.list_opened`
* `editor.get_current_summary`

### Script tools

* `script.compile`
* `script.run_current_editor`
* `script.run_editor`
* `script.get_last_result`

## Recommended Call Order

1. Call `editor.get_current_summary`
   * verify the active chart
   * store the returned `editorId`
2. Call `script.compile`
   * check diagnostics and security issues first
3. Call `script.run_current_editor` or `script.run_editor`
   * preferably provide `expectedEditorId`
   * keep `requireConfirmation = true`
   * keep `wrapUndoTransaction = true`
4. Call `script.get_last_result` if needed

## Important Parameters

### `requestedBy`

The client display name, for example:

* `Claude Desktop`
* `Cline`
* `My MCP Test Client`

### `clientId`

A stable identifier for the client instance or session.

### `expectedEditorId`

Used to avoid running a script on the wrong editor if the active editor changed.

### `requireConfirmation`

Whether the user must confirm execution. Keeping this enabled is recommended.

### `wrapUndoTransaction`

Whether the script changes should be wrapped in a single undo transaction. Keeping this enabled is usually recommended.

### `transactionName`

Optional custom undo transaction name.

## Script Restrictions

Runtime MCP scripts are intentionally restricted:

* they go through security checks
* some risky APIs and tokens are blocked
* chart mutations are expected to go through undoable actions

Because of that:

* prefer `editor.*` for read-only tasks
* use `script.*` only when you really need mutations
* compile first, run second

## `skill://` Resources

If your client supports MCP resources, you can start with:

* `skill://index`

Then read packaged guidance such as:

* `skill://ongeki-fumen-editor/index`
* `skill://ongeki-fumen-editor/SKILL.md`

These resources are read-only guidance, not a replacement for live editor queries.

## Related Pages

* [10.2 Write and run scripts](https://github.com/NyagekiFumenProject/OngekiFumenEditor/wiki/Tutorial_10_2(en-US))
* [13. File backup and rescue](https://github.com/NyagekiFumenProject/OngekiFumenEditor/wiki/Tutorial_13(en-US))

