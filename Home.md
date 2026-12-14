# Logic Definition Library wiki

Use a versioned Logic Definition Library (LDL) to share observable
behavior across implementations. Start with CLI **0.10.0** and a matching
checkout of the examples. These guides cover draft authoring, review and
local verification.

```sh
npm install -g @devpossible/ldl@0.10.0
ldl version
ldl read docs/examples/discount.ldl
ldl gherkin docs/examples/discount.ldl
```

The first rule in the example describes the context, action and outcome
of calculating savings. The second uses prose and appears in the feature
as a requirement comment. Both rules link to concrete cases in the TON.
[Download a verified standalone executable](https://github.com/DevPossible/LogicDefinitionLibrary/releases/tag/v0.10.0)
or use Node.js 22 or later for the npm package.

## Filenames

Use `.ldl` for new documents. Keep the contents in UTF-8 TON and
`specVersion` at the top. Use `project.ldl` as the default consumer
manifest. The CLI checks `ldl.ton` if the new default is absent.
Existing `.ldl.ton` and `.ton` files remain readable. If you rename
them, update references, workspace filters and any filename checks in
author schemas. [Review the migration steps](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.10.0/docs/ton.md#filenames).

## Choose a task

- [Import a library, draft a feature and export reviewed scenarios](Feature-review).

- [Inspect policies and verify a governed edit](Governance-examples).
- [Preview an edit or trace references across files](Editing-and-workspace-recipes).
- [Configure an agent client and review staged edits](MCP-setup).
- [Troubleshoot bundles and merges](Merge-troubleshooting).
- [Recover a group save or roll back an adoption](Recovery-and-rollback).

The publisher, extraction, migration and consumer workflows each start
with `ldl init --workflow NAME` and a request to the agent. Use
`publish` in a library project, `extract` in an existing library,
`migrate` in the original application or `consume` in the destination.
[Pick an agent request and runnable example](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.10.0/docs/workflows.md#try-each-workflow).

## Sources

- [Source README](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.10.0/README.md)
- [CLI reference](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.10.0/docs/cli.md)
- [0.10.0 release and migration notes](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.10.0/docs/releases/0.10.0.md)
- [Public specification and playground](https://ldlspec.com/)
