# zurep

zurep: point it at your measured quantities, get a list of area summary findings, nothing more.

zurep - area summary for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fotot/releases) and [wiki](https://github.com/gomyx/fotot/wiki)

## Getting it

```sh
npm install github:gomyx/fotot
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zurep sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
zurep [pass] quantity #1: US customary and imperial gallons differ by about 20 percent
zurep [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
zurep [repair] quantity #3: dimensionless ratios still need a stated base to compare
zurep [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
zurep [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
zurep [pass] quantity #6: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zurep only handles area summary for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
