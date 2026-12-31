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

---

# Machine 4 - Night audit report - wave 3

Wave 3 window: 14:53-15:33 UTC, 2026-12-31. Baseline: upstream `origin/master` `7ed5fb4` (all findings verified there). Static audit; verification agent built library objects but ran no runtime repros before the hard stop.

Agents (7 disjoint slices):

1. Fractured JSON remainder (tests, extreme options, recursion, corpus, builders)
2. Docs/header remainder (docs, examples, subheader self-containment, ODR, Windows hazards, exceptions-off headers)
3. Streaming leftovers (adversarial truncation, C++11/exceptions-off streaming, shared parser)
4. Reproducing wave-2 findings and remaining wave-1 repros
5. Builder/reflection serialization parity
6. Performance/allocation audit of Machine 4 paths
7. Portability/flags matrix and 32-bit arithmetic

## Findings

### M4-W3-01: `max_table_row_complexity` is ignored when compact-multiline analysis marks the array uniform (P2, bug)
- **Location:** `include/simdjson/dom/fractured_json-inl.h:168-174`, `:571-576`.
- **Evidence:** `analyze_array` sets `wants_table_columns = (enable_table_format && max_child_complexity <= max_table_row_complexity) || (enable_compact_multiline && max_child_complexity <= max_compact_array_complexity)` and calls `check_array_uniformity`, which fills `metrics.is_uniform_array`/`table_columns`. `decide_layout` then selects table mode using only `opts.enable_table_format && metrics.is_uniform_array && width-fits`, never rechecking `max_table_row_complexity`. Defaults have `enable_compact_multiline=true`, `max_compact_array_complexity=2`, so flat object arrays are marked uniform for compact-multiline and table mode is still selected even when the caller sets `max_table_row_complexity = 0` (documented: rows may only be scalars). Repro: `opts.max_table_row_complexity = 0; opts.max_total_line_length = 30; simdjson::fractured_json_string(R"([{"a":1,"b":2},{"a":3,"b":4}])", opts)` renders table-aligned object rows instead of expanded objects.
- **Suggested fix:** track table eligibility separately from compact-multiline uniformity (e.g. `bool table_row_complexity_ok` in `element_metrics` set from `max_child_complexity <= opts.max_table_row_complexity`) and require it in the table branch of `decide_layout`; avoid `max_table_row_complexity + 1` without an overflow guard.
- **Confidence:** high (static trace).

### M4-W3-02: Fractured formatter/analyzer recurse without a depth guard (P2, bug/stack exhaustion)
- **Location:** `include/simdjson/dom/fractured_json-inl.h:49-70` (`analyze_element`), `:131-219` (`analyze_array`/`analyze_object`), `:320-418` (`build_table_columns`), `:671-695` (`format_element`), `:697-719` (`format_array`), `:1148-1191` (`format_array_expanded`/`format_object`), `:1230-1266` (`format_object_expanded`); compare `include/simdjson/dom/serialization-inl.h:273-275,303-308,332-337` where the DOM serializer caps recursion at `MAX_DEPTH = 16`.
- **Evidence:** every nested array/object produces a C++ stack frame during both analysis and formatting; there is no depth counter, iterative fallback, or cap. The DOM parser has a configurable maximum depth, but the formatter imposes no independent bound; on small-stack/sanitizer builds or with raised parser depth limits, a valid deeply nested document can exhaust the stack. `internal::string_builder::append` switches to an iterative loop every 16 levels specifically to bound stack use.
- **Suggested fix:** enforce a documented depth limit in `fractured_json` returning an error for result-based APIs, or make analyzer/formatter iterative/explicit-stack, or cap recursion with a non-recursive fallback; align at minimum with the existing bounded-recursion strategy.
- **Confidence:** medium-high (static; exact threshold not measured).

### M4-W3-03: Extreme fractured JSON option values overflow and silently change/disable layout (P3, bug)
- **Location:** `include/simdjson/dom/fractured_json-inl.h:548` (`opts.max_compact_array_complexity + 1` wraps at `SIZE_MAX` to 0), `:450-452, :534-538, :543-545, :564-566` (unchecked `(depth + 1) * indent_spaces` / `depth * indent_spaces`), `:604-607` (`print_indents` loops `depth * indent_spaces`; `indent_spaces = SIZE_MAX` at depth 1 attempts `SIZE_MAX` iterations), `:847-849` (same product for aligned compact multiline).
- **Evidence:** public `size_t` options have no validation/saturation; the fuzzer bounds `indent_spaces` (`fuzz/fuzz_fractured_json.cpp`: `kMaxIndent=32`) but direct API callers are not bounded. `max_compact_array_complexity = SIZE_MAX` deterministically disables compact multiline; `indent_spaces = 2^63` at depth 2 wraps to 0 and emits no indentation.
- **Suggested fix:** clamp/validate options at public entry points (or saturate budget/indent arithmetic with checked helpers); compute `complexity <= max_compact + 1` as `complexity - 1 <= max_compact` (after the nonempty check).
- **Confidence:** high for overflow logic; P3 because options are caller-controlled.

### M4-W3-04: `padded_string_view.h` is not self-contained in C++17 (`std::variant` with incomplete `padded_string`) (P2, bug/header self-containment)
- **Location:** `include/simdjson/padded_string_view.h:155` (`std::variant<simdjson::padded_string_view, simdjson::padded_string> storage;`), with `padded_string` only forward-declared at `include/simdjson/base.h:54`; `padded_string_view.h` includes `base.h` and `error.h` but not `padded_string.h`.
- **Evidence:** in C++17 libstdc++ instantiates `_Traits<...>` for `std::variant`, requiring `padded_string` to be complete. Repro on extracted origin/master headers: `printf '#include "simdjson/padded_string_view.h"\n' > t.cpp; g++ -std=c++17 -fsyntax-only -I/tmp/m4w3-om/include t.cpp` fails with `invalid use of incomplete type 'struct simdjson::padded_string'` from `/usr/include/c++/13/type_traits:3254` (`padded_string_view-inl.h` standalone fails identically). Including `simdjson/padded_string.h` first makes it pass; C++11 passes because the `#if SIMDJSON_CPLUSPLUS17` block is skipped. Distinct from M4-W2-15 (dom.h/ondemand.h/convert.h).
- **Suggested fix:** include `"simdjson/padded_string.h"` in `padded_string_view.h` (no cycle: `padded_string.h` includes only `base.h`, `error.h`, `error-inl.h`), or store the `padded_string` alternative indirectly and define the variant later; add a standalone-header C++17 compile test.
- **Confidence:** high (deterministic compiler reproduction).

### M4-W3-05: Reflected `size_bound` consumes single-pass input ranges, so `to_json`/`append` can emit `[]` (P2, bug/data loss)
- **Location:** `include/simdjson/generic/builder/json_builder.h:748-763` (`bound_detail::size_bound` container branch), called from `append_bounded` `:780-798` and `to_json` `:884-890`; `atom(w, t)` `:387-406`.
- **Evidence:** `concepts::container_but_not_string<T>` (`include/simdjson/concepts.h:169-171`) accepts any `std::ranges::input_range<T>`, including non-forward, const-iterable single-pass ranges. For a bounded type, `to_json`/`append_bounded` calls `size_bound(t)` first; the arithmetic fast path calls `std::ranges::distance(t)` (`:752`) and the general path iterates `for (const auto& item : t)` (`:759-762`), consuming the range. `atom(w, t)` (`:387-406`) then calls `t.begin()` again and finds it exhausted, writing `"[]"` with `SUCCESS`. `is_bounded_v` is true (`:667-668`), so this path is always taken. The non-reflection `string_builder` generic range path (`json_string_builder-inl.h:634-672`) iterates once and is unaffected (parity break). Repro sketch: a const-iterable input-only range of `int` (custom generator view with `begin() const`, `end() const`, input iterator); `simdjson::to_json(range)` returns `"[]"` instead of `"[1,2,3]"`.
- **Suggested fix:** only use the pre-sizing unchecked path for `forward_range` (or `sized_range` for the arithmetic fast path); for input-only ranges fall back to the checked writer and a single pass; guard `std::ranges::distance` to sized/forward ranges.
- **Confidence:** high from code evidence; not compile-tested.

### M4-W3-06: `extract_from` / `extract_fractured_json` ignore `require_custom_serialization<T>` (P2/P3, bug/parity)
- **Location:** `include/simdjson/generic/builder/json_builder.h:994-1008` (`extract_from(string_builder&, ...)`), `:946-989` (`extract_fields`), `:1034-1042` (global `extract_from`); fractured wrapper `include/simdjson/generic/builder/fractured_json_builder.h:67-82`.
- **Evidence:** `to_json`/`append` route types with `tag_invoke(serialize, ...)` to `append` -> `b.append(z)` (`json_builder.h:875-879`; bounded predicate returns false at `:658-659`). `extract_from` is constrained only by `std::is_class_v<T> && sizeof...(FieldNames) > 0` and unconditionally wraps `{`...`}` around `extract_fields`, which walks `nonstatic_data_members_of(^^T)` and never checks `require_custom_serialization`. For a custom-serialized class, `extract_from<...>` emits raw data members (or `{}` if none are public) instead of the adapter's JSON, with no compile-time diagnostic.
- **Suggested fix:** constrain `extract_from`/`extract_fractured_json` against `require_custom_serialization<T>` (clear static_assert), or route the top-level object through its adapter if per-field extraction is not meaningful.
- **Confidence:** high from code evidence; not compile-tested.

### M4-W3-07: `extract_from` ignores `transparent` on the extracted type (P3, bug/parity)
- **Location:** `include/simdjson/generic/builder/json_builder.h:518-530` (`atom_object` transparent path) vs `:994-1008` (`extract_from`) and `:946-989` (`extract_fields`).
- **Evidence:** `to_json(UserId{17})` for `struct [[= simdjson::transparent]] UserId { int64_t value; };` writes `17` via `atom_object` (`:519-523`). `extract_from<"value">(UserId{17})` always writes `{`...`}` (`:1000-1006`) and `extract_fields` emits `"value":17` (`:965-985`); `requested_json_keys_match_members` accepts the member name, so it succeeds and returns `{"value":17}`. `extract_fractured_json` inherits the mismatch, breaking the documented "transparent = serialized as the single member" contract and extract/to_json parity.
- **Suggested fix:** reject `transparent` types in `extract_from` with a static_assert, or emit the single member's value directly (no braces/key) for transparent types.
- **Confidence:** high from code evidence.

### M4-W3-08: `transparent` serialization ignores `skip_serializing` / `skip_serializing_if` on its single member (P3, bug/annotation semantics)
- **Location:** `include/simdjson/generic/builder/json_builder.h:517-530` (`atom_object`), `:764-766` (`size_bound` transparent branch).
- **Evidence:** `transparent_member(^^T)` (`include/simdjson/annotations.h:431-444`) only excludes members annotated `skip`. `atom_object` then calls `atom_member<dm>(w, t.[:dm:])` directly without `is_serialized_member(dm)` or `should_serialize<dm>(...)`. A transparent struct whose sole member is marked `[[= simdjson::skip_serializing]]` is still serialized, and `[[= simdjson::skip_serializing_if<...>]]` is never evaluated even when true; `size_bound` mirrors the bypass. (`skip` itself triggers the "requires exactly one data member" consteval error instead of a skipped/empty representation.)
- **Suggested fix:** run the same `is_serialized_member`/`should_serialize` gate in the transparent branch (and bound) as in `atom_fields`; define what an omitted transparent member means (e.g. `{}` or compile-time error).
- **Confidence:** high from code evidence.

### M4-W3-09: `dom::to_string`/`prettify`/`minify` copy the formatter buffer into a new `std::string` (P2/perf)
- **Location:** `include/simdjson/dom/serialization.h:292-300` (`to_string`), `:319` (`minify`), `:348-353` (`prettify`); backing buffer `:79-157`, growth `:144-150`.
- **Evidence:** `internal::string_builder` writes through `vector_with_small_buffer`, allocating with `new char[new_capacity]` when output exceeds its 64-byte inline buffer (`:144-150`). `to_string` then returns `std::string(answer.data(), answer.size())` (`:299`), and `prettify` does the same (`:352`). Any output over 64 bytes requires two heap allocations and copies the entire formatted document once more before freeing the formatter buffer. `minify(T)` delegates to `to_string` (`:319`).
- **Suggested fix:** back the formatter with `std::string` or add a move-out method that hands the heap allocation to the returned `std::string` without copying; reserve/copy only for the small-buffer case.
- **Confidence:** high, static; candidate needs benchmark.

### M4-W3-10: Builder string escaping reserves 6x worst case even for unescaped strings (P2/perf)
- **Location:** `include/simdjson/generic/builder/json_string_builder-inl.h:277-303` (`:285` `capacity_check(6 * input.size())`, `:298` `capacity_check(2 + 6 * input.size())`); also `include/simdjson/dom/serialization-inl.h:213-227` reserves `6 * size + 2`.
- **Evidence:** both standard escaping paths reserve 6x regardless of whether the string contains escapable bytes; `write_string_escaped` then scans and copies (`include/simdjson/internal/json_escape.h:201-233`). On a default 1024-byte builder, appending a plain 300-byte string requests 1802 bytes and grows to 2048 for roughly 302 bytes of output. The contiguous-string-range overload already avoids this via size estimate plus small slack and a slow path (`json_string_builder-inl.h:570-623`).
- **Suggested fix:** reserve `input.size() + small_slack` and use a grow-on-overflow slow path, or compute exact escaped length with a cheap pre-scan; apply same change to DOM `base_formatter::string`.
- **Confidence:** high, static; candidate needs benchmark.

### M4-W3-11: Fractured table formatting allocates three temporary vectors per row (P2/perf)
- **Location:** `include/simdjson/dom/fractured_json-inl.h:973-1005` (`format_table_object_row`), `:1007-1034` (`format_table_array_row`), invoked per row from `:856-877`.
- **Evidence:** every object row constructs `std::vector<bool> found(num_columns, false)`, `std::vector<dom::element> values(num_columns)`, and `std::vector<const element_metrics*> value_metrics(num_columns, nullptr)` (`:977-979`); array rows allocate the same three at `:1011-1013`. `format_table_row` (`:1036-1050`) runs inside the row loop (`:856-877`), so an R x C table performs `3 * R` heap allocations plus zero-initialization for scratch storage that dies each row. Distinct from M4-W2-12 (quadratic formatting cost): this is per-row fixed-cost allocation.
- **Suggested fix:** allocate the three scratch buffers once per table/compact-multiline array and reuse them for every row, or use a small reusable frame/struct owned by `fractured_string_builder`.
- **Confidence:** high, static; candidate needs benchmark.

### M4-W3-12: JSONPath wildcard parsing heap-allocates on every call, even without wildcards (P3/perf)
- **Location:** `include/simdjson/jsonpathutil.h:230-247` (`split_json_path`), `:258-266` and `:272-353` (`parse_wildcard_json_path`); call sites `include/simdjson/generic/ondemand/value-inl.h:475`, `array-inl.h:191`, `object-inl.h:367`.
- **Evidence:** On-Demand `for_each_at_path_with_wildcard` stores `const std::vector<json_path_segment> path = internal::split_json_path(json_path);`, so even `$.a.b` allocates a vector. DOM `parse_wildcard_json_path` stores `std::vector<std::string> steps` (`:261`) and allocates one `std::string` per leading segment (`:338-341`). Once per query rather than per node (earlier quadratic re-scan already fixed), but repeated queries still pay heap allocations where keys are already `string_view`s into the caller's path.
- **Suggested fix:** On-Demand: return segments in a small fixed-size inline buffer or single flat allocation; DOM: keep step keys as offsets/views into `json_path` and escape only into one flat pointer string, avoiding one allocation per segment.
- **Confidence:** medium-high, static; benefit likely visible for small/repeated queries; candidate needs benchmark.

## Verification notes and corrections (agent C4)

- **M4-W2-11 correction:** `tests/fractured_json_tests.cpp:1587-1651` (`always_expand_depth_test`) does include a root uniform array at `always_expand_depth = 0` and explicitly asserts table-aligned rows (`~1609-1636`). So the threshold depth is covered, but the test encodes table layout rather than the finding's "fully expanded" expectation. This is a contract-vs-test conflict needing maintainer decision (test vs header doc). Severity effectively P3.
- **M4-W2-10:** existing tests explicitly lock in `arr/obj.at_pointer("") == INVALID_JSON_POINTER` (`tests/ondemand/ondemand_json_pointer_tests.cpp:404-405`) while `value.at_pointer("")` succeeds (`:415`). A fix must update those assertions.
- **M4-W1-05:** `tests/dom/pointercheck.cpp:216-217` tests only single-tilde invalid cases; no multi-tilde-on-scalar coverage.
- **M4-W1-06:** only `tests/dom/json_path_tests.cpp:793` (`"$.array."` on an array node) found; no test of `"$."`, `"$..a"`, or object empty-key paths.
- **Lead (b) confirmed statically:** `convert-inl.h:181-183` `to_adaptor<T>::operator()(simdjson_result<ondemand::value>&) const noexcept { return val.get<T>(); }`; `value.h:956` `get<T>()` returns `simdjson_result<T>`, whose `operator T()` throws `simdjson_error` on error (exceptions on) inside a `noexcept` function -> `std::terminate`. Internal/private API; no compile probe run.
- **Lead (c) confirmed:** `error-inl.h:10-12` returns true for `TAPE_ERROR || INCOMPLETE_ARRAY_OR_OBJECT || OUT_OF_ORDER_ITERATION || DEPTH_ERROR` (doc lists first two).
- **C++26 reflection findings M4-W2-01/02/03/04:** cannot be compiled on this machine (`g++ 13.3.0`, `clang++ 18.1.3`; no `-std=c++26`/`-freflection` support); static verification only.
- Setup built `/tmp/c4tree` from origin/master, `/tmp/c4/simdjson.o` (8.9s at `-O0`) and `/tmp/c4/simdjson_asan.o`; no runtime repro binary was executed before the hard stop; M4-W2-13 and M4-W2-12 not re-read this wave.

## Clean areas / partial coverage (wave 3)

- **Docs/headers:** standalone `-fsyntax-only` C++11/C++17 (exceptions on and `SIMDJSON_EXCEPTIONS=0`) for top-level headers `annotations.h`, `base.h`, `buffer_allocator.h`, `builder.h`, `builtin.h`, `common_defs.h`, `compiler_check.h`, `compile_time_json.h`/`-inl.h`, `concepts.h`, `constevalutil.h`, `dom.h`/`ondemand.h`/`convert.h` (known M4-W2-15 failures), `error.h`/`-inl.h`, `implementation_detection.h`, `implementation.h`, `jsonioutil.h`, `jsonpathutil.h`, `minify.h`, `padded_string.h`/`-inl.h`, `padded_string_view.h`/`-inl.h` (M4-W3-04), `portability.h`, `simdjson.h`, `simdjson_version.h`, plus kernel headers `fallback.h`, `haswell.h`, `icelake.h` (x86 host; arm64/lsx/ppc64/rvv-vls fail only due to missing target intrinsics, expected). `examples/quickstart/*.cpp` compile in C++17; noexceptions variants compile cleanly. `doc/compile_time.md`, `doc/compile_time_accessors.md`, `doc/sjmin.md` cross-checked against implementation. Remaining: `doc/iterate_many.md`, `doc/performance.md`, `doc/ondemand_design.md`, `doc/growing.md`, `README.md`, doc snippet compile checks, `sjmin` behavior, ODR/constexpr leak sweep, Windows min/max sweep, exceptions-off guards beyond header compiles. (Streaming/path C3/C7 agent results are recorded in the wave-3 status section below if returned before publication.)
- **Streaming (C3):** no new confirmed findings. Checked DOM/On-Demand `document_stream` source/truncation state on origin/master (truncated_bytes, next, start, next_batch_start, set_bounded_batch, move ctor/assignment, worker lifecycle; next_batch, next_document, skip_to_delimiter, run_stage1, end_batch_before_invalid_tail, end_of_complete_documents, load_from_stage1_thread). Traced nonzero trailing padding through stage-1 partial/final modes for whitespace-, comma-, and json_sequence formats: DOM `set_bounded_batch()` and On-Demand `end_batch_before_invalid_tail()` read only the sentinel byte in the padded region, and sentinels are initialized before early returns in `src/generic/stage1/json_structural_indexer.h` and `src/fallback.cpp`. Truncation plus `raw_json_token()`/`peek_root_length()`: `token_iterator-inl.h` (`peek_length`, `peek_root_length`) and `document-inl.h` (`raw_json`, `raw_json_token`); truncated-last-document underflow fixed on origin/master (guard + min of +1/+2 sentinels), existing tests `tests/ondemand/ondemand_document_stream_tests.cpp::raw_json_token_in_truncated_last_document` and `raw_json_ends_on_the_document` cover it. Development-checks string-read tracking: `start_string_pass()` calls in `json_iterator` ctor/rewind and both `next_document()` paths; `next_batch()` reconstructs `json_iterator` bumping the pass; parser swap swaps implementation/string_buf/string_reads/string_pass together and monotonic pass counter prevents stale marks. Compile check of origin/master archive with `g++ -std=c++11 -fno-exceptions -DSIMDJSON_EXCEPTIONS=0 -DSIMDJSON_DEVELOPMENT_CHECKS=1 -DSIMDJSON_THREADS_ENABLED=1` including `simdjson.h` and instantiating DOM and On-Demand `document_stream` types passed with no diagnostics. Parser threading/move/shared-parser surface (threaded capture, stage1_thread_parser setup, swap, document_stream move assignment ordering) no new lifetime/race bug beyond M4-W1-21/22. `abandon()`/`rewind()` during streams guarded consistently with fixed p1-05/p1-06. Unresolved candidates: On-Demand `iterator::source()` scalar branch (`document_stream-inl.h:672-681`) indexes `structural_indexes[cur_struct_index]` without explicit `n_structural_indexes` bound check (sentinels likely make it safe; brute-force differential not completed); `peek_root_length()` on comma-delimited scalar documents includes dropped root comma in `raw_json_token()` (comment in `tests/ondemand/ondemand_number_tests.cpp` around line 984; likely intended); `source()`/`truncated_bytes()` under CAPACITY/mid-stream errors, multi-stream same-parser interleaving, `parser::threaded` toggled before/after stream construction not finished.
- **Fractured JSON:** all 2706 lines of `tests/fractured_json_tests.cpp` read; `fractured_json_builder.h`, `fractured_json.h` API surface, `fuzz/gen_fractured_json_corpus.py`, `fuzz/fuzz_fractured_json.cpp`, `tests/builder/static_reflection_fractured_json_tests.cpp` checked. Known M4-W2-11/12/13/14 excluded. Remaining: runtime confirmation of M4-W3-01/03, stack-overflow depth threshold, perf review of nested table-column construction.
- **Builder/reflection:** key escaping runtime vs consteval, size bound arithmetic (strings bool/int/float/maps/optionals/smart pointers/enums/flatten/transparent) no overflow/off-by-more-than-slack on 64-bit, extract_from flatten recursion, should_serialize in extract_fields, bounded vs unbounded dispatch, recursive-type outlining, to_json_string/extract_fractured_json error propagation, direct vs reflected outputs for strings/chars/numbers/containers/options/unique_ptr/maps, enum serialization with rename_all/rename/aliases. Remaining: compile-confirmation of findings, `std::pair`/`std::tuple`/non-string-keyed maps in reflected atom, embedded-NUL key truncation, inheritance (not on origin/master).
- **Performance:** minify/strip_comments dispatch wrappers add only implementation dispatch/atomic lookup; On-Demand serialization `to_json_string` returns trimmed raw views with no heap allocation; `direct_parse.h`/`convert-inl.h` single-pass; `assign_plain_string` uses `resize_and_overwrite`; builder integer-array/to_json_array stack path no defect. Remaining: padded_string/error paths, DOM/On-Demand at_pointer beyond conversion, fractured_json-inl.h after line 1100, source-facing serialization call paths, benchmarks.

## Status
Wave 3 returned reports from C1, C2, C3, C4, C5, C6. C7 (portability/flags matrix) did not return before publication; its remaining items continue in wave 4.

## Late wave-3 additions (agent C7 returned after initial publication)

### M4-W3-13: POSIX `padded_memory_map` truncates/overflows 32-bit sizes (P2, bug; refines M4-W1-03)
- **Location:** `include/simdjson/padded_string-inl.h:411-412` (`size = static_cast<size_t>(st.st_size); size_t total_size = size + SIMDJSON_PADDING;`).
- **Evidence:** no check that `st.st_size` fits `size_t` and no `size + SIMDJSON_PADDING` overflow check. On 32-bit POSIX with 64-bit `off_t`, a file larger than 4 GiB truncates: `2^32 + N` yields `size = N`, the anonymous `mmap(N+64)` succeeds, `mmap(..., N, MAP_FIXED, fd, 0)` succeeds, and `view()` returns a silently truncated prefix as a valid map. A size near `SIZE_MAX` wraps `total_size`, then the `MAP_FIXED` map of the huge `size` fails or mismatches the reservation. The Windows branch (`:464-470`) explicitly rejects `file_size > SIZE_MAX - SIMDJSON_PADDING` under `SIMDJSON_IS_32BITS`; also its `file_region` round-up at `:488` is not covered for sizes in `(SIZE_MAX-4095, SIZE_MAX-64]`.
- **Suggested fix:** reject negative or `uint64_t(st.st_size) > SIZE_MAX - SIMDJSON_PADDING` before casting/adding, returning an invalid map; guard the Windows round-up too.
- **Confidence:** high on code; impact limited to 32-bit POSIX with multi-GiB files.

### M4-W3-14: `padded_input` on empty input claims padding over a null/unchecked buffer (P2/P3, bug/memory safety)
- **Location:** `include/simdjson/padded_string_view-inl.h:179-197` and `:225-230`.
- **Evidence:** `padded_input(std::string_view sv)` / `padded_input(const char* data, size_t length)` call `needs_allocation(...)`; `needs_allocation` returns `false` immediately when `len == 0` (`:226`). The constructors then store `padded_string_view(sv.data(), 0, 0 + SIMDJSON_PADDING)` (`:184-185`, `:194-195`). `padded_input(std::string_view{})` creates a view over `data() == nullptr` with `capacity() == 64`; `padded_input("", 0)` at a buffer ending on a page boundary claims 64 readable bytes without the page-crossing check given to non-empty views. Any caller passing the resulting view to `parse` can load up to 64 bytes past null or an unmapped address. Distinct from M4-W1-03 (padded_memory_map) and the lead (a) default-constructed padded_string (stage1 empty short-circuit verified).
- **Suggested fix:** treat `len == 0` like nonzero: reject `buf == nullptr`, and either return capacity 0 or run the page-crossing check with `padding` and allocate an empty `padded_string` if the bytes are not safely in the current page.
- **Confidence:** medium-high on code; did not finish tracing whether every parse entry rejects `data() == nullptr` before stage 1.

### M4-W3-15: 64-bit MinGW `padded_string::load` limited to 2 GiB (32-bit `long` fseek/ftell) (P3, portability)
- **Location:** `include/simdjson/padded_string-inl.h:192-213` and `:250-271`; `include/simdjson/portability.h:21-22`.
- **Evidence:** the large-file path is `#if SIMDJSON_VISUAL_STUDIO && !SIMDJSON_IS_32BITS` using `_fseeki64`/`_ftelli64`; `SIMDJSON_VISUAL_STUDIO` is defined only under `_MSC_VER` (`portability.h:21`). On 64-bit MinGW (`_WIN32`, `__GNUC__`, no `_MSC_VER`) the `#else` branch compiles `std::fseek`/`std::ftell` with 32-bit `long` (LLP64), and lines 209/267 reject `llen == LONG_MAX`; files >= `LONG_MAX` return `IO_ERROR` even though `padded_string.h:133-134` warns only about 32-bit systems.
- **Suggested fix:** use `#if defined(_WIN32) && !SIMDJSON_IS_32BITS` for `_fseeki64`/`_ftelli64` (MSVC, clang-cl, MinGW provide them via CRT), keeping `fseek`/`ftell` for POSIX and 32-bit.
- **Confidence:** high on preprocessor logic; functional file-size limit, not a crash.

### M4-W3-16: `SIMDJSON_DEBUG_BLOCK` expands to undefined macro names (P3, macro bug; currently unused in tree)
- **Location:** `include/simdjson/common_defs.h:70-79`.
- **Evidence:** under GCC/Clang, `#define SIMDJSON_DEBUG_BLOCK(name, block) BEGIN_DEBUG_BLOCK(name); block; END_DEBUG_BLOCK(name);` expands to unprefixed `BEGIN_DEBUG_BLOCK` / `END_DEBUG_BLOCK` (the real macros are `SIMDJSON_BEGIN_DEBUG_BLOCK` / `SIMDJSON_END_DEBUG_BLOCK`), so any use fails to compile. `grep` confirms no in-tree callers.
- **Suggested fix:** use `SIMDJSON_BEGIN_DEBUG_BLOCK(name)` / `SIMDJSON_END_DEBUG_BLOCK(name)` and wrap in `do { ... } while (0)`.
- **Confidence:** high (static text); low practical impact.

### C7 clean areas
- `jsonpathutil.h`: `parse_json_pointer_array_index` overflow guard exact (`array_index > (SIZE_MAX - digit)/10`), signed/unsigned char digit conversion safe; `get_next_key_and_json_path`, `split_json_path`, `parse_wildcard_json_path` bounds consistent. `padded_string_view-inl.h`: `slice_at` overflow guards, padding/underflow checks, `remove_utf8_bom`, `pad`/`pad_with_reserve`, `needs_allocation` modulo/uintptr arithmetic. `padded_string-inl.h`: `allocate_padded_buffer` overflow check, `append` overflow check, builder `reserve` overflow guards, Windows `size == 0`/32-bit guard, POSIX zero-size returns invalid cleanly. `json_string_builder-inl.h` partial: `capacity_check` overflow, 6x guards, integer-array bounds, string range bounds, `grow_buffer`/`move_to`. `convert-inl.h` partial: direct buffer length/capacity guards. C7 did not run the compile-file matrix (covered by D3 in wave 4) and did not finish fractured_json/reflected builder/MSVC/signedness sweeps.

---

# Machine 4 - Night audit report - wave 4

Wave 4 window: 15:27-16:07 UTC, 2026-12-31. Baseline: upstream `origin/master` `7ed5fb4` (all findings verified there). Static audit plus standalone runtime repros against an extracted origin/master tree; no repo changes, no CMake builds.

Agents (7 disjoint slices):

1. Runtime reproduction and minimal-fix validation for open findings
2. Docs remainder, doc snippets, sjmin behavior
3. Portability/flags matrix and 32-bit arithmetic (C7 leftovers)
4. Streaming unresolved candidates
5. Tools/scripts/benchmark remainder
6. Fractured JSON runtime, reflection edge cases
7. ODR/static-inline/constexpr sweep, exceptions-off guards, Windows hazards, subheader self-containment

## Findings

### M4-W4-01: `release.py` upstream freshness check is a no-op (`git log HEAD..` == `HEAD..HEAD`) (P3, release script bug)
- **Location:** `tools/release.py:46-50`.
- **Evidence:** after `git remote update`, the script runs `call_command(["git", "log", "HEAD..", "--oneline"])` and exits only if output is non-empty. A revision range with both sides omitted defaults to `HEAD`, so `HEAD..` expands to `HEAD..HEAD`, always empty. The check cannot detect that local `master` is behind `origin/master`; a release can be cut from a stale checkout. (p1-13 fixed the separate amalgamation exit-code bug at lines 157-158, not re-reported.)
- **Suggested fix:** compare against the upstream ref explicitly, e.g. `git log HEAD..@{upstream} --oneline` (or `HEAD..origin/master`), and check the command's return code.
- **Confidence:** high.

### M4-W4-02: Double result differ reports mismatch but returns success; sign-different ULP distance uses 32-bit float bias (P3, benchmark correctness)
- **Location:** `benchmark/json_benchmark/diff_results.h:115-125` and `:128-135`.
- **Evidence:** in `result_differ<double,double>::diff`, the `different` branch calls `state.SkipWithError(...)` and then unconditionally `return true;` (line 125). Other specializations return `false` on mismatch, and `run_json_benchmark` relies on `if (!bench.diff(state, reference)) return;` (`benchmark/json_benchmark/run_json_benchmark.h:38`) to stop; a double mismatch still runs the full benchmark loop. Separately, `f64_ulp_dist` (line 134) uses `0x80000000` (2^31, float-scale) instead of a 64-bit double sign bias in the opposite-sign branch (`int64_t(ub ^ ua) < 0`), so the distance for opposite-sign values (including `-0.0` vs `+0.0`) is nonsensical. Reachable for `point` comparisons (`benchmark/json_benchmark/point.h:16-18`) used by `kostya`/`large_random` benchmarks (generated inputs are non-negative).
- **Suggested fix:** return `false` after `SkipWithError`; replace opposite-sign ULP distance with a correct double implementation (mask sign bit and add 64-bit bias, or normalize sign-magnitude to monotonic integer).
- **Confidence:** high for `return true`; medium-high for the constant.

### M4-W4-03: `parse_stream.cpp` baseline and best-batch modes are unreachable; baseline parse errors are ignored (P3/perf, broken benchmark mode)
- **Location:** `benchmark/dom/parse_stream.cpp:13-15`, `:33-69`, `:130-166`.
- **Evidence:** `test_baseline`, `test_per_batch`, `test_best_batch` are file-scope booleans initialized at lines 13-15 and never assigned from `argv` or anything else; `main` only checks `argc`, so the entire baseline block (lines 33-69) and best-batch block (lines 130-166) are dead code. Inside the dead baseline block, `parser.parse(line);` at line 54 discards the result, and `parse_res` is initialized to `SUCCESS` and never updated, so the failure check at lines 65-68 is also dead. `<sstream>` is used without an explicit include.
- **Suggested fix:** add CLI flags to set these booleans (or delete dead modes); capture the parse error (`auto err = parser.parse(line).error(); if (err) parse_res = err;`) or exit immediately; include `<sstream>`.
- **Confidence:** high.

### M4-W4-04: `scripts/transitions` cannot run: include path and Makefile output path are stale (P3, broken dev script)
- **Location:** `scripts/transitions/generatetransitions.cpp:1`, `scripts/transitions/Makefile:1-7`.
- **Evidence:** `generatetransitions.cpp:1` includes `"../src/stage3_ape_machine.cpp"`, resolving relative to `scripts/transitions/` to `scripts/src/stage3_ape_machine.cpp` (no such directory). The Makefile declares target `../../include/transitions.h` (line 1) but the recipe writes `../../include/jsonparser/transitions.h` (line 4), so even if compilation worked the declared output would never be produced. Legacy, unreferenced by any build/CI file.
- **Suggested fix:** remove the stale script, or update it to the current stage-2 dispatch source and fix output path/declared target.
- **Confidence:** high.

### M4-W4-05: `perfdiff` tab-field error handling wraps `npos` to 0 and can throw uncaught (P3, benchmark check-script error path)
- **Location:** `benchmark/dom/perfdiff.cpp:46-57`.
- **Evidence:** in `readThroughput`, when fewer than 5 tabs are found, line 51 prints an error but does not return/fail; line 53 does `pos++` where `pos == std::string::npos`, wrapping to `0`. The loop then searches from 0 and `line.substr(pos)` / `std::stod` is applied to the whole line, which for a non-numeric diagnostic line throws uncaught `std::invalid_argument` instead of reporting malformed benchmark output cleanly. Normal `parse -t` output has enough fields, so this is an error-path bug.
- **Suggested fix:** on `pos == npos`, print error and return/exit failure (or wrap `std::stod` in try/catch with a clear diagnostic); use checked bounds rather than incrementing `npos`.
- **Confidence:** high.

### M4-W4-06: `doc/sjmin.md` documents a `sjq` tool and `SIMDJSON_SJQ` option that do not exist in the repo (P2, doc/contract mismatch)
- **Location:** `doc/sjmin.md:33-35`, `:146`, `:149`, `:185`.
- **Evidence:** lines 33-35 say "With `SIMDJSON_BUILD_TOOLS=ON`, the [`sjq`](../tools/sjq/README.md) processor is built and installed as well; pass `-D SIMDJSON_SJQ=OFF` to build `sjmin` alone." `git ls-tree origin/master tools/` contains only `CMakeLists.txt`, `prepare_doxygen.sh`, `release.py`, `sjmin.cpp`, `vendor_fast_float.sh`; no `tools/sjq/`, no `SIMDJSON_SJQ` option anywhere in the tree. `README.md:198` describes `sjq` as a separate project (`https://github.com/simdjson/sjq`), so the relative links at lines 34 and 146 are dead and examples `sjq empty data.json && sjmin data.json` (line 149) and `sjq -c .` (line 185) rely on a binary this build does not produce.
- **Suggested fix:** remove the `sjq` build/install claim and `-D SIMDJSON_SJQ=OFF` sentence; link `sjq` to `https://github.com/simdjson/sjq`; keep `jq`/`sjq` examples only as external tools.
- **Confidence:** high.

### M4-W4-07: `doc/iterate_many.md` contains a C++ syntax error in the C++20 `tag_invoke` snippet (P3, docs)
- **Location:** `doc/iterate_many.md:842`.
- **Evidence:** `std::cerr << simdjson::error_message(error); << std::endl;` — a stray `;` terminates the statement before `<< std::endl`; extracted snippet compiled with `g++ -std=c++20 -fsyntax-only -I include` fails with `error: expected primary-expression before '<<' token`.
- **Suggested fix:** remove the semicolon after `simdjson::error_message(error)`.
- **Confidence:** high.

### M4-W4-08: `doc/performance.md` server-loop snippets do not compile (P3, docs)
- **Location:** `doc/performance.md:93-102`, `:109-119`.
- **Evidence:** both snippets contain duplicate variable declaration `padded_string json;` followed by `padded_string json = padded_string::load(request.body);` (lines 96-97 and 113-114; GCC: "redeclaration of 'simdjson::padded_string json'"); `parser.allocate(1000*1000)  // Fix the capacity to 1 MB` (line 110) misses a semicolon; `auto error = parser.iterate(json);` (lines 98, 115) yields `simdjson_result<ondemand::document>`, not `error_code`, so `if (error == CAPACITY)` (lines 100, 117) fails ("no match for 'operator=='"); line 94 also references `json` before any declaration.
- **Suggested fix:** remove duplicated declaration, extract the document with `ondemand::document doc; auto error = parser.iterate(json).get(doc);`, compare `error == CAPACITY`, add missing semicolon.
- **Confidence:** high.

### M4-W4-09: `doc/sjmin.md` example version is stale (`5.3.0` vs current `5.6.0`) (P3, docs)
- **Location:** `doc/sjmin.md:73-76`.
- **Evidence:** doc shows `sjmin (simdjson) 5.3.0`; `tools/sjmin.cpp:68` prints `SIMDJSON_VERSION`, and `include/simdjson/simdjson_version.h:7` defines `"5.6.0"` on origin/master (singleheader also 5.6.0), so actual output is `sjmin (simdjson) 5.6.0`.
- **Suggested fix:** update example to `5.6.0` or avoid hard-coding a version.
- **Confidence:** high.

### M4-W4-10: `doc/iterate_many.md` Windows `padded_memory_map` fallback description contradicts implementation (P3, docs)
- **Location:** `doc/iterate_many.md:306-312`.
- **Evidence:** doc says "for those rare cases, it transparently falls back to reading the file into a heap-allocated padded buffer so that the returned view always has `SIMDJSON_PADDING` accessible zero bytes after the file content." Implementation in `include/simdjson/padded_string-inl.h:435-567` uses `VirtualAlloc2` placeholder + committed zero pages (`padding_view_`) for trailing padding; there is no heap-allocated padded-buffer fallback. Header comment at `include/simdjson/padded_string.h:290-296` says "always achieve true zero-copy mapping".
- **Suggested fix:** describe the `VirtualAlloc2` placeholder/zero-page padding path instead of a heap fallback.
- **Confidence:** medium-high (source-based; Windows path not compiled).

## Runtime reproduction results (agent D1)

Repros compiled at `-std=c++17 -O0` against extracted origin/master headers and `/tmp/c4/simdjson.o`; no repo edits.

| Finding | Result | Observed |
|---|---|---|
| M4-W1-05 | **Reproduced** | DOM scalar `at_pointer("/x~0~")` -> `NO_SUCH_FIELD`; `/a~0~2` -> `NO_SUCH_FIELD`; `/a~` -> `INVALID_JSON_POINTER`. DOM object `"/x~0~"` -> `INVALID_JSON_POINTER`. On-Demand scalar `/x~0~` -> `NO_SUCH_FIELD`. |
| M4-W1-06 | **Reproduced** | `{"":1}`: `doc.at_path("$.")` -> `SUCCESS value=1`. `{"a":{"":42},"":{"a":7}}`: `at_path("$.a.")` -> `SUCCESS value=42`; `at_path("$..a")` -> `SUCCESS value=7`; `at_path_with_wildcard("$..a")` -> `SUCCESS count=1`; `at_path_with_wildcard("$.")` -> `SUCCESS count=1`; On-Demand `doc.at_path("$.a.")` -> `SUCCESS value=42`. |
| M4-W1-22 | **Reproduced (SIGSEGV)** | After `allocate(1024)` + move, `a.capacity()=1024`, `b.capacity()=1024`; fresh moved-from `a.iterate_raw(small)` segfaults (exit 139). Calling `a.iterate()` first repairs state, so direct `iterate_raw()` is required to hit the null `implementation`. |
| M4-W2-10 | **Reproduced** | On-Demand `object.at_pointer("")`, `object.at_path("$")`, `array.at_pointer("")`, `array.at_path("$")` all -> `INVALID_JSON_POINTER`; `document.at_pointer("")`, `document.at_path("$")`, `value(object).at_pointer("")`, `value(object).at_path("$")`, DOM `object.at_pointer("")`, DOM `array.at_pointer("")`, DOM `document.at_path("$")`, DOM `array.at_path("$")` all -> `SUCCESS`. |
| M4-W3-04 | **Reproduced (compile fail)** | `g++ -std=c++17 -fsyntax-only -I/tmp/c4tree/include` fails with `std::is_copy_constructible_v<simdjson::padded_string>` instantiated from `std::variant<simdjson::padded_string_view, simdjson::padded_string>` at `padded_string_view.h:155` (incomplete type). |
| M4-W2-13 | **Reproduced** | `fractured_json_string(R"({"a": [1, 2,)")` returns input unchanged (`same=1`); valid `{"a":[1,2]}` returns `{ "a": [1, 2] }`. Parse errors pass through as success. |
| Lead (a) ASan default `padded_string` | **Not reproduced (safe)** | `dom::parser p; simdjson::padded_string ps;` (`size=0 data=null`): `p.parse(ps)` -> `EMPTY`; On-Demand `p.iterate(ps)` -> `EMPTY`; empty `padded_string` -> `EMPTY`. ASan run clean (exit 0). Empty-input short-circuit prevents null read. |

- **M4-W2-11 contract/test conflict confirmed:** `tests/fractured_json_tests.cpp:1587-1651` (`always_expand_depth_test`) block 2 parses a root uniform array with `always_expand_depth = 0` and requires table-aligned rows (`{"id": 1, "name": "Alice"}` etc.); comment says "A uniform array at the root is still table-formatted, not exploded into one fully-expanded object per row." Block 3 checks `{"a":{"x":1,"y":2}}` with `always_expand_depth = 1` expects expanded output. Header contract `fractured_json.h:60-64` says the option forces elements close to the root to always fully expand (`0 = root node only; 1 = root node and its children`). Maintainer decision needed (doc vs test).
- **Minimal-fix validation not completed before hard stop:** `/tmp/d1fix` copy made and target code inspected (`dom/element-inl.h:505-520`, `generic/ondemand/value-inl.h:406-424`, `ondemand/object-inl.h:307-310`, `array-inl.h:153-156`, `parser-inl.h:226-243`, `padded_string_view.h:155`), but no patches applied or after-repros run. Notes: M4-W1-05 duplicate exists in DOM and On-Demand; M4-W2-10 patch needs On-Demand object/array self-value construction and must update `tests/ondemand/ondemand_json_pointer_tests.cpp:404-405`; M4-W1-22 guard should mirror `iterate()` (`capacity() < json.length() || !string_buf` plus `!implementation`). Tests affected: M4-W2-10 lines 404-405; M4-W2-11 test above; M4-W1-05 only single-tilde invalid cases covered (`tests/dom/pointercheck.cpp:216-217`); M4-W1-22 no moved-from parser test; M4-W3-04 header-only.

## Portability corroboration (agent D3)

D3 independently re-derived the same `padded_memory_map` 32-bit overflow and `padded_input` empty/null padding issues already reported as M4-W3-13/M4-W3-14 (not duplicated as new findings; severity low practical reachability). D3 did not run the C++11/14/17/20 and `-fno-exceptions` compile matrix or the MSVC/MinGW/signedness sweeps; these remain open for a later wave. One weak additional candidate noted: `include/simdjson/convert-inl.h:78` `m_direct_cap >= m_direct_len + SIMDJSON_PADDING` can wrap for `m_direct_len > SIZE_MAX - 64`, not realistic with an allocated buffer (recorded for completeness, not promoted to a finding).

## Clean areas / partial coverage (wave 4)

- **Docs/examples (D2):** `examples/quickstart/*.cpp` all six compile cleanly in C++17 (noexcept variants with `-DSIMDJSON_EXCEPTIONS=0`). `doc/sjmin.md` behavioral claims verified against `tools/sjmin.cpp` (exit codes 0/1/2, help/version status 0, `--`, unknown-option format, `-o` handling, option placement, extra-operand error, output opened only after input read+minify, nothing written on input failure, stdin message, binary mode, no-exceptions compatibility) except version example and minor stdin-failure wording. `doc/sjmin.md` library snippet compiles in exceptions and no-exceptions modes; minify behavior claims match `json_minifier.h`; build/install claims accurate apart from sjq. `doc/iterate_many.md` API names/claims checked (iterate_many overloads, stream_format, DEFAULT_BATCH_SIZE, slice_at, padded_mmap/view/is_valid, current_index/source/error, truncated_bytes, comma_delimited_array, parser.threaded); threaded-slicing and chunked process_stream snippets compile cleanly; only F2 in C++20 tag_invoke snippet. `doc/performance.md` parser-reuse snippet compiles after adding `using namespace std`. `doc/ondemand_design.md`/README snippets inspected; README quickstart matches compiled example. `doc/growing.md` does not exist. Remaining: systematic compile of every doc code block, runtime checks of iterate_many claims.
- **Tools/scripts/benchmarks (D5):** `tools/prepare_doxygen.sh`, `tools/vendor_fast_float.sh` (generated `internal/fast_float.h` matches transformations and compiles), `tools/CMakeLists.txt`; `scripts/javascript/*`, `ruby/kostya_large.rb`, `addcmakeppa.sh`, `setupfortesting/*`; `fuzz/build_corpus.sh`, `build_fuzzer_variants.sh`, `build_like_ossfuzz.sh`, `fuzz/CMakeLists.txt`; `benchmark/CMakeLists.txt`, `benchmark/dom/CMakeLists.txt`, `checkperf.cmake`, `simdjson-user-cmakecache.cmake`; `benchmark/json_benchmark/run_json_benchmark.h` (noted missing `return` after `SkipWithError` on reference/warmup failure paths lines 35/37/43, low impact); `file_runner.h:26`/`string_runner.h:15` base `after_run` call typo, no observable behavior change; `fuzz/FuzzUtils.h:94` `ulen < Size` off-by-one (fuzz coverage only). Remaining: `benchmark/bench_*.cpp` bodies, `benchmark/static_reflect/*`, individual `fuzz_*.cpp` harnesses beyond prior waves.
- **Runtime repros (D1):** all listed above; `/tmp/d1` artifacts; M4-W2-11 conflict confirmed; ASan lead (a) clean.
- **Portability (D3):** padded_string constructors/append/load/move, builder reserve/append/convert overflow checks, padded_string_view constructor normalizations/padding/slice_at, JSONPath/pointer arithmetic, `string_builder` capacity checks, `json_builder.h` size_bound gating, `buffer_allocator.h` allocation overflow guard, `minify.h` declarations. Compile matrix and MSVC/signedness sweeps remain open.
- **Streaming (D4), fractured/reflection runtime (D6), ODR/header sweep (D7):** reports pending at publication; any late additions will be appended to issue #3 and the PR file as a comment/update.

## Status
Wave 4 returned reports from D1, D2, D3, D5. D4, D6, D7 (and completion of D1 fix validation / D3 compile matrix) continue in a later wave.

## Late wave-4 additions (agents D6, D7 returned after initial draft)

### M4-W4-11: `padded_string` cannot be constructed from a string literal / `const char*` (P2, bug/public API)
- **Location:** `include/simdjson/padded_string.h:50` (`padded_string(const std::string&)`) and `:56` (`padded_string(std::string_view)`); definitions `include/simdjson/padded_string-inl.h:87,96`.
- **Evidence:** both constructors are viable via one user-defined conversion from `const char*` (`-> std::string` vs `-> std::string_view`), so direct-initialization is ambiguous in C++11/14/17. Verified on extracted origin/master: `num=0; g++ -std=c++17 -fsyntax-only -I/tmp/c4tree/include` on `simdjson::padded_string p("{}");` fails: `error: call of overloaded 'padded_string(const char [3])' is ambiguous`, candidates `padded_string(std::string_view)` and `padded_string(const std::string&)`. Copy-init (`simdjson::padded_string ps = "{}";`) fails with "conversion from 'const char [3]' to non-scalar type ... requested". No single-argument `const char*` overload exists (only `(const char*, size_t)`). Affects `const padded_string json = "..."` patterns unless `_padded`/`std::string` is used.
- **Suggested fix:** add a single-arg `const char*` constructor (strlen, with null check) or constrain one overload (make `std::string_view` the only source of truth and delete/make explicit the `std::string` one); add a test constructing from a literal and `const char*`.
- **Confidence:** high (deterministic g++ 13 repro in C++11/14/17).

### M4-W4-12: `compile_time_json-inl.h` include guard is never defined (P3, header hygiene)
- **Location:** `include/simdjson/compile_time_json-inl.h:10` (`#ifndef SIMDJSON_GENERIC_COMPILE_TIME_JSON_INL_H`) with no matching `#define`; only other occurrence is closing `#endif` at `:917`.
- **Evidence:** `grep -n SIMDJSON_GENERIC_COMPILE_TIME_JSON_INL_H` returns only lines 10 and 917; lines 10-12 go directly from `#ifndef` to `#if SIMDJSON_STATIC_REFLECTION`. When `SIMDJSON_STATIC_REFLECTION=1` and the header is included twice (e.g. `simdjson.h` plus `compile_time_json-inl.h`, or another header includes it), all templates/consteval functions are redefined. With reflection off the body is empty so the bug is masked.
- **Suggested fix:** add `#define SIMDJSON_GENERIC_COMPILE_TIME_JSON_INL_H` after line 10 (outside the reflection block is conventional).
- **Confidence:** high from source; no C++26 compiler to reproduce directly.

### M4-W4-13: `internal/direct_parse.h` is not self-contained in C++17; uses `concept` unguarded (P3, header self-containment)
- **Location:** `include/simdjson/internal/direct_parse.h:397` (`concept` keyword).
- **Evidence:** standalone `printf '#include "simdjson/internal/direct_parse.h"\n' | g++ -std=c++17 -fsyntax-only -Iinclude` fails: `error: 'concept' does not name a type; did you mean 'const'?`. Normal path includes it only from `convert-inl.h` inside `#if SIMDJSON_SUPPORTS_CONCEPTS`, so masked for standard users, but the header is installed under `include/simdjson/internal/` and fails direct inclusion in C++17 (other `internal/*.h` headers passed).
- **Suggested fix:** wrap the concepts-dependent body (or whole header, like `convert.h`/`concepts.h`) in `#if SIMDJSON_SUPPORTS_CONCEPTS` and include `simdjson/compiler_check.h` if needed.
- **Confidence:** high (deterministic compile repro).

### M4-W4-14: Unparenthesized `numeric_limits<...>::max()/min()` in tests and unqualified `min`/`max` in benchmark header (P3, Windows macro hazard)
- **Location:** `tests/dom/integer_tests.cpp:71,73` (`numeric_limits<int64_t>::max()`, `numeric_limits<uint64_t>::max()`), `tests/builder/static_reflection_edge_cases_tests.cpp:130,131` (`std::numeric_limits<int>::max()`/`min()`), `benchmark/benchmarker.h:48,533-534` (`using std::min;` then unqualified `min(...)`/`max(...)`).
- **Evidence:** violate the AGENTS `<windows.h>` rule; none of the files includes `<windows.h>` directly, so Windows CI is not currently broken, but the pattern is unsafe for users who include `<windows.h>` without `NOMINMAX` before these headers/tests. All `include/`/`src/` uses are correctly parenthesized, including `nonstd/string_view.hpp`.
- **Suggested fix:** parenthesize `(std::numeric_limits<T>::max)()` / `(std::min)` etc.
- **Confidence:** high on source; low practical impact.

### M4-W4-15: `constevalutil.h` includes `<string_view>` unconditionally from the C++11 path (P3, low confidence, portability)
- **Location:** `include/simdjson/constevalutil.h:5` (`#include <string_view>`), unconditionally included by `include/simdjson/base.h:13` (and `simdjson.h`) in all standards; body using it is guarded by `SIMDJSON_SUPPORTS_CONCEPTS`/`SIMDJSON_CONSTEVAL`.
- **Evidence:** GCC/libstdc++ 13 compiles `<string_view>` in `-std=c++11` mode (empty/guarded content), so standalone C++11 checks pass; toolchains whose standard library does not provide the header before C++17 (or `__has_include(<string_view>)` false) would fail. Inconsistent with the `__has_include`/`SIMDJSON_HAS_STRING_VIEW` handling in `common_defs.h:256-296`.
- **Suggested fix:** move `<string>`/`<string_view>`/`<array>` includes inside `#if SIMDJSON_SUPPORTS_CONCEPTS`/`#if SIMDJSON_CONSTEVAL` (or gate on `SIMDJSON_CPLUSPLUS17`).
- **Confidence:** low/medium (not reproducible on this host's libstdc++).

### M4-W4-16: Reflected/renamed JSON keys with embedded NUL are silently truncated during serialization (P2, bug/asymmetry)
- **Location:** `include/simdjson/annotations.h:450-452` (`get_json_key_name` returns `const char*` from `detail::json_key_name(dm).data()`); `include/simdjson/generic/builder/json_builder.h:327` (`atom_key::escaped`), `:338-341` (`cached_enum_key`).
- **Evidence:** `rename<"...">`/`alias<"...">` use `fixed_string` and `rename_t<Name>::key_size = Name.view().size()`, so an embedded NUL in the literal is preserved through `detail::json_key_name()` (returns a sized `std::string_view`; `consteval_to_quoted_escaped` has an explicit `\u0000` control-char entry). `atom_key::escaped()` calls `constevalutil::consteval_to_quoted_escaped(simdjson::get_json_key_name<dm>())`, which takes `const char*`, so the implicit `std::string_view(const char*)` uses `strlen` and truncates at the first NUL. Same in `cached_enum_key`. Contrast `extract_fields` at `json_builder.h:968-969`, which correctly takes `detail::json_key_name(mem)` as a sized `string_view` and preserves the NUL. Result: `to_json` emits a truncated key (and `enum_bound`/`atom_key` padding lengths computed from truncated key), while `get<T>`/deserialization via `json_key_names()` expects the full key with `\u0000` (asymmetric/lossy round trip).
- **Suggested fix:** compute `atom_key::escaped()` and `cached_enum_key` directly from `simdjson::detail::json_key_name(dm)`/`json_key_name(enum_val)` (sized `string_view`); consider changing `get_json_key_name` to return `std::string_view` or adding a size-returning variant.
- **Confidence:** high (static; C++26 reflection cannot be compiled on this host).

### Runtime confirmations of wave-3 fractured findings (agent D6)
- **M4-W3-01 confirmed runtime:** `fractured_json_options o; o.max_table_row_complexity = 0;` on `[{"a":{"b":1}},{"a":{"b":2}}]` (rows complexity 2, documented max 0 = scalars only) emits nested table formatting (`{ "a": {"b": 1} }` rows), proving the table-column path (`format_table_object_row` with nested column `b`) and that `max_table_row_complexity=0` is bypassed because compact-multiline sets `is_uniform_array` and `decide_layout` never rechecks table row complexity.
- **M4-W3-03 confirmed runtime:** `max_compact_array_complexity = SIZE_MAX`, `enable_table_format=false`, `max_total_line_length=30`, JSON `[1,2,3,4,5,6,7,8,9,10]` outputs expanded one-per-line; control with `max_compact_array_complexity=2` outputs compact multiline. Confirms `max_compact + 1` wrap at `fractured_json-inl.h:548`. `indent_spaces = 2^63`: `decide_layout` at depth 1 returns expanded (3), at depth 2 returns single_line (0) because `depth * indent_spaces` wraps to 0; with `indent_spaces = (SIZE_MAX/3)+1`, depths 0..4 return single_line, expanded, expanded, single_line, expanded (products 0, 6.1e18, 1.2e19, 2, 6.1e18), confirming unchecked multiplication at `:450-452,534-538,543-545,564-566`. Full formatting with huge indent was avoided because `print_indents` at depth 1 loops `indent_spaces` times (hang).

## Additional D7 clean areas
- **Exceptions-off guard audit:** script over all `include/` headers (excluding `nonstd`) tracking `#if SIMDJSON_EXCEPTIONS` / `__cpp_exceptions` / `_CPPUNWIND` and `#else` branches found no real unguarded `throw`/`try`/`catch`; all hits are comments or inside exception guards. `json_string_builder-inl.h`/`padded_string_view-inl.h` guard try/catch on `__cpp_exceptions || _CPPUNWIND`; `json_builder.h` on `SIMDJSON_EXCEPTIONS`. Instantiation-heavy `-fno-exceptions -DSIMDJSON_EXCEPTIONS=0` probe was incomplete (remaining failures were test-call misuse, not library exceptions).
- **C++11 leak/ODR sweep:** `if constexpr` occurrences in `concepts.h`, `convert-inl.h`, `array.h`, `compile_time_json-inl.h`, `json_builder.h`, `fast_float.h` are behind C++17/20/26 guards; `inline constexpr`/variable templates under C++20/26 guards; `jsonpathutil.h`/`implementation.h` compile in C++11; one-TU `simdjson.h` C++17 compile succeeded; two-TU ODR link check not completed.
- **ASCII:** no non-ASCII bytes under `include/`. Standalone C++11 top-level headers all passed except known M4-W2-15 (`convert.h`/`dom.h`/`ondemand.h`, root cause `dom/document_stream.h:292` and `generic/ondemand/parser-inl.h:204`) and M4-W3-04 (`padded_string_view.h` C++17). Standalone C++17 subheader sweep partial: `dom/array-inl.h`, `dom/base.h`, `dom/document-inl.h`, `dom/element-inl.h`, `dom/object-inl.h`, `dom/serialization-inl.h`, `error-inl.h`, `padded_string-inl.h`, `builtin.h`, `builtin/base.h`, `builtin/builder.h`, `builtin/implementation.h`, `internal/atomic_ptr.h`, `internal/dom_parser_implementation.h`, `internal/four_digits.h`, `internal/fractured_formatter.h`, `internal/instruction_set.h`, `internal/json_escape.h`, `internal/jsonformatutils.h`, `internal/json_structure_analyzer.h`, `internal/partial_load.h`, `internal/tape_ref.h`, `internal/tape_ref-inl.h`, `internal/tape_type.h`, `internal/write_uint.h` passed; `dom/document_stream-inl.h`, `dom/fractured_json-inl.h`, `dom/parser-inl.h`, `builtin/ondemand.h` fail only from known M4-W2-15 causes.
- **Windows min/max in `include/` and `src/`:** all parenthesized; no `<windows.h>` included by library headers/sources; only `tests/memory_map_tests.cpp` and `tests/ondemand/ondemand_cacheline.cpp` include `<windows.h>` (with NOMINMAX / no min-max use).
- Note: D7-04 (RVV `simdutf_vrgather_u8m1x2/x4` unprefixed macros at `rvv-vls/intrinsics.h:10,17`) is the same item already listed under M4-W1-12, not a new finding.
- Remaining: full header-guard sweep (only `compile_time_json-inl.h` confirmed missing), include-cycle graph, standalone sweep for remaining subheaders (`generic/**`, kernel headers, `nonstd`), full C++14/20/23 matrix, two-TU ODR link check, D6 pair/tuple/non-string-map reflection, M4-W3-02 stack threshold, nested table-column perf.

### M4-W4-17: `raw_json_token()` / `to_json_string(value&)` include the dropped root comma in `comma_delimited` streams (P2, public API contract violation)
- **Location:** `include/simdjson/generic/ondemand/token_iterator-inl.h:44-48` (`token_iterator::peek_root_length`), reached through `include/simdjson/generic/ondemand/document-inl.h:548-559` (`document::raw_json_token`), `document-inl.h:1153` (`document_reference::raw_json_token`), and `include/simdjson/generic/ondemand/serialization-inl.h:105` (`to_json_string(value&)` calls `trim(x.raw_json_token())`).
- **Evidence:** Stage 1 in `comma_delimited` mode removes root-level commas from `structural_indexes` (`src/generic/stage1/find_next_document_index.h:337-411`), so `peek_root_length()` measures to the next structural token across the comma and whitespace. For a root scalar at index `p`, `peek_root_length()` returns `min(indexes[p+1]-indexes[p], indexes[p+2]-indexes[p])`, which includes the separator comma. `document::raw_json()` works around this manually, but `raw_json_token()` does not; the number/text getters only work because `json_iterator::copy_to_buffer()` separately strips a trailing comma when `_streaming` (`include/simdjson/generic/ondemand/json_iterator-inl.h:1114-1130`). Runtime repro against extracted origin/master, input `"1,  [2], \"a\", 3"` with `stream_format::comma_delimited`:
  ```
  doc 0 idx=0 raw_json_token=[1,  ](4) raw_json=[1](1) source=[1](1)
  doc 1 idx=4 raw_json_token=[[](1) raw_json=[[2]](3) source=[[2]](3)
  doc 2 idx=9 raw_json_token=["a", ](5) raw_json=["a"](3) source=["a"](3)
  doc 3 idx=14 raw_json_token=[3](1) raw_json=[3](1) source=[3](1)
  ```
  `raw_json_token()` is documented to contain the token plus spaces to the next token, not a comma separator; `to_json_string(value&)` trims only spaces and returns `"1,"` / `"\"a\","` (invalid JSON) for root scalar values. Tests around `tests/ondemand/ondemand_number_tests.cpp:982-1000` acknowledge that `peek_root_length()` includes the separator and compensate only inside `copy_to_buffer`.
- **Suggested fix:** trim a trailing `','` (and separator-side whitespace/RS) for root scalars in `document::raw_json_token()` when the document is a streaming root, or make `peek_root_length()`/`value_iterator::peek_root_length()` exclude the root separator consistently, while preserving internal `copy_to_buffer` handling; add a test asserting `raw_json_token()` and `to_json_string(value&)` on comma-delimited scalar documents exclude the separator.
- **Confidence:** high (runtime output and direct code path).

### D4 streaming candidate resolutions
- **`iterator::source()` scalar branch (candidate 1):** proven safe statically and by runtime harness (whitespace-delimited scalar/container streams, batch sizes 32-40, nonzero trailing padding -> exact `source()` slices, no error, no OOB/underflow). Root structural index is always `< n_structural_indexes`, and `[n]`/`[n+1]` sentinels are written by `end_batch_before_invalid_tail` (`document_stream-inl.h:578-595`) and allocation reserves `capacity rounded + 9` (`dom_parser_implementation.h:90-100`).
- **Candidate 3 (`source()`/`truncated_bytes()` under CAPACITY/errors):** `source()` error branch returns `buf + current_index()` for `len - current_index()`; `truncated_bytes()` has special CAPACITY handling (`document_stream-inl.h:174-180`). Mid-stream CAPACITY harness gave `truncated_bytes() == 60 == len - batch_start` for 68-byte input, matching the documented contract; header docs at `document_stream.h:119-129` exclude non-meaningful calls before end-of-stream.
- **Candidates 4/5/6** (multi-stream same-parser interleaving, `parser::threaded` toggling, `abandon()`/`rewind()` in streams, dev-check string-read tracking): reviewed constructor `use_thread` snapshot, parser setting propagation, threaded swap/load logic, dev-check string-read tracking; no confirmed bug. Not fully runtime-exercised; remaining: dedicated TSAN/dev-check coverage; two harness format cases produced unexpected `UTF8_ERROR` with nonzero padding, not distinguished from harness construction issue (recheck `comma_delimited`/`json_sequence` with nonzero padding).

---

# Machine 4 - Night audit report - wave 5

Wave 5 window: 16:06-16:48 UTC, 2026-12-31. Baseline: upstream `origin/master` `7ed5fb4` (all findings verified there). Static audit plus standalone compile/runtime probes in extracted origin/master trees; no repo changes, no CMake builds.

Agents (7 disjoint slices):

1. Apply and validate minimal fix patches in a /tmp scratch copy
2. Full compile matrix and portability
3. Header-guard/include-cycle/subheader self-containment sweep
4. Streaming candidate runtime verification
5. Fuzz harness line-by-line audit
6. Builder/reflection/fractured remaining
7. Systematic doc code-block compile and benchmark remainder

## Findings

### M4-W5-01: `builder::string_builder::append(bool)` fails to compile in C++11/C++14 (`std::make_unsigned<bool>` incomplete) (P2, portability/compile error)
- **Location:** `include/simdjson/generic/builder/json_string_builder-inl.h:208` and `:219`.
- **Evidence:** compiling `simdjson::builder::string_builder sb; sb.append(true);` fails in C++11 and C++14 with `error: invalid use of incomplete type 'struct std::make_unsigned<bool>'` at lines 208 and 219 (`append(number_type)` with `number_type = bool` takes the unsigned-integer branch in the pre-C++17 fallback). Verified independently on origin/master headers: `g++ -std=c++11`, `-std=c++14` FAIL with the same error (also C++11 `-fno-exceptions -DSIMDJSON_EXCEPTIONS=0`); `-std=c++17` and `-std=c++20` PASS (via `if constexpr`). The class comment documents booleans mapped to `false`/`true`, and the public library targets C++11.
- **Suggested fix:** special-case `bool` before `std::make_unsigned` (separate `append(bool)` overload or tag dispatch), avoiding instantiation of `make_unsigned<bool>`.
- **Confidence:** high (exact compiler diagnostics on origin/master across standards).

## Compile matrix and portability results (agent E2)

Top-level headers (`g++ -fsyntax-only` over all 37 `include/simdjson/*.h`, sequential nice -n 19), C++11/14/17/20 and C++11/C++17 `-fno-exceptions -DSIMDJSON_EXCEPTIONS=0`:

- **Arch kernel headers** (`arm64.h`, `lasx.h`, `lsx.h`, `ppc64.h`, `rvv-vls.h`): FAIL on x86_64 for missing intrinsics headers (`arm_neon.h`, `lsxintrin.h`, `altivec.h`, `riscv_vector.h`) - expected; kernel headers are not standalone public headers.
- **Known failures:** `convert.h`, `convert-inl.h`, `ondemand.h` (M4-W2-15, `try_pad_with_reserve` not a member of `simdjson::internal`); `dom.h` (M4-W2-15, incomplete `simdjson::internal::dom_parser_implementation`); `padded_string_view.h`/`-inl.h` FAIL in C++17 and C++20 only (M4-W3-04, incomplete `padded_string`), PASS C++11/14.
- **All remaining 27 top-level headers** (annotations, base, buffer_allocator, builder, builtin, common_defs, compiler_check, compile_time_json, compile_time_json-inl, concepts, constevalutil, error, error-inl, fallback, haswell, icelake, implementation_detection, implementation, jsonioutil, jsonpathutil, minify, padded_string, padded_string-inl, portability, simdjson.h, simdjson_version, westmere) PASS in C++11/14/17/20 and C++11/C++17 no-exceptions, except the E2-W5-01 instantiation failure of `builder::string_builder::append(bool)` in C++11/14. `simdjson.h` itself passes syntax-only in all standards (only pre-existing `error_message` "used but never defined" warning standalone).
- C++11 no-exceptions instantiation TU (`/tmp/e2_tu1.cpp`) exercised DOM `parse`/access/`parse_many`, `minify`, `strip_comments`, On-Demand `iterate`/`iterate_many`/field iteration, `to_json_string`, `builder::string_builder`, `to_json`; compilation blocked only by M4-W5-01 (and a test-code misuse `to_string(42)`), everything before the builder instantiation compiled including C++11 `std::string_view` backfill.
- Not completed before hard stop: two-TU ODR link check; MSVC/MinGW static branch review; char-signedness/endianness review; subheader matrix beyond top-level; clang++ matrix.

## Minimal-fix validation status (agent E1)

E1 copied `/tmp/c4tree` to `/tmp/e1fix` and inspected all target code paths, callers, On-Demand iterator state machine, `jsonpathutil.h`, and affected tests, but did not apply patches or rerun repros before the hard stop. Status:

- **M4-W1-05:** safe minimal loop over every `~` in both `include/simdjson/dom/element-inl.h:505-520` and `include/simdjson/generic/ondemand/value-inl.h:406-424`; must start next search at `escape + 1` so `~~` is caught and check `escape + 1 >= size()`. Existing tests cover single-tilde invalid only (`tests/dom/pointercheck.cpp:216-217`, `tests/ondemand/ondemand_json_pointer_tests.cpp:442-446`); add `/x~0~`, `/a~0~2`.
- **M4-W1-22:** safe minimal guard at `include/simdjson/generic/ondemand/parser-inl.h:233`: `if (capacity() < json.length() || !string_buf || !implementation)`; mirrors `iterate()` (`:92`) and `allocate()` guard. Note stale `_capacity` remains after defaulted move (a `size_reset_on_move` would be a larger change).
- **M4-W3-04:** safe header-only fix: add `#include "simdjson/padded_string.h"` to `include/simdjson/padded_string_view.h`; add standalone C++17 compile test.
- **M4-W2-10:** **risk note for arrays** - `object::iter`/`array::iter` are past value start; for arrays `started_array()` called `descend_to(depth()+1)`, so constructing `value(array.iter)` and calling `raw_json()`/`get_array()` may trip `assert_at_container_start()` in Debug/development checks (depth mismatch). A correct fix may need the pre-start iterator state or `start()`/`started()` distinction rather than plain `value(iter)` for arrays; must be runtime-tested with `SIMDJSON_DEVELOPMENT_CHECKS`. Test `tests/ondemand/ondemand_json_pointer_tests.cpp:396-405` explicitly asserts `INVALID_JSON_POINTER` for empty pointer on `obj`/`arr` and must be updated; `value.at_pointer("")` checks at `:408-421` stay.
- **M4-W1-06:** needs care (bracket-quoted empty key `$['']` is valid and must stay accepted; wildcard fallback double-handling at `jsonpathutil.h:308-322` can classify empty/invalid rest as pointer); byte-unchanged `/tmp/e1fix`.
- Repo untouched; `/tmp/d1` repros and `/tmp/c4` objects unchanged.

## Status
Wave 5 returned reports from E1, E2 at this point; E3-E7 (header sweep, streaming runtime, fuzz harnesses, builder/reflection/fractured, doc snippets/benchmarks) will be appended as late additions when they arrive.

## Additional wave-5 findings (agents E5, E7)

### M4-W5-02: `fuzz_builder` structured seed corpus is misaligned with the harness (P2, fuzz coverage bug)
- **Location:** `fuzz/fuzz_builder.cpp:225`, `:269`; `fuzz/gen_builder_corpus.py:37-50`, `:92-96`, `:111-145`; root cause `fuzz/FuzzUtils.h:59-69`.
- **Evidence:** `FuzzData::getInt<0,255>()` has `range = 256`; `FuzzUtils.h:64` tests `if(range<256)` (false) and `:66` tests `range<65536` (true), so it consumes a `uint16_t` (2 bytes), not 1 byte. The harness reads the opcode at `fuzz_builder.cpp:225` with `getInt<0,255>() % 16` and the int8 payload at `:269` with `getInt<0,255>() - 128`, both consuming 2 bytes. `gen_builder_corpus.py` writes one byte per opcode (`:58`, `:61`, `:64`, `:77`, ...) and one byte for int8 (`:111-116`) while its header (`:5-9`) claims to mirror consumption "EXACTLY". Example `s_int_array` bytes `[02, C8, 64, 00, 03]`: opcode reads `0xC802 % 16 == 2` (start array, consuming bytes 0-1), next `[64,00] % 16 == 4` (raw comma), next `[07,64] % 16 == 7` (int8, consuming bytes 5-6 `[00,03]`), exhausting the seed; the intended three ints and end-array never happen. All 11 seeds in `SEEDS` (`gen_builder_corpus.py:263-275`) are affected.
- **Suggested fix:** change the harness to one-byte reads (`fd.get<uint8_t>() % 16` for opcode, `static_cast<int8_t>(fd.get<uint8_t>())` for int8), or encode 2-byte little-endian fields in the generator; fix misleading comments (`FuzzUtils.h:57-63`, `fuzz_fractured_json.cpp:83-84`).
- **Confidence:** high.

### M4-W5-03: `fuzz_fractured_json` options consume 20 bytes, not the 15 bytes the generator emits (P2, fuzz coverage bug)
- **Location:** `fuzz/fuzz_fractured_json.cpp:83-119` (`:88`, `:90`, `:92`, `:94`, `:98`); `fuzz/gen_fractured_json_corpus.py:20-51`, `:156`.
- **Evidence:** same `getInt<0,255>` two-byte behavior (`FuzzUtils.h:59-69`). `make_options` reads five `getInt<0,255>()` fields (2 bytes each = 10) plus ten one-byte fields = 20 bytes, while the generator writes 15 single-byte values (`:35-51`) then the document (`:156`). Comment (`fuzz_fractured_json.cpp:83-84`, `gen_fractured_json_corpus.py:9-10`) says 15. For every seed longer than 5 document bytes, lane B (`fuzz_fractured_json.cpp:187-196`) calls `fd.remainder_as_stringview()` 5 bytes into the document, which fails to parse (e.g. `USERS` seed loses `[{"id`). Every seed is rejected by lane B and option values are misaligned (e.g. `always_expand_depth` gets `min_compact_array_row_items` byte), so crafted table/compact-multiline/padding strategies are never exercised.
- **Suggested fix:** use `static_cast<size_t>(fd.get<uint8_t>())` (or `getInt<0,254>()`) for 0..255 option fields so the 15-byte layout matches, and correct the comment; or write 2-byte little-endian fields in the generator.
- **Confidence:** high.

### M4-W5-04: `get_stringview` rejects strings that exactly consume the remaining input (P3, fuzzer utility off-by-one)
- **Location:** `fuzz/FuzzUtils.h:89-106`, specifically `:94` (`if(ulen<Size)`).
- **Evidence:** `get_stringview<Min,Max>()` reads `len` then requires `ulen<Size`; when `ulen == Size` (payload exactly the rest of input) the condition is false, sets `Data=nullptr, Size=0` and returns an empty view, discarding valid remaining bytes. Affects `fuzz_builder.cpp:67,204,207,296` and any future use; a valid last key/string at end-of-input is never tested.
- **Suggested fix:** `if (ulen <= Size)` (with `Data += ulen; Size -= ulen;`).
- **Confidence:** high.

### M4-W5-05: `fuzz_minifyimpl` allocates destination buffer without required `SIMDJSON_PADDING` (P2, harness contract violation/possible UB)
- **Location:** `fuzz/fuzz_minifyimpl.cpp:24-28`.
- **Evidence:** `Buffer ret(Size);` allocates exactly `Size` bytes (`ret.data()` null for `Size==0`), then `impl->minify(Data, Size, ret.data(), retsize)`. Public contract `include/simdjson/implementation.h:110-116` states `dst` MUST be allocated up to `len + SIMDJSON_PADDING` bytes. The harness only checks `retsize <= Size` at `:33`. For `Size==0` it passes `nullptr` as `dst`; if the minifier writes padding bytes it is an OOB write.
- **Suggested fix:** allocate `ret(Size + SIMDJSON_PADDING)` (or `padded_string`/`unique_ptr<char[]>` of `Size + SIMDJSON_PADDING`) before calling `minify`, then resize to `retsize`.
- **Confidence:** medium-high (static contract violation; no sanitizer run).

### M4-W5-06: `fuzz_builder` non-finite quarantine is unnecessary under default build and skips coverage (P3, stale rationale/coverage)
- **Location:** `fuzz/fuzz_builder.cpp:275-288` (comment `:280-287`); `fuzz/gen_builder_corpus.py:181-188`.
- **Evidence:** comment claims the float path bypasses `write_double`'s non-finite handling when `SIMDJSON_ENABLE_NAN_INF` is off and emits out-of-range text. Source contradicts: `SIMDJSON_ENABLE_NAN_INF` defaults to 0 (`CMakeLists.txt:355`, `common_defs.h:60-61`), and `string_builder::append` has an explicit `#else` branch at `json_string_builder-inl.h:260-266` writing `"null"` for non-finite doubles (`tests/builder/builder_string_builder_tests.cpp:353` documents it). The harness skips all non-finite values (`:285-287`), so neither the null-writing branch nor `s_doubles` NaN/inf seeds (`gen_builder_corpus.py:183-185`) are exercised.
- **Suggested fix:** gate quarantine on `#if SIMDJSON_ENABLE_NAN_INF` and otherwise feed non-finite doubles through the normal emitter asserting reparse succeeds (expect `null`); update comment.
- **Confidence:** high.

### M4-W5-07: `fuzz_padded` uses fixed `/dev/shm` path and debug `assert(file)` (P3, harness portability)
- **Location:** `fuzz/fuzz_padded.cpp:39-49`.
- **Evidence:** every input with `action==5` writes hard-coded `/dev/shm/fuzz_padded.tmp` and asserts `file` (`:44`) and `file.tellp()==ssize` (`:47`). CI/OSS-Fuzz replay (`CMAKE_BUILD_TYPE=Debug`, `fuzz/ossfuzz.sh:28`) keeps asserts enabled; on systems without writable `/dev/shm` this aborts on 1/11 inputs as a false crash. Concurrent fuzzer processes race on the same file; file is never removed.
- **Suggested fix:** unique per-process path (`mkstemp`/`std::filesystem::temp_directory_path()` or `TMPDIR`); check stream state and return early instead of `assert`; unlink the file.
- **Confidence:** medium.

### M4-W5-08: `doc/basics.md` snippet calls non-static `get_parser()` through the type (P3, doc snippet compile error)
- **Location:** `doc/basics.md:242`.
- **Evidence:** snippet is `ondemand::document doc = ondemand::parser.get_parser().iterate(json);`; compiling against extracted origin/master with `g++ -std=c++17 -fsyntax-only` fails: `error: expected primary-expression before '.' token` at `ondemand::parser.get_parser()`. Failure independent of namespace prelude.
- **Suggested fix:** declare `ondemand::parser parser; ondemand::document doc = parser.iterate(json);`.
- **Confidence:** high that snippet is wrong; not previously reported.

### M4-W5-09: `bench_sliced` silently swallows parse/document errors and never verifies document count (P3, benchmark methodology)
- **Location:** `benchmark/bench_stream_formats.cpp`, `bench_sliced<which>` template (exact line numbers not pinned before cutoff; code quoted below).
- **Evidence:** inside each worker thread:
  ```cpp
  ondemand::document_stream docs;
  if (parser.iterate_many(piece, piece.size(), format).get(docs)) { continue; }
  for (auto doc : docs) {
    uint64_t id;
    if (!doc["id"].get_uint64().get(id)) { local += id; }
  }
  ```
  `iterate_many` failures skip the slice silently; per-document failures are silently omitted from `local`. Unlike `bench_spaced_ondemand`/`bench_spaced_dom`, which call `state.SkipWithError` and check `count != dataset.count`, `bench_sliced` reports throughput (`SetBytesProcessed` over full dataset) even if slices/documents failed; a parse regression would appear as a faster benchmark with no error.
- **Suggested fix:** on `iterate_many` or document read failure, record error (per-slice flag/atomic) and call `state.SkipWithError(error_message(error))` after joining; count successfully parsed documents and fail on mismatch (sum expected over non-empty slices).
- **Confidence:** medium-high (logic visible; line numbers unverified at cutoff).

## Wave-5 clean/partial notes (E5, E7)
- **E5 fuzz harness sweep:** `fuzz_atpath.cpp`, `fuzz_atpointer.cpp`, `fuzz_dump.cpp`, `fuzz_dump_raw_tape.cpp`, `fuzz_print_json.cpp`, `fuzz_parser.cpp`, `fuzz_element.cpp`, `fuzz_implementations.cpp`, `fuzz_utf8.cpp`, `fuzz_minify.cpp`, `fuzz_ondemand.cpp`, `fuzz_fractured_json.cpp` property/budget logic, `fuzz_builder.cpp` state machine, `fuzz/build_corpus.sh`, `quick_check.sh`, `measure_coverage.sh`, `minimize_and_cleanse.sh`, `ossfuzz.sh`, `build_fuzzer_variants.sh`, `build_like_ossfuzz.sh`, `FuzzUtils.h` other utilities. Not audited: benchmark/bench_*.cpp bodies, `benchmark/static_reflect/*`, `benchmark/json_benchmark/*` (avoiding M4-W4-02), `fuzz/Fuzzing.md`.
- **E7 doc snippets:** 369 fenced blocks extracted from README.md and 20 doc/*.md; 307 cpp/c++. First bulk compile pass was invalidated by an ambiguous `using namespace simdjson; using namespace simdjson::ondemand;` PCH prelude (270/307 failures mostly `parser` ambiguity); only `doc/basics.md:242` confirmed independent. Remaining: re-run snippets with a non-ambiguous prelude and triage genuine errors vs fragments; verify `doc/iterate_many.md` claims statically; benchmarks `bench_stream_formats.cpp`, `bench_ondemand_walk.cpp`, `bench_small_documents.cpp` read (only E7-F2 confirmed), rest not reached. Unresolved lead: `bench_small_documents.cpp` invalid cases `"truex"`, `"1.2.3"`, `"{\"a\":1"` rely on `parser.iterate(json).get(doc)`/`read_ondemand` returning error, but `read_ondemand` does not call `at_end()`, so `"truex"` may report success and trip `unexpected success`/`SkipWithError` — needs check.

## Late wave-5 pending
E3 (header guards/include cycles), E4 (streaming runtime), E6 (builder/reflection/fractured remaining) had not returned at publication; additions will be appended as comments/updates.

## Late wave-5 additions (agent E6 returned after initial publication)

### M4-W5-10: Reflected serializer accepts `std::pair`/`std::tuple` and non-string-keyed maps instead of rejecting; tuple loses data (P2, bug/API; C++26 reflection path, static)
- **Location:** `include/simdjson/concepts.h:103-111,154-156`, `include/simdjson/generic/builder/json_builder.h:187-202,227-228,385-406,438-474,540-557,524-529`.
- **Evidence:** `std::map<int,T>`/`std::unordered_map<int,T>` are not `string_view_keyed_map` (`key_type` int not convertible to `string_view`, `concepts.h:107-111`), so they fall into `container_but_not_string` (`concepts.h:154-156`). `atom` (`json_builder.h:385-406`) iterates them as arrays and `atom(w, *it)` reflects `std::pair<const int,T>` as an object with keys `first`/`second` (pair is a class, not a range, `json_builder.h:540-557`). `std::map<int,std::string>{{1,"x"}}` silently serializes as `[{"first":1,"second":"x"}]` instead of being rejected or serialized as an object; `has_writer` (`:195-201`) also returns true via `std::is_class_v` for pair, so no `member_has_writer` static_assert fires. Contrast: C++20 non-reflection `string_builder::append(range)` (`json_string_builder-inl.h:637-653`) instantiates `append_key_value(int, ...)`, whose `static_assert` at `:753-755` rejects the key type at compile time. `std::pair` itself serializes as `{"first":...,"second":...}` (undocumented). `std::tuple`: `cached_data_members<T>` uses `std::meta::nonstatic_data_members_of(^^T, access_context::unchecked())` (`json_builder.h:227-228`), which returns only direct members, not base-class members; in libstdc++ `std::tuple` stores elements in private base classes (`_Tuple_impl`/`_Head_base`), so `cached_data_members` is empty, `atom_object` (`:524-529`) writes `{}`, `fields_bound` returns 0, `is_bounded` true, and `to_json(std::tuple<int,double>{1,2.0})` silently emits `{}`. Same mechanism silently drops data members inherited from any user base class (also relevant to the branch `reflection-inheritance-core` work but absent on origin/master).
- **Suggested fix:** explicitly reject unsupported types at compile time (extend class/container overloads to exclude `concepts::is_pair`, tuple-like, and map-like types with non-string keys, or add static_assert/member_has_writer diagnostic); document or implement pair/tuple/base-class handling deliberately. `concepts::is_pair` exists (`concepts.h:36-38`) and is used only in the C++20 path.
- **Confidence:** high static for `map<int,T>` and pair; tuple/base-class behavior tied to libstdc++ layout and non-walking `nonstatic_data_members_of` (C++26-only on host).

### M4-W5-11: Reflected `to_json` exposes private data members (unchecked reflection, no `is_public` filter) (P2/P3, bug/privacy; C++26 path, static)
- **Location:** `include/simdjson/generic/builder/json_builder.h:226-228,352-380`; compare `include/simdjson/annotations.h:344-350`.
- **Evidence:** `cached_data_members` uses `access_context::unchecked()`, and `atom_fields` (`json_builder.h:352-379`) checks only skip annotations, never `std::meta::is_public(dm)`. `extract_from`'s `is_extractable_member` (`annotations.h:346`) requires `is_public`, as does deserialization. So for a class with private data members, `to_json` serializes the private members (assuming splicing private members from unchecked reflections is permitted), while `extract_from`/deserialization skip them.
- **Suggested fix:** use `access_context::current()`/filter `is_public` in `cached_data_members` and `atom_fields` (for private-member serialization of std types this yields `{}` rather than leaking), or explicitly document that all members are serialized.
- **Confidence:** medium (C++26-only, splice access semantics not testable on host).

### M4-W5-12: `flatten_deepest_columns` / `build_table_columns` superlinear on deep nested columns (P3, perf)
- **Location:** `include/simdjson/dom/fractured_json-inl.h:483-510` (`column_height`, `flatten_deepest_columns`), `:320-436` (`build_table_columns`), `:449-459` loop.
- **Evidence:** `column_height` recursively walks a column's whole subtree (`:483-489`); `flatten_deepest_columns` calls it for every top-level column for `max_height` (`:493-495`) and again for every column in the second loop (`:499`), then recurses. The outer `while (width > budget && flatten_deepest_columns(...))` (`:455`) runs once per nesting level d, so worst-case skewed column trees approach O(C*d^2) height computations per table, plus `recompute_column_widths` O(C) per iteration. `build_table_columns` recurses per nesting level, materializing a fresh vector-of-vectors `per_column_values` (`:338-434`) that copies every row value/pointer once per level (O(n*d) storage/allocations) and re-runs classification at each level. Also notes: table analysis already built then discarded an `unordered_map<std::string_view,size_t> column_index` (`fractured_json-inl.h:348-366`), which formatting redoes without a map (related to M4-W2-12/M4-W3-11).
- **Suggested fix:** store `height` in `table_column` and compute bottom-up once (update on flatten); have `flatten_deepest_columns` return whether it changed anything in a single traversal; build nested columns in one pass or reserve inner vectors.
- **Confidence:** high static (pathological/deep tables; typical tables unaffected).

### E6 clean areas
- `json_string_builder-inl.h:650-1037` range append (`:630-672`), `append_key_value` (`:750-774`), consteval key helpers (`:776-862`), `to_json_array` overflow/bounds math and `write_element` signed handling (`:895-1006`), `to_json` dispatch (`:1010-1032`) — bounds consistent, no new bug beyond key-name upstream.
- `fractured_json_builder.h` thin wrappers, `internal/fractured_formatter.h` declarations/RAII; `json_builder.h` string escape overflow guards (`:429-431,462-464`), map/container handling for string-keyed maps, extract_from key-path except F1 divergence; `std::map<std::string,T>` excluded from container overload via `container_but_not_string`'s `!string_view_keyed_map` (`concepts.h:154-156`). Remaining: M4-W3-02 stack-depth measurement not run; no C++26 compiler for F2/F3 compile probes; fractured formatting details below line 1080 not fully reviewed.

## Late wave-5 notes (E3, E4)

- **E3 (header guards/cycles/subheaders):** no new confirmed findings. Header-guard sweep over all 241 headers under `include/`: every traditional header has matching `#ifndef`/`#define`, no duplicate guard names, balanced preprocessor nesting; only missing guard is `compile_time_json-inl.h` (already M4-W4-12). `generic/**` use the intentional two-level guard (`SIMDJSON_CONDITIONAL_INCLUDE`), `*/begin.h`/`end.h` are fragments by design. Include-cycle graph: 4 cycles found, all benign/false positives (`include/simdjson.h` comment example; `base.h<->error.h` compiles standalone; `dom/element-inl.h<->object-inl.h` and `dom/document_stream-inl.h<->parser-inl.h` are guarded). Standalone C++11/C++17 sweep of 115 subheaders ran (results in `/tmp/sweep_results.txt` on host, not triaged before hard stop); preliminary probes show generic headers require kernel implementation definitions (expected fragment behavior). Exceptions-off probe and spine comparison not completed.
- **E4 (streaming candidates):** no new confirmed findings beyond M4-W4-17 (D4 runtime-confirmed comma_delimited `raw_json_token()` including the dropped root comma; E4 static analysis extends the same concern to `json_sequence` RS separator: input `"\x1e1\x1e2"` -> `raw_json_token()`/`raw_json()` would span `"1\x1e"`). E4 built `/tmp/e4/simdjson.o` and `/tmp/e4/simdjson_asan.o` (ASan/UBSan + `SIMDJSON_DEVELOPMENT_CHECKS=1`) but did not run harnesses before hard stop. Static: `iterator::source()` scalar branch likely safe (stage-1 sentinels at `structural_indexes[n]`/`[n+1]`, root scalar index `< n`; caveat `end_batch_before_invalid_tail` rewriting `[n]` after cut not fully traced; `next()` at `:294-298` reads `structural_indexes[cur]` before `cur >= n` check); `source()`/`truncated_bytes()` under CAPACITY, multi-stream interleaving, `parser::threaded` toggling, `abandon()`/`rewind()`, dev-check string tracking inspected with no confirmed bug. Remaining: run harnesses (source differential with nonzero padding across batch boundaries; raw_json_token/raw_json on comma_delimited/json_sequence arrays; truncated_bytes CAPACITY; multi-stream/threaded; verify `[n]` sentinel after cut).

---

# Machine 4 - Night audit report - wave 6

Wave 6 window: 16:41-17:21 UTC, 2026-12-31. Baseline: upstream `origin/master` `7ed5fb4` (all findings verified there). Static audit plus compile/runtime probes in extracted origin/master trees; no repo changes, no CMake builds.

Agents (7 disjoint slices):

1. Apply and validate minimal fix patches in /tmp scratch
2. Re-run doc snippet compile with clean prelude; static doc claims
3. Benchmark remainder
4. Runtime verification of wave-5 fuzz findings
5. Internal headers line-by-line audit
6. Machine 4 test-suite audit
7. Reflection/compile_time/C++11 builder verification

## Findings

### M4-W6-01: Compile-time pointer treats `"/"` as root instead of the empty-key token (P2, bug/contract mismatch)
- **Location:** `include/simdjson/generic/ondemand/compile_time_accessors.h:489` (`count_tokens`), `:506` (`get_token`), `:598-604` (`access`); docs `doc/compile_time_accessors.md:194-196`; test `tests/ondemand/compile_time_json_pointer_tests.cpp:227-241`.
- **Evidence:** `count_tokens()` returns 0 for `pointer_str == "/"` at line 489, and `access()` early-returns the root value for `pointer_view == "/"` at lines 598-604. Per RFC 6901, `""` is the root and `"/"` is a single reference token of length zero (object member `""`). Runtime `document::at_pointer("")` returns root (`document-inl.h:564-566`), while `object::at_pointer("/")` strips the slash and looks up key `""`; `array::at_pointer("/")` calls `parse_json_pointer_array_index` on an empty token and errors (`object-inl.h:307-315`, `array-inl.h:153-165`). Docs explicitly document `"/"` as root, contradicting RFC 6901 and runtime behavior. `get_token` line 506 also reads `pointer_str[0]` unsafely for empty input (unreached today because `count_tokens("") == 0`).
- **Suggested fix:** treat only `""` as root; make `count_tokens("/") == 1`, `get_token` return the empty token, reject empty-key token in struct validation (C++ members cannot be named `""`) or let runtime return `NO_SUCH_FIELD`; update docs/tests.
- **Confidence:** high.

### M4-W6-02: Compile-time pointer numeric tokens always mean array index, never object key (P3, bug/contract mismatch)
- **Location:** `include/simdjson/generic/ondemand/compile_time_accessors.h:545-549`, `:579-585`, `:641-642`.
- **Evidence:** `access_impl` checks `is_numeric(token)` and unconditionally calls `current.get_array().at(index)` (`:579-581`); `validate_pointer` requires `is_array_like_reflected(current_type)` (`:545-549`). Runtime `object::at_pointer("/0")` looks up object key `"0"`. With untyped `at_pointer_compiled<"/0">(doc)` on `{"0":"x"}`, compile-time code returns `INCORRECT_TYPE`; runtime `doc.at_pointer("/0")` returns `"x"`.
- **Suggested fix:** for the untyped path, mirror runtime dispatch by current JSON type (object -> `find_field`, array -> `at`); for typed validation, reject numeric token on non-array.
- **Confidence:** high (static).

### M4-W6-03: `path_accessor` validation accepts malformed JSONPath syntax silently (P2, bug/validation bypass)
- **Location:** `include/simdjson/generic/ondemand/compile_time_accessors.h:258-285` (`parse_bracket`), `:324-413` (`validate_path`), `:134-204` (`get_final_type`), `:207-244` (`access_impl`).
- **Evidence:** bracket index branch never checks for digits or closing `]`: `validate_path` lines 388-393 skip digits (possibly none) and optionally skip `]`; `get_final_type` lines 189-196 do the same; `parse_bracket` lines 274-284 starts `index = 0` and consumes zero digits for `.emails[abc]` or `.emails[]`. Unknown characters are skipped by `else { ++i; }` in `validate_path` lines 407-409, `get_final_type` lines 198-200, and `access_impl` lines 241-243. Thus `at_path_compiled<User, "garbage.name">`, `"$.name???"`, `".name,"` pass `static_assert(validate_path())` and silently navigate (or return root/null) instead of failing compilation; `skip_root` (lines 78-83) only handles `$` at position 0 and does not reject `$` elsewhere.
- **Suggested fix:** make validation a strict parser: accept only `.identifier`, `["..."]`, `[digits]` with required closing bracket and at least one digit; reject any other character.
- **Confidence:** high (static).

### M4-W6-04: Duplicate alias (or alias equal to member key) breaks `extract_into`/`extract_from` only (P3, bug/inconsistent rejection)
- **Location:** `include/simdjson/annotations.h:324-335` (`json_key_names` no dedup), `:402-410` (`append_extractable_names`), `:414-427` (`requested_json_keys_match_members`); callers `include/simdjson/generic/ondemand/object-inl.h:483`, `document-inl.h:636`, `include/simdjson/generic/builder/json_builder.h:997`; contrast `include/simdjson/generic/ondemand/std_deserialize.h:538-546`.
- **Evidence:** `accepted_keys_of` in `std_deserialize.h:538-546` deduplicates identical keys within a member, so `get<T>()` accepts `int x [[= alias<"x">]]` or `alias<"a","a">`. But `json_key_names` returns `[key, aliases...]` verbatim; `append_extractable_names` appends each; `requested_json_keys_match_members` counts `matches != 1` at line 424. For `alias<"x">` on member `x`, requesting `"x"` yields `matches == 2` -> `static_assert` fails in `object::extract_into`, `document::extract_into`, and `string_builder::extract_from`, although exactly one member matches. Duplicate keys across different members are correctly caught by `accepted_keys_are_distinct` (`std_deserialize.h:596-608`, `:1023`).
- **Suggested fix:** deduplicate `json_key_names` output (or count distinct member matches) so one member with repeated alias counts once.
- **Confidence:** medium-high (static; no C++26 compiler).

### M4-W6-05: `rename_all` on underscore-only member yields empty JSON key (P3, edge-case bug/questionable contract)
- **Location:** `include/simdjson/annotations.h:255-276` (`split_identifier`), `:278-302` (`apply_case_style`), `:307-320` (`json_key_name`).
- **Evidence:** `split_identifier` skips every `'_'` (`:260-263`); for identifier `_` or `__`, `words` is empty and `apply_case_style` returns `""` for word-based styles (`snake_case`, `camel_case`, `kebab_case`, etc.), while `lowercase`/`uppercase` return the raw identifier unchanged (`:280-285`), so behavior is style-dependent. Result is JSON key `""`. Two such members both map to `""` and are caught by `accepted_keys_are_distinct` (compile error), so not a silent collision; empty key forces key-selector fallback (`keys_fit_selector` requires non-empty keys, `std_deserialize.h:702-714`).
- **Suggested fix:** preserve a nonempty fallback (e.g. return original identifier or underscore) when word splitting produces no words.
- **Confidence:** medium.

### M4-W6-06: `doc.extract_into` example contradicts the API: `extract_into` exists only on `ondemand::object` (P2, doc/API example)
- **Location:** `doc/basics.md:1652` (fenced block opening; offending snippet line ~1670), prose section starting ~1640.
- **Evidence:** prose says `extract_into` is "supported by both `object` and `document` instances", and snippet calls `doc.extract_into<"make","model">(car);` where `doc` is `ondemand::document`. Clean `g++ -std=c++17 -fsyntax-only` fails: `error: 'class simdjson::fallback::ondemand::document' has no member named 'extract_into'`. Static grep on origin/master finds `extract_into` only in `include/simdjson/generic/ondemand/object.h` and `object-inl.h` (plus annotation comments), never in `document` headers.
- **Suggested fix:** either add `document::extract_into` forwarder if documented API is intended, or change prose/snippet to use `doc.get_object().extract_into<...>(...)` / state only `object` supports it.
- **Confidence:** high.

### M4-W6-07: Custom `get<T>` specialization examples in `doc/basics.md` no longer compile (P2, stale documented customization API)
- **Location:** `doc/basics.md:1122` (offending line ~1124), `:1210` (~1225), `:1240` (~1291).
- **Evidence:** blocks define explicit specializations `template <> simdjson_inline simdjson_result<Car> simdjson::ondemand::value::get() noexcept` and call `val.get<Car>()` / `document::get<Car>()`. Clean compile errors: `template-id 'get<>' for 'simdjson::fallback::ondemand::value::get()' does not match any template declaration`; `no matching function for call to 'simdjson::simdjson_result<...ondemand::value>::get<Car>()'`; `template-id 'get<>' for '...ondemand::document::get()' does not match any template declaration`. Complete definition-level snippets, not console fragments.
- **Suggested fix:** update examples to current customization mechanism (`tag_invoke`, or whatever `get<T>()` registration origin/master supports), or restore the primary template declaration these examples specialize.
- **Confidence:** medium-high (compile evidence exact; did not finish checking whether a feature macro/C++ standard gate explains the absent template).

### M4-W6-08: `doc/builder.md` snippet uses `simdjson::extract_from` / `simdjson::to_fractured_json_string` unqualified by builder namespace (P3, doc namespace error)
- **Location:** `doc/builder.md:372` (offending line ~382), `:455` (offending line ~463).
- **Evidence:** clean compile errors: `'extract_from' is not a member of 'simdjson'` for `simdjson::extract_from<"year","price">(car);`; `'to_fractured_json_string' is not a member of 'simdjson'; did you mean 'fractured_json_string'?` for `simdjson::to_fractured_json_string(data, opts);`. Headers exist at `include/simdjson/generic/builder/json_builder.h` and `fractured_json_builder.h`; definitions are in builder headers, not `simdjson::` top level. Namespace fix likely `simdjson::builder::...` (namespace body not printed before hard stop).
- **Suggested fix:** qualify with `simdjson::builder::` (or verify intended public alias).
- **Confidence:** medium (compile failure high; exact namespace fix left to verify).

### M4-W6-09: Reference/warmup error paths missing `return` after `SkipWithError` (P3, benchmark error handling)
- **Location:** `benchmark/json_benchmark/run_json_benchmark.h:35`, `:37`, `:43`.
- **Evidence:** line 35 `if (!reference.before_run(state)) { state.SkipWithError("reference before_run failed"); };` falls through to `reference.run(state)`/`after_run` and line 38 `bench.diff(state, reference)` runs with a reference that never ran (compare line 36/49 which `return`). Line 37 `if (!reference.after_run(state)) { state.SkipWithError("reference before_run failed"); };` (wrong message: says `before_run` for `after_run` failure) falls through to `bench.diff`. Line 43 `if (!bench.before_run(state)) { state.SkipWithError("before_run failed"); };` still calls `collector.start()`, `bench.run(state)`, `SetIterationTime`, `bench.after_run`, records an event; loop continues despite the error. Failed warmup/reference/`before_run` still times invalid runs and populates `events`, possibly with empty events (`iterations()==0`) giving inf/nan divisions at lines 54-56/85-86.
- **Suggested fix:** add `return;` inside each of the three `if` blocks; fix line 37 message to `"reference after_run failed"`.
- **Confidence:** high.

### M4-W6-10: `before_run` calls base `after_run` in both JSON benchmark runners (P3, correctness/copy-paste; currently latent)
- **Location:** `benchmark/json_benchmark/file_runner.h:26`, `benchmark/json_benchmark/string_runner.h:15`.
- **Evidence:** both read `if (!runner_base<I>::after_run(state)) { return false; };` inside `before_run()`. `runner_base` declares both at `runner_base.h:23` and `:26`. Because the call is qualified and non-virtual, any future meaningful base `before_run` logic would be skipped, and `after_run` is invoked twice per iteration (once here, once by `run_json_benchmark` at line 49); `after_run` runs before the iteration rather than after it.
- **Suggested fix:** change to `runner_base<I>::before_run(state)` in both files.
- **Confidence:** high that code is wrong; low current runtime impact.

### M4-W6-11: `TARGET_BYTES` dataset actually exceeds 128 MB for small payloads (P3/perf, wrong dataset size)
- **Location:** `benchmark/bench_stream_formats.cpp:49` (with `make_document` at `:33-37`).
- **Evidence:** `count = TARGET_BYTES / (payload_size + 48)`, but `make_document` emits `{"id":<id>,"name":"aaaaaaaa","payload":"<payload>","flag":true}` = `50 + digits(id) + payload_size` bytes. For small (`payload_size=16`, ids up to ~6-7 digits, ~73 bytes/doc vs 64 assumed), the dataset is ~146 MB instead of declared 128 MB; large case ~128.3 MB (4153 vs 4144). `out.reserve(count * (payload_size + 64))` uses yet another size. This skews reported bytes/throughput between small/large cases and under-estimates actual length.
- **Suggested fix:** compute exact per-document length (or build documents once and use `out.size()`/actual count) instead of `+48`.
- **Confidence:** high on arithmetic; benchmark sizing only.

## Verification/notes (F7, F2, F3)

- **C++26 static verdicts (F7):**
  - M4-W2-01 compile-time pointer unescape: CONFIRMED with nuance (raw token used at `:543/:584/:647`; `unescape_token` never called; invalid `~2` also not rejected; validated struct identifiers cannot contain `/`/`~`, so main observable failures are untyped overload and `~`/`/` JSON keys).
  - M4-W2-02 root pointer `""` empty indexing: CONFIRMED as standard UB (out-of-bounds `operator[]` at `compile_time_accessors.h:536` and `:633`), CORRECTED on compile-failure claim: plain libstdc++ `fixed_string<1>` holds an in-bounds `'\0'` (`constevalutil.h:58-71`), so unchecked libstdc++ likely compiles; fails under hardened libstdc++ (`_GLIBCXX_ASSERTIONS`), libc++ hardening, or MSVC checked STL. No test exercises T-validated overload with `Pointer=""` (`compile_time_json_pointer_tests.cpp:234` uses untyped overload).
  - M4-W2-03 compile_time_json malformed JSON: CONFIRMED all three paths (missing comma arrays `:670-674` + loop `:580` (objects reject at `:877-878`); trailing commas arrays `:671-674/:580/:677` and objects `:874-876/:738/:882`; leading zeros `:152-158/:201-202/:215-216`, both object `:844` and array `:653`).
  - M4-W2-04 missing includes: confirmed variant use `:144/:652/:843` without `<variant>` (already reported).
  - M4-W4-16 embedded-NUL key truncation: PARTIALLY VERIFIED and extended: `json_key_name` preserves length (`annotations.h:91-92,307-320`), but `get_json_key_name()` drops size at `:449-452`, builder uses `const char*` (`json_builder.h:327,341`), and `requested_key_result` (`annotations.h:352-364`) plus `accepted_keys_of` (`std_deserialize.h:538-546`) also convert via `const char*`, truncating at embedded NUL.
  - M4-W4-12 missing include guard: CONFIRMED exact line (`compile_time_json-inl.h:10` no `#define`, closing `:916-917`); duplicate inclusion re-expands file and redefines `simdjson_consteval_error` macro `:27-30`.
  - Flatten cycles (`annotations.h:378-410`): no reachable cycle bug found (rvalue/flatten reference rejected; by-value recursive structs impossible; pointer/without-flatten terminate).
  - Low-confidence observation: `compile_time_json` object keys do not check embedded NUL (`compile_time_json-inl.h:743-745`) while string values do (`:606-611,785-790`); key `"a\u0000b"` carries NUL into `data_member_options.name`.
- **Doc snippet compile (F2):** 369 fenced blocks extracted, 307 cpp/c++; re-ran all 307 sequentially with clean prelude (`using namespace simdjson; using namespace std;`): 47 pass, 260 fail. Most failures are fragments at namespace scope/missing surrounding definitions/omitted includes/C++20-26 features compiled as C++17 (e.g. `std::u8string` `basics.md:460`, ranges `basics.md:2397,2428`, `simdjson::from` `basics.md:2011-2040`, compile_time `_json`/literals/`#embed`, `fixed_string`). Genuine high-signal errors: M4-W6-06/07/08. Known prior: builder `<simdjson>`, `basics.md:242 get_parser`, iterate_many semicolon, performance fragments. Candidates not confirmed: `doc/builder.md:251` (`sb << c` no match for `operator<<`), `doc/dom.md:730` (`use of 'error' before deduction of 'auto'`, overlaps M4-W2-17). Behavioral claims verified: `comma_delimited_array` stripping/error conditions match `doc/iterate_many.md` (`generic/ondemand/parser-inl.h:517-535`, `dom/parser-inl.h:234-252`); `slice_at` semantics match (`padded_string_view-inl.h:233-273`); `newline_delimited` enum description matches `base.h:71`. Not completed: `truncated_bytes()` conditions, newline-delimited skip path, comma-delimited batch behavior/current_index offsets, `doc/ondemand_design.md`, README claims, `doc/sjmin.md` stdin message.
- **Benchmark notes (F3):** `bench_small_documents.cpp` unresolved lead resolved NOT a bug: root On-Demand getters pass `check_trailing = true` (`get_root_bool(true)` at `value_iterator-inl.h:961-975`; `get_root_double` -> `parse_double` rejects non-structural/whitespace terminator `numberparsing.h` ~1352); `"truex"` -> `INCORRECT_TYPE`, `"1.2.3"` -> `NUMBER_ERROR`, `{"a":1` errors via `count_fields`. `benchmark/json_benchmark/runner_base.h`, `point.h`, `constants.h`; `benchmark/CMakeLists.txt` (static_reflect only when enabled + CPM, competitor targets guarded, C++20 feature guard for 3 benchmarks) no new findings; `bench_stream_formats.cpp` beyond `bench_sliced` race-free (distinct `sums[t]`, atomic relaxed `next`, join before reduce), spaced benches verify `count == dataset.count`. Remaining: line-by-line `bench_dom_api.cpp`, `bench_parse_call.cpp`, `bench_builder_arrays.cpp`, `bench_from.cpp`, `bench_number_accessors.cpp`, `bench_number_serialization.cpp`, `bench_object_revert_position.cpp`, `bench_ondemand.cpp`, `bench_vector_deserialize.cpp`, `bench_array_iteration.cpp`, `bench_ondemand_walk.cpp`, `benchfeatures.cpp`, `benchmark/static_reflect/*`, remaining `json_benchmark` semantics.

## Status
Wave 6 returned reports from F2, F3, F7 at publication; F1, F4, F5, F6 will be appended as late additions when they arrive.

## Runtime verification of wave-5 fuzz findings (agent F4)

- **M4-W5-01:** reproduced; additionally `append(float)`/`append(double)` fail in C++11/C++14 via the same `std::make_unsigned<T>` instantiation (`json_string_builder-inl.h:208`), broadening the finding to bool/float/double.
- **M4-W5-02:** reproduced; correction: actual `int-array` seed is 8 bytes (`02 07 C8 07 64 07 00 03`); instrumented harness decodes ops 2,8 and emits `[0]`, not `[200,100,0]`. The finding's 5-byte example and decode narrative are wrong; the 2-byte consumption root cause and misalignment conclusion stand.
- **M4-W5-03:** reproduced; options consume 20 bytes vs generator's 15; USERS lane B document becomes `":1,"name"...`.
- **M4-W5-04:** reproduced; string that exactly consumes remaining input returns empty and invalidates `FuzzData`.
- **M4-W5-05:** contract violation confirmed, but ASan exact-`Size` probe on haswell/westmere/fallback showed no OOB write and `n=0` null `dst` is safe; lower severity to latent/P3. Also `minify.h` contradicts `implementation.h` on padding requirement.
- **M4-W5-06:** reproduced; `SIMDJSON_ENABLE_NAN_INF=0`, NaN/+-inf append emits `"null"`, reparse succeeds; quarantine comment false.
- **M4-W5-07:** `/dev/shm` writable on this host; action 5 runs and leaves `/dev/shm/fuzz_padded.tmp` (7 bytes, no cleanup); portability false-abort not reproducible here but static path/race confirmed.

## Status
Wave 6 returned reports from F2, F3, F4, F7 at publication; F1, F5, F6 will be appended as late additions when they arrive.

## Additional wave-6 findings (agent F6, test suite)

### M4-W6-12: Copy-path guard in `strip_comments_tests` cannot detect a one-byte overrun (P2, test gap/dead check)
- **Location:** `tests/strip_comments_tests.cpp:165-168` (comment at 154-156).
- **Evidence:** comment states "The copy goes between buffers of exactly the input size, so that a sanitizer sees any read or write past them." In `check()`: `std::unique_ptr<uint8_t[]> src(new uint8_t[input.size() + 1]); std::unique_ptr<uint8_t[]> dst(new uint8_t[input.size() + 1]); std::memcpy(src.get(), input.data(), input.size()); std::memset(dst.get(), 'z', input.size());` Both allocations are one byte larger than input, `dst[input.size()]` is left uninitialized, and result comparison/memcmp only cover `input.size()` bytes. A one-byte OOB read in source or write in destination stays inside the allocation (ASan will not fire) and is never checked; the independent implementation also accepts such a write without noticing.
- **Suggested fix:** allocate exactly `input.size()` bytes (zero-size special case if needed) and/or fill and assert an explicit sentinel byte after input (`dst[input.size()] == 'z'`).
- **Confidence:** high.

### M4-W6-13: Two allocation-failure tests silently pass when injection does not fire (P3, silent skip/unchecked test)
- **Location:** `tests/allocation_failure_tests.cpp:340-343` and `:362-365`.
- **Evidence:** `ondemand_iterate_std_string_failure()` and `ondemand_iterate_many_std_string_failure()` do `if (injected == before) { std::cout << "  injection did not fire, skipping" << std::endl; TEST_SUCCEED(); }`, returning true without incrementing `missed` or `fired`. The file has a dedicated skip/error protocol in `main()` (lines 396-406) based on `missed`/`fired` (returns EXIT_FAILURE when some injections fire and some do not, 77 when none fire), but these two functions bypass it. If throwing `operator new` interposition is not observed (shared library/different allocator path), these tests report success with zero checks executed; if other tests' injections fired, `main()` still returns success.
- **Suggested fix:** route both skip branches through `missed++` (and `fired++` on the real path), like `allocate_with_failure()`/`dom_number_copy_failure()`, keeping `result == EXIT_SUCCESS` so `main()` reports skip/failure correctly.
- **Confidence:** high.

### M4-W6-14: `tests/staticchecks.cpp` is not registered in any build file (P3, unregistered test)
- **Location:** `tests/staticchecks.cpp:1-28`.
- **Evidence:** on origin/master `git grep -n staticchecks` returns nothing; not referenced by `tests/CMakeLists.txt`, `tests/dom/CMakeLists.txt`, or any CMake file. It includes `simdjson.cpp` and implements an error-table ordering check, but no target/CTest entry/script compiles it. Distinct from `tests/dom/singleheadertest.cpp`, which explicitly states it is not part of regular tests. (Previously reported unregistered `ondemand_object_index_tests.cpp` is now registered on origin/master.)
- **Suggested fix:** register it as a compile/run test (needs standalone build because it includes `simdjson.cpp`) or delete if obsolete.
- **Confidence:** high.

### F6 clean areas
- `tests/unicode_tests.cpp` (earlier nondeterminism fixed: seed=1234, rng seeded, XOR bitflip lines 156-178); `allocation_failure_tests.cpp` `structural_bytes()`/`ondemand_string_bytes()` match library formulas, `main()` skip protocol otherwise consistent; `buffer_allocator_tests.cpp` allocation/deallocation counts and failure injection match; `minify_tests.cpp` integer boundary loops no overflow, escaping checks exact-size, GCC -Wrestrict workarounds present; `prettify_tests.cpp`; `test_macros.h`, `test_main.h`, `document_stream_fuzz_test_common.h` deterministic seed; CMake registration scan: all test .cpp except `staticchecks.cpp` and intentionally excluded `singleheadertest.cpp` are referenced; `tests/dom`/`ondemand`/`builder`/`compile_time`/`compilation_failure_tests` CMake wiring reviewed. Remaining: `fractured_json_tests.cpp`, `padded_string_tests.cpp`, `padded_string_builder_padding_tests.cpp`, `reflection_autodetect_tests.cpp`, `memory_map_tests.cpp`, `tests/builder/*.cpp`, `tests/compile_time/*.cpp`, remaining DOM/OnDemand pointer/path/deserialize/compile_time tests, `tests/installation_tests`, detailed compilation-failure sources.

## Minimal-fix validation results (agent F1)

- **M4-W1-05 — patch applied and verified in /tmp/f1fix:** loop over all `'~'` escapes (`dom/element-inl.h:509-520`, `generic/ondemand/value-inl.h:413-423`; `find('~', escape + 2)` catches `~~`). Before: DOM scalar `/x~0~` and `/a~0~2` -> `NO_SUCH_FIELD`; On-Demand scalar same. After: all -> `INVALID_JSON_POINTER` (DOM/On-Demand object unchanged `INVALID_JSON_POINTER`); no side effects on valid pointers. Add tests for `/x~0~`, `/a~0~2`, `~~` (existing tests only single-tilde invalid).
- **M4-W1-22 — patch applied and verified in /tmp/f1fix:** `parser-inl.h:233` guard `if (capacity() < json.length() || !string_buf || !implementation)`. Before: fresh moved-from `iterate_raw(small)` -> SIGSEGV rc=139. After: `iterate_raw` -> `SUCCESS: No error`; `iterate` also SUCCESS; stale `_capacity` remains but harmless for this path. Add moved-from parser test.
- **M4-W3-04 — patch applied, after-compile not run:** added `#include "simdjson/padded_string.h"` at `padded_string_view.h:6`; verified no include cycle (`padded_string.h` forward-declares `padded_string_view` line 16; only `padded_string-inl.h` includes view headers). Before standalone C++17 failed with incomplete `padded_string` at `padded_string_view.h:155` (C++11 passed). Verdict: likely safe, compile-after unverified.
- **M4-W5-01 — not applied:** baseline reproduced C++11/C++14 `append(bool)` fail `make_unsigned<bool>`, C++17 pass; logs in `/tmp/f1fix/probe_builder_c++{11,14,17}.log`.
- **M4-W2-10 — not applied:** dev-checks baseline (`-g -O0 -DSIMDJSON_DEVELOPMENT_CHECKS=1`, pre-patch `/tmp/f1fix/simdjson_dev.o`) rc=0 with current behavior: On-Demand `object`/`array` empty `at_pointer("")`/`at_path("$")` -> `INVALID_JSON_POINTER`; On-Demand `document`/`value(object)` -> SUCCESS; DOM -> SUCCESS. Array-iterator depth/`started_array()` risk still to validate when fixing; `tests/ondemand/ondemand_json_pointer_tests.cpp:396-405` asserts current rejecting behavior.
- **M4-W1-06 — not applied:** baseline `/tmp/d1/r_w106` reproduced `"$."`, `"$.a."`, `"$..a"`, wildcard variants SUCCESS as reported.
- Artifacts: `/tmp/f1fix` (patches 1-3 only), `simdjson.o` (patched 1-2), `simdjson_dev.o` (pre-patch), repro binaries `r_w105_after`, `r_w122b_after`, `r_w210_dev_base`.

## Additional wave-6 finding (agent F5, internal headers)

### M4-W6-15: `escape_json_string` leaks the stream fill character `'0'` (P3, bug/stream state)
- **Location:** `include/simdjson/internal/jsonformatutils.h:50-52`.
- **Evidence:** `operator<<(std::ostream&, const escape_json_string&)` saves only `out.flags()` before using `std::hex`, `std::setw(4)`, and `std::setfill('0')` for control characters, then restores only `out.flags(f)`. `std::ios::fill()` is not part of `fmtflags`, so the caller's stream permanently retains fill `'0'`. Call path: `dom::document::dump_raw_tape(std::ostream&)` at `include/simdjson/dom/document-inl.h:108-111` -> `internal::escape_json_string` -> `operator<<`. Any dumped string containing a control byte (e.g. `\n`) changes user stream state; subsequent `os << std::setw(5) << 42` emits `00042` instead of space padding.
- **Suggested fix:** save/restore `fill()` alongside `flags()` (`const char old_fill = out.fill(); ... out.fill(old_fill);`), or emit precomputed `\u00xx` without `setfill`/`setw`.
- **Confidence:** high.

### F5 clean areas
- `internal/direct_parse.h` logic (int64/uint64/bool/null tokens, whitespace/trailing junk, string scanning/unescaping, surrogate pairs, UTF-8 validation, `\u0000`, `find_string_stop` SSE2/NEON/SWAR/scalar, `copy_short`, string-array/double-array parsers, reservation/trimming, `parse_double_padded` exponent/overflow fallback and closing-bracket padding contract; 20-digit uint64 overflow check and no-OOB around trailing `]`); `internal/partial_load.h` (all n=0..15 `load_small_words`, `shift_tail_mask` offsets); `internal/four_digits.h`, `internal/write_uint.h` (table sizes 40004/201, magic division, digit copies, scratch slack); `internal/json_escape.h` (scalar and SIMD finder bounds, tail reconstruction <16, NEON nibble mask scaling, block escaping loop, 6-byte copy scratch vs 6*len reservations); `internal/tape_ref.h`/`-inl.h`/`tape_type.h` (`before_element`, run parity, container link validation, reverse iterators, `next_tape_value` memcpy, string-buffer offsets); `internal/dom_parser_implementation.h` (`try_stage1_lone_atom`, allocate ordering, moves); atomic_ptr.h, instruction_set.h, jsoncharutils_tables.h, simdprune_tables.h; `src/internal/error_tables.cpp` ordering matches enum through `UNCLOSED_COMMENT`; `src/internal/isadetection.h` (x86 CPUID/OSXSAVE/AVX-512 gating, AArch64 SVE/SVE2, Windows, LoongArch, RISC-V fallbacks); `json_structure_analyzer.h`/`fractured_formatter.h` adjacent helpers. Remaining: `jsonformatutils.h`/`tape_ref.h` transitive `<string_view>` include check by compile; SIMD paths reasoned statically; adversarial `before_element` fuzz not done.

---

# Machine 4 - Night audit report - wave 7 (final wave, closed by user instruction)

Wave 7 window: 17:19-17:55 UTC, 2026-12-31. Baseline refresh: latest upstream `origin/master` `e148475` (5.6.1 + unnamed-namespace removal), previous baseline `7ed5fb4`. Static audit plus /tmp compile/runtime probes; no repo changes.

Agents (7 disjoint slices, closed early on user instruction):

1. Finish minimal-fix validation in /tmp
2. Refresh all Machine 4 findings against e148475
3. Streaming runtime harnesses
4. Remaining doc behavioral claims and candidates
5. Header sweep triage, exceptions-off TU probe, ODR, clang matrix, spine
6. Benchmark remainder bodies
7. C++11/14 builder probes and reflection/compile_time verification

## Findings

### M4-W7-01: `doc/dom.md` error-chaining snippets are ill-formed C++ (`auto error` used in its own initializer) (P2, docs/compile bug)
- **Location on e148475:** `doc/dom.md:734` and `:743`.
- **Evidence:** both snippets do:
  ```cpp
  auto error = parser.parse(j, std::strlen(j))
        .at(0)
        .get(d, error);
  ```
  `error` is referenced in its own `auto` initializer; compiler reports `use of 'error' before deduction of 'auto'` (same at line 743 with `answer, error`). Not valid C++17. Earlier snippet in the same file also has `doc/dom.md:707` calling `innerobj["b"].get(vc)` before `int64_t vc;` is declared at line 716, and prints `vb` at line 713 although `vb` is never assigned (get calls target `va`/`vc`) - overlapping/extending the earlier doc/dom.md item M4-W2-17 with exact lines.
- **Suggested fix:** declare `simdjson::error_code error;` first and assign separately (`error = parser.parse(...)...get(d, error);` or unified `.get(d, error)`), then check; in earlier snippet declare `int64_t vc;` with `double va, vb;` and fetch/print `vb` correctly.
- **Confidence:** high.

## Baseline refresh against latest upstream `e148475` (agent G2)

- `e148475` = 5.6.1 bump (`CMakeLists.txt:15`, `Doxyfile:41`, `include/simdjson/simdjson_version.h:7,22` -> `"5.6.1"`, regenerated singleheader) plus unnamed-namespace removal in `generic/{atomparsing,jsoncharutils,numberparsing}.h`, `generic/ondemand/parser-inl.h`, and kernel headers (drops `static` from several `simdjson_inline` functions; converts `integer_string_finisher` table to inline accessor). All other 810 tracked files are byte-identical to `7ed5fb4`.
- **All 99 findings remain present and open on e148475; none fixed or invalidated.**
- Line-number corrections:
  - **M4-W1-22:** `capacity()` lines `:556-558` -> `:554-556` (2 lines removed at old 245 and 259); other cited lines unchanged (`:226-243`, `:233`, `:238`, `:92`, `:29`).
  - **M4-W2-15:** On-Demand `parser-inl.h` try_pad* call lines `:467, :505, :550` -> `:465, :503, :548`; `:204` unchanged.
  - **M4-W4-09:** `simdjson_version.h:7` now `"5.6.1"` (was 5.6.0); doc still `5.3.0`; update wording accordingly.
  - Non-finding note: `numberparsing.h ~1352` reference shifts to ~1350 after `integer_string_finisher` changes.
- Automated validation: all 868 tracked paths inspected; 266 explicit `path:line` references resolve to existing files with in-range lines; 224 colon-only shorthand references checked in context; no missing cited repo paths or out-of-range locations.

## Minimal-fix validation status (agent G1, continues F1)

- **M4-W3-04** — **PASS (safe)**: with `#include "simdjson/padded_string.h"` added at `padded_string_view.h:6` in `/tmp/g1fix`, standalone `g++ -fsyntax-only -I /tmp/g1fix/include` on `#include "simdjson/padded_string_view.h"` passes C++11, C++14, C++17, C++20; TU including `simdjson.h` and constructing `std::string` -> `padded_string` -> `padded_string_view` compiles in all four standards (link failed only because no library object was linked).
- **M4-W5-01** — patch applied in `/tmp/g1fix/include/simdjson/generic/builder/json_string_builder-inl.h`, not compiled before stop: added `builder::internal::unsigned_for_number<T>` trait (maps bool/floating-point to `uint64_t`, keeps `std::make_unsigned<T>` for non-bool integral) and replaced both `std::make_unsigned<number_type>` usages (originally lines 208/219, now ~219/230). Rationale: C++11/14 `SIMDJSON_IF_CONSTEXPR` is `if`, so all branches instantiate and `std::make_unsigned<bool/float/double>` is incomplete. Runtime branch selection unchanged. Needs compile probe with `sb.append(true/1.5/2.5f/int32_t(7))` in C++11/14/17 and output verification.
- **M4-W2-10 / M4-W1-06** — not started before stop; empty-pointer rejection still present at `object-inl.h:307-310`, `array-inl.h:153-156`; `tests/ondemand/ondemand_json_pointer_tests.cpp:396-405` asserts current rejection; `jsonpathutil.h` still accepts empty dot segments.

## Docs/behavioral verification (agent G4)

- **G4-1 duplicate:** `doc/builder.md:215,423` `#include <simdjson>` is the already-reported M4-W1-13, not new.
- **G4-3 refuted:** `doc/builder.md:262` `sb << c` (F2 candidate) requires C++26 static reflection (`operator<<` for `string_builder` at `json_builder.h:935-939` inside `#if SIMDJSON_STATIC_REFLECTION`); expected for a C++26 snippet, not a missing API. Optional doc clarity note only.
- Verified no mismatch on e148475: `doc/iterate_many.md:441-470` `truncated_bytes()` claims vs `generic/ondemand/document_stream-inl.h:174-179` and `dom/document_stream-inl.h:348-354` (zero-length guard, CAPACITY case, sentinel subtraction, whitespace-only zero, arbitrary/32-bit-wrap values); `doc/iterate_many.md:603` newline_delimited skip/validation semantics vs `ondemand/document_stream-inl.h:375-379,399-433`; `doc/iterate_many.md:524-560` comma_delimited limitations vs `src/generic/stage1/find_next_document_index.h:321-416`, `json_structural_indexer.h:477-512`, `src/fallback.cpp:421-453`; `doc/iterate_many.md:629-644` comma_delimited_array stripping/offsets vs `generic/ondemand/parser-inl.h:509-533`, `dom/parser-inl.h:228-253`; `doc/builder.md:210-240` `serialize_tag`/`has_custom_serialization` exist (`json_string_builder.h:22-36`).
- Not checked before stop: `doc/ondemand_design.md`, README claims, `doc/sjmin.md` vs `tools/sjmin.cpp:95` stdin message; full compile checks of remaining snippet candidates.

## Header sweep/ODR results (agent G5, partial)

- **No new verified findings.**
- E3 sweep `/tmp/sweep_results.txt` (115 subheaders, 30 FAIL names) triage: clusters are expected/known — M4-W2-15 (`dom/document_stream.h:292` on e148475 still missing `internal/dom_parser_implementation.h`, affecting `dom/document_stream.h`, `-inl.h`, `dom/parser-inl.h`, `dom/fractured_json-inl.h`); generic fragments (`generic/builder/*` needs `simdjson::validate_utf8` at `json_string_builder-inl.h:711`; `generic/ondemand/*` depends on non-generic deps); kernel fragments (`fallback|haswell|icelake|westmere/builder.h` and `.../ondemand.h` included only after `builtin.h`).
- **Suspicious, needs e148475 re-run:** `include/simdjson/internal/fast_float.h` standalone fails at `:5095` because `SIMDJSON_DISABLE_GCC_WARNING` is undefined without `compiler_check`/`common_defs`; likely genuine header self-containment gap in an installed internal header, not previously reported (not verified on e148475).
- **ODR two-TU check:** built `/tmp/g5_simdjson.o`; two TUs including `simdjson.h` with DOM parse/minify, On-Demand iterate, `builder::string_builder` append/to_json compiled cleanly with `-c` (a_rc=0, b_rc=0); link failed only due to no `main` in probe TUs (full link verdict not reached).
- **Spine:** `include/simdjson.h` transitively reaches 239/240 headers under `include/simdjson/`; unreachable deprecated `jsonioutil.h` and `simdjson/simdjson.h`; `src/simdjson.cpp` reaches all 46 files under `src/`. DOM `-inl.h` cycles (`element-inl.h<->object-inl.h`, `document_stream-inl.h<->parser-inl.h`) are guarded; E3 reported standalone OK in C++11/C++17.
- `getInt<...>` grep outside `fuzz/`: no matches; integer APIs (`get_uint8/16/32/64`, `narrow_integer<T>` at `value-inl.h:22,131-138`, `document-inl.h:262-269`) range-check.
- Not completed: re-run suspicious sweep failures on e148475; exceptions-off TU probe; ODR link with real `main`; clang++ 18 matrix; standalone compile of DOM cycles on e148475.

## Status
Wave 7 closed early on user instruction. Reports returned from G1, G2, G4, G5; G3 (streaming runtime), G6 (benchmark bodies), G7 (builder/reflection probes) did not return before this consolidation cutoff. All nine previous waves remain in this issue; no finding was fixed by e148475.
