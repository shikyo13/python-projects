# Getting Started (5-Minute Orientation)

## What This Codebase Is

`shikyo13/python-projects @ 19664b0d55c1` contains four completely independent, single-file Python 3.6+ console scripts written while learning (source `README.md:3` at `19664b0d55c1`). They share no modules, no configuration files, no database, no network layer, and no automated test suite.

| Script | Lines | What It Does | Key Hazard |
|---|---:|---|---|
| `calc/calc.py` | 30 | Reads 2 floats and 1 literal operator (`+`, `-`, `*`, `/`), prints result or error, exits. | Unhandled `ValueError` on bad float; blocks on import (no `__main__` guard). |
| `weight-conversion/Converter.py` | 9 | Converts weight between Kg and Lbs using factor `2.2`. | Any unit other than exact `K`/`k` silently enters `else:` and converts as Lbs -> Kg; blocks on import. |
| `slot-machine/slotmachine.py` | 134 | Interactive 3x3 weighted terminal slot machine with in-memory balance. | No-affordable-exit retry loop in `spin()` when `balance < lines` (including `$0` once a spin starts); Unicode digits that `int()` cannot convert (such as `"²"`) pass `.isdigit()` then raise `ValueError` (while decimal Unicode digits like `"١"`, `"٢"`, `"１"` parse to integers); blocks on import. |
| `folder-cleanup/cleanup.py` | 60 | Recursively scans a folder and **permanently deletes** files whose names do not end with one of 8 lowercase extensions. | Source `README.md:12` at `19664b0d55c1` falsely calls it an organizer; deletes uppercase `.JPG`/`.PNG`/`.PDF`; no trash, rollback, or error handling. |

## Safety Warning Before Running

Do not run `folder-cleanup/cleanup.py` on a real user directory. Test it only against a disposable temporary folder containing sample files, and answer `no` at the confirmation prompt (`folder-cleanup/cleanup.py:51-57`) during initial checks.

## Prerequisites and Commands

- Python 3.6 or newer on `PATH` (required by f-strings and `random.choices`).
- No `pip install`, build step, environment variables, or configuration files exist.

Run from the repository root:

```bash
python calc/calc.py
python weight-conversion/Converter.py
python slot-machine/slotmachine.py
python folder-cleanup/cleanup.py
```

## Recommended Reading Order

1. [README.md](../README.md) (1 min): Program inventory, archive provenance, and top-level warnings.
2. [Docs/Architecture.drawio](Architecture.drawio) tab `00 Overview` (1 min): System boundary map showing process isolation, stdlib usage, and the single filesystem mutator. Click any script box to jump to its detail tab.
3. [Docs/Architecture.drawio](Architecture.drawio) tabs `01 Slot Machine Flow`, `02 Folder Cleanup Sequence`, `03 Calc & Converter Decisions`, and `04 Dependencies & Failure Map` (2 min): Complete branch predicates, loops, TOCTOU sequence, and fault paths.
4. [Docs/Programs.md](Programs.md) (2 min): Full reference for runtime state, exact limits/constants, code map, dependencies, and recorded design rationale.
5. [Docs/Change-guide.md](Change-guide.md) (when editing): Exact "where to change what" table, coupled behaviors, and manual verification steps.
6. [calc/README.md](../calc/README.md) (optional): Compact standalone note for `calc/calc.py`.
