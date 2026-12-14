# Recovery and rollback

## Check a conflict during editing

CLI previews carry the original source SHA-256. Take a new preview after
an external edit. In MCP inspect `ldl_diff` for `externalChange` and
`diskSha256` before discarding or reconciling a dirty buffer. Copy any
changes you want to keep before using `ldl_discard`, which reloads the file
and clears history.
[Session behavior](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.10.0/docs/editing.md#design-sessions).

## Recover an interrupted group save

Pause edits and consumers. Use CLI 0.10.0 from the same account that
started the save. LDL stores the original bytes under `ldl/recovery` in
the user configuration directory. Keep the recovery records private.

```sh
ldl recover
ldl recover ID
ldl recover ID --apply
```

Choose the ID from the first command and inspect the second command's
report before applying. A missing file, later edit or changed permissions
can block recovery. Preserve later edits separately and reconcile the
reported paths before retrying. Reopen affected sessions afterward.
During a group save, other processes can observe a mix of old and new
files. Use repository history and backups for disk failure.
[Recovery procedure and storage requirements](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.10.0/docs/editing.md#save-and-recover-multiple-files).

## Restore a reviewed adoption

Keep each reviewed manifest, source snapshot, binding, lock, translation,
native implementation and observation report together. Restore that set
from its reviewed commit or release directory. Use the corresponding CLI
version and rerun offline verification and native tests. If an upgrade
also changed host state, follow the host's rollback or migration procedure.

To rehearse the audited editor policy change locally, run the script from
the matching source checkout with the installed executable on PATH.

```powershell
./scripts/Test-Adoption.ps1 -Cli (Get-Command ldl).Source
```

[Adoption rollback rehearsal](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.10.0/docs/adoption.md#upgrade-and-roll-back)
· [Rollback after a CLI or skill update](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.10.0/docs/cli.md#export-and-update-skills)
