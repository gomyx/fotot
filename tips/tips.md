# rahaj

rahaj is a TypeScript utility that inspects YAML documents for anchor report issues and returns a precise exit code.

rahaj - anchor report for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fotot/releases) and [wiki](https://github.com/gomyx/fotot/wiki)

## Getting it

```sh
npm install github:gomyx/fotot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rahaj sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: anchors and aliases can expand exponentially (the billion laughs pattern). Also, a document can hold several streams separated by ---.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
rahaj [note] document #1: anchors and aliases can expand exponentially (the billion la
rahaj [repair] document #2: a document can hold several streams separated by ---
rahaj [pass] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
rahaj [pass] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
rahaj [repair] document #5: tabs are not allowed for indentation, only spaces
rahaj [repair] document #6: the Norway problem: unquoted NO, off and y become booleans u
rahaj [repair] document #7: anchors and aliases can expand exponentially (the billion la
rahaj [note] document #8: a document can hold several streams separated by ---
rahaj [repair] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
