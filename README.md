# gojic

I wrote gojic after the third time cmyk approx in color values broke a release; it is one Python file.

gojic - cmyk approx for color values, in Python


## Links

- [Releases](https://github.com/gomyx/gojic/releases) and [wiki](https://github.com/gomyx/gojic/wiki)

## Motivation

It is easy to assume this is solved. It is not: WCAG contrast uses relative luminance, not perceived lightness, while hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/gomyx/gojic
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gojic sample.color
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
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
gojic [pass] color #1: WCAG contrast uses relative luminance, not perceived lightne
gojic [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
gojic [note] color #3: alpha may be written as 0-1 or as a percentage
gojic [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
gojic [note] color #5: named CSS colors differ slightly from X11 names with the sam
gojic [repair] color #6: sRGB values are gamma-encoded, so averaging them darkens the
gojic [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
gojic [repair] color #8: hex colors come in 3, 4, 6 and 8 digit forms
gojic [note] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
