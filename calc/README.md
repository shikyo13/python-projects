# Calculator (`calc/calc.py`)

Single-run console arithmetic script (`calc/calc.py:1-30`). There is no `if __name__ == "__main__":` guard, so importing the module immediately blocks on `input()`.

## Execution Order and Branching

1. Reads and parses `first = float(input("First: "))` (`calc/calc.py:2`). Non-numeric input raises an unhandled `ValueError`.
2. Reads raw `operation = input("Operation (+, -, *, /): ")` (`calc/calc.py:5`). No whitespace stripping is applied, so `" + "` is treated as invalid.
3. Reads and parses `second = float(input("Second: "))` (`calc/calc.py:8`). Non-numeric input raises an unhandled `ValueError` even if `operation` at line `5` was invalid.
4. Evaluates `operation` in exact order: `+` (`12-13`), `-` (`14-15`), `*` (`16-17`), `/` (`18-23`), fallback `else` (`24-26`).
   - Inside `/` only, `second != 0` (`19`) guards against `0` and `-0.0`; zero prints `"Error: Division by zero is not allowed"` and sets `result = None` (`21-23`). Other operators (`+`, `-`, `*`) accept `0` as the second operand.
   - Any other operator prints `"Error: Invalid operation"` and sets `result = None` (`24-26`).
5. Checks `if result is not None:` (`29`) and prints `"Result:", result` (`30`). Valid numeric `0.0` prints normally; error branches suppress the `Result:` line.

## State and Failure Recovery

- **Dependencies**: Python built-ins only (`input`, `float`, `print`).
- **State**: Four module globals (`first`, `operation`, `second`, `result`) that remain bound on a successfully imported module; zero persistent storage.
- **Failures**: Unhandled `ValueError` on non-numeric floats (`2,8`) and unhandled `EOFError`/`KeyboardInterrupt` on EOF or `Ctrl+C`. Recovery is re-running `python calc/calc.py`; no state is lost.
