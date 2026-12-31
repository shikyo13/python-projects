# Program Behavior, State, Dependencies and Failures

Technical reference for all four scripts in `shikyo13/python-projects @ 19664b0d55c1`. Companion diagrams live in [Architecture.drawio](Architecture.drawio).

## 1. End-to-End Actions and Decisions

### 1.1 Recursive File Removal (`folder-cleanup/cleanup.py:1-60`)

- **Entry**: Guarded by `if __name__ == "__main__": main()` (`folder-cleanup/cleanup.py:59-60`). Safe to import without executing prompts.
- **Hardcoded allowlist** (`folder-cleanup/cleanup.py:31`): `['.jpg', '.doc', '.docx', '.xlsx', '.xls', '.pdf', '.jpeg', '.png']` (8 lowercase strings).
- **Decision sequence**:
  1. Prompts `"Enter the path to the folder you want to clean: "` (`folder-cleanup/cleanup.py:33`, no quote or whitespace stripping).
  2. Checks `if not os.path.isdir(path):` (`folder-cleanup/cleanup.py:36`): when `not os.path.isdir(path)` is `True` (`os.path.isdir(path)` is `False`), prints `f"The path {path} does not exist."` and returns (`37-38`); when `False`, proceeds to scanning.
  3. Calls `clean_folder(path, approved_exts)` (`folder-cleanup/cleanup.py:13-24,40`): walks reachable subdirectories recursively via `os.walk(path)` (`17`, defaulting to `onerror=None` so unreadable directories are skipped silently), tests `not any(file.endswith(ext) for ext in approved_exts)` (`19`, case-sensitive), and for unmatched filenames only builds joined paths via `os.path.join(root, file)` (`20`, preserving whatever relative or absolute root was supplied; for input `demo`, a result can be `demo/a.txt` with no resolution to an absolute path), appends each path to `files_to_remove` (`21`, where that path's TOCTOU window begins), and adds `os.path.getsize(file_path)` (`22`). Retained files (including broken symlinks with an approved lowercase extension) never reach `getsize()`.
  4. Checks `len(files_to_remove) == 0` (`folder-cleanup/cleanup.py:42`): prints `"No files to remove."` and returns (`43-44`). Because the check tests list length rather than `total_size == 0`, a nonempty list of zero-byte files still proceeds to preview and confirmation.
  5. Prints every queued path (`folder-cleanup/cleanup.py:46-48`) and `total_size / (1024 * 1024)` formatted to 2 decimal places with an `"MB"` label (binary MiB, `49`).
  6. Prompts `"Do you want to proceed? (yes/no): "` (`folder-cleanup/cleanup.py:51`) and evaluates `confirm.lower() == 'yes'` (`53`, exact 3 characters, no `.strip()`).
     - True: calls `remove_files(files_to_remove)` (`26-28,54`), which sequentially runs `os.remove(file)` on every queued path (ending each path's TOCTOU window at its individual unlink at `:28`), then prints `"Cleanup complete."` (`55`) only if all removals succeed without raising. If the first `os.remove()` fails, 0 files are removed by the script; if a later call fails, prior removals remain permanent because no rollback is implemented.
     - False: prints `"Cleanup cancelled."` (`57`).
- **Dead code**: `shutil` (`folder-cleanup/cleanup.py:2`), `pathlib.Path` (`3`), and `get_size(path)` (`5-11`, which also shadows its `path` parameter at line `7`) are never called.

### 1.2 Terminal Slot Machine (`slot-machine/slotmachine.py:1-134`)

- **Entry**: Unconditional top-level `main()` call (`slot-machine/slotmachine.py:134`). Importing executes prompts immediately.
- **Hardcoded constants and tables** (`slot-machine/slotmachine.py:3-22`):

| Constant / Table | Lines | Exact Value | Effect |
|---|---:|---|---|
| `MAX_LINES` | `3` | `3` | Upper bound for `getlines()` (`66`) |
| `MAX_BET` | `4` | `100` | Upper bound for `getbet()` (`80`) |
| `MIN_BET` | `5` | `1` | Lower bound for `getbet()` (`80`) |
| `ROWS`, `COLS` | `7-8` | `3`, `3` | Reel grid dimensions passed to `getslotspin()` (`117`) |
| `symbolcount` | `10-15` | `A: 2, B: 4, C: 6, D: 8` | Draw weights (total weight `20`) for `random.choices` (`27-33`) |
| `symbolvalues` | `17-22` | `A: 5, B: 4, C: 3, D: 2` | Payout multiplier per matched row (`99`) |

- **End-to-end flow and decision order**:
  1. `deposit()` (`slot-machine/slotmachine.py:47-59`, called at `125`): loops on `amount.isdigit()` (`50`) -> `int(amount) > 0` (`52`) -> break; otherwise prints `"Amount must be greater than 0."` (`55`) for values `<= 0`, or `"Please enter a number."` (`57`) for non-digit input (including signed negatives like `"-5"`).
  2. Outer `while True` loop in `main()` (`slot-machine/slotmachine.py:126-131`): prints `f"Current balance is ${balance}"` (`127`), prompts `"Press enter to play. (q to quit)."` (`128`), breaks only on literal `answer == "q"` (`129-130`, case-sensitive, no `.strip()`; still accepts `"q"` at `$0` balance), otherwise runs `balance += spin(balance)` (`131`).
  3. `spin(balance)` (`slot-machine/slotmachine.py:104-122`):
     - Calls `getlines()` (`61-73`, invoked once at `105` outside the affordability loop): validates `lines.isdigit()` (`64`, non-digits including signed negatives print `"Please enter a number."` at `:71` and retry) and `1 <= int(lines) <= 3` (`66`, out-of-range values print `"Number of lines must be between 1-3)"` at `:69` and retry). Prompt (`63`, ending `1-3)? `) and error (`69`, ending `1-3)`) each contain an unmatched `)`.
     - Enters inner `while True` affordability loop in `spin()` (`106-113`): calls `bet = getbet()` (`75-87`, returning `bet` at `:87` after validating `bet.isdigit()` with non-digit retry at `:84-85` and `1 <= int(bet) <= 100` with range retry at `:82-83`), computes `totalbet = bet * lines` (`108`), and checks `if totalbet > balance:` (`110`). True prints `f"You don't have enough to cover this bet, your current balance is ${balance}"` (`111`) and retries `getbet()` without letting the user change `lines` or quit; False breaks (`112-113`).
     - Prints `f"You are betting ${bet} on {lines}. Total bet is equal to: ${totalbet}"` (`115`), then calls `getslotspin(ROWS, COLS, symbolcount)` (`24-36,117`) which draws 3 independent columns of 3 symbols with replacement via `random.choices(allsymbols, weights=weights, k=rows)` (`33`).
     - Calls `printslots(slots)` (`38-45,118`), transposing column-major `slots` into 3 console rows with `end=" | "` between columns within a row (`i != len(columns) - 1`, `41-42`), `end=""` on the last column (`43-44`), and a final `print()` separating rows (`45`).
     - Calls `checkwinnings(slots, lines, bet, symbolvalues)` (`89-102,119`): for `line` in `0..lines-1` (`92`), compares `columns[0][line]` against each column's `column[line]` (`93-97`); breaks inner column loop only on first mismatch (`96-97`); Python `for-else` (`98-100`) adds `values[symbol] * bet` and appends 1-based `line + 1`. Both wins and mismatches advance to the next selected row when one exists; only after all selected rows finish does `checkwinnings()` return `(winnings, winninglines)` (`102`).
     - Prints total winnings (`120`) and 1-based winning line numbers (`121`), and returns net delta `winnings - totalbet` (`122`).
  4. On `"q"`, `main()` prints `f"You left with ${balance}"` (`slot-machine/slotmachine.py:132`) and exits.

### 1.3 Weight Converter (`weight-conversion/Converter.py:1-9`)

- **Entry**: Top-level script with no `__main__` guard (`weight-conversion/Converter.py:1-9`). Importing blocks on `input()`.
- **Decision order**:
  1. Reads raw strings `weight = input("Weight: ")` (`1`) and `unit = input("(K)g or (L)bs: ")` (`2`). `weight` is not converted to `float` yet.
  2. Checks `unit.upper() == "K"` (`4`):
     - True (`"K"` or `"k"`): evaluates `float(weight) * 2.2` (`5`) before printing `"Weight in Lbs:", result` (`6`).
     - False (catch-all `else:` at `7`, matching `"L"`, `"l"`, `""`, `"kg"`, `" K "`, `"lbs"`, or any invalid text): evaluates `float(weight) / 2.2` (`8`) before printing `"Weight in Kg:", result` (`9`).
  3. Invalid numeric input raises `ValueError` at line `5` or `8` and reaches no result `print()`. A valid conversion prints once and exits. No rounding or precision policy exists (`2.2` is used instead of `2.20462`).

### 1.4 Calculator (`calc/calc.py:1-30`)

- **Entry**: Top-level script with no `__main__` guard (`calc/calc.py:1-30`). See also [calc/README.md](../calc/README.md).
- **Decision order**:
  1. Reads and parses `first = float(input("First: "))` (`2`), reads raw `operation = input("Operation (+, -, *, /): ")` (`5`, no `.strip()`), then reads and parses `second = float(input("Second: "))` (`8`).
  2. Evaluates `operation` in exact order: `"+"` (`12-13`), `"-"` (`14-15`), `"*"` (`16-17`), `"/"` (`18-23`), fallback `else` (`24-26`).
  3. Inside `"/"` only, checks `second != 0` (`19`): True computes `first / second` (`20`); False prints `"Error: Division by zero is not allowed"` and sets `result = None` (`21-23`). Other operators (`+`, `-`, `*`) accept `0` as the second operand.
  4. Unmatched operator prints `"Error: Invalid operation"` and sets `result = None` (`24-26`).
  5. Output gate `if result is not None:` (`29`) prints `"Result:", result` (`30`), preserving numeric `0.0` while suppressing output after errors.

## 2. State and Storage

Each direct launch starts a separate script in its own single-threaded foreground Python process with no locks, timers, IPC, sockets, or configuration files.

| Script | In-Memory Runtime State | Owner | Persistent Storage Effect |
|---|---|---|---|
| `calc/calc.py` | `first: float`, `operation: str`, `second: float`, `result: float \| None` (`2,5,8,13-26`) | Module globals (persist on a successfully imported module) | None |
| `weight-conversion/Converter.py` | `weight: str`, `unit: str`, `result: float` (`1,2,5,8`) | Module globals (persist on a successfully imported module) | None |
| `slot-machine/slotmachine.py` | Module constants (`3-22`); `balance: int` in `main()` (`125-131`); `columns: list[list[str]]` created in `getslotspin()` (`31-36`) and bound to `slots` in `spin()` (`117`); `winninglines: list[int]` created in `checkwinnings()` (`91,100`) and bound in `spin()` (`119`) | Module constants; `main()`, `spin()`, `getslotspin()`, and `checkwinnings()` locals | None (balance lost on exit or interrupt) |
| `folder-cleanup/cleanup.py` | `approved_exts: list[str]` (`31`); `files_to_remove: list[str]` and `total_size: int` (`14-15,40`) | `main()` and `clean_folder()` locals | Validates path (`os.path.isdir` at `36`), walks reachable directories (`os.walk` at `17`), queries sizes of unmatched files (`os.path.getsize` at `22`), and **permanently unlinks files** (`os.remove` at `28`). Empty directories remain intact. No trash, journal, or backup file is written. |

## 3. Failure Modes and Manual Recovery

| Script | Failure Trigger | Exact Code Location | Behavior and Impact | Manual Recovery |
|---|---|---|---|---|
| `folder-cleanup/cleanup.py` | Operator expects file sorting based on source `README.md:12` at `19664b0d55c1` | Source `README.md:12` (`19664b0d55c1`), `folder-cleanup/cleanup.py:26-28,53-54` | Permanently unlinks unmatched files on `"yes"` confirmation; no rollback is implemented | External backup (out-of-band recovery option) |
| `folder-cleanup/cleanup.py` | Uppercase extension (`.JPG`, `.PNG`, `.PDF`, `.DOCX`) | `folder-cleanup/cleanup.py:19,31` | Case-sensitive `endswith` queues file for permanent deletion; no rollback is implemented | External backup (out-of-band recovery option) |
| `folder-cleanup/cleanup.py` | Unlink failure during removal (e.g. insufficient permissions, missing path, or OS lock) | `folder-cleanup/cleanup.py:27-28` | The script does not check permissions or lock status before calling `os.remove(file)`. Unhandled `PermissionError`/`FileNotFoundError`/`OSError` aborts the loop immediately with no rollback or log: a first-path failure leaves 0 script removals, whereas a later failure leaves prior removals permanent and skips remaining paths | Inspect remaining files; restore any removed files from an external backup |
| `folder-cleanup/cleanup.py` | Unmatched broken symlink or file removed during scan (`getsize`) | `folder-cleanup/cleanup.py:19-22,28` | Only unmatched filenames (`:19`) reach `os.path.getsize(file_path)` (`:22`); a broken symlink with an approved lowercase extension is skipped. For an unmatched symlink, `getsize()` follows the target (raising `FileNotFoundError`/`OSError` if broken or missing), whereas `os.remove()` (`:28`) removes the symlink entry itself rather than its target, so the preview sum does not guarantee reclaimed bytes | Fix or remove the broken target and re-run |
| `folder-cleanup/cleanup.py` | Unreadable subdirectory during scan | `folder-cleanup/cleanup.py:17` | `os.walk(path)` defaults to `onerror=None` and silently skips unreadable directories without raising (distinct from file `getsize()`/`remove()` failures) | Verify directory permissions separately |
| `folder-cleanup/cleanup.py` | Filesystem mutation between scan (`:17-22`) and unlink (`:28`) | `folder-cleanup/cleanup.py:17-22,28,51-54` | Per-path TOCTOU race begins during `clean_folder()` (`:17-22`), stays open through preview and `input()` confirmation (`:51`), and ends only at each individual `os.remove(file)` (`:28`). Paths are never re-verified; no rollback is implemented | External backup (out-of-band recovery option) |
| `folder-cleanup/cleanup.py` | Quoted path input (`"C:\dir"`) | `folder-cleanup/cleanup.py:33,36-38` | `input()` does not test or strip literal quotes; `os.path.isdir(path)` (`:36`) receives literal quote characters, returns `False`, prints the missing-path error, and exits | Re-run without surrounding quotes |
| `slot-machine/slotmachine.py` | Play started with `balance < lines` (including `$0` balance after pressing Enter) | `slot-machine/slotmachine.py:78-79,87,104-113,126-131` | At `$0` balance the outer prompt still accepts `"q"`. Once `spin()` begins with `balance < lines`, `totalbet = bet * lines` (`:108`) always exceeds `balance` for every valid `bet >= 1`; `spin()`'s retry loop still accepts input with no affordable exit, terminating only via `Ctrl+C`, `EOF`, or an uncaught `int()` conversion error at `:79` | Interrupt with `Ctrl+C` or `EOF` (in-memory balance lost) and restart |
| `slot-machine/slotmachine.py` | Unicode digit that `int()` cannot convert (e.g. `"²"`) at deposit/lines/bet prompt | `slot-machine/slotmachine.py:50-51,64-65,78-79` | `str.isdigit()` returns `True`, then `int()` raises unhandled `ValueError` (whereas decimal Unicode digits like Arabic-Indic `"١"`/`"٢"` and full-width `"１"` convert to `1`/`2`/`1`) | Restart script (balance lost) |
| `slot-machine/slotmachine.py` | Typing `"Q"` or `"q "` to quit | `slot-machine/slotmachine.py:128-131` | Fails exact `answer == "q"` check and starts another spin | Enter exact lowercase `"q"` after spin |
| `weight-conversion/Converter.py` | Unknown unit (`"kg"`, `"K "`, `"lbs"`, `"oz"`, `""`) | `weight-conversion/Converter.py:4,7-9` | Silently enters `else:`, divides by `2.2`, prints `"Weight in Kg:"` | Re-run with exact `"K"`/`"k"` or `"L"` |
| `weight-conversion/Converter.py` | Non-numeric `weight` input | `weight-conversion/Converter.py:1-2,5,8` | Unhandled `ValueError` raised after unit prompt, before arithmetic and before any result `print()` | Re-run with numeric text |
| `calc/calc.py` | Non-numeric `first` or `second` input | `calc/calc.py:2,8` | Unhandled `ValueError` (`second` is parsed even if `operation` at `:5` is invalid) | Re-run with numeric values |
| `calc/calc.py` | Zero divisor under `"/"` (`0` or `-0.0`), or unknown/padded operator (`" + "`) | `calc/calc.py:18-26,29` | Handled cleanly: prints error message, sets `result = None`, suppresses `Result:`. Other operators (`+`, `-`, `*`) accept `0` as the second operand | Re-run with valid operator and non-zero divisor |
| All 4 scripts | `EOF` or `Ctrl+C` at `input()` | `calc/calc.py:2-8`, `weight-conversion/Converter.py:1-2`, `slot-machine/slotmachine.py:49-128`, `folder-cleanup/cleanup.py:33,51` | Unhandled `EOFError` or `KeyboardInterrupt` | Re-run script (in-memory slot balance is lost) |

## 4. Code Map

| File | Symbol / Section | Lines | Role |
|---|---|---:|---|
| `calc/calc.py` | Top-level script | `1-30` | Reads two floats and one literal operator, evaluates `+ - * /`, prints result or error |
| `weight-conversion/Converter.py` | Top-level script | `1-9` | Reads weight and unit, selects branch, parses `float(weight)` and multiplies or divides by `2.2` |
| `slot-machine/slotmachine.py` | Constants (`MAX_LINES`, `MAX_BET`, `MIN_BET`, `ROWS`, `COLS`, `symbolcount`, `symbolvalues`) | `3-22` | Rules, 3x3 dimensions, draw weights, and payout multipliers |
| `slot-machine/slotmachine.py` | `getslotspin(rows, cols, symbols)` | `24-36` | Draws 3x3 column-major grid via `random.choices` with replacement |
| `slot-machine/slotmachine.py` | `printslots(columns)` | `38-45` | Transposes columns to 3 console rows with `" \| "` between columns (`41-44`) and `print()` after each row (`45`) |
| `slot-machine/slotmachine.py` | `deposit()` | `47-59` | Prompts until positive digit string (`> 0`) |
| `slot-machine/slotmachine.py` | `getlines()` | `61-73` | Prompts until integer in `1..MAX_LINES` (`1..3`) |
| `slot-machine/slotmachine.py` | `getbet()` | `75-87` | Prompts until integer in `MIN_BET..MAX_BET` (`1..100`) and returns `bet` (`87`) |
| `slot-machine/slotmachine.py` | `checkwinnings(columns, lines, bet, values)` | `89-102` | Scores top `lines` rows for 3-of-a-kind matches; returns `(winnings, winninglines)` |
| `slot-machine/slotmachine.py` | `spin(balance)` | `104-122` | Reads lines once (`105`), loops `getbet()` until `totalbet <= balance` (`106-113`), draws, prints, scores, returns `winnings - totalbet` |
| `slot-machine/slotmachine.py` | `main()` and top-level call | `124-134` | Deposit plus play/quit loop; called unconditionally at `:134` |
| `folder-cleanup/cleanup.py` | Imports (`os`, unused `shutil`, unused `Path`) | `1-3` | Filesystem stdlib imports |
| `folder-cleanup/cleanup.py` | `get_size(path)` | `5-11` | Unused dead function summing recursive file bytes (shadows `path` parameter at `:7`) |
| `folder-cleanup/cleanup.py` | `clean_folder(path, approved_exts)` | `13-24` | Walks reachable subdirectories, builds joined paths preserving relative roots, collects unmatched file paths and total byte size |
| `folder-cleanup/cleanup.py` | `remove_files(files_to_remove)` | `26-28` | Sequential permanent `os.remove(file)` loop |
| `folder-cleanup/cleanup.py` | `main()` and `__main__` guard | `30-60` | Hardcoded allowlist, directory check, preview, `"yes"` gate, deletion |

## 5. Dependencies

- **Internal dependencies**: Zero inter-file imports; zero shared modules; zero cycles.
- **External / third-party packages**: None (`requirements.txt`, `pyproject.toml`, `setup.py` absent).
- **Subprocesses / native binaries / env vars / SQL tables**: None.
- **Python standard library & minimum runtime (Python 3.6+)**:

| Script | Stdlib / Built-in Dependency | Used For | Location |
|---|---|---|---|
| `calc/calc.py` | Built-ins only (`input`, `float`, `print`) | Console I/O and float parsing | `calc/calc.py:2,5,8,22,25,30` |
| `weight-conversion/Converter.py` | Built-ins only (`input`, `float`, `print`, `str.upper`) | Console I/O and unit comparison | `weight-conversion/Converter.py:1-9` |
| `slot-machine/slotmachine.py` | `random.choices` (Python 3.6+), f-strings (Python 3.6+), built-ins | Weighted reel sampling and formatted output | `slot-machine/slotmachine.py:1,33,83,111,115,120-121,127,132` |
| `folder-cleanup/cleanup.py` | `os` (`walk`, `path.join`, `path.getsize`, `remove`, `path.isdir`), f-strings (Python 3.6+) | Directory validation, recursive scan, size sum, permanent unlink | `folder-cleanup/cleanup.py:1,17-28,36-37,49` |
| `folder-cleanup/cleanup.py` | `shutil`, `pathlib.Path` (**unused**) | Imported but never referenced | `folder-cleanup/cleanup.py:2-3` |

## 6. Why It Is Built This Way

Source `README.md:3` at `19664b0d55c1` records one high-level reason: `"A collection of small Python projects built while learning."` No ADRs, commit explanations, or code comments record why specific design choices were made, including:

- Using `2.2` instead of `2.20462` in `weight-conversion/Converter.py:5,8` (no reason recorded).
- Sampling with replacement via `random.choices` in `slot-machine/slotmachine.py:33` instead of drawing without replacement from a finite reel pool (no reason recorded).
- Implementing permanent file deletion in `folder-cleanup/cleanup.py:26-28` while describing it as an `"Automatic file organizer by extension"` in source `README.md:12` at `19664b0d55c1` (no reason recorded).
- Leaving `shutil`, `pathlib.Path`, and `get_size()` unused in `folder-cleanup/cleanup.py:2-11` (no reason recorded).

## 7. Automated Tests and Manual Verification Scope

Zero automated tests exist in the repository. See [Change Guide](Change-guide.md) for the exact manual verification cases required before modifying any script.
