# jiqof

Use jiqof when you want dotdot score on file paths to fail loudly in CI instead of quietly in production.

Dotdot score checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/katob/releases) and [wiki](https://github.com/tahuq/katob/wiki)

## The problem

Path length limits differ between systems and APIs. That alone justifies a check. Add the fact that reserved names like CON and NUL cannot be files on Windows.

## Quick start

```sh
python -m jiqof sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Windows accepts both slashes but some APIs only one.
- Symlinks can make two different paths point to one file.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Setup

```sh
pip install git+https://github.com/tahuq/katob
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N paths |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Symlinks can make two different paths point to one file. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[FIXABLE] jiqof path=1 path length limits differ between systems and APIs
[FIXABLE] jiqof path=2 reserved names like CON and NUL cannot be files on Windows
[OK] jiqof path=3 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] jiqof path=4 Windows accepts both slashes but some APIs only one
[FIXABLE] jiqof path=5 symlinks can make two different paths point to one file
[FIXABLE] jiqof path=6 Unicode file names may be stored in NFC or NFD depending on 
[WARN] jiqof path=7 path length limits differ between systems and APIs
[OK] jiqof path=8 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jiqof only handles dotdot score for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
