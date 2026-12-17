# rezuv

Lint-style schema lint checks for XML documents, implemented in TypeScript with zero dependencies.

Schema lint checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about schema lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/rezuv/releases) and [wiki](https://github.com/tahuq/rezuv/wiki)

## Quick start

```sh
npx rezuv sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: external entities can read local files if the parser resolves them (XXE); and separately, whitespace between elements may or may not be significant.

## Setup

```sh
npm install github:tahuq/rezuv
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- CDATA sections and escaped text are equivalent after parsing.
- Attribute order is not significant, so canonical form needs sorting.
- An XML declaration's encoding must match the actual bytes.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

External entities can read local files if the parser resolves them (XXE). Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. CDATA sections and escaped text are equivalent after parsing. Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes.

## Example run

```
[FIXABLE] rezuv element=1 external entities can read local files if the parser resolve
[WARN] rezuv element=2 whitespace between elements may or may not be significant
[OK] rezuv element=3 namespace prefixes are arbitrary; only the URI identifies th
[OK] rezuv element=4 CDATA sections and escaped text are equivalent after parsing
[WARN] rezuv element=5 attribute order is not significant, so canonical form needs 
[FIXABLE] rezuv element=6 an XML declaration's encoding must match the actual bytes
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
