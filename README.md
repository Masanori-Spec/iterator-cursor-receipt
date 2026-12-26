# IteratorCursorReceipt

[配布ZIPをダウンロード](./IteratorCursorReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline review tool for changes to Java ListIterator traversal and mutation policy. Lists with the same values can hide a different cursor gap or different last-returned element. A later set/remove may affect another duplicate or throw even if the visible list previously matched. Review exact ordered state, hypothetical eligibility and target evidence, and a minimum permitted policy correction.

**Synthetic nullable small integers only.** No real records, files, user account, arbitrary Java code/commands, external collection modification or concurrency. Fixed Java probe executes public ListIterator APIs on independent mutable ArrayList and LinkedList instances. No reflection, private-field access, network or added dependencies.

## Quick start

Python 3 standard library and OpenJDK **21.0.13.1** source-file launcher/compiler (verified Python 3.12.16/Linux). Unsupported Java version, launcher/compiler failure, timeout, or native/model difference HOLD. Unzip and use fresh paths.

    python3 -B iterator_cursor.py plan examples/01-next-vs-previous-gap.json --out receipt.json --export replay
    python3 -B iterator_cursor.py check examples/01-next-vs-previous-gap.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir rerun

Plan/replay exit 0 certified, 3 HOLD, 2 invalid input/I/O. Check recomputes whole receipt including correct HOLD. No overwrite. Successful export includes standalone replay.py, IteratorProbe.java, recipe, trace, observations, final .list (normalized ASCII JSON list, no added LF, not Java serialization), and .iterator.json. Each standalone replay launches its own JVM.

## Observed boundaries

- Cursor is a gap between elements; nextIndex is the next position, previousIndex is one smaller. next and previous can alternate and return the same element.
- next/previous set the last-returned target. set acts on that target, not on the cursor gap, and can be repeated. remove acts on that target once; after next it moves cursor back one index, after previous the gap remains unchanged.
- add inserts directly before implicit next, moves the gap after inserted value and invalidates last-returned eligibility. Subsequent next would return the same element as before add (if any); previous returns the inserted value. remove likewise invalidates eligibility.
- At start/end, failed previous/next throws NoSuchElementException without clearing the last-returned target in both tested backends. A subsequent set/remove can still be legal. Before any successful traversal, and after add/remove without traversal, set/remove throw IllegalStateException.
- Returning a null element is a successful result (result_present true, result_value null). No result/failed traversal is result_present false, result_value null. Duplicates may have identical values but distinct positions; last_returned_index and probe evidence identify the target.
- Expected API exceptions are observations and subsequent operations continue. A certified receipt means explicit views preserved under real verified state, not no API errors.

## Contract v1

- 1..48 sequential operation sites, each old plus 1..5 different allowed choices; choice 0 initial candidate. Each trace starts with a new mutable list and its initial gap. Stage 0 is initial values/cursor/probe results; operations update the same iterator in sequence.
- 1..6 fixtures: values array of 0..12 integers in [-20,20] or null; gap integer 0..len(values); probes <=16 distinct nonempty lowercase hex byte strings of 1..8 bytes. Invalid initial gap rejected at schema stage, not treated as API exception.
- Exact policy keys: next/previous/remove have op only; add/set have op and value (null or allowed integer). No external list mutation, second iterator, arbitrary callback, forEachRemaining, unmodifiable lists, sublists, synchronization or concurrent/fail-fast semantics. Both selected backends are mutable ArrayList/LinkedList and compared every profile.
- At each stage, actual primary ListIterator exposes ordered list, nextIndex/previousIndex, hasNext/hasPrevious, operation result (present/null distinction) and exception class. Last-returned index is **not** directly accessible by public API. A separate diagnostic replay reconstructs the exact same operation prefix on a fresh list, then attempts iterator.set(2147483647). This reserved marker cannot occur in input; its resulting position identifies the target. A second fresh replay attempts remove. Compare marker/probe list, probe cursor, and actual probe exception. Neither probe ever mutates the primary iterator/list or one another. Probe result is hypothetical and not a command recommendation.
- Production index-state model compared with both Java backends at each primary stage and all shadow probe outcomes. Independent left/right zipper oracle verifies list, target and probe state. Any mismatch in either backend or any probe => native_mismatch, later stages blocked; runtime unsupported or launch failure => HOLD before accepting. Backend agreement in certified snapshots explicitly true.
- Views 1..60: id/fixture/stage/metric/target old or candidate exact hard equality, soft secondary objective; at least one hard. count additionally selects declared probe and counts non-overlapping byte patterns in normalized JSON output (not semantic integer frequency). Metrics: state/status/output_hex/size/counts/count/values/length/next_index/previous_index/has_next/has_previous/last_returned_index/result_present/result_value/exception/error_count/can_set/can_remove/set_probe_values/set_probe_cursor/set_probe_exception/remove_probe_values/remove_probe_cursor/remove_probe_exception/backend_agreement/diagnostic/unsafe_hex. can_set/can_remove from corresponding actual checked hypothetical probe; error_count cumulative primary API exceptions, excludes probe errors. Marker only in diagnostic set_probe_values, never primary values. JSON list is compact ASCII, size bytes.
- Objective fewest changed sites versus candidate, then changed views including soft, then lexicographic candidate indices. Evaluate whole first feasible depth; discrepancy there or in references prevents certification. Cap <=10,000 candidate vectors, incomplete proof HOLD; contract/receipt JSON <=6 MB. Within process one JVM reused; every requested profile uses new lists/iterators, and each diagnostic probe has its own fresh list. Standalone process independently launches fixed Java source. No persistent state.
- Scope: supported public sequential operations with mutable ArrayList/LinkedList and exact bounded nullable int input. No guarantee of arbitrary List implementations, external changes, fail-fast detection, threaded mutation or production patch. ListIterator optional operations outside these implementations not modeled.

## Tests and primary sources

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

Official [Java SE21 ListIterator](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ListIterator.html), [ArrayList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html), [LinkedList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html). Existing APIs supply the operations. Added capability is temporal gap/target/exception evidence plus non-mutating fresh-replay diagnostic, independent zipper oracle, two-backend native verification and minimum policy change. GroupLeaseReceipt concerns Python groupby lifetime, ListViewSpanReceipt Arrow pool spans; RangeViewReceipt TreeMap views. None cover this supported ListIterator cursor scope. See VALIDATION.md and verification JSON. MIT and inherited MIT notices; Java external, not bundled.
