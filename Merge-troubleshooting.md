# Merge troubleshooting

Run from a CLI 0.8.1 source checkout with fresh output paths. A bundle
preserves the original bytes. A merge writes a new editable library.
Resolution selects a consumer's pinned roots and their dependencies.

## Try both kinds of output

```sh
ldl bundle docs/examples/discount.ldl.ton docs/examples/round.ldl.ton docs/examples/discount.consumer.ton --out pricing.bundle.ton
ldl plan --bundle pricing.bundle.ton --manifest discount.consumer.ton
ldl unbundle pricing.bundle.ton --out originals
ldl merge docs/examples/discount.ldl.ton docs/examples/round.ldl.ton --domain pricing --id example/pricing --version 1.0.0 --out pricing.ldl.ton
ldl read pricing.ldl.ton
ldl list pricing.ldl.ton --kind function
```

The promoted `pricing` domain carries both functions and rewrites the
pinned rounding call to a local call. Keep the bundle when consumers need
the original manifests and reviewed pins.
[Bundle and merge guide](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.8.1/docs/composition.md).

## Resolve a failed merge

| Symptom | What to inspect |
| --- | --- |
| Profiles or operations are incompatible | Use compatible source profiles. Use `--domain` to promote pure function operations into one named domain. |
| Two records disagree | Compare qualified names, versions, aliases, signatures, licenses and rule or policy bodies. Resolve the difference in reviewed draft inputs. |
| Author schema or inline type cannot move | Move compatible checks to a common explicit author schema, or keep the documents in a bundle. |
| A requirement or case moved to a new key | Check the merge report's source-to-output mappings and validate links in the new library. |
| The output already exists or overlaps an input | Choose a new output path on a filesystem that supports hard links. |
| A bundled manifest cannot resolve a source | Include every pinned dependency and preserve relative directories using `--root` where needed. |

After a merge, review its identity, origin comments, key mapping and
profile checks. Review the exact new bytes before introducing consumer
pins. [Merge constraints](https://github.com/DevPossible/LogicDefinitionLibrary/blob/v0.8.1/docs/composition.md#create-an-editable-library).
