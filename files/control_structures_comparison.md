# Control Structures Mental Model: Shell vs. Python vs. C++

Keep the language boundary clean: **shell** uses **exit codes** (`0` = true/success, non-zero = false/failure), while **Python and C++** use **boolean `True`/`false`** directly (plus `until` is shell-only; Python and C++ use `while not ...` or `while (!...)`).

## Clean Mental Model

* **Shell (`if`, `while`, `until`):** Evaluates commands by **exit status** (`0` = satisfied, non-zero = not satisfied). `until` is the inverse of `while`.
* **Python and C++ (`if`, `while`):** Evaluates expressions as **boolean `True`/`false`** directly (no `until` keyword—negate the condition instead).
* **`for` across all three:** Iterates through a **list, collection, or numeric range/sequence** (including C-style counter loops like `for ((i=0; i<5; i++))` in Bash and `for (int i=0; i<5; ++i)` in C++).

## Quick Comparison Table

| Construct | Shell | Python | C++ |
| :--- | :--- | :--- | :--- |
| **Condition type** | Command exit code (`0` vs. non-zero) | Boolean (`True` / `False`) | Boolean (`true` / `false`) |
| **Conditional branch (`if`)** | `if cmd; then ... fi` | `if cond: ...` | `if (cond) { ... }` |
| **Loop while true** | `while cmd; do ... done` | `while cond: ...` | `while (cond) { ... }` |
| **Loop until true** | `until cmd; do ... done` | `while not cond: ...` | `while (!cond) { ... }` |
| **`for` loop** | List, `{1..5}`, or `((init; cond; step))` | `for x in seq:` / `range(...)` | Range-based or `for (init; cond; step)` |