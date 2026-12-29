# qeraq

Small Python command for bounce diff across email addresses and headers, written so the output can be committed and diffed.

qeraq - bounce diff for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/fotot/releases) and [wiki](https://github.com/gomyx/fotot/wiki)

## Running it

```sh
python -m qeraq sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: header lines must be folded under 998 characters, while the local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/gomyx/fotot
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
qeraq [note] address #1: header lines must be folded under 998 characters
qeraq [pass] address #2: the local part is case-sensitive by spec but almost never in
qeraq [pass] address #3: internationalized addresses need SMTPUTF8 support end to end
qeraq [pass] address #4: plus addressing (user+tag) is supported by many providers bu
qeraq [note] address #5: display names with commas must be quoted
qeraq [pass] address #6: a valid syntax says nothing about whether the mailbox exists
qeraq [repair] address #7: header lines must be folded under 998 characters
qeraq [note] address #8: the local part is case-sensitive by spec but almost never in
qeraq [repair] address #9: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
