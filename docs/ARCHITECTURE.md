# MOTTO: Architecture & Scope of Work Brief

## 1. Executive Summary & Strategic Context
**MOTTO** is a zero-dependency, pure C99 source-to-source translator that converts **Unified PIM Modula-2** source files (`.def` and `.mod`) into clean, human-readable **C99** headers (`.h`) and implementation files (`.c`).

Within the broader Modula-2 ecosystem roadmap, MOTTO serves a distinct, complementary role alongside the native **64-bit MOCKA/BEG -> M2 R10** compiler toolchain:

* **Preserving Modula-2 Literature & Legacy Code:** Provides a frictionless, zero-bootstrap way to compile and run classic examples from Niklaus Wirth's *Programming in Modula-2* (PIM2, PIM3, PIM4) and existing PIM codebases on any modern platform using a resident C99 compiler (`gcc`, `clang`, `tcc`, MSVC).
* **Automated Migration Pipeline:** Operates downstream of **`Delouser`**, **`Lomox`** (Local Module Extractor), and **`M2-Redux`**, which normalize legacy PIM2/3/4 dialects into Unified PIM before translation.
* **Zero-Dependency Sovereign Engineering:** Written strictly in standard C99 with zero external runtime, library, or build-script dependencies.

---

## 2. System Architecture

### 2.1 End-to-End Translation Pipeline

```text
  [Legacy PIM2/3/4 Source]
             |
             v  (Optional: --legacy mode)
   +-------------------+

   |  Delouser / Lomox |  (Hoists local modules, normalizes PIM quirks)
   |     M2-Redux      |
   +---------+---------+
             |  [Unified PIM .def / .mod]
             v
   +-------------------+

   |    m2t-lexer      |  (Interned strings, 0x hex, <* FFI *>, ?< ... >?)
   +---------+---------+
             |
             v
   +-------------------+

   |    m2t-parser     |  (Flat LL(1) recursive descent, precomputed resync sets)
   +---------+---------+
             |
             v
   +-------------------+

   |     m2t-ast       |  (Flexible-array AST nodes + S-expr / GraphViz writers)
   +---------+---------+
             |
             v
   +-------------------+

   |    m2t-symtab     |  (Lexical & qualified scopes, type checking, FFI binding)
   +---------+---------+
             |
             v
   +-------------------+

   |   m2t-codegen     |  (1:1 C99 emitter + clean identifier mapping)
   +---------+---------+
             |
             +--> [Module.h]  (from .def)
             +--> [Module.c]  (from .mod)
```

### 2.2 Auxiliary Zero-Dependency Tooling
To eliminate manual maintenance of parser lookahead tables without introducing scripting dependencies (such as Python or Perl):

1. **`LL1Check` (`MOCKA/utils`, Modula-2):** Shares `GllLexer`, `GllParser`, and `EbnfAst` with `SyntaxViz` to verify LL(1) disjointness across `m2-grammar.gll` and output a structured key-value table (JSON/Plist) of `FIRST`, `FOLLOW`, and `RESYNC` token bitmaps.
2. **`gen-tokensets` (`MOTTO/tools`, C99):** A lightweight C99 utility linking `m2t-tokenset` that reads the bitmap table and emits `m2t-production.h/.c` and `m2t-*-set-inits.h`.

### 2.3 Key Language & C99 Lowering Rules
* **Source Language (Unified PIM):**
  * *Retained:* Variant records, `LOOP`/`EXIT`, `FOR` loops, `SET OF` / `BITSET`, open array parameters (`ARRAY OF T`), strict `CARDINAL` vs. `INTEGER` type separation.
  * *Removed (handled by upstream `Lomox`/`M2-Redux`):* Local modules (`MODULE` inside blocks), `EXPORT` lists, `WITH` statements, module priorities, octal literals (`...B`), and `FLOAT`/`TRUNC` synonyms.
  * *Added:* Fixed-width types (`CARDINAL16/32/64`, `INTEGER16/32/64`), `0x` hex literals, `?< ... >?` disabled-code blocks, `<* FFI="C" *>` / `<* FFIDENT="..." *>` pragmas, and `SYSTEM` intrinsics (`CAST`, `SHL`, `SHR`, `BWAND`, `BWOR`, `BWXOR`, `BWNOT`).
* **C99 Target Mapping:**
  * **Identifier Mapping:** Human-readable `snake_case` / `MACRO_CASE` with module prefixes, C keyword collision escaping, and direct symbol passthrough via `FFIDENT`.
  * **Nested Procedures:** Hoisted to file-static C functions with a `_0XXXXX` scope suffix and an explicit activation-record backlink pointer when up-level variables are accessed.
  * **Semantic Preservation:** Safe lowering for signed floored `DIV`/`MOD`, open array `(T *ptr, size_t high)` parameter pairs, `SET` bitmasks, and idempotent module initialization guards.

---

## 3. Current Repository Inventory & State

| Directory | Status | Notes |
| :--- | :--- | :--- |
| **`grammar/`** | **90% Ready** | `m2-grammar.gll` is structured and clean; requires pruning of PIM2 `EXPORT`, `FOREIGN`, `WITH`, `moduleDeclaration`, `modulePriority`, and octal literals, plus minor syntax fixes. |
| **`src/lib/`** | **Complete (Minor Rot)** | `cstring`, `fifo`, `filesys`, `intstr`, `io`, `pathnames` are self-contained. Minor logic fixes required in `m2-unique-string.c` and `cstring.c`. |
| **`src/ast/`** | **Complete (Needs Pruning)** | `m2-ast`, `m2-ast-nodetype`, `m2-astwriter` (S-expr), `m2-ast-print`, and `m2-ast-draw` are implemented. Requires removing R10/dropped PIM node types, fixing table/macro offsets, and adding symbol/location annotation fields. |
| **`src/imp/`** | **95% Ready** | `m2t-lexer.c`, `m2t-parser.c` (~5,000 LOC), `m2t-token.c`, `m2t-tokenset.c`, and `m2t-option-flags.c` are written in flat LL(1) style. Requires pruning dropped productions and fixing minor rot. |
| **`src/unsorted/` & `src/imp/unsorted/`** | **Needs Consolidation** | Contains `m2c.c` (CLI driver), `m2-filereader.c`, `m2-error.h/.c`, `m2-production.h/.c`, `m2-resync-sets.h/.c`, `m2-dotwriter.h/.c`, and `m2-symtab.h/.c`. Needs renaming to `m2t-*` and integration. |
| **`m2t-symtab`** | **Scaffold Only** | Lexical hash-chained scope stack exists; needs module-qualified lookup, pervasive/`SYSTEM` predeclared scopes, read-only import enforcement, and FFI/mapped-name attributes. |
| **`m2t-codegen`** | **Not Started (0%)** | Clean slate; ready to be built directly on top of the verified AST and existing identifier-mapping library. |

---

## 4. Scope of Work & Execution Plan (4 to 6 Weeks / ~160–240 Hours)

### Phase 1: Grammar Pruning & Set-Generation Tooling
* **Duration:** ~1 Week (35–45 hours)
* **Deliverables:**
  * Implement `LL1Check` in 64-bit MOCKA (reusing `SyntaxViz`'s `GllLexer`, `GllParser`, and `EbnfAst`) to validate LL(1) conditions and output token bitmaps.
  * Prune `grammar/m2-grammar.gll` to Unified PIM and verify zero LL(1) conflicts.
  * Write `tools/gen-tokensets.c` in C99 to emit `m2t-production.h/.c` and `m2t-*-set-inits.h`.

### Phase 2: Repository Consolidation, Pruning & Clean Build
* **Duration:** ~1 Week (40–50 hours)
* **Deliverables:**
  * Move and rename `src/unsorted` and `src/imp/unsorted` files into the unified `m2t-*` structure.
  * Repair known C99 rot in `src/lib` (`m2-unique-string.c`, `cstring.c`), `src/imp/m2t-tokenset.c`, and `src/ast/*`.
  * Prune dropped PIM/R10 rules (`WITH`, `EXPORT`, `FOREIGN`, local modules, extensible/variable-size records, `ARGLIST`, `CONST` params) from `m2t-lexer`, `m2t-parser`, and `m2-ast-nodetype`.
  * Achieve a warning-free C99 build capable of parsing Unified PIM files and emitting S-expression (`m2t-astwriter`) and GraphViz (`m2t-dotwriter`) AST outputs.

### Phase 3: Symbol Table & Semantic Analysis Pass
* **Duration:** ~1 Week (40 hours)
* **Deliverables:**
  * Upgrade `m2t-symtab` to use interned `m2t_string_t` keys, cross-module symbol tables (`IMPORT` / `FROM ... IMPORT`), and AST node type/symbol annotations.
  * Populate pervasive and `SYSTEM` scopes (fixed-width integers/cardinals, `CAST`, `SHL`, `SHR`, `BWAND`, `BWOR`, `BWXOR`, `BWNOT`, standard intrinsics).
  * Implement semantic validation: type compatibility, read-only enforcement on imported variables, `FOR`-loop control variable rules, and `<* FFI *>` / `<* FFIDENT *>` pragma binding.

### Phase 4: C99 Code Generator & Minimal Runtime
* **Duration:** ~1.5 to 2 Weeks (50–70 hours)
* **Deliverables:**
  * Implement `m2t-codegen.h/.c` to emit `.h` interfaces from `.def` modules and `.c` implementations from `.mod` modules.
  * Integrate the clean identifier-mapping library (`snake_case`/`MACRO_CASE`, `FFIDENT` overrides, `_0XXXXX` local procedure suffix + activation backlink pointer).
  * Implement lowering for open arrays, `SET` bitmasks, signed floored `DIV`/`MOD`, and module initialization guards, backed by a minimal `m2t-runtime.h`.

### Phase 5: Verification, Literature Suite & Documentation
* **Duration:** ~0.5 to 1 Week (20–35 hours)
* **Deliverables:**
  * Compile and run a regression suite of Niklaus Wirth's PIM2/3/4 book examples (both direct Unified PIM and via `Delouser` / `Lomox` / `M2-Redux`) using `gcc`, `clang`, and `tcc`.
  * Update remaining `MOTTO` wiki pages (*Identifier Mapping*, *Compiler Options*, *Syntax Diagrams*) to match the completed implementation.

---

## 5. Out of Scope (Deferred / External)
* **Legacy PIM2/3/4 Dialect Normalization:** Handled externally by `Delouser`, `Lomox`, and `M2-Redux` (invoked by `MOTTO` when `--legacy` is passed).
* **M2 R10 Systems Features:** Coroutines (`NEWPROCESS`/`TRANSFER`), atomic operations, and inline assembly (`CODE`/`CLOBBER`) remain exclusive to the native **64-bit MOCKA/BEG** toolchain.
* **Alternative Backends (e.g., MIR JIT):** Potential future extension once the C99 backend is complete and verified.
