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

## How To Connect A Model Client

If you want a model client to use this MCP server directly, the simplest path is to connect it from an MCP-capable coding client. `Codex` is a good example.

### Codex CLI / IDE Extension

OpenAI's official docs state that Codex supports MCP in both the CLI and the IDE extension, and the configuration is shared between them.

The easiest setup is:

```bash
codex mcp add ongekiFumenEditor --url http://127.0.0.1:39281/mcp
```

Then verify it:

```bash
codex mcp list
```

Notes:

* if your editor is not actually running on port `39281`, replace the URL with the one copied from the editor's `MCP` menu
* the editor may probe a different port automatically if the configured port is occupied, so do not assume the default port is always correct

### Editing `config.toml` Manually

You can also configure Codex manually. OpenAI's docs describe the default Codex MCP config file as:

* `~/.codex/config.toml`

Add:

```toml
[mcp_servers.ongekiFumenEditor]
url = "http://127.0.0.1:39281/mcp"
```

If you want project-specific behavior, you can also use a project-level `.codex/config.toml`.

### How To Use It From Codex

Once connected, Codex can use this MCP server to read the current editor state or run runtime scripts.

Recommended flow:

1. call `editor.get_current_summary`
2. confirm the active chart is the intended one
3. prefer `editor.*` for read-only tasks
4. use `script.compile` and `script.run_*` only when a mutation is actually needed

You can also add a short rule to your project's `AGENTS.md` so the agent is more likely to use the MCP server consistently, for example:

```md
If a task involves the currently running Ongeki Fumen Editor instance, use the `ongekiFumenEditor` MCP server first to inspect editor state. Only call `script.*` when a chart mutation is actually needed.
```

### Practical Notes For Codex

* the first tool call will trigger an authorization dialog in the editor
* providing `requestedBy` and `clientId` is strongly recommended
* keeping `requireConfirmation = true` is recommended
* keeping `wrapUndoTransaction = true` is recommended
* if you only want chart metadata or counts, avoid starting with `script.run_*`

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
* OpenAI Codex MCP docs:
  * https://developers.openai.com/codex/mcp
  * https://developers.openai.com/learn/docs-mcp
