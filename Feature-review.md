# Feature review and imports

Use LDL 0.10.0. To reuse files from a local library, run
`ldl LibraryImport ../library --targetdir ./project`. Navigate with the
arrow keys and Space. Check the selected paths and count before confirming.
Omit `--targetdir` to use the current directory. The browser preserves
subfolders and refuses overwrites.

## Draft a feature

In a new directory, start a feature without an operation signature or test.

```sh
ldl create checks.requirements.ldl --id F-1 --title "Check a release"
ldl add checks.requirements.ldl scenario F-1-01 --title "Inspect results" --steps "When I open a release" --steps "Then I see its results"
ldl markdown checks.requirements.ldl
```

The scenario starts in Draft. `F-1-01` is the stable public ID. `SC1` is
the local editing key. Keep a source link on every concrete case.
Review and approve the exact saved revision in a separate update with
a real ticket and review reference. The [review guide](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.10.0/docs/requirements.md)
shows how to bind that approval to the file digest.

## Generate and check

Once approved, run `ldl gherkin checks.requirements.ldl --strict --scenario F-1-01`.
The command fails for a missing, repeated, draft or retired selection.
Markdown includes all statuses. For the original simple rule format use
`ldl gherkin FILE` to retain prose as comments.

Use the [workspace example](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.10.0/docs/requirements.md#generate-and-check-a-workspace)
to set up a dedicated output tree. Repeat generation with `--check` for a
read-only comparison. Check typed cross-file links with `ldl links --workspace FILE`
in a scope containing both the requirements and their governance sources.
See [governance examples](Governance-examples) and [MCP setup](MCP-setup).
