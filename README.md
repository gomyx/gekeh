# gekeh

Small Python command for gamut audit across color values, written so the output can be committed and diffed.

gekeh - gamut audit for color values, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about gamut audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/gekeh/releases) and [wiki](https://github.com/gomyx/gekeh/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/gekeh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gekeh sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. WCAG contrast uses relative luminance, not perceived lightness. On top of that, sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
gekeh [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
gekeh [note] color #2: sRGB values are gamma-encoded, so averaging them darkens the
gekeh [note] color #3: alpha may be written as 0-1 or as a percentage
gekeh [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
gekeh [pass] color #5: named CSS colors differ slightly from X11 names with the sam
gekeh [pass] color #6: hex colors come in 3, 4, 6 and 8 digit forms
gekeh [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
gekeh [repair] color #8: sRGB values are gamma-encoded, so averaging them darkens the
gekeh [pass] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
