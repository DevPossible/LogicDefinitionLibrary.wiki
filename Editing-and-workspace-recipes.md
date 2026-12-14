# Editing and workspace recipes

Use CLI 0.8.1 and PowerShell 7. Make a disposable copy from the source
checkout. The commands below run in the copy.

```powershell
$scratch = Join-Path ([IO.Path]::GetTempPath()) ('ldl-' + [guid]::NewGuid())
New-Item -ItemType Directory -Path $scratch | Out-Null
Copy-Item docs/examples/discount.ldl.ton, docs/examples/round.ldl.ton, docs/examples/discount.consumer.ton $scratch
Set-Location $scratch
```

## Add a rule and case together

```powershell
$edit = @('add', 'discount.ldl.ton', 'requirement', 'D3',
          '--given', 'a valid price in cents',
          '--when', 'the discount rate is zero percent',
          '--then', 'the amount saved is zero cents',
          '--case-id', 'zeroRate', '--arg-number', '300', '--arg-number', '0', '--result-number', '0')
$preview = ldl @edit --dry-run | ConvertFrom-Json
$preview.diff | Format-List
ldl @edit --if-sha256 $preview.sha256
ldl gherkin discount.ldl.ton
```

The edit allocates `RQ3`, links the new test and preserves the tie comment
and author schema. The exported feature includes `@rule.D3 @RQ3`. Prose
rules and incomplete step blocks appear as comments. Their cases still
run.

## Check why a removal fails

The case `zeroRate` uses `source = "#RQ3"`. Inspect the incoming link before
trying to remove its source. The removal below is expected to fail.

```powershell
ldl references discount.ldl.ton requirement RQ3
$saved = (Get-FileHash discount.ldl.ton).Hash
ldl remove discount.ldl.ton requirement RQ3
if ($LASTEXITCODE -eq 0) { throw 'Expected a rejected removal' }
if ((Get-FileHash discount.ldl.ton).Hash -ne $saved) { throw 'File changed' }
```

The error names `RQ3` because deleting it would leave the case with an
unresolved key. Recompute a preview if the source hash changes.
[Property flags and test sources](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.8.1/docs/editing.md#test-sources).

## Trace links and rename across the workspace

Restore a fresh set of three files from the source examples before this
recipe so the consumer manifest matches the libraries.

```powershell
ldl list --folder . --kind requirement --limit 5
ldl references discount.ldl.ton requirement D1
ldl impact --folder . --document round.ldl.ton operation root
$rename = @('rename-workspace', 'round.ldl.ton', 'operation', 'nearest', 'rounded', '--folder', '.')
$preview = ldl @rename | ConvertFrom-Json
$preview.files | Format-List file, references, diff
ldl @rename --apply --if-sha256 $preview.sha256 --repin
ldl plan --manifest discount.consumer.ton
```

The rename preview shows the operation, the new dependent call, and
recalculated consumer pins. Review the entire scanned scope before
applying. Use `--repin` when you have reviewed the changed draft pins.
References outside the selected files can require a separate search.
Read-only dependents and stale revisions stop the save. Repeat the
preview after reconciling the affected drafts.
[Workspace scope and manifests](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.8.1/docs/editing.md#workspace-queries).
