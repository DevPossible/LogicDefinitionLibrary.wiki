# Logic Definition Library wiki

Use a versioned Logic Definition Library (LDL) to share observable
behavior across implementations. Start with CLI **0.8.1** and a matching
checkout of the examples. These guides cover draft authoring, review and
local verification.

```sh
npm install -g @devpossible/ldl@0.8.1
ldl version
ldl read docs/examples/discount.ldl.ton
ldl gherkin docs/examples/discount.ldl.ton
```

The first rule in the example describes the context, action and outcome
of calculating savings. The second uses prose and appears in the feature
as a requirement comment. Both rules link to concrete cases in the TON.
[Download a verified standalone executable](https://github.com/DevPossible/LogicDefinitionLibrary/releases/tag/v0.8.1)
or use Node.js 22 or later for the npm package.

## Choose a task

- [Inspect policies and verify a governed edit](Governance-examples).
- [Preview an edit or trace references across files](Editing-and-workspace-recipes).
- [Configure an agent client and review staged edits](MCP-setup).
- [Troubleshoot bundles and merges](Merge-troubleshooting).
- [Recover a group save or roll back an adoption](Recovery-and-rollback).

The publisher, extraction, migration and consumer workflows each start
with `ldl init --workflow NAME` and a request to the agent. Use
`publish` in a library project, `extract` in an existing library,
`migrate` in the original application or `consume` in the destination.
[Pick an agent request and runnable example](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.8.1/docs/workflows.md#try-each-workflow).

## Sources

- [Source README](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.8.1/README.md)
- [CLI reference](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.8.1/docs/cli.md)
- [0.8.1 release and migration notes](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.8.1/docs/releases/0.8.1.md)
- [Public specification and playground](https://ldlspec.com/)
