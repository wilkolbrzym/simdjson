# Machine 4 - Night audit report - wave 1

Machine 4: Public API and auxiliary systems. Wave 1 window: 13:29-14:05 UTC, 2026-12-31.
Baseline: upstream `origin/master` at `7ed5fb4` (every finding below was checked against that commit via `git show origin/master:<path>`). Static-only audit; no builds, no repo modifications.

Agents were split into 7 disjoint slices:

1. `padded_string` / `padded_string_view` / `error` / `simdjson_result` / `minify` / `compile_time_json` / `convert`
2. JSON Pointer and JSONPath
3. Builder and fractured JSON
4. Reflection and deserialization
5. Streaming, concurrency, parser lifecycle, allocation
6. Build, CMake, CI, amalgamation, fuzz, tests, benchmarks
7. Docs, examples, public API surface, header hygiene

## Findings

### M4-W1-01: `simdjson_result<std::string_view>::get(std::string&)` is `noexcept` but allocates (P2, bug)
- **Location:** `include/simdjson/error.h:373-382` (`get(std::string &value) && noexcept`, line 379 `value.assign(v.data(), v.size())`).
- **Evidence:** `std::string::assign` can throw `std::bad_alloc` / `std::length_error`; escaping `noexcept` terminates, and the API cannot return `MEMALLOC`.
- **Suggested fix:** drop `noexcept` and wrap `assign` in `try/catch` returning `MEMALLOC`, or document termination.
- **Confidence:** high on code; OOM-only severity.

### M4-W1-02: `padded_string::load()` constructs throwing `std::string` / `std::wstring` inside `noexcept` (P3, bug)
- **Location:** `include/simdjson/padded_string-inl.h:176-179` (`const std::string null_terminated_filename(filename);`) and `:234-237` (Windows `std::wstring`); declared `noexcept` at `include/simdjson/padded_string.h:138,150`.
- **Evidence:** allocation failure in the temporary terminates instead of returning an error.
- **Suggested fix:** catch allocation failure and return `MEMALLOC`, avoid the temporary, or drop `noexcept`.
- **Confidence:** high on code; rare path.

### M4-W1-03: `padded_memory_map` POSIX constructor lacks size validation; empty files always fail (P3, bug/portability)
- **Location:** `include/simdjson/padded_string-inl.h:400-428` (line 411 `static_cast<size_t>(st.st_size)`, line 412 `size + SIMDJSON_PADDING`, lines 419-420 `mmap(..., MAP_FIXED, ...)`).
- **Evidence:** no overflow/fit check on 32-bit/large-file systems (Windows path has a 32-bit guard at 464-470); a zero-length file makes the `MAP_FIXED` `mmap` fail (`EINVAL`), leaving `is_valid() == false` for a valid empty file (Windows path at 472-475 too).
- **Suggested fix:** validate `st_size >= 0`, fits `size_t`, `size <= SIZE_MAX - SIMDJSON_PADDING`; handle empty files as a valid empty view.
- **Confidence:** high on empty-file behavior; medium on truncation impact.

### M4-W1-04: `error_message(error_code)` indexes error table without bounds check (P3, memory-safety hardening)
- **Location:** `include/simdjson/error-inl.h:25-28` (`internal::error_codes[int(error)].message`); deprecated `int` overload at lines 32-37 does bounds-check.
- **Evidence:** `simdjson_error(error_code)` accepts any cast value; an out-of-range value reads past the 35-entry table in `src/internal/error_tables.cpp`.
- **Suggested fix:** clamp out-of-range values to `UNEXPECTED_ERROR`.
- **Confidence:** high on code; low practical impact.

### M4-W1-05: `is_pointer_well_formed()` validates only the first `~` escape (P3, bug)
- **Location:** `include/simdjson/dom/element-inl.h:505-520`; duplicated in `include/simdjson/generic/ondemand/value-inl.h:410-424`.
- **Evidence:** only the first `~` is checked; for a scalar, `at_pointer("/x~0~")` or `at_pointer("/a~0~2")` passes validation and returns `NO_SUCH_FIELD`, while containers reject the invalid escape via the unescape loop. Tests expect `INVALID_JSON_POINTER` for malformed escapes (`tests/dom/pointercheck.cpp:216-217`, `tests/ondemand/ondemand_json_pointer_tests.cpp:442-443`).
- **Suggested fix:** iterate over every `~` occurrence; reject if at `size()-1` or not followed by `0` or `1`.
- **Confidence:** high.

### M4-W1-06: `json_path_to_pointer_conversion()` accepts empty segments from `.` / `..` / trailing dots (P3, bug)
- **Location:** `include/simdjson/jsonpathutil.h:89-133`; related fallback in `parse_wildcard_json_path()` at `include/simdjson/jsonpathutil.h:308-322`.
- **Evidence:** `"."` and `"$."` convert to `"/"`; `"$..a"` converts to `"//a"`. Parsing `{"":1}` and calling `doc.at_path("$.")` returns `1` instead of `INVALID_JSON_POINTER`; `{"a":{"":42}}` resolves `doc.at_path("$.a.")` and DOM `at_path_with_wildcard("$.a.")` to `42`. `get_next_key_and_json_path()` / `split_json_path()` and On-Demand `for_each_at_path_with_wildcard` reject these. `tests/dom/json_path_tests.cpp:793` only passes because the selected node is an array.
- **Suggested fix:** require a valid non-empty segment after each `.` (reject end-of-string and consecutive dots); in `parse_wildcard_json_path()`, treat an empty key from `get_next_key_and_json_path()` as invalid.
- **Confidence:** high on behavior; medium-high on intended contract.

### M4-W1-07: `append_key_value` copies keys and values by value (P3, perf)
- **Location:** `include/simdjson/generic/builder/json_string_builder.h:203-204` (non-template overload), `:206-207` (`fixed_string` key overload); definitions at `include/simdjson/generic/builder/json_string_builder-inl.h:750-752`, `:786-788`.
- **Evidence:** both overloads take `value_type` (and `key_type`) by value; the documented example `doc/builder.md:165` copies an entire `std::vector<double>`, the non-template overload copies `std::string` keys/values, and the range branch (`json_string_builder-inl.h:645,651`) copies every pair. Output is unaffected.
- **Suggested fix:** take parameters by `const &` (decay char arrays/string literals to `std::string_view` or forward to existing overloads).
- **Confidence:** high.

### M4-W1-08: Bounded static-reflection `to_json(z, std::string&)` lets allocation/length exceptions escape an `error_code` API (P2, bug)
- **Location:** `include/simdjson/generic/builder/json_builder.h:883-920` (`:889`, `:912`, `:914-915`).
- **Evidence:** bounded path computes `bound = size_bound(z) + unchecked_slack` (`:889`) and calls `s.resize_and_overwrite(bound, ...)` (`:912`) or `s.resize(bound)` (`:914`) outside any `try`/`catch`; only the `atom` call inside `write` is caught (`:894-903`). Other builder paths catch allocation failures and return `MEMALLOC`/`OUT_OF_CAPACITY` (`json_string_builder-inl.h:63-73`, `:88-97`, `:941-966`, `:993-1005`). With exceptions enabled, `std::bad_alloc` or `std::length_error` propagates out of a function documented as returning `error_code` (`doc/builder.md:359-364`). Distinct from drafted `audit-issues/reflection-inheritance/02-bounded-to-json-predicate-exceptions.md`.
- **Suggested fix:** check `bound <= s.max_size()` before resizing (return `MEMALLOC`), wrap `resize_and_overwrite`/`resize` in `try/catch (...) { return MEMALLOC; }` under exceptions.
- **Confidence:** medium-high.

### M4-W1-09: Bounded static-reflection `to_json(z, std::string&)` retains worst-case capacity (~6x output size) (P3, perf/memory)
- **Location:** `include/simdjson/generic/builder/json_builder.h:889, 912-915`, compared with `include/simdjson/generic/builder/json_string_builder-inl.h:84-100, 970-979, 993-1005`.
- **Evidence:** `size_bound` for strings is `2 + 6 * size` (`json_builder.h:727-730`), so a 1 MiB ASCII string produces `bound` ~6 MiB + 64. `resize_and_overwrite(bound, ...)` / `resize(bound); resize(used);` shrinks `size()` but leaves capacity at `bound`; there is no shrink/copy step, unlike `move_to` and `to_json_array` (`shrink_to_size`). Reusing `std::string s` across calls retains the inflated buffer.
- **Suggested fix:** after writing in the bounded path, shrink/copy when `used` is much smaller than `bound`, mirroring `to_json_array`/`move_to`.
- **Confidence:** medium-high.

### M4-W1-10: Null `const char*` in builder/reflection paths is UB without validation (P3, bug)
- **Location:** `include/simdjson/generic/builder/json_string_builder-inl.h:316-320` (`escape_and_append_with_quotes(const char*)` -> `std::string_view(input)`); `include/simdjson/generic/builder/json_builder.h:408-436` (`atom`, `std::string_view(t)` at `:421`); `json_builder.h:727-730` (`size_bound`); `json_builder.h:189-191` (`has_writer`).
- **Evidence:** a reflected struct with a null `const char*` member passes `member_has_writer`, then `size_bound`/`atom` constructs `std::string_view` from `nullptr` (UB, typically crash in `strlen`) before any error can be returned. Same for `string_builder::append(const char*)` with `nullptr`.
- **Suggested fix:** define and implement a policy (commonly serialize `null`) in `atom`, `size_bound`, and `escape_and_append_with_quotes(const char*)`, or document and validate a non-null precondition; add tests.
- **Confidence:** medium (UB certain; null policy is a design choice).

### M4-W1-11: `noexcept` specification of string-like deserialization ignores a throwing `assign` (P3, low confidence, bug)
- **Location:** `include/simdjson/generic/ondemand/std_deserialize.h:91-107` (also `:113-124` for `u8string`).
- **Evidence:** the `tag_invoke` overload for `concepts::constructible_from_string_view T` is `noexcept(std::is_nothrow_constructible_v<T, std::string_view>)`, but the body prefers `out.assign(str.data(), str.size())` whenever `requires { out.assign(...); }` succeeds, and only falls back to `out = T{str}`. A user type with a `noexcept` `string_view` constructor but a throwing `assign(const char*, size_t)` would terminate inside the `noexcept` function.
- **Suggested fix:** include the selected operation in the noexcept condition (compute a `nothrow_assign` helper concept) or use `.get()`-style checked extraction.
- **Confidence:** medium-low (requires a specific user type shape).

### M4-W1-12: Unprefixed macros leak from public headers into user translation units (P2, bug/header hygiene)
- **Location:** `include/simdjson/generic/numberparsing.h:21-31` (`INVALID_NUMBER`, `WRITE_INTEGER`, `WRITE_UNSIGNED`, `WRITE_DOUBLE`, `BIGINT_NUMBER`, `JSON_TEST_NUMBERS`), also `include/simdjson/haswell/intrinsics.h:46`, `include/simdjson/icelake/intrinsics.h:54` (`_blsr_u64`), `include/simdjson/lasx/intrinsics.h:15`, `include/simdjson/rvv-vls/intrinsics.h:10,17`.
- **Evidence:** macros are defined unconditionally (both `#ifdef JSON_TEST_NUMBERS` branches) and never `#undef`ed. Verified with a preprocessor dump on an extracted origin/master tree: `g++ -std=c++11 -I.../include -E -dM` on `#include "simdjson.h"` leaves `INVALID_NUMBER`, `WRITE_INTEGER`, etc. defined. Violates the AGENTS rule "Macros in public headers start with `SIMDJSON_` or `simdjson_`"; user macros with those names get clobbered or trigger `-Werror` redefinition.
- **Suggested fix:** rename to `SIMDJSON_*` and `#undef` at end of file, or move to private constants/helpers; prefix or `#undef` kernel intrinsics macros similarly.
- **Confidence:** high.

### M4-W1-13: `doc/builder.md` examples include non-existent header `<simdjson>` (P3, bug)
- **Location:** `doc/builder.md:215` and `doc/builder.md:423` (`#include <simdjson>`).
- **Evidence:** no installed header named `simdjson` exists; the public header is `simdjson.h` (as used in README, examples, `doc/basics.md:93`). Copy-pasting either `tag_invoke` example fails with "simdjson: No such file or directory".
- **Suggested fix:** replace with `#include <simdjson.h>` at both locations.
- **Confidence:** high.

### M4-W1-14: `value_unsafe()` used in library code, including one unchecked result (P3, bug/policy)
- **Location:** `include/simdjson/generic/ondemand/ranges-inl.h:48-49`, `:90-91`; `include/simdjson/generic/ondemand/parser-inl.h:215,222`.
- **Evidence:** in `ranges-inl.h`, only `begin()`'s error is checked; `end()`'s `simdjson_result` is unwrapped with `value_unsafe()` without checking `error()`. Today `array::end()`/`object::end()` (`array-inl.h:93-95`, `object-inl.h:303-305`) return a value without error, so this is latent, but it is the forbidden "check `error()` then call `value_unsafe()`" pattern. `parser-inl.h:214-222` does `SIMDJSON_TRY(result.error()); ... result.value_unsafe();` for `iterate(const simdjson_result<padded_string_view>&)` and `&padded_string` after an explicit comment that there is no const `T&` accessor without throwing.
- **Suggested fix:** check `arr.end()`/`obj.end()` errors and extract with `.get()`; add a checked const accessor or `get` on a copy in `parser-inl.h`.
- **Confidence:** high (policy); medium (runtime impact).

### M4-W1-15: Fuzz workflow's valgrind step can never fail on valgrind errors (P2/P3, CI gap)
- **Location:** `.github/workflows/fuzzers.yml:150-154`.
- **Evidence:** `valgrind` is run without `--error-exitcode=1`, so it exits with the guest program's status (normally 0) even when it reports memory errors/leaks; output is also piped through `tee`, whose status is 0 (GitHub's default `bash -e` without `pipefail` uses the last pipeline command). The step is green regardless of valgrind findings; only artifacts capture the text.
- **Suggested fix:** add `--error-exitcode=1 --leak-check=full` and `set -o pipefail` in the step.
- **Confidence:** high.

### M4-W1-16: `compile_only` label is appended to the wrong variable; compile-only targets miss label targets (P3, test infra bug)
- **Location:** `cmake/add_cpp_test.cmake:27-29` and `:68-70`.
- **Evidence:** `list(APPEND ${ARGS_LABELS} compile_only)` expands `${ARGS_LABELS}` to the list of labels, so with `LABELS acceptance` it is `list(APPEND acceptance compile_only)` (creates/updates a local variable `acceptance`; `ARGS_LABELS` unchanged). With no labels (`tests/compile_time/CMakeLists.txt:4`) it is `list(APPEND compile_only)` (no-op). Consequence: no `COMPILE_ONLY` test gets the `compile_only` label (`tests/dom/CMakeLists.txt:114,121`, `tests/compilation_failure_tests/CMakeLists.txt:11-12`, `tests/ondemand/compilation_failure_tests/CMakeLists.txt:11-12`). Separately, lines 68-70 (folding `ARGS_LABELS` into `ARGS_DEPENDENCY_OF`, creating `<label>_tests`/`all_tests` dependencies) are inside the non-compile-only `else()` branch (line 64); compile-only targets are `EXCLUDE_FROM_ALL` (lines 55/63) and are never dependencies of label targets, so `make all_tests` does not build any compile-only target.
- **Suggested fix:** use `list(APPEND ARGS_LABELS compile_only)`; hoist `ARGS_DEPENDENCY_OF` label propagation out of the `else()` branch.
- **Confidence:** high.

### M4-W1-17: Three registered fuzzers are never run or given a corpus in CI (P3, CI coverage gap)
- **Location:** `.github/workflows/fuzzers.yml:26-29` vs `fuzz/CMakeLists.txt` (`implement_fuzzer(fuzz_atpath)`, `fuzz_fractured_json`, `fuzz_builder`).
- **Evidence:** `fuzz/CMakeLists.txt` defines 17 `fuzz_*` targets, but `fuzzers.yml` loops only over `defaultimplfuzzers: atpointer dump dump_raw_tape element minify parser print_json` and `implfuzzers: implementations minifyimpl ndjson ondemand padded utf8`. All explore/sanitizer/minimize/corpus-tar/valgrind loops use only these lists, so `atpath`, `fractured_json`, `builder` are built (`ninja all_fuzzers`) but never executed and never get corpus/cross-pollination.
- **Suggested fix:** add `atpath`, `fractured_json`, `builder` to the appropriate lists, or derive the lists from `print_all_fuzzernames`.
- **Confidence:** high.

### M4-W1-18: `just_ascii` test skips the `fuzz/` tree (P3, CI gap)
- **Location:** `CMakeLists.txt:589-592`.
- **Evidence:** `find include src windows tools singleheader tests examples benchmark ...` omits `fuzz`, although `AGENTS.md` requires `.h`/`.cpp` files to be ASCII and `fuzz/` contains `.h`/`.cpp` sources (`fuzz/*.cpp`, `fuzz/FuzzUtils.h`, `fuzz/NullBuffer.h`, `fuzz/main.cpp`). Non-ASCII added there passes CI. The same `find` also treats `file` output `empty` as non-ASCII if an empty `.h`/`.cpp` is added, since grep excludes only lines containing `ASCII`.
- **Suggested fix:** add `fuzz` to the find roots; optionally `grep -v 'ASCII\|empty'`.
- **Confidence:** high.

### M4-W1-19: Option help text for `SIMDJSON_SINGLEHEADER` is inverted (P3, bug)
- **Location:** `CMakeLists.txt:194` (used at `:563-565`).
- **Evidence:** `option(SIMDJSON_SINGLEHEADER "Disable singleheader generation" ON)` but `if(SIMDJSON_SINGLEHEADER) add_subdirectory(singleheader) endif()`. Default ON enables the singleheader subdirectory/targets, while the description says ON disables generation.
- **Suggested fix:** change description to "Build and test the singleheader amalgamation" (keep default ON).
- **Confidence:** high.

### M4-W1-20: `simdjson.pc` omits implementation-selection defines (P2, medium confidence, packaging bug; adjacent to drafted p2-18)
- **Location:** `CMakeLists.txt:468-487` (`PKGCONFIG_CFLAGS`), `cmake/implementation-flags.cmake:37-54`, `cmake/simdjson-props.cmake`.
- **Evidence:** `implementation-flags.cmake` adds `SIMDJSON_IMPLEMENTATION_<IMPL>=0/1` and `SIMDJSON_BUILTIN_IMPLEMENTATION=<impl>` via `simdjson_add_props(target_compile_definitions PUBLIC ...)` (exported in `simdjsonTargets.cmake`), but `PKGCONFIG_CFLAGS` carries only `SIMDJSON_EXCEPTIONS`, `SIMDJSON_MINUS_ZERO_AS_FLOAT`, `SIMDJSON_ENABLE_NAN_INF`, `SIMDJSON_ALLOW_TRAILING_COMMAS`, `SIMDJSON_THREADS_ENABLED`. A `pkg-config --cflags simdjson` consumer of a library built with `-DSIMDJSON_IMPLEMENTATION=haswell;fallback` compiles headers with all kernels retained and a different builtin selection than the installed library. Drafted `p2-18` already covers "pkg-config omits public configuration macros" for three flags (fixed on master), so this may be considered in-scope of the same issue.
- **Suggested fix:** generate `PKGCONFIG_CFLAGS` from the authoritative public compile definitions list instead of hand-listing five options.
- **Confidence:** medium (novelty vs p2-18 uncertain).

### M4-W1-21: `document_stream::start()` is `noexcept` but starts a `std::thread`, which can throw (P2, bug)
- **Location:** `include/simdjson/dom/document_stream-inl.h:222` (`start() noexcept`), call at `:251` (`worker->start_thread()`); `stage1_worker::start_thread()` at `:32`, `thread = std::thread(...)` at `:37`; `include/simdjson/generic/ondemand/document_stream-inl.h:244` (`start() noexcept`), call at `:282`; `start_thread()` at `:38`, `std::thread` at `:43`. `start()` is called from `begin() noexcept` (`dom/document_stream-inl.h:167`, `generic/ondemand/document_stream-inl.h:234`); `start_stage1_thread()` carries `TODO this is NOT exception-safe.` at `dom:453` / `ondemand:784`.
- **Evidence:** `std::thread` construction throws `std::system_error` when thread creation fails (`EAGAIN`/resource limits), and the header comment itself says "this may throw". Both stream constructors use `new(std::nothrow)` and return `MEMALLOC` on worker-allocation failure, so the API intends graceful OOM handling, but `worker->start_thread()` is called from a `noexcept` function, so thread-creation failure calls `std::terminate()` instead of returning an error. Same with `SIMDJSON_EXCEPTIONS=OFF` (`std::thread` still throws internally). `std::mutex::lock()` in the same noexcept paths can also throw `std::system_error`.
- **Repro sketch:** lower `RLIMIT_NPROC`/`ulimit -u` and call `parser.parse_many(json, batch, ..., 2)` / iterate with `parser.threaded = true`; process terminates instead of returning `MEMALLOC`/error.
- **Suggested fix:** catch exceptions around `start_thread()`/`worker->run()` under `#if defined(__cpp_exceptions) || defined(_CPPUNWIND)`, convert to `MEMALLOC`/`IO_ERROR`, or make `start_thread()` return `error_code`; ensure partial state reports the error from `begin()`/`next()`.
- **Confidence:** high (code-level, exact lines on origin/master).

### M4-W1-22: On-Demand `parser::iterate_raw()` dereferences null `implementation` after a defaulted move (P3, bug)
- **Location:** `include/simdjson/generic/ondemand/parser-inl.h:226-243` (`iterate_raw()` allocates only `if (capacity() < json.length())` at `:233`, then `implementation->stage1(...)` at `:238`); compare `iterate()` at `:92` guarding with `if (capacity() < json.length() || !string_buf)`. `ondemand::parser` move ctor/assignment are `= default` at `include/simdjson/generic/ondemand/parser.h:46-49`; `implementation` (`unique_ptr`) and `string_buf` are nulled by the move while `_capacity` keeps the old nonzero value; `capacity()` returns `_capacity` (`parser-inl.h:556-558`).
- **Evidence:** after `ondemand::parser a; a.allocate(1024); ondemand::parser b = std::move(a); auto r = a.iterate_raw(small_json);` (length <= 1024), `capacity()` still returns 1024, so `allocate()` is skipped, `a.implementation` is `nullptr`, and `implementation->stage1(...)` dereferences null. `iterate()` on the same moved-from parser is safe because of the `|| !string_buf` guard; `parser::allocate` has a `string_buf &&` guard at `:29`, so the entry points disagree.
- **Suggested fix:** guard `iterate_raw()` like `iterate()` (`if (capacity() < json.length() || !string_buf || !implementation)`), and/or make `_capacity` a `size_reset_on_move` (helper exists at `include/simdjson/buffer_allocator.h:107-131`); add a test for `iterate_raw`/`iterate` on a moved-from parser.
- **Confidence:** high on code path; medium whether moved-from misuse is accepted as a bug (public defaulted move, `iterate()` already defends the state).

## Unverified leads (not counted as findings)
- Default-constructed `padded_string` has `data_ptr == nullptr`, while `operator padded_string_view()` (`padded_string-inl.h:172-174`) reports capacity `SIMDJSON_PADDING`; if parser entry does not early-return on length 0, parsing it reads 64 bytes from null. Parser empty-input short-circuit not verified.
- `convert-inl.h:181-183` `to_adaptor<T>::operator()(simdjson_result<ondemand::value>&) const noexcept` returns `val.get<T>()`; unclear whether that is `simdjson_result<T>` requiring a throwing conversion inside `noexcept` or `T` directly.
- `is_fatal` (`error-inl.h:10-12`) also returns true for `OUT_OF_ORDER_ITERATION` and `DEPTH_ERROR` versus doc at `error.h:61-65`.

## Clean areas checked (no new findings)
- `padded_string`/`-inl.h`: move/swap, `append` overflow guard, `allocate_padded_buffer` overflow + zeroed padding, `load` `ftell`/`LONG_MAX`/short-read checks, `padded_string_builder` reserve/append/build/convert guards, `_padded` literals, Windows `padded_memory_map` placeholder flow.
- `padded_string_view`/`-inl.h`: capacity clamping, padding, `has_sufficient_padding`, `use_trailing_whitespace_as_padding`, `remove_utf8_bom`, `slice_at` bounds, `padded_input` page logic. `pad()`/`pad_with_reserve()` `noexcept` + throwing allocation is already drafted (`p1-02`); `padded_input` lifetime is `p1-01`; origin/master already has `try_pad`/`try_pad_with_reserve`.
- `error.h`/`error-inl.h`: result base/derived ctors, `tie`/`get`, `error`/`has_value`, conversion operator SFINAE, `default_if_missing`, `operator<<`.
- `minify.h` + `src/generic/stage1/json_minifier.h`: remainder-block guard, `finish` error handling; `strip_comments` dispatch only.
- `convert.h`/`convert-inl.h` + `internal/direct_parse.h`: `auto_parser` lifetime gating, deferred iterate, direct-parse dispatch/double padding check, `padded_string_view` reconstruction, `result()`/`optional()`/exception conversions, token bounds, UTF-8/escape validation, container reserve/shrink.
- JSON Pointer/JSONPath: `parse_json_pointer_array_index`, DOM/On-Demand `at_pointer`/`at_path`, wildcard walkers, depth guards, tests reviewed; no memory-safety/UB issue found beyond M4-W1-05/06.
- Builder: `json_string_builder.h`/`-inl.h` integer/double formatting, scratch bounds, non-finite handling (fixed on origin/master), escaping bounds, contiguous string-range paths, `append_long_integer_array`, `to_json_array`; `json_builder.h` writer state, bounds, recursion, optional/smart-pointer/map/container/enum writers, `extract_from`/`extract_fields`; `internal/json_escape.h`, `constevalutil.h`, `internal/write_uint.h`; `doc/builder.md` behavior (except M4-W1-13).
- Reflection/deserialization: `std_deserialize.h` (number/string/container/map/smart-pointer/optional/reflected-struct/enum `tag_invoke`s, error propagation, exception-safety guards, duplicate-key handling, `extract_members`, `deny_unknown_fields`), `deserialize.h`, `object-inl.h`/`object.h` `for_each` and `get<T>`, `document-inl.h` `extract_into`/`find_field_unordered`, `annotations.h`, `dom/element.h`/`-inl.h` `get<T>`, `compile_time_accessors.h` lines 1-260 (known P1 `pointer_accessor` is fixed on origin/master).
- Streaming/concurrency: DOM/On-Demand `document_stream` construction/default/batch-size clamp, `start()` first-batch + EMPTY-batch loop, `next()`, `load_batch`/`next_batch_start`, `truncated_bytes()`, bounded-batch selection, `run_stage1` format/mode mapping, `source()` scalar/container bounds, stage1 worker run/finish/stop protocol and condition-variable usage. `document_stream` move assignment already has the `worker.reset()`/`other.worker->finish()` fix with comment, so drafted `p1-04` is fixed on origin/master and not re-reported. On-Demand `document_stream`: `next_batch()` parser swap/re-anchor, `invalid_tail_error`/`invalid_tail_offset`, `next_document()` delimiter fast path and token-position gallop, `source()`, `end_batch_before_invalid_tail`/`end_of_complete_documents`, move assignment `finish()`+swap ordering, `stage1_thread_error` synchronization. `parse_many`/`iterate_many` overloads (BOM stripping, `comma_delimited_array` bracket/whitespace stripping, padding checks, trailing-whitespace-as-padding, deleted rvalue overloads). `buffer_allocator.h` (`allocated_array` overflow guard, `size_reset_on_move`). `ondemand::parser::allocate` capacity/max_depth/string-buffer growth, allocator propagation.
- Build/CMake/CI: root `CMakeLists.txt` install/export/pkg-config flow, static library export (`cmake/simdjson-config.cmake.in` includes `simdjson_staticTargets.cmake OPTIONAL`), `simdjson-props.cmake`, reflection mode AUTO/ON/OFF, `cmake/developer-options.cmake` sanitizers/Debug/threads/AVX512/UTF8, `cmake/run_compile_command.cmake`, `cmake/add_compile_only_test.cmake`, `singleheader/CMakeLists.txt` and `amalgamate.py` arg handling (partial), test registration cross-check (no unregistered test files), installation tests/offline logic (skimmed), `release.yml`, `ubuntu24-offline.yml`, `gcc16.yml`, `ubuntu24-sani.yml`, `vs18-ci-sani.yml`, `fix-trailing-whitespace.yml`, `documentation.yml`, `cifuzz.yml`, `fuzz/main.cpp`, `FuzzUtils.h`, `build_fuzzer_variants.sh`, `benchmark/CMakeLists.txt`, `tools/CMakeLists.txt`, `windows/CMakeLists.txt` (skimmed). Drafted issues now fixed on origin/master and not re-reported: p1-11, p1-12, p1-13, p2-18 items 1-3, p2-19 item 2, p1-10 install path.
- Docs/header hygiene: all 287 files under `include/simdjson/`, `include/simdjson.h`, `src/` are ASCII; no active stdout/stderr printing in core (only verbose logging paths); no unparenthesized `std::max`/`min`/`numeric_limits` hazards; C++11 gating present; exceptions-off guards in builder; spines include all top-level headers; quickstart examples use current APIs and are registered in CMake/Makefile; documented API identifiers exist.
- Not completed due to hard stop: `dom/fractured_json-inl.h` (1387 lines), `internal/json_structure_analyzer.h`, `internal/fractured_formatter.h`, `tests/fractured_json_tests.cpp`, `tests/builder/*`; `compile_time_accessors.h` lines 260-682, `compile_time_json-inl.h` full, reflection tests/docs; ODR verification; deep docs `doc/dom.md`, `doc/parse_many.md`, `doc/iterate_many.md`, `doc/performance.md`, `doc/implementation-selection.md`, `doc/compile_time.md`, `nonstd/string_view.hpp`.

## Status
All 7 agents of wave 1 returned. Partial-coverage notes: hard stops left `dom/fractured_json-inl.h`, `internal/json_structure_analyzer.h`, `internal/fractured_formatter.h`, `compile_time_accessors.h` lines 260-682, `compile_time_json-inl.h` full, reflection tests/docs, cloud of `json_iterator` stream/bounds, full scripts/benchmark methodology, remaining CI workflows, and deep docs files for a later wave.
