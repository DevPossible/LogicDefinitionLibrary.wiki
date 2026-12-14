# Governance examples

Run the commands with CLI 0.8.1 from the root of a matching checkout.
The policies, approvers, storage and audit service in these examples are
synthetic. Follow consumer review to approve a policy or exception.

## Inspect a set and its origins

```sh
ldl explain sales --governance docs/examples/governance.ldl.ton --scope userEdits
ldl explain sales --governance docs/examples/governance.ldl.ton --scope persistentStorage
ldl plan --governance docs/examples/reviews.governance.ton
```

In `userEdits`, the `sales` set reaches policy `P003` through
`dataProtection`. The policy requires `auditSystem`. Guidance `G1`
recommends optimistic concurrency. In `persistentStorage` inspect the
retention policy `P002`. The consumer plan shows all origins where the
same policy applies through organization and module assignments. Inspect
`blockers` for missing evidence or unresolved applicability.
[Governance profile and exception format](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.8.1/docs/ton.md#governance-records).

## Compare a writer and reader

```sh
ldl plan --adoption docs/examples/adoption/edit.ton
ldl explain sales.reviews.editNote --adoption docs/examples/adoption/edit.ton
ldl plan --adoption docs/examples/adoption/summary.ton
```

Both operations inherit retention. The writer adds audit behavior and
requires a reviewed audit binding. The reader reaches the status and note
operations and uses a read-only database binding. Scope comes from the
selected operation, resource effects, the optional application surface
and declared assignments. Incompatible mandatory requirements need
review with both origins intact. A consumer exception names the exact
target, policy, manifest digest, reviewer and rationale. The host still
controls provider access.
[Adoption guide and authority model](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.8.1/docs/adoption.md#determine-which-policies-apply).

## Verify the audit observation

Use Node.js 22 or later and a fresh output directory.

```sh
ldl translate --adoption docs/examples/adoption/edit.ton --out review
node scripts/observe-reviews.mjs review/resolved.json observed.json
ldl verify --adoption docs/examples/adoption/edit.ton --out review --observations observed.json --locked --offline
node scripts/observe-reviews.mjs review/resolved.json broken.json --omit-audit
ldl verify --adoption docs/examples/adoption/edit.ton --out review --observations broken.json --locked --offline
```

The first verification passes. The last command rejects the missing
audit effect although the adapter can return the correct result. Inspect
the observed outcome and effect for each case before accepting the new
pins. [Case and observation reference](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.8.1/docs/adoption.md#check-the-observations).
