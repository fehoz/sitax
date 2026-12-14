# sitax

Need patch stat for Git repositories without pulling in a framework? sitax does that one job in plain Python.

sitax: compact git utility for patch stat (python)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/sitax/releases)
- [Wiki](https://github.com/fehoz/sitax/wiki)

## Why

The tool exists because default branch names vary between main, master and others. A related trap is that tags can be lightweight or annotated, with different metadata.

## Usage

```sh
python -m sitax input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Shallow clones hide history that age checks depend on.
- Branch names can contain slashes, which look like paths.
- Merged branches are not always deleted on the remote.

## Install

```sh
pip install git+https://github.com/fehoz/sitax
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed ref; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Default branch names vary between main, master and others. Tags can be lightweight or annotated, with different metadata. Shallow clones hide history that age checks depend on. Branch names can contain slashes, which look like paths. Merged branches are not always deleted on the remote. Commit dates and author dates differ after a rebase.

## Example report

```
sitax: ref 1: warn - default branch names vary between main, master and others
sitax: ref 2: warn - tags can be lightweight or annotated, with different metadat
sitax: ref 3: fix - shallow clones hide history that age checks depend on
sitax: ref 4: ok - branch names can contain slashes, which look like paths
sitax: ref 5: warn - merged branches are not always deleted on the remote
sitax: ref 6: warn - commit dates and author dates differ after a rebase
sitax: ref 7: warn - default branch names vary between main, master and others
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- unreleased: initial version.
