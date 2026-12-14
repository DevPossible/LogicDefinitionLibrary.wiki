# MCP setup

Use CLI 0.9.0. Start an agent-managed session over stdio or a separate
server over authenticated loopback HTTP. A session starts with the files
in the launch scope. In a writable folder, `ldl_create` can register a new
requirements file even when the folder starts empty.

Preview with `file`, `id` and `title`. Review the document and destination,
then repeat with `apply: true` and the returned `sha256` as `ifSha256`.
This creates the file immediately. Only subsequent edits are staged.
Use `ldl_links` to check typed relationships in scope and `ldl_impact`
with `incoming: true` to trace those links backward.

## Agent-managed stdio

In the MCP host, use the installed `ldl` as the command. Set the argument
array to `["mcp", "--file", "/absolute/path/to/discount.ldl.ton", "--stdio"]`
and substitute your absolute path. Repeat `--file` for explicit files,
or use `--folder DIR` with optional `--recursive` or `--workspace FILE`.
Add `--read-only` for an inspection session. Stdout carries protocol
messages and stderr carries startup details. The process exits on EOF.

Call `ldl_files` with `{}` to check the scope. Use `ldl_get` with
`{"kind":"requirement","id":"D1"}` to inspect the first discount rule.
In a multi-file session include the listed `file` when needed to select it.
[Workspace and query parameters](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.9.0/docs/editing.md#workspace-queries).

## Streamable HTTP

Run this PowerShell example from the directory containing the draft.

```powershell
$server = ldl mcp --file discount.ldl.ton --background | ConvertFrom-Json
$headers = @{ Authorization = 'Bearer ' + [IO.File]::ReadAllText($server.tokenFile) }
```

Configure the client for Streamable HTTP using `$server.url` and the
Authorization header. Keep the token private. A client implementing the
transport maintains the `Mcp-Session-Id` returned at initialization.
For foreground operation, omit `--background` and stop with Ctrl+C.
The printed server PID belongs to the listener.

When done, stop the server from the same PowerShell session.

```powershell
Invoke-RestMethod -Method Post -Uri $server.stopUrl -Headers $headers
```

To close one HTTP session and discard its unsaved edits, send DELETE
to the MCP URL with the Authorization and `Mcp-Session-Id` headers.
[Transport, tools and shutdown](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.9.0/docs/editing.md#mcp).

## Review one staged transaction

On a fresh discount copy, send this arguments object to `ldl_apply`.
The transaction adds the requirement and links its case to the new key.

```json
{
  "operations": [
    {
      "action": "add",
      "kind": "requirement",
      "id": "D3",
      "properties": {
        "given": "a valid price in cents",
        "when": "the discount rate is zero percent",
        "then": "the amount saved is zero cents"
      }
    },
    {
      "action": "add",
      "kind": "case",
      "id": "zeroRate",
      "properties": {"sourceKey": "RQ3", "args": [300, 0], "result": 0}
    }
  ]
}
```

Call `ldl_validate` and `ldl_diff` with `{}` in a single-file
session. Review the diff and save with `ldl_save` and the current buffer
hash as `ifSha256`, or discard with `ldl_discard`. Use `ldl_undo`
and `ldl_redo` for the staged transaction. If disk changes while the
buffer is dirty, inspect the diff before discarding or reconciling the
draft. Use `ldl_save_all` for multiple dirty files.
[Complete tool inventory](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.9.0/docs/editing.md#tool-reference).
