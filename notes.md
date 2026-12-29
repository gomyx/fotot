# nibaq

nibaq: point it at your geographic coordinates, get a list of route stats findings, nothing more.

nibaq - route stats for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/fotot/releases) and [wiki](https://github.com/gomyx/fotot/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fotot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nibaq sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Degrees-minutes-seconds strings use several symbol conventions. On top of that, distance on a sphere is not Euclidean; haversine is the usual approximation.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.
- Ring winding order matters in GeoJSON RFC 7946.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
nibaq [repair] point #1: degrees-minutes-seconds strings use several symbol conventio
nibaq [note] point #2: distance on a sphere is not Euclidean; haversine is the usua
nibaq [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
nibaq [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
nibaq [pass] point #5: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

nibaq only handles route stats for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
