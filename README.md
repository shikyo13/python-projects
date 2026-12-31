# Python Projects

A collection of four standalone Python 3.6+ console programs built while learning. **Warning: `folder-cleanup/cleanup.py` permanently deletes files via `os.remove()` after `"yes"` confirmation.** The original source `README.md:12` at commit `19664b0d55c1` inaccurately called it an `"Automatic file organizer by extension"`; it does not organize or move files into folders.

[Getting started](Docs/Getting-started.md) | [Architecture diagrams](Docs/Architecture.drawio) | [Program reference](Docs/Programs.md) | [Change guide](Docs/Change-guide.md)

## Programs and Archive Provenance

| Program | Entry Point | `__main__` Guard | Persistent Storage | Script Blob Prefix | Archived Repo Commit |
|---|---|---|---|---|---|
| [Calculator](calc/README.md) | `calc/calc.py` (`1-30`) | None (prompts on import) | None | `583b51c452f4` | `Calc` (`acca5b171a93`) |
| Weight conversion | `weight-conversion/Converter.py` (`1-9`) | None (prompts on import) | None | `6bc69b6f9d74` | `Weight-Conversion` (`a89f949a9f1c`) |
| Terminal slots | `slot-machine/slotmachine.py` (`1-134`) | None (`main()` at `:134`) | None (memory-only balance) | `2c74caa7b1b6` | `SlotMachine` (`13ee6b08e2dd`) |
| Recursive file removal | `folder-cleanup/cleanup.py` (`1-60`) | Yes (`:59-60`) | **Permanent recursive file deletion** | `5432604059a5` | `Folder-Cleanup` (`b6e991f891a2`) |

In the archived-source comparison (`git hash-object --no-filters`), all four Python script blobs at `19664b0d55c1` match their standalone archived repository commits byte-for-byte (the archived `Calc` repository also has a Git text normalization rule). The original source `README.md:9-12` at `19664b0d55c1` lists short descriptions only and contains no archive hashes. `Downloads-cleaner` is a distinct codebase.

## Run Commands and Runtime Requirements

- **Runtime**: Python 3.6+ required for f-strings (`slot-machine/slotmachine.py:83,111,115,120-121,127,132`, `folder-cleanup/cleanup.py:37,49`) and `random.choices` (`slot-machine/slotmachine.py:33`).
- **Dependencies**: Standard library only. Actively used modules: `random` (`slot-machine/slotmachine.py:1,33`) and `os` (`folder-cleanup/cleanup.py:1,17-28,36`). Imported but unused modules: `shutil` and `pathlib.Path` (`folder-cleanup/cleanup.py:2-3`). Zero third-party packages, zero internal cross-script imports, and zero environment variables or CLI flags.
- **Build, test, release, license**: None declared in the repository. Zero automated tests exist.

```bash
python calc/calc.py
python weight-conversion/Converter.py
python slot-machine/slotmachine.py
python folder-cleanup/cleanup.py   # DESTRUCTIVE: run only against a disposable test directory
```

## Critical Fragility Highlights

1. **Destructive misdescription and case-sensitive deletion** (source `README.md:12` at `19664b0d55c1`, `folder-cleanup/cleanup.py:19,26-28,31`): Deletes uppercase `.JPG`, `.PNG`, `.PDF`, `.DOCX` files permanently with no recycle bin, rollback, deletion log, or TOCTOU recheck.
2. **Slot machine no-affordable-exit retry loop** (`slot-machine/slotmachine.py:78-79,87,104-113,126-131`): At `$0` balance the outer prompt still accepts `"q"`, but once `spin()` begins with `lines > balance` (for example `$1` balance with `2` lines, or any spin started at `$0`), `spin()`'s affordability loop (`if totalbet > balance:` at `:110`) repeatedly calls `getbet()` (which returns `bet` at `:87`) with no affordable exit because `getlines()` executes once before the loop (`:105`). The loop continues accepting input and terminates only via `Ctrl+C`, `EOF`, or an uncaught `int()` conversion error (such as `"²"` at `:78-79`).
3. **Silent wrong-unit conversion** (`weight-conversion/Converter.py:4,7-9`): Any unit string other than exact `"K"` or `"k"` silently enters `else:`, divides by `2.2` (not `2.20462`), and prints `"Weight in Kg:"`.
4. **Import side effects** (`calc/calc.py:2`, `weight-conversion/Converter.py:1`, `slot-machine/slotmachine.py:134`): Importing any of those three scripts blocks on `input()`.

## Documentation Links

- [Project overview and diagram guide](Docs/Project-overview.md)
- [5-Minute Getting Started](Docs/Getting-started.md)
- [Program Behavior, State, Dependencies and Failures](Docs/Programs.md)
- [Change Guide and Fragility Reference](Docs/Change-guide.md)
- [Calculator Reference](calc/README.md)
- [Architecture Diagrams (5 tabs, dark mode)](Docs/Architecture.drawio)
