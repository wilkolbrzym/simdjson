# Machine 2 - Night audit report - wave 1

Machine 2: Stage 1 and SIMD kernels. Wave 1 window: 13:40-14:25 UTC, 2026-12-31.
Baseline: upstream `origin/master` at `7ed5fb4`. Static audit plus standalone C++ repros linked
against a precompiled `src/simdjson.cpp`; no repository files were modified and no full CMake
builds were run.

Agents were split into 7 disjoint slices:

1. Generic stage 1: `src/generic/stage1` structural indexer, block reader, UTF-8 validators,
   `find_next_document_index.h`, `json_character_block.h`, `dom_parser_implementation.h`.
2. Haswell and Icelake kernels.
3. Westmere and Fallback kernels.
4. ARM64 kernel.
5. PPC64, LSX, LASX and RVV-VLS kernels.
6. Implementation detection, dispatch and portability.
7. Stage 1 scanners, escape scanner, comment stripper, minifier and `jsonformatutils.h`.

## Findings

### M2-W1-01: Disabling LASX or RVV-VLS explicitly leaves `CAN_ALWAYS_RUN_*` set and selects an uncompiled kernel (P2, build/dispatch)

Machine 2 wave 1, agent 6.

- **Location:** `include/simdjson/implementation_detection.h:105-123`
  (`SIMDJSON_CAN_ALWAYS_RUN_LASX`, `SIMDJSON_IMPLEMENTATION_LASX`,
  `SIMDJSON_CAN_ALWAYS_RUN_RVV_VLS`, `SIMDJSON_IMPLEMENTATION_RVV_VLS`).
- **Root cause:** `SIMDJSON_CAN_ALWAYS_RUN_LASX` is defined as `(SIMDJSON_IS_LASX)` and
  `SIMDJSON_CAN_ALWAYS_RUN_RVV_VLS` is defined as `SIMDJSON_IS_RVV_VLS`, without ANDing with the
  corresponding `SIMDJSON_IMPLEMENTATION_*` macro. The macro is also defined before the
  `#ifndef SIMDJSON_IMPLEMENTATION_RVV_VLS` default in the RVV case.
- **Trigger:** On LoongArch64 with `-mlasx`, compile with `-DSIMDJSON_IMPLEMENTATION_LASX=0`.
  On RISC-V with fixed VLEN in [128, 512], compile with `-DSIMDJSON_IMPLEMENTATION_RVV_VLS=0`.
  Preprocessor simulation on this machine gives:
  - LASX with explicit `-DSIMDJSON_IMPLEMENTATION_LASX=0`:
    `IMPLEMENTATION_LASX=0`, `CAN_ALWAYS_RUN_LASX=1`, `IMPLEMENTATION_LSX=0`,
    `IMPLEMENTATION_FALLBACK=0`, `BUILTIN_IMPLEMENTATION=lasx`.
  - RVV-VLS with explicit `-DSIMDJSON_IMPLEMENTATION_RVV_VLS=0`:
    `IMPLEMENTATION_RVV_VLS=0`, `CAN_ALWAYS_RUN_RVV_VLS=1`, `IMPLEMENTATION_FALLBACK=0`,
    `BUILTIN_IMPLEMENTATION=rvv_vls`.
  In both cases no kernel is compiled, LSX/fallback is disabled, and public headers instantiate the
  disabled builtin kernel, producing undefined references at link time. If linked, the builtin
  lookup returns null and `builtin_implementation()` asserts.
  Note: the default `-mlasx` build is fine. `portability.h:62-107` disables LASX runtime dispatch
  only in the `__loongarch_sx && !__loongarch_asx` branch; with `-mlasx`,
  `SIMDJSON_IMPLEMENTATION_LASX` is not forced to 0 and the default resolves to `SIMDJSON_IS_LSX`.
- **Suggested fix:** define
  `SIMDJSON_CAN_ALWAYS_RUN_LASX (SIMDJSON_IMPLEMENTATION_LASX && SIMDJSON_IS_LASX)` and
  `SIMDJSON_CAN_ALWAYS_RUN_RVV_VLS (SIMDJSON_IMPLEMENTATION_RVV_VLS && SIMDJSON_IS_RVV_VLS)`,
  moving the latter definition after the `SIMDJSON_IMPLEMENTATION_RVV_VLS` default. Add a
  preprocessor test that overrides each implementation macro to 0 and verifies at least one
  implementation remains enabled.
- **Confidence:** high on macro state and consequences.

### M2-W1-02: Fallback stage 1 validates UTF-8 only inside strings (P3, error-code divergence)

Machine 2 wave 1, agent 3.

- **Location:** `src/fallback.cpp:247-307` (string validation vs primitive scan branch).
- **Root cause:** the fallback scanner calls `validate_utf8_character` only from `validate_string`.
  High-bit bytes outside strings are absorbed into a primitive token and fail later in stage 2
  with a token-specific error instead of `UTF8_ERROR`.
- **Confirmed repro:** same standalone program built against `7ed5fb4`, run with
  `SIMDJSON_FORCE_IMPLEMENTATION=haswell` and `SIMDJSON_FORCE_IMPLEMENTATION=fallback`, parsing
  inputs with `dom::parser::parse`:
  - `123\xFF`: haswell `UTF8_ERROR`, fallback `NUMBER_ERROR`.
  - `true\xFF`: haswell `UTF8_ERROR`, fallback `T_ATOM_ERROR`.
  - `{"a":"\xFF"}`: both `UTF8_ERROR` (inside a string is validated).
- **Related prior report:** `audit-issues/p1-09-fallback-utf8.md` targets the atom-prefix probe.
  This repro shows the same root cause affects numeric and other non-string primitives, so a fix
  limited to atom terminators would leave the divergence. Fix the primitive branch to segment at
  `>= 0x80` and validate UTF-8 in fallback stage 1, then add numeric and atom cases to the
  fallback-vs-SIMD error-code test.
- **Confidence:** high; reproduced.

### M2-W1-03: Westmere implementation mask omits POPCNT although the kernel emits `popcnt` (P3, latent #UD)

Machine 2 wave 1, agent 3.

- **Location:** `include/simdjson/westmere/implementation.h:19`,
  `include/simdjson/westmere/begin.h:6`, `include/simdjson/westmere/bitmanipulation.h:59-61`.
- **Root cause:** the implementation advertises `SSE42 | PCLMULQDQ`, while the target region is
  `"sse4.2,pclmul,popcnt"` and `count_ones` calls `_popcnt64`. No `POPCNT` bit exists in
  `internal/instruction_set.h`, so runtime selection can choose westmere on a CPU or hypervisor
  that exposes SSE4.2 and PCLMULQDQ but masks POPCNT, executing an illegal instruction.
  This is the westmere instance of the haswell contract gap already listed in
  `audit-issues/p2-15-simd8x64-contracts.md`; westmere was not included there.
- **Suggested fix:** add a POPCNT requirement to the implementation mask (or drop `popcnt` from
  the target region and use a portable popcount). No current CPU with SSE4.2 + PCLMULQDQ is known
  to lack POPCNT, so this is a latent contract issue.
- **Confidence:** medium-high on source; not reproducible on current hardware.

## Internal-only observations (not documented public API)

- `include/simdjson/internal/jsonformatutils.h:48-53` (`escape_json_string`) saves and restores
  `std::ostream::flags()` but not `fill()`, leaving `setfill('0')` on the caller stream after a
  control character. The only caller is `@private` `dom::document::dump_raw_tape` /
  `dom::element::dump_raw_tape` (`include/simdjson/dom/document-inl.h:108`). Standalone repro
  parsed `{"a":"\u0001"}`, called `dump_raw_tape`, then `os << std::setw(5) << 42`, and got
  `00042` with `os.fill() == '0'`. Save and restore `out.fill()`.
- `include/simdjson/lasx/simd.h:75-78` `simd8<bool>::to_bitmask` shifts a signed `int` result of
  `__lasx_xvpickve2gr_w` left by 16; a high bit in the upper half yields signed overflow UB.
  No caller of `simd8<bool>::to_bitmask` was found in generic stage 1 code (generic code uses
  `simd8x64<bool>::to_bitmask`, which has a separate LASX implementation), so it is not reachable
  through the public API.

## Rejected after verification

- ARM64 `count_ones` perf note (`include/simdjson/arm64/bitmanipulation.h:60-69`): a clang 18
  cross-compile for `aarch64-linux-gnu -mcpu=cortex-a53 -O2` lowers `__builtin_popcountll` to
  `fmov / cnt v0.8b / uaddlv / fmov`, the same 4-instruction AdvSIMD sequence as the MSVC branch.
  The claim that baseline AArch64 builds cannot emit it does not hold for clang. GCC cross-check
  was not available; no finding reported.
- Fallback `minify` missing UTF-8 validation: tested with the same standalone program. Both
  haswell and fallback return `SUCCESS` for invalid UTF-8 in `minify`, and `minify.h` documents
  that it does not validate input. No cross-backend divergence.

## Open leads and not fully cleared (continuing in wave 2)

- Icelake custom UTF-8 checker (`src/icelake.cpp:43-94`) was only partially inspected; its
  ternary-logic masks and `second_bounds` permutation still need differential validation against
  the generic UTF-8 validator.
- RVV-VLS kernel (`include/simdjson/rvv-vls/*`, `src/rvv-vls.cpp`) was not audited in wave 1.
  LSX/LASX `src/*.cpp` wrappers and parts of the LSX/LASX bitmanipulation/stringparsing headers
  remain to be read; LASX `base8::prev<N>` semantics are unverified without LoongArch docs/QEMU.
- Westmere/Fallback JSON-sequence quote state machine and `structural_indexes` sentinel margin
  were only partially reviewed.
- Generic stage 1 leads: `get_remainder_unpadded` combined with backend `load_partial` over-read
  checks for unpadded `validate_utf8`/`minify`; stale checker state across skipped ASCII runs
  (`SIMDJSON_UTF8_SKIP_ASCII_RUNS`); comma-delimited / json-sequence partial sentinel combinations
  after an unclosed string. None had a repro before the cutoff.

## Examined and found clean (summary)

- Generic stage 1: `buf_block_reader` padding/index math, structural indexer small paths and
  sentinel writes, UTF-8 lookup tables and validator loop bounds, `find_next_document_index`
  compaction bounds, `json_character_block`, and stage 1 include glue.
- Haswell/Icelake: byte compares, `prev`, shifts, `get_bit`, compress tables and write extents,
  `prefix_xor`, string parsing masks, classify tables, `bit_indexer::write`, dispatch glue.
- Westmere/Fallback: `simd8`/`simd8x64` masks and compress extents, `load_partial_16`,
  `prefix_xor`, classify tables, fallback SWAR predicates, `validate_utf8_character` bounds,
  fallback `validate_utf8` fast path and minifier state.
- ARM64: `to_bitmask`, `compress`/`compress_halves` offsets, `load_partial` fast path,
  `must_be_2_3_continuation`, `classify`, `bit_indexer::write`, `stringparsing_defs.h`.
- PPC64/LSX/LASX: `prev`, compress offsets, `to_bitmask`, `load_partial`, classify, bitmask and
  bitmanipulation helpers; LASX unaligned store from p1-08 is already fixed at `7ed5fb4`.
- Dispatch: runtime ISA detection (x86 CPUID/XGETBV, ARM64 HWCAP SVE/SVE2, LoongArch auxv, PPC64,
  RISC-V, Windows), implementation list order, single-implementation path, `SIMDJSON_FORCE_IMPLEMENTATION`,
  `atomic_ptr`, `builtin/*`, `compiler_check.h`, `common_defs.h`.
- Scanners/minifier: `json_scanner`, `json_string_scanner`, `json_escape_scanner`, comment scanner
  and stripper, `json_minifier`, `json_escape.h` SIMD finders and tail masks.
