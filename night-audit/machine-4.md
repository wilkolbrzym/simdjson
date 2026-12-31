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

---

# Machine 4 - Night audit report - wave 2

Wave 2 window: ~14:07-14:48 UTC, 2026-12-31. Baseline: upstream `origin/master` `7ed5fb4` (all findings verified there). Static audit; verification agent used small standalone repros against an extracted origin/master tree.

Agents (7 disjoint slices):

1. Fractured JSON implementation and tests
2. `compile_time_json` / `compile_time_accessors` remainder, reflection tests/docs
3. Deep streaming / `json_iterator` bounds, lifetime, C++11/exceptions-off paths
4. Build remainder: `scripts/`, benchmark methodology, remaining CI workflows, `amalgamate.py`, fuzz sources, test harness, ODR
5. Deep docs, examples, `nonstd/string_view.hpp`, public-header self-containment
6. Verification/repro of wave-1 findings and unverified leads
7. Edge-case differential audit: pointer/path/wildcard/minify/strip_comments/builder escaping

## Findings

### M4-W2-01: Compile-time JSON Pointer does not unescape `~0`/`~1` despite documented support (P2, bug)
- **Location:** `include/simdjson/generic/ondemand/compile_time_accessors.h`: `unescape_token` defined at `:440` and never called; `access_impl` `:577-585` uses the raw token (`parser::get_token(TokenIndex)` then `find_field_unordered(token)`); `validate_pointer` `:546-560` and `get_final_type` `:639-650` compare the raw token against `std::meta::identifier_of(mem)`.
- **Evidence:** `doc/compile_time_accessors.md` JSON Pointer Syntax table documents `~0` -> `~` and `~1` -> `/`. `at_pointer_compiled<"/field~1name">(doc)` looks up literal key `field~1name` instead of `field/name`; validated `pointer_accessor<T, ...>` fails `static_assert(pointer_valid)` for any `~0`/`~1` token because `validate_pointer` does not consult `annotations.h` rename either.
- **Suggested fix:** unescape each token in `get_token`/`validate_pointer`/`get_final_type` using `unescape_token`, or document escaped tokens as unsupported; add `~0`/`~1` tests.
- **Confidence:** high.

### M4-W2-02: Root pointer `""` with type validation indexes an empty `string_view` in consteval (P2, bug/UB)
- **Location:** `include/simdjson/generic/ondemand/compile_time_accessors.h:536` (`validate_pointer`: `std::size_t pos = pointer_view[0] == '/' ? 1 : 0;`), `:633` (same in `get_final_type`), and `access()` ordering `:593-596` validation before `:598-604` empty/`"/"` early return.
- **Evidence:** `doc/compile_time_accessors.md:195-196` documents `at_pointer_compiled<Car, "">(doc)`. That instantiates `validate_pointer()` -> `pointer_view[0]` on an empty `std::string_view` in a constant expression (ill-formed/UB). `pointer_accessor<Car, "">::extract_field(doc, x)` hits both `:536` and `:633`. The only root-pointer test (`tests/ondemand/compile_time_json_pointer_tests.cpp:234`) uses the unvalidated `T = void` overload.
- **Suggested fix:** handle `pointer_view.empty()` at the top of `validate_pointer()` and `get_final_type()` (return `true` / `^^T`), and/or move root early-return before validation in `access()`.
- **Confidence:** high.

### M4-W2-03: `compile_time::parse_json` accepts malformed JSON: missing commas in arrays, trailing commas, leading zeros (P2, bug)
- **Location:** `include/simdjson/compile_time_json-inl.h`: array loop `:580-675` (comma consumed only if present at `:670-674`, no `else` requiring `]`), trailing comma arrays `[1,]` (`:671-673`, loop condition `:580`, `expect_consume(']')` `:677`), trailing comma objects `{"a":1,}` (`:874-876`, `:738`, `:882`), leading zeros in `parse_number` `:156-158` with `std::from_chars` `:201-202`, `:215-216`.
- **Evidence:** `[1 2]` compiles as `std::array<int,2>{1,2}`; `[true false]` likewise; `[1,]` and `{"a":1,}` compile; `[01]`, `{"a":01}`, `-01` compile (`from_chars` consumes fully, `res.ptr - data == scope`). Runtime parser rejects these (`NUMBER_ERROR` / syntax errors). Header comment claims malformed input yields compile-time errors, but here it silently produces data.
- **Suggested fix:** after optional comma require next non-whitespace char to be `]` or value and forbid `]` immediately after `,`; in object loop after `,` reject `}`; in `parse_number` reject leading zero followed by another digit (also after `-`); add negative compilation-failure tests.
- **Confidence:** high.

### M4-W2-04: `compile_time_json-inl.h` uses `<variant>`, `<cstdlib>`, `<utility>`, `<system_error>` without including them (P3, portability)
- **Location:** `include/simdjson/compile_time_json-inl.h:14-25` includes only `compile_time_json.h`, `fast_float.h`, `<algorithm>`, `<array>`, `<charconv>`, `<cstdint>`, `<expected>`, `<limits>`, `<meta>`, `<string>`, `<string_view>`, `<vector>`.
- **Evidence:** uses `std::variant` (`:144, :652, :843`), `std::abort()` (`:29`), `std::pair` (`:53, :235, :538`), `std::errc` (`:203, :217`); none is guaranteed by the listed headers (works on libstdc++ via transitive includes).
- **Suggested fix:** add `#include <variant>`, `<cstdlib>`, `<utility>`, `<system_error>`, `<cstddef>`.
- **Confidence:** medium-high (header hygiene; no observed toolchain failure).

### M4-W2-05: `fuzz_ndjson` failure checks are dead because `LLVMFuzzerTestOneInput` return value is ignored (P2, fuzz harness bug)
- **Location:** `fuzz/fuzz_ndjson.cpp:23,31` and `fuzz/main.cpp:21`.
- **Evidence:** `LLVMFuzzerTestOneInput` returns `EXIT_FAILURE` when the second `parse_many` fails (`:23`) or when the passes disagree on document/bool counts (`:31`), but libFuzzer ignores the return value and the standalone driver also discards it (`fuzz/main.cpp:21`: `LLVMFuzzerTestOneInput(as_bytes(buf.data()), buf.size());`). Both consistency checks never fail a fuzz run. The first pass also silently returns `0` on error (`:15`), masking first-pass error vs second-pass success.
- **Suggested fix:** replace `return EXIT_FAILURE;` with diagnostic to stderr plus `std::abort()`/`__builtin_trap()`; make `fuzz/main.cpp` exit non-zero on non-zero return (or return `void`/assert).
- **Confidence:** high.

### M4-W2-06: RVV VLEN=128 clang-17 job installs QEMU but never runs any tests (P3, CI coverage gap)
- **Location:** `.github/workflows/rvv-128-clang-17.yml:25-30`.
- **Evidence:** line 25 installs `qemu-user-static`; the workflow has only `Build` (`:26-30`) and ends there. Every other RVV workflow (`rvv-128-clang-20.yml`, `rvv-256-gcc-14.yml`, `rvv-512-clang-19.yml`, `rvv-1024-clang-18.yml`) has an explicit `Test ...` step running `ctest` under `QEMU_CPU=...`. The clang-17 VLEN=128 build is never tested, so miscompiles/regressions can pass CI.
- **Suggested fix:** add the `Test VLEN=128` step used in `rvv-128-clang-20.yml` (`QEMU_LD_PREFIX`, `QEMU_CPU="rv64,v=on,vlen=128,..."`, `ctest --timeout 1800 ...`).
- **Confidence:** high.

### M4-W2-07: `ubuntu24.yml` matrix runs 48 uncached, full-suite jobs with sequential `ctest` (P3/perf, CI time)
- **Location:** `.github/workflows/ubuntu24.yml:24-38`.
- **Evidence:** matrix is `shared` (2) x `cxx` (2) x `sanitizer` (2) x `nan_inf` (2) x `build_type` (3) = 48 jobs. No `actions/cache@v5` for `dependencies/.cache` (unlike every other Ubuntu workflow), so all 48 jobs re-download Google Benchmark, counters, simdjson-data and competition libraries. Build uses `cmake --build build -j=2` on 4-core runners (`:36`); `ctest --output-on-failure --test-dir build` has no `-j` and no `-LE explicitonly` (`:38`), unlike other workflows which exclude expensive `explicitonly` tests.
- **Suggested fix:** add the standard cache step keyed on `hashFiles('dependencies/CMakeLists.txt')`; add `-LE explicitonly` (or justify); add `-j` to `ctest` and raise build parallelism; consider trimming matrix on pull requests.
- **Confidence:** high (flags/matrix observed).

### M4-W2-08: `scripts/minifier.sh` invokes a removed Makefile build and binary (P3, broken developer script)
- **Location:** `scripts/minifier.sh:4,9`.
- **Evidence:** line 4 runs `make minifiercompetition`; line 9 executes `$SCRIPTPATH/../minifiercompetition`. On origin/master there is no root `Makefile` and `git grep minifiercompetition` matches only `scripts/minifier.sh`; no CMake target/source produces that binary. The script always fails at line 4. `scripts/shootout.sh` is likewise Makefile-era (`git checkout` old branches, `make parse`).
- **Suggested fix:** delete both stale scripts, or update `minifier.sh` to the current CMake minifier benchmark target and drop/document `shootout.sh`.
- **Confidence:** high.

### M4-W2-09: LoongArch CI passes misspelled, unused `-DARCH=lonngarch64` (P3, CI configuration bug)
- **Location:** `.github/workflows/loongarch64.yml:60`.
- **Evidence:** configure line has `-DCMAKE_SYSTEM_PROCESSOR=loongarch64 -DARCH=lonngarch64 ...`. `ARCH` is not consumed anywhere in CMake (`git grep '\bARCH\b'` matches only usage strings in benchmarks), so the misspelled variable is silently ignored. The job only builds (no emulator/test step), so the typo is never detected.
- **Suggested fix:** remove `-DARCH=...` (or correct and wire it to something real), add a test/emulator step or a `-Werror=dev`/`--warn-unused-cli` guard.
- **Confidence:** high.

### M4-W2-10: On-Demand `object::at_pointer("")` / `array::at_pointer("")` reject the RFC 6901 empty pointer, and `at_path("$")` fails for containers (P2, bug/differential)
- **Location:** `include/simdjson/generic/ondemand/object-inl.h:307-310` (`if (json_pointer.empty() || json_pointer[0] != '/') return INVALID_JSON_POINTER;`); `include/simdjson/generic/ondemand/array-inl.h:153-156` (same); `object-inl.h:350-355` and `array-inl.h:176-181` (`at_path` converts `"$"` to `""` via `jsonpathutil.h:89-93`, then calls the rejecting `at_pointer("")`).
- **Evidence:** RFC 6901 says the empty pointer refers to the current node; headers document `at_pointer` as RFC 6901 (`include/simdjson/generic/ondemand/object.h:341-375`, `array.h:88-116`) and `doc/dom.md:406` says "An empty JSON Pointer expression refers to the whole document." DOM `object::at_pointer("")`/`array::at_pointer("")` return the current node (`include/simdjson/dom/object-inl.h:107-111`, `dom/array-inl.h:114-118`), and On-Demand `value::at_pointer("")`/`document::at_pointer("")` return the current value (`generic/ondemand/value-inl.h:426-429`, `document-inl.h:561-569`). Only On-Demand `object` and `array` reject it; `tests/ondemand/ondemand_json_pointer_tests.cpp:404` asserts the rejection while `:415` asserts `value` succeeds (comment at `:396-397` only cites avoiding a null-`string_view` crash).
- **Repro:** on `{"a":1}`: `obj.at_pointer("")` and `obj.at_path("$")` return `INVALID_JSON_POINTER`; same for `arr.at_pointer("")`/`arr.at_path("$")`; `doc.at_path("$")`, `value.at_path("$")`, DOM and `for_each_at_path_with_wildcard` differ or succeed.
- **Suggested fix:** in both On-Demand `object::at_pointer` and `array::at_pointer`, return the current node value when `json_pointer.empty()` (mirroring `value`/`document`/DOM), keep the `json_pointer[0] != '/'` check for non-empty pointers; update `tests/ondemand/ondemand_json_pointer_tests.cpp:404` and add `obj.at_path("$")`/`arr.at_path("$")` cases.
- **Confidence:** high (code + tests on 7ed5fb4).

### M4-W2-11: `always_expand_depth` still allows table layout at the threshold depth (P3, bug/option contract)
- **Location:** `include/simdjson/dom/fractured_json-inl.h:529-531`, `:572-575`; contract at `include/simdjson/dom/fractured_json.h:60-64`.
- **Evidence:** header says the option "Forces elements close to the root to always fully expand, regardless of other settings" (`0 = root node only; 1 = root node and its children`). `decide_layout` gates inline/compact with `signed_depth > opts.always_expand_depth` but gates table with `signed_depth >= opts.always_expand_depth`. At exactly the threshold depth a uniform array of objects/arrays can still be emitted in `table` mode instead of `expanded`. Repro sketch: `[{"a":1,"b":2},{"a":33,"b":4}]` with `always_expand_depth = 0`, `enable_table_format = true`, `max_total_line_length = 120` renders table-aligned instead of fully expanded; nested `{"t":[{"a":1},{"a":33}]}` with `always_expand_depth = 1` allows table at depth-1 child. `always_expand_depth_test` (`tests/fractured_json_tests.cpp:1587-1651`) does not cover a uniform array at exactly the threshold depth.
- **Suggested fix:** change `depth_allows_table` condition to `signed_depth > opts.always_expand_depth` (or document the exemption), add tests at `depth == always_expand_depth`.
- **Confidence:** medium-high.

### M4-W2-12: Quadratic table-row formatting and per-row vector allocations (P3, perf)
- **Location:** `include/simdjson/dom/fractured_json-inl.h:973-1005` (allocations `:977-979`, nested scan `:981-993`), recursion `:923-935`; analogous allocations `:1007-1013`.
- **Evidence:** `format_table_object_row` allocates `found`, `values`, and `value_metrics` vectors of size `num_columns` for every row, then for every column scans the whole object from the start (`for col_idx` outer, `for field : obj` inner) comparing keys: `O(rows * columns * fields)` string comparisons plus `O(rows * columns)` allocations per table level; nested table cells re-invoke this per cell. Wide/deep attacker-shaped tables make this expensive.
- **Suggested fix:** build a column-key-to-index map once per table (or pass it with `columns`), fill row data in one pass over `obj`, reuse scratch buffers across rows; for array rows iterate positions directly instead of allocating `found`/`values`/`value_metrics`.
- **Confidence:** high.

### M4-W2-13: `fractured_json_string` silently swallows parse errors (P3, bug/error handling)
- **Location:** `include/simdjson/dom/fractured_json-inl.h:1370-1383` (especially `:1376-1381`); declaration `include/simdjson/dom/fractured_json.h:186-192`; builder wrappers `include/simdjson/generic/builder/fractured_json_builder.h` (`to_fractured_json_string`, `extract_fractured_json`).
- **Evidence:** on parse failure it returns the original input string unchanged as a successful `std::string`:
  ```cpp
  auto error = parser.parse(padded).get(doc);
  if (error) {
    // If parsing fails, return the original string
    return std::string(json_str);
  }
  ```
  Malformed JSON is returned unchanged with no error signal; the builder wrappers return `simdjson_result<std::string>` but delegate here, so parse/format failures cannot be reported. The comment shows the fallback is intentional, so this may be a design gap rather than accidental crash, but it conflicts with result-returning wrapper signatures.
- **Suggested fix:** add an error-returning string entry point (or have wrappers parse and propagate errors), and either change `fractured_json_string` to return `simdjson_result<std::string>` or document/test the pass-through explicitly.
- **Confidence:** high on behavior; medium on maintainer intent.

### M4-W2-14: `fractured_json(simdjson_result<T>)` does not exist with exceptions disabled (P3, exceptions-off API gap)
- **Location:** `include/simdjson/dom/fractured_json.h:163-169`, `include/simdjson/dom/fractured_json-inl.h:1344-1360`.
- **Evidence:** result overloads are inside `#if SIMDJSON_EXCEPTIONS` and throw `simdjson_error` on failure. With `SIMDJSON_EXCEPTIONS=OFF`, calls like `fractured_json(parser.parse(json))` or `fractured_json(doc["key"])` have no overload: the generic `fractured_json(T)` template instantiates with `T = simdjson_result<...>` and fails inside `sb.append`. No non-throwing error-code entry point exists for formatting a DOM result.
- **Suggested fix:** add always-available non-throwing overloads, e.g. `error_code fractured_json(const simdjson_result<T>&, std::string&)` and/or `simdjson_result<std::string> fractured_json(const simdjson_result<T>&)`, plus exceptions-off tests.
- **Confidence:** high on absent overload; medium on required API scope.

### M4-W2-15: Top-level public headers `dom.h`, `ondemand.h`, `convert.h`, `convert-inl.h` are not self-contained (P2, bug/public API)
- **Location (origin/master):** `include/simdjson/dom/document_stream.h:292` (`internal::dom_parser_implementation::stage2_next_function_t stage2_next_fn{nullptr};`); `include/simdjson/ondemand.h:14` (`namespace builder = builtin::builder;`); `include/simdjson/generic/ondemand/parser-inl.h:204,467,505,550` (calls `simdjson::internal::try_pad_with_reserve`/`try_pad`). Missing from include chain: `include/simdjson/internal/dom_parser_implementation.h:111` (typedef), `include/simdjson/padded_string_view-inl.h:118,133` (`try_pad`, `try_pad_with_reserve`).
- **Evidence:** standalone `g++ -std=c++11 -fsyntax-only -I<origin/master>/include` on a one-line TU fails for `simdjson/dom.h`, `simdjson/ondemand.h`, `simdjson/convert.h`, `simdjson/convert-inl.h`; same under `-std=c++17` and `-std=c++20`. `dom/document_stream.h` includes only `dom/base.h` and `dom/parser.h`, leaving `dom_parser_implementation` as forward declaration from `base.h:86`; `document_stream-inl.h` includes the internal header only after the class declaration. `generic/ondemand/parser-inl.h` includes `padded_string_view.h` (line 7) but not `padded_string_view-inl.h`; `ondemand.h` never includes `builder.h`, so `builtin::builder` is undefined. The amalgamation spine `simdjson.h` hides both by including `implementation.h` and `builder.h` earlier. The other 15 top-level headers listed in `include/simdjson.h` pass standalone C++11 checks.
- **Suggested fix:** add `#include "simdjson/internal/dom_parser_implementation.h"` to `include/simdjson/dom/document_stream.h`; add `#include "simdjson/padded_string_view-inl.h"` to `include/simdjson/generic/ondemand/parser-inl.h`; add `#include "simdjson/builder.h"` (or `builtin/builder.h`) to `include/simdjson/ondemand.h`. Add a header self-containment compile test for each top-level header.
- **Confidence:** high.

### M4-W2-16: `nonstd/string_view.hpp` leaks ~80 unprefixed macros; C++11 fallback breaks non-`char` views and has null-pointer UB paths (P3, header hygiene/C++11 bug)
- **Location:** `include/simdjson/nonstd/string_view.hpp:14-18,20-21,25-123,246,395-415` define `string_view_lite_MAJOR/MINOR/PATCH/VERSION`, `NONSTD_SV_LITE_H_INCLUDED`, and many `nssv_*` macros; included by `include/simdjson/common_defs.h:299` when native `string_view` is unavailable (C++11/C++14 or TS libc++ path).
- **Evidence:** preprocessor sweep over extracted `include/` shows only these plus M4-W1-12 macros are unprefixed; in C++11/14 builds the nonstd branch is taken and all `nssv_*`/`string_view_lite_*` names leak into user TUs, violating the AGENTS macro-prefix rule. Independently, `detail::length` overloads at `:537` and `:547` take non-const `CharT*`, while `basic_string_view(CharT const* s)` at `:657-665` calls `detail::length(s)` in C++11; only the `char const*` overload (`:524`) is const, so `nonstd::wstring_view(L"...")`, `u16string_view`, `u32string_view` fail to compile in C++11/14. `compare()` at `:801`/`:513-516` can call `memcmp`/`__builtin_memcmp(nullptr, nullptr, 0)` for two empty default views, and `std::hash<nonstd::string_view>::operator()` at `:1666-1668` is `noexcept` but constructs a `std::string` (terminates on allocation failure; `std::string(nullptr, 0)` for empty default view is UB). Line `:412` maps `nssv_nodiscard` to `simdjson_warn_unused`, which only resolves if `common_defs.h` was included first.
- **Suggested fix:** keep vendored macros internal (`#undef` all `nssv_*`/`string_view_lite_*`/`NONSTD_SV_LITE_H_INCLUDED` after inclusion, or vendor with `SIMDJSON_`-prefixed configuration), accept `CharT const*` in `detail::length`, guard zero-count `compare`/`hash` against null data, drop `noexcept` from the allocating hash.
- **Confidence:** high on macro leak/C++11 length; medium on practical UB impact.

### M4-W2-17: `doc/dom.md` contains a non-existent type name and broken code examples (P3, docs)
- **Location:** `doc/dom.md` paragraph starting "Whenever you pass an `std::string` reference..." (near line 119; exact line not re-verified before hard stop): claims `simdjson::pad(std::string&)` returns `simdjson::padding_string_view`; real type is `padded_string_view` (header comment repeats typo at `include/simdjson/dom/parser.h:212` and `include/simdjson/generic/ondemand/parser.h:98`). JSONPath `$` example (`obj.at_path("$[3].foo.a[1]")` on an object document) cannot resolve shown data, and the second Error Handling example uses `vc` before declaration and passes `vc` for `innerobj["b"]` where `vb` was declared.
- **Evidence:** grep of `include/` finds no `padding_string_view` declaration; `pad()` returns `padded_string_view`. Examples are inconsistent with actual API/data shown.
- **Suggested fix:** rename to `padded_string_view` in doc and header comments; fix JSONPath example to matching document/path, declare `int64_t vc` before use, pass `vb` to `["b"]`.
- **Confidence:** high on type name; medium on exact doc line numbers.

## Wave-1 verification (agent B6)

All 22 wave-1 findings were source-verified against origin/master 7ed5fb4; corrections:

- **M4-W1-05:** On-Demand `is_pointer_well_formed` signature starts at `generic/ondemand/value-inl.h:406` (the reported 410-424 is only the body); substantive claim confirmed.
- **M4-W1-12:** on x86-64 Linux `g++`, exactly 5 macros leak into a user TU: `INVALID_NUMBER`, `WRITE_INTEGER`, `WRITE_UNSIGNED`, `WRITE_DOUBLE`, `BIGINT_NUMBER` (`JSON_TEST_NUMBERS` is only `#ifdef`-tested, not defined). `_blsr_u64`, `simdutf_vrgather_*`, `__loongarch_asx` leak only on their respective toolchains/arches.
- **M4-W1-17:** `fuzz/CMakeLists.txt:57-72` defines 16 `fuzz_*` targets (not 17); 7 in `defaultimplfuzzers` + 6 in `implfuzzers`, missing 3 confirmed (`atpath`, `fractured_json`, `builder`).
- **M4-W1-04:** table confirmed 35 entries; ASan repro shows global-buffer-overflow read of 8 bytes after `error_codes` at `error-inl.h:27`; index 999 SEGV. Deprecated `int` overload returns `UNEXPECTED_ERROR` correctly (bounds check works).
- Runtime repros: M4-W1-04 (ASan), M4-W1-12 (preprocessor dump), M4-W1-13 (`fatal error: simdjson: No such file or directory`). Library object compiled fine (`/tmp/b6/simdjson.o`, 8s at `-O0`). Runtime repros for 05/06/22 and leads were not run before the hard stop.

Unverified leads status:
- (a) Default-constructed `padded_string` + empty parser input: `operator padded_string_view()` reports capacity 64 with `data_ptr=nullptr`, but `src/generic/stage1/json_structural_indexer.h:198-201` returns `EMPTY` before any access when `len == 0`; all kernels dispatch there. Likely not a bug; an ASan check of `dom::parser p; padded_string ps; p.parse(ps);` remains recommended.
- (b) `convert-inl.h:180-183` `to_adaptor<T>::operator()(simdjson_result<ondemand::value>&) const noexcept { return val.get<T>(); }`: unresolved; likely a terminate path on parse error if `val.get<T>()` throws inside `noexcept`; internal/private API, needs compile probe.
- (c) `is_fatal` (`error-inl.h:10-12`) returns true for `TAPE_ERROR`, `INCOMPLETE_ARRAY_OR_OBJECT`, `OUT_OF_ORDER_ITERATION`, `DEPTH_ERROR`; `error.h:59-65` documents only the first two. Doc/code mismatch verified at source; doc update is the safer fix.

## Clean areas / partial coverage (wave 2)

- **Fractured JSON:** `json_structure_analyzer.h`, `fractured_formatter.h`, `fractured_json-inl.h` escaping/encoding estimates, number measurement (double/int64/uint64/bigint/bool/null), table correctness (empty/duplicate keys, null containers, ragged rows, missing-column blank padding, comma modes, right alignment, nested cells, bracket padding), analyzer `current_opts_` lifetime, column/child index bounds, `dom.h` includes, test registration. Partial: line-by-line review of all `tests/fractured_json_tests.cpp` not complete, extreme option values (`indent_spaces`, `max_total_line_length`, `min_compact_array_row_items = 0`), deep-recursion stack usage, benchmark numbers for M4-W2-12, `fuzz/gen_fractured_json_corpus.py` not reviewed.
- **compile_time/reflection:** `compile_time_accessors.h:250-682`, `json_pointer_parser`, p1-07 fix verified present (no `value_unsafe()` in range), `extract_field` error path; `compile_time_json.h` API surface; `compile_time_json-inl.h` string escape/surrogate handling, UTF-8 validation, float overflow/denormal, integer range, empty arrays/objects, `type_builder`; `annotations.h:260-457`; `tests/compile_time/*`, `tests/reflection_autodetect_tests.cpp`, pointer tests, docs compared. Unresolved lead: unnamed bit-field `identifier_of` without `has_identifier` guard (`annotations.h:314-319`, `:402-410`).
- **Streaming:** `json_iterator-inl.h` `rewind`, skip tables, `skip_rest`/`skip_child`/`skip_value`/`skip_partial`, `has_backslash`, `count_digits`, `validate_number`/`validate_scalar`, `validate_container`, `visit_container` stack growth, token position assertions, `report_error`, `unescape`, `abandon`, `copy_to_buffer`; `document_stream` worker state machine, `run`/`finish`/`stop_thread`, construction/start, `next`/`next_batch`, delimiter skip, invalid-tail truncation, `current_index`/`source`/`error`; `parser-inl.h` `allocate`, `threaded` snapshot, development checks; `document-inl.h` `rewind`/`validate`/`visit`/`consume`/`raw_json`/`raw_json_token`, `document_reference`. No new confirmed bug; candidates left open: `source()`, `peek_root_length()` after truncation, `json_iterator-inl.h:1008` C++11 gating, shared-parser concurrent-stream semantics.
- **Build remainder:** `benchmark/dom/parse.cpp`, `benchmarker.h`, `benchmark.h`, `checkperf.cmake`, `perfdiff.cpp`, `parse_stream.cpp`, benchmark CMake; `fuzz/CMakeLists.txt`, `FuzzUtils.h`, `NullBuffer.h`, all 16 `fuzz_*.cpp` (only M4-W2-05 substantive; `FuzzData::get_stringview` `ulen < Size` off-by-one and hardcoded `/dev/shm/fuzz_padded.tmp` noted low-severity); workflows `ubuntu22*`, `ubuntu24-*`, `msys2*`, `macos`, `alpine`, `freebsd`, `emscripten`, `gcc16`, `aarch64`, `riscv64`, `loongarch64`, `ppc64`, `s390x`, `rvv-*`; `dependencies/CMakeLists.txt` offline logic; `tests/installation_tests/*`, `test_macros.h`, `test_main.h`; `singleheader/amalgamate.py` first 240 lines; `scripts/remove_trailing_whitespace.sh`, `detect_nonascii_sourcefiles.py`, `setupfortesting/*`.
- **Docs/nonstd/self-containment:** standalone C++11 syntax check passed for 15/19 top-level headers (`common_defs.h`, `simdjson_version.h`, `base.h`, `buffer_allocator.h`, `error.h`, `error-inl.h`, `implementation.h`, `minify.h`, `padded_string.h`, `padded_string-inl.h`, `padded_string_view.h`, `padded_string_view-inl.h`, `builder.h`, `compile_time_json.h`, `compile_time_json-inl.h`); `doc/parse_many.md`, `doc/implementation-selection.md`, `doc/tape.md`, `doc/basics_doxygen.md` read; `doc/dom.md` identifiers checked (parse_unpadded overloads, parse_into_document_unpadded, allocate, max_depth, set_max_capacity, DEFAULT_MAX_DEPTH, rbegin/rend, number_as_string, get_bigint, prettify, element_type::BIGINT all exist); `nonstd/string_view.hpp` full read (ODR/inline/template, warning push/pop, literals, stream inserter, find/rfind/find_first_of/find_last_of bounds, npos). Remaining: `doc/iterate_many.md`, `doc/performance.md`, `doc/compile_time.md`, `doc/compile_time_accessors.md`, `doc/sjmin.md`, `doc/ondemand_design.md`, `doc/growing.md`, `README.md`, examples; subheader self-containment (`jsonpathutil.h`, `jsonioutil.h`, `implementation_detection.h`); exceptions-off header compile guards; Windows min/max sweep; full ODR/constexpr leak sweep.
- **Edge cases:** `jsonpathutil.h` quoted keys, brackets, root `$`, index tokens, leading-zero/overflow, wildcard parsing/escaping; `minify.h`, `json_minifier.h`, `json_comment_scanner.h`, `json_comment_stripper.h`, fallback `strip_comments`/`minify`; `internal/json_escape.h` tables/finders/tail handling; `json_string_builder-inl.h` escaping capacity and `write_string_escaped`/`append_raw`. No new issue beyond M4-W2-10.

## Status
Wave 2 returned reports from all 7 agents (B1-B7). B3 found no fully confirmed new bug (candidates listed above); B5 returned a partial report after a stall and was stopped/resumed, with remaining docs/header items listed. Wave-1 report issue #3 now includes wave 2 above.
