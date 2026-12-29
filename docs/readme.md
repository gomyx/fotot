# sanep

Small Python command for hex guard across color values, written so the output can be committed and diffed.

sanep - hex guard for color values, in Python


## Links

- [Releases](https://github.com/gomyx/fotot/releases) and [wiki](https://github.com/gomyx/fotot/wiki)

## Motivation

It is easy to assume this is solved. It is not: alpha may be written as 0-1 or as a percentage, while named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/gomyx/fotot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sanep sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
sanep [repair] color #1: alpha may be written as 0-1 or as a percentage
sanep [repair] color #2: named CSS colors differ slightly from X11 names with the sam
sanep [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
sanep [note] color #4: WCAG contrast uses relative luminance, not perceived lightne
sanep [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
sanep [pass] color #6: sRGB values are gamma-encoded, so averaging them darkens the
sanep [pass] color #7: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
