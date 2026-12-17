# piful-inline-lint

A tiny TypeScript checker: inline lint for HTML pages, readable in one sitting.

Inline lint checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about inline lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/piful-inline-lint/releases) and [wiki](https://github.com/tahuq/piful-inline-lint/wiki)

## Quick start

```sh
npx piful-inline-lint sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: relative links resolve against the base element when one is present. Example two: the lang attribute affects hyphenation and screen reader voice.

## Setup

```sh
npm install github:tahuq/piful-inline-lint
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Browsers repair broken markup differently than strict parsers.
- A canonical link only helps when it points to a reachable page.
- Inline event handlers block a strict content security policy.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Relative links resolve against the base element when one is present. The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. A canonical link only helps when it points to a reachable page. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers.

## Example run

```
[WARN] piful-inline-lint page=1 relative links resolve against the base element when one is 
[OK] piful-inline-lint page=2 the lang attribute affects hyphenation and screen reader voi
[OK] piful-inline-lint page=3 browsers repair broken markup differently than strict parser
[FIXABLE] piful-inline-lint page=4 a canonical link only helps when it points to a reachable pa
[FIXABLE] piful-inline-lint page=5 inline event handlers block a strict content security policy
[FIXABLE] piful-inline-lint page=6 heading levels are often skipped, which hurts navigation for
[OK] piful-inline-lint page=7 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
