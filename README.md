# razup

razup: point it at your geographic coordinates, get a list of antimeridian sort findings, nothing more.

razup - antimeridian sort for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/razup/releases) and [wiki](https://github.com/gomyx/razup/wiki)

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/gomyx/razup
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m razup sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
razup [pass] point #1: ring winding order matters in GeoJSON RFC 7946
razup [repair] point #2: WGS84 and web mercator coordinates look alike but are not in
razup [repair] point #3: distance on a sphere is not Euclidean; haversine is the usua
razup [note] point #4: GeoJSON puts longitude before latitude, the reverse of most 
razup [pass] point #5: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

razup only handles antimeridian sort for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
