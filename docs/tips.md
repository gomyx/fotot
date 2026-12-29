# rizef

rizef handles sig fix for TLS certificates with no configuration and no third-party packages.

rizef - sig fix for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/fotot/releases) and [wiki](https://github.com/gomyx/fotot/wiki)

## Running it

```sh
python -m rizef sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/gomyx/fotot
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Public certificate lifetimes are capped and keep getting shorter.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
rizef [repair] certificate #1: the subject CN is ignored by modern clients when a SAN exten
rizef [note] certificate #2: wildcards cover exactly one label, not sub-subdomains
rizef [repair] certificate #3: intermediate certificates must be sent by the server; client
rizef [pass] certificate #4: public certificate lifetimes are capped and keep getting sho
rizef [note] certificate #5: clock skew on a client makes a fresh certificate look not-ye
rizef [repair] certificate #6: PEM bundles can hold certificates in any order, but servers 
rizef [pass] certificate #7: the subject CN is ignored by modern clients when a SAN exten
rizef [repair] certificate #8: wildcards cover exactly one label, not sub-subdomains
rizef [repair] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
