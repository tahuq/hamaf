# hamaf

Lint-style store only checks for archives, implemented in Python with zero dependencies.

Store only checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/hamaf/releases) and [wiki](https://github.com/tahuq/hamaf/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/hamaf
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m hamaf sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: ZIP file names have no fixed encoding unless the UTF-8 flag is set. Example two: tar stores Unix permissions and owners that zip usually does not.

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- The central directory at the end of a zip is the authoritative index.
- A small archive can expand to a huge size (decompression bombs).

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

ZIP file names have no fixed encoding unless the UTF-8 flag is set. Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[OK] hamaf entry=1 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] hamaf entry=2 tar stores Unix permissions and owners that zip usually does
[FIXABLE] hamaf entry=3 timestamps in zip have two-second resolution and no time zon
[WARN] hamaf entry=4 the central directory at the end of a zip is the authoritati
[WARN] hamaf entry=5 a small archive can expand to a huge size (decompression bom
[WARN] hamaf entry=6 entries with ../ in the name can write outside the target di
[WARN] hamaf entry=7 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hamaf only handles store only for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
