# riqid

Use riqid when you want slash trace on file paths to fail loudly in CI instead of quietly in production.

Slash trace checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/riqid/releases) and [wiki](https://github.com/tahuq/riqid/wiki)

## The problem

Symlinks can make two different paths point to one file. That alone justifies a check. Add the fact that reserved names like CON and NUL cannot be files on Windows.

## Setup

```sh
pip install git+https://github.com/tahuq/riqid
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m riqid sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |

## Checks

- Path length limits differ between systems and APIs.
- Case-insensitive file systems make Readme.md and README.md collide.
- Windows accepts both slashes but some APIs only one.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Symlinks can make two different paths point to one file. Reserved names like CON and NUL cannot be files on Windows. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[WARN] riqid path=1 symlinks can make two different paths point to one file
[OK] riqid path=2 reserved names like CON and NUL cannot be files on Windows
[WARN] riqid path=3 path length limits differ between systems and APIs
[FIXABLE] riqid path=4 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] riqid path=5 Windows accepts both slashes but some APIs only one
[FIXABLE] riqid path=6 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] riqid path=7 symlinks can make two different paths point to one file
[WARN] riqid path=8 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
