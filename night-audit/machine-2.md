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

---

# Machine 2 - Night audit report - wave 2

Machine 2: Stage 1 and SIMD kernels. Wave 2 window: 14:35-15:25 UTC, 2026-12-31.
Baseline: upstream `origin/master` at `7ed5fb4`. Static audit plus differential tests against the
prebuilt objects (`/tmp/audit-m2/simdjson.o`, `/tmp/audit-m2/simdjson_asan.o`); no repository files
were modified and no full CMake builds were run.

Agents were split into 7 slices: (1) RVV-VLS kernel, (2) LSX/LASX remaining files, (3) deeper
Westmere/Fallback, (4) Icelake custom UTF-8 checker, (5) streaming/multi-document differential,
(6) dispatch/implementation macro matrix, (7) cross-backend `load_partial` contracts and performance.
The LSX/LASX agent stalled and was stopped; its slice continued in wave 3.

## Findings

### M2-W2-01: Icelake implementation mask omits POPCNT and LZCNT (P3, latent #UD)

Machine 2 wave 2, agent 7.

- **Location:** `include/simdjson/icelake/implementation.h:19-23`,
  `include/simdjson/icelake/begin.h:7`,
  `include/simdjson/icelake/bitmanipulation.h:41,47,51`.
- **Root cause:** the icelake implementation advertises AVX2, PCLMULQDQ, BMI1, BMI2 and the required
  AVX512 bits, but not POPCNT or LZCNT. Its target region enables `lzcnt,popcnt`, and
  `leading_zeroes`/`count_ones` call `_lzcnt_u64` and `_popcnt64`/`__popcnt64`. The instruction set
  enum has no POPCNT/LZCNT entries and runtime detection never records them, so a CPU or hypervisor
  exposing the AVX512 bits without POPCNT/LZCNT would select icelake and execute an illegal
  instruction. This is the icelake instance of the same contract class as haswell
  (`audit-issues/p2-15-simd8x64-contracts.md`, item 3) and westmere (`M2-W1-03` in issue #6).
- **Suggested fix:** add POPCNT/LZCNT requirement and detection bits consistently for
  westmere/haswell/icelake, or remove `popcnt,lzcnt` from the target regions and use portable
  operations. All real AVX512 CPUs have both instructions, so this is a latent contract gap.
- **Confidence:** high on source mismatch; not reproducible on current hardware.

## Verification and rejected candidates

- **Icelake custom UTF-8 checker statically cleared** (agent 4): lane-level derivation of
  `src/icelake.cpp:27-94` matched the generic lookup4 validator. `prev<1/2/3>` cross-block lane
  construction is correct; `0xfe` computes the expected-continuation predicate; `0x6a` flags
  continuation mismatches; `0xea` combines mismatch and delta/lead checks; all 64 low-6-bit groups
  of `second_bounds` cover overlong, surrogate, >U+10FFFF and invalid-lead cases; `incomplete_bounds`
  flags exactly incomplete leads at the last three lanes; ASCII fast path and stale previous block
  are safe because `prev_incomplete` is sticky when it has a high bit. No AVX-512 hardware was
  available for execution.
- **Runtime differential for available backends** (main agent, standalone probe): `validate_utf8`
  on exhaustive 0/1/2-byte inputs, sampled 3-byte inputs and 200,000 random inputs of length 0..64
  gave identical validity counts for haswell, westmere and fallback (198651/7806 on the fixed
  corpus). DOM `parse` error-code distributions were identical between haswell and westmere.
  Fallback differed only in the already-reported UTF-8 non-string error classification
  (`M2-W1-02`). Haswell and westmere error distributions matched exactly over the same corpus.
- **LSX/LASX `load_partial` alignment issue** (agent 7): `uint8_t block[16/32]` passed to aligned
  `__lsx_vld`/`__lasx_xvld` is already listed in `audit-issues/p2-14-stage1-contracts.md`
  (item 3 and proposed change "Add `alignas(16/32)`"), so it is not a new finding.
- **`load_partial` over-read contract** (agent 7): under `get_remainder_unpadded`
  (`src/generic/stage1/buf_block_reader.h:117-133`), no backend reads outside `[ptr, ptr+n)` for
  `n < width`. ARM64's 16-byte window and 32-byte `shift_tail_mask` indices are in bounds; haswell
  and westmere have the same guarded window; icelake uses a masked load with `n < 64`; LSX, LASX,
  PPC64 and RVV copy exactly `n` bytes with `memcpy`.
- **Fallback `minify` UTF-8 behavior**: haswell and fallback both return `SUCCESS` for invalid
  UTF-8 and `minify.h` documents that it does not validate input; no divergence (already noted in
  wave 1).

## Open leads and not-cleared items (wave 3)

- RVV-VLS (`include/simdjson/rvv-vls/*`, `src/rvv-vls.cpp`) was only partially audited. Open
  candidates: signed `simd8<int8_t>::lookup_16` index conversion
  (`rvv-vls/simd.h:298-302`); integer-to-mask `compress` construction under tail-agnostic policies
  (`rvv-vls/simd.h:209-219,361-373`); VLEN=1024 CI workflow vs the `[128,512]` gate in
  `portability.h:58-59`. None confirmed.
- LSX/LASX remaining headers and `src/lsx.cpp`/`src/lasx.cpp` were not cleared after the wave-2
  agent stalled; assigned to a fresh wave-3 agent.
- Fallback JSON-sequence conditional quote compaction (`src/fallback.cpp:241-244,308-315`):
  `touching_quotes &= ~QUOTE_AFTER_RS` may leave quote indexes after RS scalars; needs
  fallback-vs-SIMD `parse_many(..., json_sequence)` probes (`\x1etrue\x1e"a"`, escaped RS,
  consecutive RS). Fallback vs SIMD `strip_comments` UTF-8 behavior was not compared.
- Streaming/multi-document differential matrix (formats, batch sizes 1..64, partial sentinel after
  unclosed string, truncated UTF-8 at boundaries) was planned but not executed in wave 2; wave-1
  lead L3 remains unverified.
- Dispatch remains partly unread this wave: `dependencies/CMakeLists.txt`,
  `src/implementation.cpp`, `src/simdjson.cpp`, implementation headers, `cmake/implementation-flags.cmake`
  and the executable override matrix. Leads to confirm: LoongArch `HWCAP_LOONGARCH_LSX/LASX`
  constants lack local fallbacks (`src/internal/isadetection.h:58-60,303,306`);
  `SIMDJSON_CAN_ALWAYS_RUN_LSX` omits `SIMDJSON_IS_LSX`
  (`implementation_detection.h:118`); PPC64 macro detection uses `__PPC64__` in
  `isadetection.h:77` while `portability.h:108` also accepts `_M_PPC64`.
- `SIMDJSON_UTF8_SKIP_ASCII_RUNS` stale `prev_input_block` after ASCII runs was re-reasoned as safe
  (same sticky-error argument as the generic checker) but not differential-tested with the macro
  on/off. PPC64 `vec_vsx_ld` in `ppc64/simd.h:133-135` is a VSX intrinsic while detection advertises
  only ALTIVEC; alignment/feature contract unverified.

## Performance observations (no measured claim yet)

No benchmark was completed in wave 2. Source-level candidates recorded for wave 3 measurement:
- LSX/LASX/PPC64/RVV `load_partial` uses stack `memset` + variable `memcpy` + vector load on every
  remainder block; sharing `internal::load_small_words` or an overlapping-load scheme may reduce
  tail cost for short inputs (alignment must be fixed first per p2-14).
- Haswell GCC target region omits `bmi2` while the implementation requires it; enabling it only if a
  measured gain exists is a follow-up.
- `get_remainder_unpadded` stores a splat 0x20 into every unfilled tail word once per call; not a
  hot-loop issue.

## Examined and found clean (wave 2 summary)

- RVV-VLS partial: `bitmanipulation.h`, `bitmask.h`, `load_partial`, `prev<N>`, `to_bitmask`,
  string/number parsing defs, `src/rvv-vls.cpp` classify and wrappers.
- Westmere/Fallback deeper: `structural_indexes` sentinel margin (`roundup+9` covers max write),
  `validate_utf8_character` bounds and truncated-sequence handling, touching-quote helpers, scan
  error precedence, `json_comment_scanner` state machine, `strip_comments` padding/overlap,
  fallback `minify` fast-path masking, fallback `validate_utf8` fast path.
- Icelake custom UTF-8 checker (static proof), `icelake/simd.h` `prev<N>` and single-chunk layout.
- Dispatch macro walks for x86/ARM64/PPC64/LoongArch/RISC-V/32-bit overrides; no new broken override
  combination beyond `M2-W1-01`.
- Cross-backend `load_partial` over-read contract (see above); target feature summary: ARM64
  baseline NEON, LSX/LASX per target, RVV fixed VLEN, plus the icelake mask gap in `M2-W2-01`.

---

# Machine 2 - Night audit report - wave 3

Machine 2: Stage 1 and SIMD kernels. Wave 3 window: 15:17-16:05 UTC, 2026-12-31.
Baseline: upstream `origin/master` at `7ed5fb4`. Static audit, preprocessor simulation, object
disassembly and standalone ASan/UBSan probes; no repository files were modified and no full CMake
builds were run. Several agents hit their cutoffs before executing their harnesses; those tests
continue in wave 4 and are listed as not cleared.

Agents were split into: (A) performance measurements, (B) ASan boundary/contract tests,
(C) x86 codegen and feature-mask audit, (D) dispatch/non-x86 codegen completion,
(E) wave-2 finding verification, (F) RVV-VLS completion, (G) randomized differential fuzzing,
(H) LSX/LASX completion. Agent H stalled and was stopped; its slice continued in wave 4.

## Findings

### M2-W3-01: LoongArch HWCAP_LOONGARCH_LSX/LASX constants have no local fallback (P3, portability)

Machine 2 wave 3, agent D.

- **Location:** `src/internal/isadetection.h:57-60,303,306`.
- **Root cause:** the LoongArch Linux branch includes `<sys/auxv.h>` and uses
  `HWCAP_LOONGARCH_LSX` and `HWCAP_LOONGARCH_LASX` directly. The ARM64 branch in the same file
  (`isadetection.h:85-98`) defines local fallbacks for `AT_HWCAP2`, `HWCAP_SVE` and `HWCAP2_SVE2`
  because older/musl headers may not provide them; AGENTS.md explicitly requires local fallbacks
  for CPU feature constants read from `<sys/auxv.h>`. Toolchains whose `<sys/auxv.h>` does not
  transitively include the LoongArch HWCAP bits fail to compile.
- **Values:** local kernel UAPI header
  `/usr/src/linux-headers-6.8.0-147/arch/loongarch/include/uapi/asm/hwcap.h` defines
  `HWCAP_LOONGARCH_LSX (1 << 4)` and `HWCAP_LOONGARCH_LASX (1 << 5)`. (The wave-2 note suggesting
  bits 11/12 was wrong; bits 11/12 are LBT_ARM/LBT_MIPS.)
- **Suggested fix:** add `#ifndef HWCAP_LOONGARCH_LSX` / `#ifndef HWCAP_LOONGARCH_LASX`
  fallbacks with `(1 << 4)` / `(1 << 5)` in the LoongArch block.
- **Confidence:** high on source; no LoongArch sysroot available to reproduce a compile failure.

### M2-W3-02: PPC64 macro mismatch between portability and isadetection (P3, latent portability)

Machine 2 wave 3, agent D.

- **Location:** `include/simdjson/portability.h:108` vs `src/internal/isadetection.h:77`.
- **Root cause:** `portability.h` recognizes `__PPC64__ || _M_PPC64`; `isadetection.h` tests only
  `__PPC64__`. A compiler defining only `_M_PPC64` would enable the PPC64 kernel and select it as
  the builtin (and disable fallback) at compile time while runtime `detect_supported_architectures()`
  falls through to the generic `DEFAULT` branch, leaving `supported_by_runtime_system()` false and
  inconsistent with the single-implementation fast path. Clang 18 ppc64/ppc64le targets define
  `__PPC64__`, so ordinary GCC/Clang are unaffected; this is a latent consistency defect.
- **Suggested fix:** include `defined(_M_PPC64)` in `src/internal/isadetection.h:77` (or drop it
  everywhere).
- **Confidence:** high on source mismatch; no compiler producing only `_M_PPC64` available.

### M2-W3-03: PPC64 kernel uses VSX/POWER8 intrinsics while advertising only ALTIVEC (P3, feature contract)

Machine 2 wave 3, agents D and 7.

- **Location:** `include/simdjson/ppc64/simd.h:108-120,133-135,143-145,199-203`
  (`vec_vsx_ld`, `vec_vsx_st`, `vec_vbpermq`), `include/simdjson/ppc64/implementation.h:17-18`,
  `src/internal/isadetection.h:77`.
- **Root cause:** `ppc64::implementation` requires only `instruction_set::ALTIVEC` and runtime
  detection sets only `ALTIVEC`, while the kernel emits VSX/POWER8 intrinsics. Compile-time gating
  (`portability.h:110` requires `__ALTIVEC__ && __POWER8_VECTOR__`) currently prevents compiling
  the kernel for a non-POWER8 target, so safety relies on the compile-time contract; the runtime
  `required_instruction_sets()`/`supported_by_runtime_system()` metadata under-reports the actual
  requirement.
- **Suggested fix:** add a VSX/POWER8 requirement bit (or document and enforce the compile-time
  POWER8 contract as the requirement).
- **Confidence:** high on source; no POWER hardware available.

### M2-W3-04: `minify` reports different `dst_len` on `UNCLOSED_STRING` between SIMD and fallback (P3, output contract divergence)

Machine 2 wave 3, agent B; reproduced by the coordinator.

- **Location:** `src/generic/stage1/json_minifier.h:47-52` vs `src/fallback.cpp:525-580`.
- **Root cause:** on scanner error, SIMD `json_minifier::finish` sets `dst_len = 0` and returns
  the error, while fallback sets `dst_len = pos` (bytes written so far) before returning
  `UNCLOSED_STRING`. `include/simdjson/minify.h` documents `dst_len` as an output but does not
  define its value on error.
- **Repro:** standalone probe linked against the prebuilt object, input `{"a":"unterminated`
  (length 18): haswell and westmere return `UNCLOSED_STRING` with `dst_len = 0`; fallback returns
  `UNCLOSED_STRING` with `dst_len = 18` and the copied prefix in `dst`.
- **Suggested fix:** define `dst_len` on error in `minify.h` and make both paths agree (either
  always zero on error or always report bytes written).
- **Confidence:** high; reproduced.

### M2-W3-05: `minify` buffer-size contract comments disagree; writes stay within `len` (P4, docs/contract)

Machine 2 wave 3, agent B; verified by the coordinator.

- **Location:** `include/simdjson/minify.h:21-23` says `dst` must be allocated up to `len` bytes;
  `include/simdjson/implementation.h:116-119` says `len + SIMDJSON_PADDING`.
- **Evidence:** ASan/UBSan probe allocated exact `len`-byte `malloc` buffers for both `buf` and
  `dst` and ran `minify` for lengths 60..135 on haswell, westmere and fallback: no ASan report and
  output length equal to input length for valid docs. The internal comment over-specifies the
  requirement; public API behavior matches `len`.
- **Suggested fix:** align the two comments (keep `len` for the public contract if no path writes
  padding).

### M2-W3-06: Icelake implementation mask over-requires AVX512CD and BMI2 (P4, contract/perf note)

Machine 2 wave 3, agent C.

- **Location:** `include/simdjson/icelake/implementation.h:19-23`,
  `include/simdjson/icelake/begin.h:7`.
- **Evidence:** disassembly of the GCC 13.3 `-O3` object shows zero BMI2 instructions
  (`shlx/shrx/sarx/bzhi/mulx/pext/pdep/rorx`) and zero AVX512CD-only instructions
  (`vplzcntd/vpconflictd`) in `simdjson::icelake::*`, while the mask requires both. The GCC/Clang
  target region enables `avx512cd` but not `bmi2`. All known AVX512VBMI2 CPUs have these features,
  so this is a latent contract/optimization note rather than a practical bug.
- **Suggested fix:** if emission checks hold for Clang too, remove `AVX512CD` and `BMI2` from the
  mask and `avx512cd` from the target region, or enable `bmi2` where beneficial and keep the mask.

## Verification results

- **Icelake POPCNT/LZCNT mask gap confirmed by object code** (agent E): the prebuilt `-O1` object
  contains 16 `lzcnt` and 12 `popcnt` instructions inside `simdjson::icelake::*` functions
  (e.g. `icelake::implementation::minify` at 0x4f34, `icelake::stage1::json_comment_stripper::blank_commas`
  at 0x48b3), while the implementation mask lacks both features (reported as `M2-W2-01`).
- **`SIMDJSON_CAN_ALWAYS_RUN_ICELAKE` does not test `__POPCNT__`**: tested with GCC 13.3 and
  AVX512 flags plus `-mno-popcnt`. The macro is 1, the library compiles, and popcount lowers to
  a call to `__popcountdi2` rather than emitting an illegal instruction. Not reported as a bug;
  only a performance/contract observation.
- **`M2-W1-01` fix verified by preprocessor simulation:** patching a temporary header copy to
  `(SIMDJSON_IMPLEMENTATION_LASX && SIMDJSON_IS_LASX)` and moving the RVV definition after its
  default gives: default `-mlasx` -> `IMPLEMENTATION_LASX=1`, `CAN_ALWAYS_RUN_LASX=1`,
  `BUILTIN=lasx` (policy preserved); explicit `LASX=0` -> `CAN_ALWAYS_RUN_LASX=0`, `LSX=1`,
  `BUILTIN=lsx`; default RVV -> `rvv_vls`; explicit RVV=0 -> `CAN_ALWAYS_RUN_RVV_VLS=0`,
  `FALLBACK=1`, `BUILTIN=fallback`. No broken combinations remain. This corrects the earlier
  wave-3 agent D caveat that the fix would make default `-mlasx` select LSX; the preprocessor
  result above is the verified behavior.
- **RVV candidates resolved** (agent F): signed `simd8<int8_t>::lookup_16` has zero callers and
  unsigned callers mask indexes to 0..15; `compress` integer-to-mask construction is exact for
  masks of 16/32/64 bits and VLEN 128/256/512 under tail-agnostic policies; `prev<N>`,
  `load_partial`, `get_remainder_padded`, `is_incomplete`, classifiers and wrappers checked clean.
  The `rvv-1024-clang-18.yml` workflow does not pass `-mrvv-vector-bits=zvl`, so the `[128,512]`
  gate selects fallback for that job; this appears to be an intentional fallback/portability test
  and is not reported as a bug.
- **`minify` exact-size buffers**: ASan/UBSan clean on haswell, westmere and fallback for lengths
  60..135 with `malloc(len)` input and output buffers.

## Open items continuing in wave 4

- Execute the stage-1 performance matrix using the harness and corpora prepared by agent A
  (`/tmp/audit-m2/wave3/agentA/bench.cpp`); no final measurements were collected in wave 3.
- Execute ASan boundary tests for `validate_utf8` and `strip_comments`; execute streaming and
  multi-document differential matrix; execute fallback JSON-sequence RS compaction probes,
  randomized differential fuzzing and the dispatch override matrix.
- Finish LSX/LASX remaining audit (`src/lsx.cpp`, `src/lasx.cpp`, remaining headers); the wave-3
  agents stalled and were stopped twice.
- Runtime differential for icelake UTF-8 checker is not possible on this host; static proof is
  recorded in wave 2 and available-backend differential was run in the coordinator probe.

---

# Machine 2 - Night audit report - wave 4

Machine 2: Stage 1 and SIMD kernels. Wave 4 window: 16:00-17:05 UTC, 2026-12-31.
Baseline: upstream `origin/master` at `7ed5fb4`. Execution-focused wave: performance matrix,
ASan/UBSan streaming differential, focused probes and wave-3 finding verification. No repository
files were modified. Several agents hit their cutoffs before writing or running their harnesses;
what was executed by the coordinator is recorded below, and unexecuted items stay listed as not
cleared.

## Findings

### M2-W4-01: LASX `simd8<bool>::to_bitmask` signed-shift UB is reachable through public string parsing (P2, UB)

Machine 2 wave 4, agent 7; updates the internal-only note in wave 1 issue #6.

- **Location:** `include/simdjson/lasx/simd.h:75-78`,
  called from `include/simdjson/lasx/stringparsing_defs.h:37-45` (`copy_and_find`).
- **Root cause:** `to_bitmask` returns
  `(__lasx_xvpickve2gr_w(mask, 4) << 16) | (__lasx_xvpickve2gr_w(mask, 0))`. The intrinsic
  returns a signed `int`, so when any byte in offsets 16..31 has its high bit set, element 4 is
  `0x8000..0xFFFF` and the left shift overflows signed `int` (UB under C++ and UBSan).
- **Public reachability:** `backslash_and_quote::copy_and_find` calls
  `(v == '\\').to_bitmask()` and `(v == '"').to_bitmask()` on every 32-byte string chunk while
  parsing any JSON string. A backslash or quote in byte offset 16..31 of a chunk triggers the
  signed overflow. This is normal input, not an internal misuse.
- **Suggested fix:** cast each extracted word to `uint32_t` before shifting:
  `(uint32_t(__lasx_xvpickve2gr_w(mask, 4)) << 16) | uint32_t(__lasx_xvpickve2gr_w(mask, 0))`.
- **Confidence:** high on UB and reachability; no LoongArch hardware/QEMU available to run UBSan.

### M2-W4-02: RVV VLEN=1024 CI workflow exercises fallback, not RVV-VLS (P3, CI coverage observation)

Machine 2 wave 4, agent 6; also noted by wave-3 agent F.

- **Location:** `.github/workflows/rvv-1024-clang-18.yml:28,34`,
  `include/simdjson/portability.h:56-59`.
- **Evidence:** the workflow compiles with
  `--target=riscv64-linux-gnu -march=rv64gcv_zvbb` without `-mrvv-vector-bits=zvl`, so Clang 18
  leaves `__riscv_v_fixed_vlen` undefined. `SIMDJSON_IS_RVV_VLS` is therefore not defined and the
  `[128,512]` gate selects fallback; the job runs QEMU with `vlen=1024` but never exercises the
  rvv_vls kernel. Other rvv workflows carry `-mrvv-vector-bits=zvl` and a separate fallback job.
  This is a coverage/naming gap, not a library runtime bug; the gate comment says fixed-size
  types are only supported up to 512.
- **Suggested action:** either document the job as a fallback/VLEN=1024 portability test, or add
  an explicit fixed-VLEN test configuration if the toolchain supports it; do not claim RVV-VLS
  coverage for VLEN=1024.

## Executed results

### Stage-1 performance matrix (wave-4 agent 1; shared 4-vCPU host, `nice -n 19`, median of 3 reps)

117 cells measured with `/tmp/audit-m2/simdjson_o3.o` and the wave-3 harness. Selected median MB/s
(haswell / westmere / fallback):

| API | twitter | citm_catalog | recipe_book | non_ascii_utf8 | pure_ascii | comments.jsonc |
|---|---:|---:|---:|---:|---:|---:|
| parse | 1006 / 1038 / 508 | 1032 / 1232 / 654 | 832 / 1240 / 554 | 1393 / 1170 / 389 | 404 / 456 / 321 | n/a |
| validate_utf8 | 6549 / 10844 / 1862 | 10206 / 23427 / 7156 | 51722 / 20606 / 5352 | 7059 / 2729 / 501 | 21963 / 12865 / 7736 | 23010 / 19528 / 6035 |
| minify | 3304 / 3064 / 557 | 3613 / 3160 / 500 | 3365 / 3620 / 557 | 4485 / 5404 / 1648 | 4480 / 5899 / 420 | 2299 / 2709 / 481 |
| strip_comments | 1221 / 2299 / 528 | 1955 / 1413 / 526 | 3467 / 1676 / 473 | 3080 / 2617 / 835 | 3530 / 2208 / 425 | 880 / 546 / 402 |

Caveats: shared VM noise produced >20% min/max spread in several cells; haswell vs westmere
minify ordering is not trustworthy from this run. Fallback is 3-12x slower on minify, 2-10x on
validate_utf8 and 1.5-10x on strip_comments. DOM parse is stage-2 dominated on tree/string-heavy
inputs (e.g. pure_ascii minify 4480 MB/s vs parse 404 MB/s), so stage-2 work is the dominant DOM
target; that belongs to Machine 3's domain and is only noted here.

Stage-1 optimization opportunities (reasoned, not A/B measured):
- **Comment stripper mask reuse** (`src/generic/stage1/json_comment_stripper.h:168-303`):
  `strip_one` computes quote/slash/comma/closer/space masks, then `strip_block` reloads the block
  and recomputes `eq('*')`, `eq('\n')`, `eq('\r')`, `comment_end` and `prefix_xor(m.quote)`, and
  walks comments scalar-style. Comment-dense JSONC is 3-4x slower than comment-free input
  (880 vs 3530 MB/s haswell). Passing the masks to `strip_block` and adding a fast path for one
  contiguous comment range per block is expected to gain 20-40% on comment-dense input; unmeasured.
- **Westmere non-ASCII UTF-8 throughput** (`src/generic/stage1/utf8_lookup4_algorithm.h:157-183`):
  measured 2729 MB/s vs haswell 7059 MB/s on non_ascii_utf8, consistent with four sequential
  16-byte chunk carries vs two 32-byte chunks. Combining two 16-byte chunks per carry is a
  candidate, confidence low-medium; unmeasured.

### Streaming/multi-document differential executed (coordinator, ASan/UBSan)

The wave-4 agent-3 harness was fixed, compiled with `-fsanitize=address,undefined` and run for
haswell, westmere and fallback over 68 batch sizes (1..64, 65, 128, 1024, 1000000) and all
formats (whitespace/newline/json_sequence/comma_delimited/comma_delimited_array, unclosed strings,
truncated UTF-8, RS sequences, negative cases). All three runs exited 0 with no ASan/UBSan output
(6053 output lines each).
- haswell and westmere outputs were identical except the implementation name.
- fallback differed only on the already-known UTF-8 error-code cases (`w_trunc_utf8_end`,
  `{"a":1} "abc\xC3`): SIMD yields a second document with `UTF8_ERROR`; fallback yields one
  document and reports trailing truncated bytes with no error. This is the streaming manifestation
  of `M2-W1-02`/`p1-09` fallback stage-1 UTF-8 validation gap, not a new root cause.
- 136 harness mismatches per implementation were oracle bugs in the harness: scalar JSON-sequence
  records without an LF delimiter (`1\x1e2\x1e3`) are not separable by RFC 7464; all three
  implementations behaved identically (`NUMBER_ERROR`).
- Focused public `parse_many(json_sequence)` probes on `\x1etrue\x1e"a"\n`,
  `\x1e"a"\n\x1e"b"\n`, with and without LF, matched across haswell/westmere/fallback; the
  internal stage1 `fallback_only` test case did not produce a public-API count divergence in
  these probes.

### Other verification results

- **Minify exact-size buffers and docs**: exact `malloc(len)` input/output allocations are
  ASan/UBSan clean on haswell/westmere/fallback for lengths 60..135; `minify.h:21-23` says
  `len` while `implementation.h:116-119` says `len + SIMDJSON_PADDING`. Reported as `M2-W3-05`.
- **`minify` `UNCLOSED_STRING` `dst_len`**: haswell/westmere `dst_len = 0`, fallback
  `dst_len = 18` for `{"a":"unterminated`; reported as `M2-W3-04`.
- **LASX/LSX completion** (agent 7): `src/lsx.cpp`, `src/lasx.cpp`, classifiers, compress extents,
  lookup_16, wrappers and feature use checked; only new result is public reachability of the
  LASX signed-shift UB (`M2-W4-01`). Remaining uncertainties: LASX `xvpermi_q` source/immediate
  convention in `base8::prev<N>`/`compress`, LSX `vilvl_h` lane ordering, LSX `begin.h` lacking a
  target-region guard; none confirmed without LoongArch tooling/QEMU.
- **Dispatch confirmation** (agent 6): LoongArch HWCAP fallback missing (`M2-W3-01`), PPC64
  `_M_PPC64` mismatch (`M2-W3-02`), PPC64 VSX/POWER8 mask (`M2-W3-03`), icelake over-requiring
  AVX512CD/BMI2 (`M2-W3-06`) all confirmed; Clang 18 ppc64 targets always define `__PPC64__`, and
  no compiler defining only `_M_PPC64` was found. RVV VLEN=1024 workflow coverage gap recorded as
  `M2-W4-02`.

## Not cleared

- The planned wave-4 ASan boundary harness for `validate_utf8`/`strip_comments` (agent 2) was not
  executed by the agent; only the coordinator's exact-size minify and streaming runs plus the
  earlier wave-2 UTF-8 probe cover part of it.
- Random differential fuzz campaign (agent 5) was not executed.
- Full per-architecture dispatch preprocessor matrix (agent 4) was not executed; the
  `M2-W1-01` fix was verified by the coordinator's preprocessor run (wave 3).
- LSX/LASX QEMU/ISA verification and remaining `base8::prev<N>`/`vilvl_h` lane-order questions
  remain open.
