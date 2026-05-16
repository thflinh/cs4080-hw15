# CS4080 HW15 — Chapter 30 (Crafting Interpreters / clox)

This submission extends the `craftinginterpreters/c` tree with (1) optional computed-goto bytecode dispatch and (2) small string optimization on the struct/tag-based `Value` representation.

## Build

From the **`craftinginterpreters`** directory (Linux/macOS with `make` and a GCC-compatible C compiler):

```bash
make clean
make clox
```

Default interpreter loop uses a `switch`. For direct threading (GCC/Clang extension):

```bash
make clean
make clox COMPUTED_GOTO=1
```

The repo copies the binary to `craftinginterpreters/clox` for convenience.

On Windows, use the same commands in MSYS2, WSL, or any environment where `make` and GCC/Clang are installed (this workspace did not have `make`/`gcc` on `PATH`).

## Run sanity check and benchmarks

```bash
./clox c/test.lox
./clox c/benchmark_counter.lox
./clox c/benchmark_small_string.lox
./clox c/benchmark_concat.lox
```

## Challenge 1 — Computed goto dispatch

**Change:** In `vm.c`, when `COMPUTED_GOTO` is defined *and* the compiler is GCC or Clang, the interpreter uses a label array and `goto *dispatchTable[opcode]` (`USE_COMPUTED_GOTO`). Otherwise the original `switch` dispatch is used.

**Why:** The main VM loop is a hotspot; direct threading avoids central dispatch overhead on compilers that support it.

**How to test:** Build without and with `COMPUTED_GOTO=1`, run `c/benchmark_counter.lox` repeatedly, compare printed times.

**Result (author environment):** Build/benchmark numbers were not recorded here because no C toolchain was available in the automated environment. On a typical Linux box with `-O3`, computed goto often modestly improves tight bytecode loops; exact results depend on CPU and compiler.

## Challenge 2 — Small string optimization

**Change:**

- `common.h`: `NAN_BOXING` is undefined in the trailing “omit” section so the implementation uses the tagged struct `Value`.
- `value.h` / `value.c`: `VAL_SMALL_STRING` with up to 7 bytes inlined, helpers `makeSmallString`, `makeStringValue`, `valueIsStringLike`, `stringValueLength`, `stringValueWriteInto`, `printValue` / `valuesEqual` updated (including cross-form string equality).
- `compiler.c`: string *literals* use `makeStringValue` (short literals avoid `ObjString`).
- Identifiers and all table-key paths still use `ObjString` via `copyString` / `identifierConstant`; `vm.c` uses `valueToObjStringKey(READ_CONSTANT())` so any small string used where `READ_STRING()` applies is promoted to `ObjString` for `Table` keys.
- `vm.c` `concatenate()` keeps results inline when total length ≤ 7.

**Why:** Very short strings are common; avoiding heap object overhead reduces allocation and GC pressure.

**How to test:** Compare `benchmark_small_string.lox` and `benchmark_concat.lox` before vs after; fewer `ObjString` allocations for one- and two-character literals and concatenations when results stay ≤ 7 characters.

## Challenge 3 — Reflection

What helped most was the book’s step-by-step construction of the VM tied to a single running interpreter: each feature had a clear place in the pipeline, and the staged diffs made it possible to see how compiler output and VM behavior stayed aligned.

The hardest parts were keeping many small coordinated rules correct (e.g. when a value is a table key vs a plain value) and reasoning about GC safepoints whenever the string representation splits between inline and heap forms.

I learn best when a concept is stated plainly, then traced through concrete code with a minimal reproducible example (a tiny `.lox` file) to validate assumptions.

## Git remote / submission

Per assignment instructions, point the cloned repo’s `origin` at your homework remote (for example `https://github.com/thflinh/cs4080-hw15.git`) from the repository you intend to push.

**Commits:** Create commits only if your course requires it; suggested messages from the handout:

- `Optimize VM dispatch` (computed-goto work)
- `Add small string value optimization`
- `Complete Chapter 30 challenges`
