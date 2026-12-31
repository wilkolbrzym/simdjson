# Machine 3 - Night audit report

Machine 3: parsing frontends and data formats (DOM, On-Demand, numbers, strings/UTF-8).
Baseline: upstream `origin/master` at `7ed5fb4` (clean checkout). All line numbers below refer to that commit.
Repository for posts: fork `wilkolbrzym/simdjson` only. No changes were made to source files.

Method: 7 parallel agents per wave, each with a disjoint file slice. Static review plus minimal repro programs compiled against a Debug build of `7ed5fb4` with `SIMDJSON_DEVELOPMENT_CHECKS=ON` (`libsimdjson.a`). The local `reflection-inheritance-core` branch (50366c5) was discarded as the audit base mid-wave because upstream `origin/master` had moved to `7ed5fb4`; branch-only reflection changes are outside the Machine 3 slice.

Severity: P1 = critical memory-safety or spec violation, P2 = high/real bug, P3 = low severity or hardening, perf = optimization opportunity.

## Wave 1 (13:23-14:05 UTC, report updated 14:27 UTC)

7 agents covered: DOM stage2/parser, DOM API, On-Demand core, On-Demand containers, fast_float, numbers, strings/UTF-8.

### Summary table

| ID | Severity | Area | Title | Status |
|---|---|---|---|---|
| M3-W1-ODCORE-1 | P2 (candidate) | On-Demand core | Null parser deref in value::visit / for_each_at_path_segments after abandon | static, wave-2 verification |
| M3-W1-DOMSTAGE2-1 | P3 | DOM stage2 / dump | dump_raw_tape returns false for valid documents | runtime-confirmed |
| M3-W1-DOMAPI-1 | P3 | DOM / pointer | is_pointer_well_formed validates only first ~ escape | reproduced; same defect as M4-W1-05 |
| M3-W1-DOMAPI-2 | P3 | DOM / noexcept | noexcept DOM functions allocate and can terminate on OOM | static |
| M3-W1-DOMAPI-3 | P3 | DOM / ostream | escape_json_string leaks stream fill('0') | static |
| M3-W1-DOMAPI-4 | P3 | DOM / comparison | element and forward-iterator equality ignore document pointer | static |
| M3-W1-ODCONT-1 | P3 | On-Demand containers | ranges from result overloads leave dangling parent pointer | static + repro |
| M3-W1-ODCONT-2 | P3 | On-Demand containers | array::raw_json lacks locked guard present on object::raw_json | static |
| M3-W1-ODCORE-2 | P3 | On-Demand core | iterate_raw fresh parser + empty input leaves null string_buf | static; related to M4-W1-22 |
| M3-W1-ODCORE-3 | P3 | On-Demand core | to_json_string / operator<< silently consume element | static |
| M3-W1-NUM-1 | P3 | numbers / direct_parse | dead leading-zero check in int64/uint64 token parsers | static, latent |
| M3-W1-NUM-2 | P3 | numbers | 19-digit exponent path relies on implementation-defined unsigned-to-int64 conversion | static |
| M3-W1-STR-1 | P3 | strings | parse_string_tail comment/invariant weaker than actual guard | static |
| M3-W1-STR-2 | P3 | strings | decode_nearby_escapes relies on stage-1 closing-quote invariant | static, not reachable via public API |
| M3-W1-DOMSTAGE2-P1 | perf-med | DOM stage2 | increment_count reloads open_containers pointer and does memory RMW per value | unmeasured |
| M3-W1-DOMSTAGE2-P2 | perf-med | DOM stage2 | visit_root_number always copies/memsets padded single-number documents | unmeasured |
| M3-W1-DOMSTAGE2-P3 | perf-low | DOM stage2 | parse_number_near_end copies iterator and rebuilds builder | unmeasured |
| M3-W1-ODCONT-P1 | perf-low | On-Demand containers | object::for_each splits key/colon reads instead of fused field_key_and_colon | unmeasured |
| M3-W1-NUM-P1 | perf-low | numbers | direct parse_double/parse_float send zero mantissa with out-of-table exponent to fallback | unmeasured |
| M3-W1-NUM-P2 | perf-low | numbers | parse_fraction_digits re-reads 8 bytes after SWAR decode | unmeasured |
| M3-W1-STR-P1 | perf-med | strings | decode_nearby_escapes instantiated in all kernels under C++11 SIMDJSON_IF_CONSTEXPR | unmeasured |
| M3-W1-STR-P2 | perf-med | strings | parse_string_safe lacks adjacent-\u loop present in parse_string | unmeasured |
| M3-W1-STR-P3 | perf-low | strings | escape_json_char always memcpy's 6 bytes for 2-byte escapes | unmeasured |
| M3-W1-FF-P1 | perf-low | fast_float | clang runtime format-bit tests on slow path; find_end_of_number pre-scan | unmeasured |

fast_float 9.0.2 audit (agent fastfloat): no new actionable finding. Previously known issues present in the older local tree (exponent truncation, signed-char is_space) are fixed at master by commit ba6c24f. Two low-impact perf notes are recorded above.

### Findings

#### M3-W1-ODCORE-1 (P2 candidate, verification pending): null `parser` dereference after iterator abandonment
- Location: `include/simdjson/generic/ondemand/value-inl.h:332-347` (`value::visit`), `:490` (`value::for_each_at_path_segments`); dereference sites `include/simdjson/generic/ondemand/json_iterator-inl.h:662` (`visit_container`: `parser->max_depth()`) and `value-inl.h:490`.
- Root cause: `json_iterator::abandon()` sets `parser = nullptr` (`json_iterator-inl.h:891-894`). `document::validate()/visit()/at_pointer()` guard through `iter.rewind()`, which returns `dead_error()` when `!is_alive()`. `value::visit()` and `value::for_each_at_path_segments()` check only `iter.is_at_start()` / depth, then dereference `parser` through `json_iter()`. A value obtained before a fatal parse error that abandons the document stays usable by type and can null-deref.
- Evidence: code inspection only in wave 1; a concrete public-API repro is being built in wave 2.
- Suggested fix: return `json_iter.dead_error()` when `!json_iter().is_alive()` (or `parser == nullptr`) in both entry points before touching `parser`.

#### M3-W1-DOMSTAGE2-1 (P3, runtime-confirmed): `document::dump_raw_tape()` returns false for valid documents
- Location: `include/simdjson/dom/document-inl.h:75-83,160-174` (reader) vs `src/generic/stage2/tape_builder.h:194-199` (writer).
- Root cause: `visit_document_end()` appends a ROOT sentinel at tape index N, then writes `tape[0] = (N + 1) | ROOT`. `dump_raw_tape` sets `how_many = N + 1`, loops `tape_idx < how_many` and visits index N, whose type is `'r'`; `case 'r'` returns false. For `[1,2,3]` the writer stores how_many 10 with sentinel at index 9.
- Evidence: consumer repro compiled and run against master Debug lib: `el.dump_raw_tape(std::cout)` prints entries through index 8 (`]`) and then `9 :` with no newline and returns `dump_ok=0`; `parser.dump_raw_tape` also returns false for a valid parse.
- Suggested fix: make the loop stop before the trailing ROOT sentinel (`tape_idx < how_many - 1`, then print `tape[how_many - 1]`) or have the writer store the sentinel index consistently; add a unit test.

#### M3-W1-DOMAPI-1 (P3, reproduced): `is_pointer_well_formed()` only validates the first `~` escape
- Location: `include/simdjson/dom/element-inl.h:505-520` (call site `:531`).
- Root cause: the helper finds only the first `~` with `json_pointer.find('~')`, validates one escape, and returns true without scanning further. `element::at_pointer` on a scalar uses it to choose between `NO_SUCH_FIELD` and `INVALID_JSON_POINTER`. Object/array at_pointer scan segments themselves, so only primitive starting nodes show the wrong code.
- Evidence: `/tmp/audit-m3/wave1/dom-api-repro.cpp` against master: `42` with `"/~0~"` returns 20 (`NO_SUCH_FIELD`) while `"/foo~"` and `"/~2"` return 22 (`INVALID_JSON_POINTER`); object `{"a":1}` with `"/a~"` correctly returns 22.
- Suggested fix: scan all escapes in one loop (reject trailing `~` and any `~` not followed by `0`/`1`), matching object/array pointer validation.
- Cross-reference: Machine 4 independently reported the same defect as M4-W1-05 in issue #3; this copy adds the runtime output above. Pointer semantics are otherwise owned by Machine 4.

#### M3-W1-DOMAPI-2 (P3): `noexcept` DOM functions allocate and can terminate on allocation failure
- Locations: `include/simdjson/dom/object-inl.h:105-149` (`object::at_pointer` noexcept, constructs `std::string unescaped(key)` at line 123); `include/simdjson/dom/element-inl.h:543-573` (`at_path`/`at` noexcept, string and vector allocation); `include/simdjson/dom/element-inl.h:234-281` (`at_path_with_wildcard` noexcept, vectors); `include/simdjson/internal/jsonformatutils.h:17` (`escape_json_string::operator std::string() const noexcept` builds a `std::stringstream`).
- Root cause: public result-returning APIs are declared `noexcept` but use throwing standard containers/streams; on allocation failure with exceptions enabled the process terminates instead of returning `MEMALLOC`.
- Suggested fix: either catch `std::bad_alloc` in the noexcept entry points and return `MEMALLOC`, or avoid allocation in the common no-escape path of `object::at_pointer` (fast path already uses `at_key` directly) and drop `noexcept` where appropriate.

#### M3-W1-DOMAPI-3 (P3): `escape_json_string` leaks stream fill state
- Location: `include/simdjson/internal/jsonformatutils.h:48-55`.
- Root cause: control-character escaping uses `std::hex`, `std::setw(4)`, `std::setfill('0')`, then restores only `flags(f)`. `flags()` does not restore the fill character, so the caller's stream keeps `fill == '0'` and later formatted output with width changes padding. `setfill` is sticky by the C++ standard.
- Evidence: code inspection; simple repro: `std::ostringstream os; os << internal::escape_json_string(std::string_view("\\x01")); assert(os.fill() == '0');`.
- Suggested fix: save and restore `out.fill()` around the escape formatting, or write the four hex digits directly.

#### M3-W1-DOMAPI-4 (P3): element and forward-iterator equality ignore the document pointer
- Location: `include/simdjson/dom/element-inl.h:585-590`; `include/simdjson/dom/array-inl.h:233-250`; `include/simdjson/dom/object-inl.h:226-243`.
- Root cause: element `operator==`/`operator<` and array/object forward iterator equality compare only `tape.json_index`, not `tape.doc`. `array::reverse_iterator::operator==` (`array-inl.h:210-212`) compares both, showing the inconsistency. Elements from different documents at the same tape index compare equal; iterators from different containers with the same index compare equal.
- Suggested fix: include `tape.doc == other.tape.doc` in equality; for ordering either compare doc pointer deterministically or document that ordering is within one document. Match `reverse_iterator`.

#### M3-W1-ODCONT-1 (P3): ranges from result overloads leave a dangling iterator parent pointer
- Location: `include/simdjson/generic/ondemand/ranges-inl.h:45-50,87-92,115-121`.
- Root cause: `get_range(simdjson_result<array> result)` and `get_key_value_range(simdjson_result<object> result)` take the result by value and pass `result.value()` to the range constructor. Under `SIMDJSON_DEVELOPMENT_CHECKS`, the lvalue `begin() &` stores `parent = &result.first`, which dies when the helper returns. Destroying or moving the range calls `~array_iterator`/`~object_iterator`, which writes `parent->set_locked(false)` through a dangling pointer. The helpers are `simdjson_inline`, so ASan did not fire in the repro, but the lifetime is formally invalid.
- Evidence: `/tmp/audit-m3/wave1/ondemand-containers-repro.cpp` iterates keys and prints done without crash; lifetime analysis from code.
- Suggested fix: acquire the result into a named local that outlives the range, or construct the range without locking the ephemeral object (rvalue path that does not set parent).

#### M3-W1-ODCONT-2 (P3): `array::raw_json()` lacks the locked guard that `object::raw_json()` has
- Location: `include/simdjson/generic/ondemand/array-inl.h:102-110` vs `include/simdjson/generic/ondemand/object-inl.h:262-266`.
- Root cause: `object::raw_json()` returns `OUT_OF_ORDER_ITERATION` when `locked` is true; `array::raw_json()` calls `consume()` unconditionally, so calling it during a live range-for over the same array advances the shared iterator mid-iteration.
- Suggested fix: add the same `#if SIMDJSON_DEVELOPMENT_CHECKS if (locked) return OUT_OF_ORDER_ITERATION; #endif` guard.

#### M3-W1-ODCORE-2 (P3): `parser::iterate_raw()` fresh parser with empty input does not allocate string_buf
- Location: `include/simdjson/generic/ondemand/parser-inl.h:226-243` (condition at `:233` is `if (capacity() < json.length())`).
- Root cause: unlike `iterate()` (`:92`) and `iterate_allow_incomplete_json()` (`:143`), the condition omits `|| !string_buf`. On a fresh parser with empty input, no allocation occurs and the returned iterator has a null `_string_buf_loc`. No string is present in empty input so immediate impact is low; later unescape/string paths on the iterator would operate on null. `iterate_raw` is documented `@private`.
- Suggested fix: use `if (capacity() < json.length() || !string_buf || !implementation)`, matching `iterate()`; also reset `_capacity` on move or guard `implementation`.
- Cross-reference: Machine 4 reported a stronger moved-from-parser variant of the same `iterate_raw()` condition as M4-W1-22 in issue #3 (null `implementation` dereference). This entry is the fresh-parser empty-input variant observed in the On-Demand core slice.

#### M3-W1-ODCORE-3 (P3): `to_json_string()` and `operator<<` silently consume the element
- Location: `include/simdjson/generic/ondemand/serialization-inl.h:36-41,69-115,140-154`; `document::raw_json()` at `document-inl.h:472-508` calls `consume()`; `value::raw_json()` at `value-inl.h:378-396` consumes containers.
- Root cause: no copy/peek-only serialization path exists; `trimmed_raw_json`/docs do not state consumption, so printing `out << doc` or `to_json_string(obj)` then iterating yields `OUT_OF_ORDER_ITERATION`/dead document. Also `document::raw_json()` does not reject trailing content: `to_json_string(doc)` on `1 garbage` returns "1" with SUCCESS instead of TRAILING_CONTENT behavior.
- Suggested fix: document the consumption in `serialization.h`/`serialization-inl.h` and `value.h` (or add a non-consuming raw span path via `raw_json_token`); decide whether `to_json_string(document&)` should report `TRAILING_CONTENT` like `get_double()`/`validate()`.

#### M3-W1-NUM-1 (P3, latent): dead leading-zero check in direct int64/uint64 token parsers
- Location: `include/simdjson/internal/direct_parse.h:66-82` (`parse_int64_token`), `:95-108` (`parse_uint64_token`).
- Root cause: when `*p == '0'`, the code does `p++` only, so `digit_count == 1` always; `if (*digits == '0' && digit_count > 1)` can never fire. `"0123"` returns SUCCESS with `out = 0` and `p` pointing at `'1'`. Current sole caller `parse_document<int64_t/uint64_t>` (`:152-171`) rejects the leftover via `finish_ws_only`, so public `simdjson::from()` still rejects it correctly (verified by reading callers).
- Suggested fix: in the `*p == '0'` branch, if the next byte is a digit, consume the digit run and return UNINITIALIZED.

#### M3-W1-NUM-2 (P3): 19-digit exponent path relies on implementation-defined conversion
- Locations: `include/simdjson/generic/numberparsing.h:1349-1351,1443-1445,1598-1600,1697-1699`; `include/simdjson/internal/direct_parse.h:561-562`.
- Root cause: exponent accumulates in `uint64_t` with up to 19 digits accepted, then `exponent += exp_neg ? 0-exp : exp;`. A 19-digit exponent can exceed `INT64_MAX`; `0-exp` wraps and conversion of an out-of-range `uint64_t` to `int64_t` is implementation-defined in C++11. The later range check rejects the value so no wrong result is observable, but it is inconsistent with the #3193-capped `parse_exponent()` (`numberparsing.h:748-767`) and forces fallback for leading-zero exponents longer than 19 chars (e.g. `1e00000000000000000001`).
- Suggested fix: mirror `parse_exponent`: clamp the accumulator before forming a signed value and skip leading zeros before the digit-count test.

#### M3-W1-STR-1 (P3): `parse_string_tail` comment/invariant weaker than actual guard
- Location: `src/generic/stage2/stringparsing.h:259` (comment) vs `:292` (guard `src + SIMDJSON_PADDING + 12 <= buf_end`).
- Root cause: on loop exit `remaining` can be up to `SIMDJSON_PADDING + 11` (75), not `< SIMDJSON_PADDING` (64). The `memcpy` into `scratch[SIMDJSON_PADDING * 3]` (192 bytes) is safe: 75 + 64 max SIMD read = 139 < 192. No overflow is reachable today; the comment and invariant can drift from the arithmetic.
- Suggested fix: tighten the guard or update the comment and add a `static_assert(SIMDJSON_PADDING * 3 >= SIMDJSON_PADDING + 12 + SIMDJSON_PADDING)`.

#### M3-W1-STR-2 (P3, not reachable via public API): `decode_nearby_escapes` depends on stage-1 closing-quote invariant
- Location: `src/generic/stage2/stringparsing.h:157,170-174`.
- Root cause: in `decode_nearby_escapes<false,true>` the 12-byte bound is checked only for `\u` escapes; simple-escape and raw-copy loops have no `buf_end` check and stop only at an unescaped `"` or after 4 raw bytes. Safe only because stage 1 validated an unescaped closing quote exists in `[src, buf_end)`; caller is UNPADDED `tape_builder_impl<false>::visit_string` (`tape_builder.h:223`). Also uses signed `ptrdiff_t` comparison for `buf_end - src < 12`.
- Suggested fix: pass `buf_end` checks into the simple-escape/raw-copy loops or add a development-check assumption; low priority since unreachable with validated documents.

### Performance opportunities (wave 1, unmeasured unless noted)

- M3-W1-DOMSTAGE2-P1 (perf-med): `tape_builder_impl::increment_count()` (`src/generic/stage2/tape_builder.h:206-209`, called from `json_iterator.h:170,188,214,228`) reloads `iter.dom_parser.open_containers` and does a memory read-modify-write per array element/object field; count is only read at `end_container()`. Caching the pointer in `json_iterator` or count in a local could remove a pointer load and reduce aliasing.
- M3-W1-DOMSTAGE2-P2 (perf-med): `visit_root_number()` (`tape_builder.h:276-345`) always memcpys and memsets 64 padding bytes through `copy_and_parse_root_number` for padded single-number documents even when the next byte cannot extend the number.
- M3-W1-DOMSTAGE2-P3 (perf-low): `parse_number_near_end()` (`tape_builder.h:297-314`) copies the 40-byte iterator and reconstructs a builder for numbers in the final 64 bytes of unpadded documents.
- M3-W1-ODCONT-P1 (perf-low): `object::for_each` (`object-inl.h:110-124`) uses separate key/value selectors instead of the fused `field_key_and_colon` fast path (`value_iterator-inl.h:457-475`).
- M3-W1-NUM-P1 (perf-low): direct `parse_double`/`parse_float`/`_in_string` (`generic/numberparsing.h:1353-1361,1447-1456,1602-1610,1701-1709`) send zero mantissa with out-of-table exponent (`0e-400`, 343 zero fraction) to fast_float fallback while `write_float` short-circuits zero.
- M3-W1-NUM-P2 (perf-low): `parse_fraction_digits` SWAR loop (`generic/numberparsing.h:648-653`) reloads the same 8 bytes via `memcpy` after `parse_eight_digits_unrolled(p)` already read them (may be CSE'd by compiler).
- M3-W1-STR-P1 (perf-med): `decode_nearby_escapes` is instantiated in every kernel even though it runs only when `BYTES_PROCESSED <= 16`; under C++11 `SIMDJSON_IF_CONSTEXPR` is a runtime `if` (`stringparsing.h:235,316,374`), forcing instantiation and branches in 32/64-byte hot loops.
- M3-W1-STR-P2 (perf-med): `parse_string_safe` (`stringparsing.h:301-306`) lacks the adjacent `\u` do-while loop present in `parse_string` (`:206-212`), forcing a SIMD scanner pass per adjacent Unicode escape in UNPADDED DOM input.
- M3-W1-STR-P3 (perf-low): `escape_json_char` (`internal/json_escape.h:149-161`) always memcpy's 6 bytes for 2-byte escapes, writing 4 junk bytes past produced output; callers over-reserve 6N slack.
- M3-W1-FF-P1 (perf-low): fast_float `from_chars_fixed_format`/hinted specializations exist only for `chars_format::general`; clang retains runtime format-bit tests for `chars_format::json` (`fast_float.h:5211-5225,5853+`). `find_end_of_number` (`src/from_chars.cpp:38-45`) does a byte-wise pre-scan before fast_float on the adversarial slow path.

### Verified-clean coverage (wave 1)

- DOM stage2/parser: `src/generic/stage2/{amalgamated,base,dependencies,json_iterator,logger,tape_builder,tape_writer}.h`, `src/generic/dom_parser_implementation.h`, `include/simdjson/generic/dom_parser_implementation.h`, `include/simdjson/dom/{base,parser,parser-inl,document,document-inl}.h`. Checked depth limits, malformed input paths, tape writer bounds, BIGINT-as-string capacity, padding contracts, parser reuse, allocation overflow checks.
- DOM API: `include/simdjson/dom/{element,element-inl,array,array-inl,object,object-inl,serialization,serialization-inl}.h`, `include/simdjson/internal/{tape_ref,tape_ref-inl,tape_type,jsonformatutils}.h`. Checked accessors, iterators, escaping/serialization, integer fast path, tape traversal, exception conversions.
- On-Demand core: `include/simdjson/generic/ondemand/{amalgamated,base,dependencies,json_type*,json_iterator*,logger*,token_iterator*,value*,document*,parser*,raw_json_string*,serialization*}.h`, `ondemand.h`. Checked rewind/abandon, validate/visit, one-pass visit, raw_json bounds, token_iterator peek bounds, parser allocation.
- On-Demand containers: `array*`, `array_iterator*`, `object*`, `object_iterator*`, `field*`, `key_selector.h`, `value_iterator*`, `ranges*`, `deserialize.h`, `std_deserialize.h`, `compile_time_accessors.h`. Checked key_selector PHF/window matching, iterator locking, value_iterator bounds, wildcard/path helpers.
- fast_float: `include/simdjson/internal/fast_float.h` (v9.0.2, only vendoring name/pragma transforms; JSON path end-to-end).
- numbers: `include/simdjson/generic/numberparsing.h`, `include/simdjson/internal/{numberparsing,numberparsing_tables,four_digits,write_uint,direct_parse}.h`, `src/from_chars.cpp`, `src/internal/numberparsing_tables.cpp`. Not fully reviewed in wave 1: `src/to_chars.cpp`, `four_digits` table values, full `numberparsing_tables.cpp` (wave 2).
- strings/UTF-8: `include/simdjson/internal/{json_escape,jsoncharutils_tables}.h`, `src/internal/jsoncharutils_tables.cpp`, `include/simdjson/generic/jsoncharutils.h`, `src/generic/stage1/{json_string_scanner,json_escape_scanner}.h`, `src/generic/stage2/stringparsing.h`. Tables verified programmatically (quotable/control/structural/digit_to_val32), surrogate handling, scanner invariants, escape finders.

## Wave 2 (14:22-15:15 UTC)

7 agents: DOM/On-Demand validation parity, strings deep audit, On-Demand core verification, frontend performance audit, On-Demand containers edge audit, DOM API verification, numbers deep verification. Several agents hit the 14:45 investigation cutoff before their runtime harnesses were compiled; wave 3 is completing runtime verification. All line numbers refer to upstream master 7ed5fb4.

### Summary table

| ID | Severity | Area | Title | Status |
|---|---|---|---|---|
| M3-W2-VALEDGE-1 | P2 (candidate) | On-Demand ranges | Error or default-constructed array_range/object_range segfaults in range-for (null _json_iter) | static; wave-3 runtime verify |
| M3-W2-ODCORE2-1 | P2 (candidate) | On-Demand core | value::for_each_at_path_with_wildcard dereferences null parser after abandon (extends M3-W1-ODCORE-1) | static; wave-3 runtime verify |
| M3-W2-VALEDGE-2 | P3 | On-Demand containers | object::count_fields() lacks locked guard | static |
| M3-W2-VALEDGE-3 | P3 | On-Demand containers | object::for_each(Selector) ignores locked state | static |
| M3-W2-VALEDGE-4 | P3 | On-Demand ranges | range copy loses lock; result overload locks ephemeral copy | static; M4-W1-14 overlap |
| M3-W2-STR2-1 | P3 | strings | parse_string_tail comment/invariant bound wrong (confirms M3-W1-STR-1) | static proof |
| M3-W2-PARITY | none | DOM vs On-Demand | no confirmed divergence; harness not compiled in wave 2 | inconclusive |
| M3-W2-PERF | none | frontends | 0 measured wins; hypotheses H1-H10; wave 3 measuring | hypothesis |

### Findings

#### M3-W2-VALEDGE-1 (P2 candidate): error or default-constructed ranges segfault in range-for
- Location: `include/simdjson/generic/ondemand/ranges-inl.h:45-50,87-92`; `array_iterator-inl.h:87-89`; `object_iterator-inl.h:100-102`; `value_iterator-inl.h:1024-1026` (`is_open()` dereferences `_json_iter`); docs at `ranges.h:70-72,133-134`.
- Root cause: when `array::begin()`/`object::begin()` fails (already-advanced array under DEV checks, or locked), the range constructor stores `error_` and returns with default-constructed `begin_`/`end_` iterators whose `value_iterator::_json_iter` is null. Range-for compares `begin != end`; `operator!=` reaches `is_open()` and dereferences null. Same for a default-constructed public `ondemand::array_range`/`object_range` iterated in range-for. This violates the documented contract that an errored range is empty and reports `error()`.
- Evidence: static data flow; wave-3 verification compiles and runs the repro.
- Suggested fix: guard `array_iterator::operator!=` and `object_iterator::operator!=` with `iter.is_valid() && iter.is_open()`, matching `simdjson_result<array_iterator>::operator!=` (`array_iterator-inl.h:130-135`), or null-check in `value_iterator::is_open()`.

#### M3-W2-ODCORE2-1 (P2 candidate): wildcard path iteration dereferences null parser after abandon
- Location: `include/simdjson/generic/ondemand/value-inl.h:490` (`iter.json_iter().parser->max_depth()`), reached from `value::for_each_at_path_with_wildcard()` (`:467-482`); related unguarded sites `value-inl.h:332-347` (`value::visit` -> `visit_container` `json_iterator-inl.h:666`) and `json_iterator-inl.h:1064/1083/1084/1088/1089`, `value_iterator-inl.h:66,499` under DEV checks.
- Root cause: `json_iterator::abandon()` sets `parser = nullptr` (`json_iterator-inl.h:891-894`). Document entry points guard via `iter.rewind()` (`is_alive()` check); `value::for_each_at_path_segments()` dereferences `parser` unconditionally and has no `is_at_start()` or `is_alive()` check. A `value` obtained before a fatal error that abandons the document shares the same `json_iterator`; calling `for_each_at_path_with_wildcard("$.x", cb)` after abandonment can null-deref. The `value::visit` variant also lacks the guard but additionally requires `is_at_start()` to stay true across abandonment.
- Evidence: static trace; wave-3 verification attempts a public-API abandonment sequence under ASan (`document::consume()` is protected, so public triggers are tried).
- Suggested fix: at the start of `value::for_each_at_path_segments()` and `value::visit()`, check `if (!iter.json_iter().is_alive()) return iter.json_iter().dead_error();`; consider guarding `json_iterator::visit_container`.

#### M3-W2-VALEDGE-2 (P3): object::count_fields() lacks locked guard
- Location: `include/simdjson/generic/ondemand/object-inl.h:420-430`, compare `array::count_elements()` (`array-inl.h:114-117`) and `object::is_empty/reset` (`object-inl.h:432-447`).
- Root cause: `count_fields()` checks neither `locked` nor returns `OUT_OF_ORDER_ITERATION`; inside an active iteration it runs a range-for with an errored begin (count 1) and then unconditionally calls `iter.reset_object()` (`:428`), repositioning the shared iterator while an outer iterator is live.
- Suggested fix: add `#if SIMDJSON_DEVELOPMENT_CHECKS if (locked) return OUT_OF_ORDER_ITERATION; #endif` before the range-for.

#### M3-W2-VALEDGE-3 (P3): object::for_each(Selector) ignores locked state
- Location: `include/simdjson/generic/ondemand/object-inl.h:86-99` (guard at `:94-98` checks only `is_at_iterator_start()`), compare `object::begin/find_field/operator[]/reset`.
- Root cause: `for_each` copies the value_iterator and walks the shared json_iterator without checking `locked`; `object::begin()` does not advance the object's own iterator, so a live `object_iterator` holding the lock can coexist with `for_each` starting at iterator start, corrupting the active iteration. In Release the single-pass reentry corruption exists because lock checks are absent.
- Suggested fix: add a DEV-checks `locked` guard next to the existing `is_at_iterator_start()` check at `:94-98`.

#### M3-W2-VALEDGE-4 (P3): range copy lock loss; result overload locks ephemeral copy
- Location: `include/simdjson/generic/ondemand/ranges-inl.h:45-50,87-92,115-121`; iterator copy ctors `array_iterator-inl.h:55-60`, `object_iterator-inl.h:61-66`.
- Root cause: range copy constructs unlocked iterator copies (copy ctors set `parent = nullptr`) while the original remains locked; destroying the original unlocks the source while a copy still iterates. Result overloads lock `result.first`, a by-value copy destroyed on return (same root as M3-W1-ODCONT-1); the lock never protects the caller's container.
- Also: `ranges-inl.h:48-49,90-91` call `value_unsafe()` on checked results; this is cross-referenced with Machine 4's M4-W1-14 (issue #3).
- Suggested fix: make ranges move-only or define lock transfer; have result overloads avoid locking a temporary; replace `value_unsafe()` with checked `get()`.

#### M3-W2-STR2-1 (P3, doc only): parse_string_tail comment misstates remaining bound
- Location: `src/generic/stage2/stringparsing.h:248-259` (comment) vs guard `:292`.
- Root cause: guard permits exit with `remaining <= SIMDJSON_PADDING + 11` (75 bytes), while comments say `< SIMDJSON_PADDING` and "under 2*SIMDJSON_PADDING"; worst-case scratch span is up to ~139 bytes but scratch is 192 bytes (`3 * SIMDJSON_PADDING`), so no overflow. Confirms M3-W1-STR-1 as documentation-only.
- Suggested fix: update comments and add a `static_assert` covering worst-case scratch use.

### Wave-1 item verification in wave 2

- M3-W1-NUM-1: CONFIRMED with runtime output (`parse_int64_token("0123")` returns SUCCESS out=0 consumed=1 rest="123"; token helpers return early; all public API paths DOM, On-Demand, simdjson::from return NUMBER_ERROR because of `finish_ws_only`/fallback). Still latent only.
- M3-W1-NUM-2: CONFIRMED implementation-defined conversion; 12 runtime cases across DOM, On-Demand, direct double-array all give correct consistent values (`1e999...` NUMBER_ERROR, `1e-999...` 0, `0e...` 0, `1e000...001` 10, etc.); leading-zero long exponents force fallback (perf nit only).
- M3-W1-NUM-P1/P2: code paths confirmed by reading; no benchmark run in wave 2.
- M3-W1-ODCORE-1: PARTIAL; missing `is_alive()` guard confirmed; wildcard path extension is M3-W2-ODCORE2-1; runtime repro pending.
- M3-W1-ODCORE-2: confirmed by source; condition omits `!string_buf`; moved-from parser variant is Machine 4's M4-W1-22. Runtime pending.
- M3-W1-ODCORE-3: confirmed by source (serialization consumes; trailing content not rejected); runtime pending.
- M3-W1-ODCONT-1/2: confirmed by source; runtime pending.
- M3-W1-STR-1: extended/confirmed by M3-W2-STR2-1 (doc only).
- M3-W1-STR-2: resolved as unreachable through public API; stage-1 `json_string_scanner::finish()` rejects a backslash at `buf_end - 1` inside a string as UNCLOSED_STRING; optional hardening only.
- M3-W1-ODCONT-1/2, DOM API items: DOM API runtime verification was still pending at report update; see wave 3.
- `src/to_chars.cpp`: static bounds review found no memory-safety or wrong-value defect (all fixed-size stores within 40-byte buffer; table indices in range); table values (`four_digits`, `numberparsing_tables`) not machine-verified yet; differential round-trip tests deferred to wave 3.
- DOM vs On-Demand parity: source-level contract review only (parse/parse_unpadded vs iterate/validate/visit; one-pass parser::visit 32-byte path); harness drafted but not compiled in wave 2; no divergence claimed.
- Performance wave 2: 0 measured wins; hypotheses H1-H10 with file:line and hot-path evidence (see wave 1 perf entries plus H5 field_key_and_colon fusion unused by concepts for_each, H6 root-string double scan / has_backslash scratch, H7 On-Demand root-number 1082-byte tmpbuf memset, H8 scalar exponent/integer digit loops, H10 fast_float clang format-bit tests). Wave 3 is measuring H1/H2/H3.

## Wave 3 (15:07-15:57 UTC)

7 agents: ASan/UBSan DOM vs On-Demand fuzzing, ASan numbers/strings fuzzing, runtime verification of On-Demand core/ranges items, runtime verification of DOM/numbers items, frontend performance measurement, scratch fix validation for DOM/On-Demand, scratch fix validation for numbers/strings. The host was heavily loaded (concurrent builds plus other sessions); several agents hit their cutoff before executing binaries, so wave 4 is completing execution. Results actually obtained in wave 3:

### Runtime confirmation (new in wave 3)

- M3-W2-VALEDGE-1 (P2) CONFIRMED at runtime by Machine 3 coordinator: `ondemand::array_range`/`object_range` are gated by `SIMDJSON_SUPPORTS_RANGES` (C++20). Default-constructed `ondemand::array_range r; for (auto v : r) {}` compiled with `-std=c++20 -fsanitize=address,undefined` against the Debug dev-checks library produces UBSan "member call on null pointer" at `value_iterator-inl.h:1025` (`is_open` -> `_json_iter->depth()`), "member access within null pointer" at `json_iterator-inl.h:973`, and ASan SEGV read at address 0x24 via `array_iterator::operator!=` (`array_iterator-inl.h:88`) -> `array_range_iterator::operator==` (`ranges.h:56`). The crash does not depend on DEV checks (default-constructed iterators have null `_json_iter`). Error-range variant (get_range on an advanced array) is being run in wave 4.
- M3-W1-DOMAPI-3 CONFIRMED with observed output (`dom2/repro`): before fill `' '`, after fill `'0' (48)`; `std::setw(4) << 7` after an escaped control char yields `a\u00010007` instead of `   7`.
- M3-W1-DOMAPI-4 CONFIRMED with observed output: elements/forward iterators from two different parsers compare equal (`e1==e2: 1`, array begin `i1==i2: 1`, object begin `oi1==oi2: 1`, after `++`: equal). In the same repro the subsequent `std::distance(a1.begin(), a2.end())` across docs did not return (process timed out at 8s with output line-buffered); static trace shows `after_element()` walking past the logical tape of the shorter document and potentially jumping via a `'['`/`'{'` high byte. Note cross-container iterator distance is a standard precondition violation, while element equality is a documented API contract bug.
- M3-W1-DOMSTAGE2-1 CONFIRMED with runtime output earlier: `dump_raw_tape` prints entries through the closing `]` then `9 :` and returns false; no test in `tests/` calls `dump_raw_tape`.
- M3-W1-NUM-1 / NUM-2 runtime confirmed by wave-2 numbers2 outputs re-read and summarized in wave 3: token helper dead check returns SUCCESS with consumed=1 on "0123" (all public paths still reject via fallback); 19-digit exponent conversion is implementation-defined but all 12 tested cases return correct consistent DOM/On-Demand/direct values.
- M3-W1-DOMAPI-2 refined: heap allocation in `object::at_pointer` escaped segments needs segment length > 15 (libstdc++ SSO), `at_path` needs json_path size >= 8, `at_key` allocates 0, `escape_json_string -> std::string` always allocates a `std::stringstream` buffer even for short strings. All those entry points are `noexcept`; wave 4 OOM agent tests termination behavior.

### Wave-3 fix-validation patches (scratch only, not pushed)

- fix-dom-od: 236-line patch over 10 files applied in `/tmp/audit-m3/fix-dom-od` (patch saved at `/tmp/audit-m3/wave3/fix-dom-od.patch`): dump_raw_tape sentinel index (`tape_builder.h` `next_tape_index(iter) - 1`), fill restore in `jsonformatutils.h`, document-aware equality and ordering (`element-inl.h`, `array-inl.h`, `object-inl.h`, `std::less<const document*>` ordering), `array::raw_json` locked guard, iterator `operator!=` `iter.is_valid() && iter.is_open()` guard (VALEDGE-1), `count_fields` and `for_each` locked guards, `iterate_raw` `!string_buf || !implementation` condition, `value::visit`/`for_each_at_path_segments` `is_valid`/`is_alive` guards. Build was interrupted after PCH at the hard stop; not runtime-verified in wave 3 (wave 4 continues).
- fix-num-str: 193-line patch over 3 files applied in `/tmp/audit-m3/fix-num-str` (patch saved at `/tmp/audit-m3/wave3/fix-num-str.patch`): token leading-zero rejection (consume digit run, return UNINITIALIZED), exponent cap/skip-leading-zero at all 5 sites mirroring `parse_exponent()`, parse_string_tail comment correction + `static_assert`, parse_string_safe adjacent `\u`/simple escape loops with explicit `src + 12 <= buf_end` / `src + 2 <= buf_end` guards (naive mirror would over-read near the +12 margin; tail fallback handles the edge). Not built or run in wave 3; wave 4 builds and differentially tests it.

### Coverage notes from wave 3

- ASan+UBSan Debug library built successfully from 7ed5fb4 at `/tmp/build-audit-master-asan/libsimdjson.a` (reused in wave 4).
- Differential DOM/On-Demand harness `/tmp/audit-m3/wave3/fuzz-dom-od/fuzz.cpp` (16.5 KB, curated seeds, 12 mutation operators, padded/unpadded, validate/visit, serialization round-trip) was written but failed to compile due to a harness bug (`for (dom::field f : o)` should iterate `dom::key_value_pair`); 0 cases ran in wave 3. Wave 4 runs the fixed harness.
- numbers/strings ASan differential harness and perf measurement: 0 cases/0 measurements in wave 3 (time spent waiting on host starved compiles); wave 4 executes both. Baseline Release library is ready at `/tmp/build-audit-master-rel/libsimdjson.a`; benchmark harness `bench.cpp`/`bench.o` and `driver.py` are ready; H1 scratch patch had an incomplete tape_builder replacement (5 occurrences), fixed in wave 4.
- On-Demand verify agent wrote repro sources r1-r7 under `/tmp/audit-m3/wave3/verify-od/` but did not compile/run them; wave 4 verify agent runs them.
- units: no new P1/P2 findings outside the already-listed candidates were confirmed in wave 3.

## Wave 4 (15:50-16:30 UTC)

7 agents: DOM vs On-Demand differential fuzzing (ASan+UBSan), numbers/strings fuzzing, runtime verification of P2/P3 items, OOM/noexcept and exceptions-off/C++11 audit, scratch fix build/test (numbers/strings), frontend performance measurement, parser stress/spec corpus. Host load average was ~13 on 4 CPUs for much of the wave, so several agents did not reach execution; wave 5 is executing their prepared artifacts.

### Results actually obtained in wave 4

#### M3-W4-FUZZDOMOD (clean fuzz campaign): 178,150 cases, 0 findings
- Harness `/tmp/audit-m3/wave4/fuzz-dom-od/fuzz_w3.cpp` ran 178,150 mutated inputs (seed 0x12345678) in about 90 seconds under the Debug ASan+UBSan library with `SIMDJSON_DEVELOPMENT_CHECKS=ON`.
- DOM accepted 13,219 inputs; On-Demand accepted 13,219; both accepted the same set: 0 accept divergences, 0 padded-unpadded divergences, 0 `validate()`/`visit()` divergences.
- No crashes, sanitizer errors, assertion failures, or hangs; process exited 0.
- The 5,902 `DIV_VALUE` and 5,902 `DIV_SER` log blocks were a harness formatting artifact (DOM summary emitted commas after container elements, On-Demand visitor summary did not); offline normalization of both sides showed equality for all 11,804 blocks, including serialization round-trips. No library divergence.
- Coverage gaps: one-pass `parser::visit()` on <=32-byte root containers and a separate recursive `get_*` On-Demand traversal were not exercised. Fixed harness with 0x1E separators is compiled at `/tmp/audit-m3/wave4/fuzz-dom-od/fuzz_w3`, not yet rerun.

#### M3-W4-OOM-1 (P3, runtime-confirmed): `noexcept` DOM navigation APIs terminate on allocation failure
- Confirmed DOMAPI-2 with a failing `operator new` harness (`/tmp/audit-m3/wave4/oom-noexc/oom_harness.cpp`; matrix in `matrix.txt`):
  - `element::at_pointer` with a long escaped segment, fail on allocation 1: exit code 134, `terminate called after throwing an instance of 'std::bad_alloc'`.
  - `element::at_path` with a long path, fail on allocation 1: exit code 134, `std::terminate`.
  - `element::at_path_with_wildcard`, fail on allocations 1..5: exit code 134, `std::terminate` (six allocations total on success).
  - `escape_json_string -> std::string` did not allocate in this harness run (small string; earlier static review expected stringstream allocation, so this is not confirmed as allocating in all builds).
- Clean OOM behavior confirmed on the same matrix: DOM `parse`, `parse_unpadded`, and reallocating parse return `MEMALLOC` for failures at allocations 1..7 and recover to SUCCESS after; custom failing allocator returns MEMALLOC with live allocations 0, then a later successful parse works with live=3 and no leaks; On-Demand `iterate` and `allocate` return MEMALLOC cleanly and recover; `to_string`/`minify`/`prettify` are not noexcept and throw `bad_alloc` (caught by the harness).
- On-Demand `get_string(string_type&)` terminating on `bad_alloc` is documented in `document.h:243-249` ("This method is noexcept: if assigning to the receiver throws (e.g., std::bad_alloc), the program ends with std::terminate"); not reported as a new bug.
- Suggested fix for DOMAPI-2: avoid allocation on common `at_pointer`/`at_path` paths or catch `std::bad_alloc` and return MEMALLOC; drop noexcept where appropriate.

#### Wave-4 scratch patch build status
- fix-num-str: patched scratch library built successfully (`/tmp/build-fix-num-str/libsimdjson.a`, build log EXIT=0 at 16:06). The differential harness failed to compile because it was invoked with `-std=c++17` while using `simdjson::from`/concepts (`direct_parse.h` concepts require C++20) and used a non-existent `field::get_string`; wave 5 is fixing and running it.
- fix-dom-od: patch remains unbuilt/unverified (PCH build interrupted); wave 5 is completing the build and runtime validation.
- perf: H1 patch completed in `/tmp/audit-m3/perf-variant-h1` and the Release variant library built successfully at 16:20 (`/tmp/build-audit-perf-h1/libsimdjson.a`); benchmark relink and driver run deferred to wave 5 because the build finished after the investigation cutoff.
- fuzz-num-strings and stress agents executed 0 cases (setup/API inspection consumed the window under host load); wave 5 runs compact harnesses. verify-p2 re-confirmed all items statically with exact line numbers; no new findings.

## Wave 5 (16:33-17:15 UTC)

Execution-focused follow-up. Results obtained:

### Clean fuzz campaign: 2,288,119 DOM vs On-Demand differential cases
- Fixed harness (0x1E separators) `/tmp/audit-m3/wave4/fuzz-dom-od/fuzz_w3` ran 4 seeds x 120 seconds plus smoke under ASan+UBSan Debug dev-checks library:
  - seed 0x12345678: 531,304 cases
  - seed 0xdeadbeef: 504,047 cases
  - seed 0xcafebabe: 637,159 cases
  - seed 0x0123456789abcdef: 604,430 cases
  - smoke: 11,179 cases
  - Total 2,288,119 cases; DOM and On-Demand accepted the identical 168,440 inputs; all divergence counters (`div_accept`, `div_value`, `div_unpadded`, `div_od_validate`, `div_ser`) were 0; no crashes, ASan/UBSan reports, assertions, or hangs. Remaining coverage gaps: one-pass `parser::visit()` on <=32-byte root containers and a separate recursive On-Demand `get_*` traversal.

### Scratch fix validation: DOM/On-Demand patch (11 files, 236 lines)
- Patched Debug dev-checks library built cleanly: `/tmp/build-fix-dom-od/libsimdjson.a` (exit 0, no warnings).
- Coordinator runtime differential harness (`/tmp/audit-m3/wave5/fixdom/harness.cpp`, C++20, DEV checks) baseline vs patched:
  - dump_raw_tape: base `ok=0 stream_len=252` -> patched `ok=1 stream_len=283`.
  - escape_json_string fill: base `after=48 out=[a\u00010007]` -> patched `after=32 out=[a\u0001   7]`.
  - cross-doc element equality: base `elem cross_eq=1 arr_it cross_eq=1 obj_it cross_eq=1` -> patched `0/0/0`; same-doc equality/inequality and begin()==begin() preserved (`1/1`).
  - array::raw_json inside live range loop: base `err=0` -> patched `err=26` (OUT_OF_ORDER_ITERATION), matching object raw_json (`err=26` in both).
  - default-constructed array_range/object_range range-for: base core dump `rc=139` -> patched `err=0`, `iterated n=0`.
  - locked/error range (array locked by live begin()): base core dump `rc=139` -> patched `locked_error_range err=26`, `iterated n=0`. This confirms both default and error-range crash variants of M3-W2-VALEDGE-1.
  - object::count_fields in active loop: base `err=0 count=1` -> patched `err=26 count=0`. object::for_each<"a"> while locked: base `err=0 matched=1` -> patched `err=26 matched=0`.
  - `parser::iterate_raw(empty)` on a fresh parser: base core dump `rc=139` -> patched `err=13` (EMPTY). NOTE: `iterate_raw` carries `@private` in parser.h, so this is an internal/private API crash; the wave-1 ODCORE-2 wording should be read with that scope.
  - default-constructed `ondemand::value`: base `visit`/`for_each_at_path_with_wildcard` core dump `rc=139` -> patched `err=12` (UNINITIALIZED), `events=0`, `n=0`. Confirms crash path for ODCORE-1/ODCORE2-1 on default/abandoned value; the specific `value::visit` abandoned-document sequence remains unverified separately.
  - Regression corpus: twitter.json, citm_catalog.json, recipe_book.json outputs identical baseline vs patched (DOM err, serialized length/sum, OD iterate/validate/visit event counts: 29573/85035/1564 events; ser sums 49018882/38169701/1346799).
- Patch review notes: patch touches 11 files (not 10); `value::for_each_at_path_with_wildcard("$", cb)` still invokes callback on default/abandoned value without aliveness check; dump_raw_tape comment slightly stale; escape_json_string fill restore is not exception-safe if stream exceptions are enabled.

### Scratch fix validation: numbers/strings patch (3 files, 193 lines)
- Patched Debug dev-checks library `/tmp/build-fix-num-str/libsimdjson.a` built cleanly (EXIT=0 at 16:06).
- Coordinator differential harness (C++20, `/tmp/audit-m3/wave5/fixnum/harness.cpp`) baseline vs patched: output diff is exactly one line: `parse_int64_token/parse_uint64_token("0123")` baseline `SUCCESS out=0 cons=1` -> patched `UNINITIALIZED(12) cons=4`; all other cases identical: 16 double/exponent cases (including 1e9999999999999999999, 1e-9999999999999999999, 0e..., 1e00000000000000000001, 1e308/1e309, 1e-324/1e-325, bigint, -0.0), token helpers on "0","-0","12345","9999999999999999999","9223372036854775807", and 10 escape/surrogate/adjacent-\u docs parsed padded + unpadded DOM and On-Demand (byte-for-byte hex outputs equal). No regressions observed.

### OOM/noexcept, exceptions-off and C++11 (wave-4 agent report completed)
- See M3-W4-OOM-1..5 above: `at_pointer` long escaped key, `at_path` long path, and `at_path_with_wildcard` terminate on OOM in noexcept APIs (fail_at 1..5, rc=134); DOM parse/parse_unpadded/realloc, On-Demand allocate/iterate return MEMALLOC and recover; custom allocator recovery works; to_string/minify/prettify propagate catchable bad_alloc.
- Exceptions-off library built at `/tmp/build-audit-noexc/libsimdjson.a`; `-fno-exceptions -DSIMDJSON_EXCEPTIONS=0` harness ran cleanly (`NOEXC_RC=0`) exercising DOM parse/parse_unpadded/at_pointer/at_path/to_string/minify/prettify and On-Demand iterate/get_object/find_field_unordered().get_string(); no Machine 3 header compile errors.
- C++11 check (`-std=c++11`) compiled and ran (`dom ok 25`, `od err=0`, rc 0) against master headers/library; single-TU check only, library itself built C++17 by CMake.

### Parser stress / edge corpus (wave-5 agent, completed after wave-5 report cutoff)
- 275 curated corpus cases (DOM padded/unpadded, On-Demand iterate/validate/visit, one-pass parser::visit, checksum/visit comparison) plus DOM reuse (240 iterations, 48 malformed docs, 11 allocate calls, moves), On-Demand reuse (260 iterations, 762 visits, 1022 rewinds, 37 malformed docs, 60 interleaved-parser loops), and 110 reused-buffer/garbage-padding loops; ASan/UBSan/leak checks clean, exit 0, no crashes/asserts/leaks/hangs.
- M3-W5-STRESS-1 (P3): DOM padded `parse` error code for malformed `"[[]"` depends on stale padding bytes when the parser's `loaded_bytes` buffer is reused after a longer document: padded `parse` returns NUMBER_ERROR (9) while `parse_unpadded` returns TAPE_ERROR (3). Root cause: `include/simdjson/dom/parser-inl.h:101-115` reuses `loaded_bytes` without clearing padding; `src/generic/stage1/json_structural_indexer.h:243-277` writes the sentinel at `len`, and padded `src/generic/stage2/json_iterator.h:279-294` returns `&buf[idx]` for the `len` sentinel, so stage 2 reads stale `buf[len]`; unpadded path substitutes a zero byte and yields TAPE_ERROR. Both reject; no accept/value/memory divergence. Suggested fix: stop at `idx >= len` deterministically on the non-streaming padded path or document padding-dependent error codes; do not change parse_unpadded. Confidence medium-high (mechanism confirmed in code; not minimized standalone across fresh vs reused parser).
- M3-W5-STRESS-2 (P3): On-Demand `allocate(max_depth)` documentation mismatch. `include/simdjson/generic/ondemand/parser.h:385-387` (and document_stream-inl.h:476) says `max_depth` is only relevant with `SIMDJSON_DEVELOPMENT_CHECKS`, but with DEV checks OFF, `parser.allocate(4096, 1)` caused `document::validate()` to return DEPTH_ERROR on root arrays; enforcement is unconditional in `value_iterator-inl.h:66,499` and `json_iterator-inl.h:539,574,729`. Fix comments or gate checks. Confidence high.
- Known intentional differences confirmed, not findings: big integers (DOM BIGINT_ERROR vs On-Demand validate SUCCESS; matches tests/ondemand/ondemand_validate_tests.cpp:344-345; OD visit rejects like DOM); On-Demand does not unescape keys when matching (documented doc/basics.md:628-629, doc/ondemand_design.md:635-642; `doc["a\nb"]` on JSON `{"a\\nb":1}` returns NO_SUCH_FIELD as expected); DOM/On-Demand depth acceptance agreed on all 275 corpus cases.

### Performance measurement (H1) and status of H3
- H1 variant (`open_containers` pointer cached in `json_iterator` + 5 tape_builder uses) built into `/tmp/build-audit-perf-h1/libsimdjson.a`; bench checksums match baseline on all workloads.
- Measurements on the shared, heavily loaded host were noise-dominated:
  - 5-round driver: dom_twitter median -9.80%, dom_citm -11.69%, dom_recipe -1.94%; controls od_validate_twitter -1.09%, od_validate_recipe -1.17%; min deltas -1.65%/-0.83%/+0.54%.
  - 15-round driver: dom_twitter median -1.14%, dom_citm -1.71%; unaffected control od_root median -6.40% (min -0.95%).
  - Longer pinned runs (load 7.6): dom_twitter +6.92%, dom_citm +91.99%, dom_recipe -25.69%; unaffected control od_validate_twitter +60.56% (min -6.04%).
- Conclusion: do not claim a speedup for H1 from these runs; host noise dominates and control workloads (identical code in both binaries) show comparable swings. A reliable evaluation needs an isolated machine with fixed CPU frequency and many interleaved rounds. H3 Release variant measurement is scheduled in wave 6.

## Wave 6 (17:05-17:55 UTC, finalized on stop instruction)

### Measured optimization win: H3 (unpadded adjacent escape loops)
- H3 variant built from `/tmp/audit-m3/fix-num-str` (parse_string_safe adjacent `\u` and simple-escape loops with `buf_end` guards) as Release library `/tmp/build-fix-num-str-rel/libsimdjson.a`; benchmark h3 linked against patched headers+lib. 9 interleaved rounds, CPU-pinned, host load ~7.1-7.9 (still shared/noisy, but CPU-time deltas are consistent):
  - `dom_unpadded_u` (unpadded DOM parse of repeated `\u0041` string): base median 2291.6 ns CPU -> variant 1934.9 ns CPU, **-11.72% CPU** in batch 2 and **-18.70% CPU** in batch 1 (-11.88%/-17.4% wall; min deltas -31.0%/-18.9%); checksum OK. Treat as a 12-19% range.
  - `dom_unpadded_simple` (unpadded DOM parse of repeated `\n\t\"\\` string): base median 6615.8 ns CPU -> variant 1895.5 ns CPU, **-71.35% CPU** in batch 2 and -71.41% in batch 1 (-71.23%/-73.0% wall; min delta -74.8%); checksum OK.
- Controls with identical code confirmed the H3 signal is outside noise: dom_twitter +0.25% CPU, od_validate_twitter -1.35% CPU. This is the only measured frontend win from the audit; the patch is the parse_string_safe adjacent-escape loop change validated in wave 5.
- H1 re-check with CPU-time driver (7 rounds, load 4.2-9.3): dom_twitter CPU -1.89% (min -3.37%), dom_citm +1.78% (min -1.14%), dom_recipe -4.93% (min -0.67%), unaffected control od_validate_twitter -0.31% (min +0.44%). H1 remains inconclusive/minor; no reliable speedup claim under host noise.

### Cross-check against latest upstream master e148475 and duplicate audit
- Upstream moved since audited base 7ed5fb4 by 2 commits: 2572d54 (5.6.1 version bump) and e148475 ("Remove the unnamed namespaces from the headers (#3309)", plus regenerated singleheader). Only finding-relevant file changes: `include/simdjson/generic/numberparsing.h` unnamed-namespace delimiter removal and `integer_string_finisher` table-to-inline-accessor change (no parsing logic change; lines before ~815 shift -2, after ~1100 net shift -2); `include/simdjson/generic/ondemand/parser-inl.h` unnamed-namespace delimiter removal after line 242 (iterate_raw/iterate/iterate_allow_incomplete_json line numbers unchanged). All other Machine 3 slice files byte-identical to 7ed5fb4.
- Result: 0 Machine 3 findings fixed by e148475; all 35 tracked entries (25 behavior finding IDs including OOM-1..5 and STR2-1 plus 10 perf entries) are still present at e148475.
- Line-number updates for e148475: exposed numberparsing.h exponent sites 1351/1445/1600/1699 -> 1349/1443/1598/1697; parse_exponent 741 -> 739; parse_fraction_digits 636 -> 634; parse_double 1282 -> 1280; parse_float 1376 -> 1374; parse_double_in_string 1523 -> 1521; parse_float_in_string 1622 -> 1620. Report refinements: DOMSTAGE2-1 function starts at document-inl.h:83, case 'r' at 164-166; NUM-1 token functions direct_parse.h:56-88 (dead check 82) and 90-115 (dead check 108); OOM-4 get_string(receiver) at value-inl.h:94-97; ODCORE-3 serialization-inl.h ends at 114 and 153.
- Upstream duplicates: 0 exact open duplicates. Related upstream items: #3303 CLOSED COMPLETED (root-number allocation/memset; maintainer said "We don't care about root numbers") for DOMSTAGE2-P2 and H7; #3193 CLOSED (parse_exponent cap; the four direct sites remain uncapped, NUM-2); #1943 CLOSED COMPLETED (raw_json docs/consuming, ODCORE-3 context); #3182 CLOSED (sibling abandon dead-iterator fix, ODCORE-1/ODCORE2-1 context); #1446 CLOSED 2021 (dump_raw_tape format, not return false).
- Open upstream PRs touching our findings (do not report as new without checking): #3299 OPEN directly fixes ODCONT-P1 (object::for_each key/colon fusion); #3305 OPEN raw_json root scan perf (ODCORE-3 area); #3306 OPEN on-demand root-number in-place parse (DOMSTAGE2-P2/H7 area).
- Cross-machine overlaps resolved: DOMAPI-1 = M4-W1-05 exact (M4 also names the On-Demand value-inl.h copy); ODCORE-2 = M4-W1-22 same condition (moved-from parser null implementation is the stronger M4 variant); VALEDGE-4 and ODCONT-1 share the ranges root (M4-W1-14 covers only the value_unsafe clause); OOM-1..3 = DOMAPI-2 subcases; DOMAPI-3 = internal-only observation in M2 issue #6 (not a numbered M2 finding); OOM-4 (On-Demand get_string(std::string&) terminate on bad_alloc) is explicitly documented in `ondemand/document.h:243-249` and is not a new finding; OOM-5 (escape_json_string stringstream noexcept) is static/unconfirmed; ODCORE-3 is adjacent to M4-W4-17 (comma-delimited raw_json_token, distinct defect).
- Test coverage: 0 of 25 finding IDs have a dedicated regression test in tests/; 12 have partial/adjacent coverage and 13 have none (DOMSTAGE2-1, DOMAPI-3, DOMAPI-4, ODCORE-2, ODCONT-2, STR-1, STR-2, STR2-1, VALEDGE-1, VALEDGE-2, VALEDGE-3, OOM-4, OOM-5).

### Exceptions-vs-error-code API parity
- Not executed (agent harness failed to compile: invalid bool conversion of dom::object, dom::document misuse in parse result, ambiguous padded_string(const char*) literal constructor; 0 runtime cases). No parity conclusion drawn; harness source remains at `/tmp/audit-m3/wave6/excapi/harness.cpp`.

### Final audit state
- No P1 findings were confirmed in Machine 3's slice (DOM, On-Demand, numbers, strings, validation parity).
- Strongest findings: M3-W2-VALEDGE-1 (P2, runtime-confirmed crash in C++20 ranges API: default or error/locked range-for segfaults; scratch patch verified and fixes it), M3-W2-ODCORE2-1 / M3-W1-ODCORE-1 (P2 candidate, unguarded null parser after abandon/default value; default-value crash runtime-confirmed in scratch patch test; exact abandoned-document wildcard sequence still unverified at runtime), M3-W4-OOM-1..3 (P3, runtime-confirmed terminate on OOM in noexcept at_pointer/at_path/at_path_wildcard).
- All other findings are P3 low-severity/hardening/private-API issues listed above; the single measured optimization win is H3 (-11.7% CPU on unpadded repeated \u escapes, -71.4% CPU on unpadded repeated simple escapes).
- Scratch patches validated: fix-dom-od (11 files, 236 lines, built and runtime-verified for all patch items with identical regression corpus outputs) and fix-num-str (3 files, 193 lines, built and differentially verified with only the intended token-helper change). Neither patch was pushed; only reports are on the fork.
- Stop instruction received during this wave: no new waves were started; this report is the final Machine 3 contribution for the consolidated report assembled by Machine 2.
- ID mapping note: M3-W4-OOM-2 and OOM-3 are subcases of M3-W1-DOMAPI-2 (at_path conversion and wildcard path allocation); M3-W4-OOM-4 is documented noexcept-terminate behavior and not a new bug; M3-W4-OOM-5 is static/unconfirmed. No POP-1..3 IDs exist in any Machine 3 artifact. All finding line numbers above refer to the audited base 7ed5fb4; for later e148475 only the numberparsing.h shifts noted in the cross-check paragraph apply.
