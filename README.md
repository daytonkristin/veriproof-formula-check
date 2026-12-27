# VeriProof Formula Check

Exact equality checks for integer polynomial refactors in Python and CI.

**[Get the Pro CLI ($49 perpetual license)](https://ailoopguard.gumroad.com/l/veriproof-formula-check)**

## When two passing tests miss a bug

The original formula is `(x + 2)(x − 2)`. The faulty rewrite multiplies `x² − 4` by `1 − x(x − 1)`. At x=0 and x=1 that extra factor equals 1, so both smoke tests pass. At x=3 the original returns 5 and the rewrite returns −25.

| Input | Original | Faulty rewrite |
|---|---:|---:|
| x=0 | −4 | −4 |
| x=1 | −3 | −3 |
| x=3 | 5 | −25 |

[Equivalent fixture](examples/equivalent.json) and [faulty rewrite fixture](examples/different.json).

```json
{
  "domain_spec": {"domain": "mathematical_integer"},
  "spec": ["mul", ["add", "x", 2], ["sub", "x", 2]],
  "candidate": ["sub", ["pow", "x", 2], 4]
}
```

From the extracted Pro download, run `python -m formula_check check /path/to/pair.json`. A shortened JSON result for the pair above is:

```json
{"status":"EQUIVALENT","domain":"mathematical_integer","overflow_checked":false}
```

| Exit | Meaning |
|---|---|
| 0 | Equivalent |
| 1 | Different |
| 2 | Unsupported, invalid, or input error |

The CLI runs offline on Python 3.10+. It compares bounded polynomial normal forms and emits JSON or Markdown. Mathematical integers are the supported domain. Division, decimals, rounding, and fixed-width overflow are outside that scope. The request digest lets reviewers identify the exact input. It is not a signature.

The [CI example](.github/workflows/examples.yml) exercises the public fixtures without the paid tool. The implementation and paid archive are distributed through Gumroad.

## More Utilities by AI Loop Guard

| Utility | Use |
|---|---|
| [Row Anchor](https://ailoopguard.gumroad.com/l/row-anchor) | Preserve manual notes when CSV rows reorder |
| [AI Loop Guard storefront](https://ailoopguard.gumroad.com/) | Browse local software utilities |
