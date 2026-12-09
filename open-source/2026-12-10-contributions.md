# Open-source contributions — December 10, 2026

One pull request and nine code reviews were performed and published on **December 10, 2026**, with OpenAI Codex assistance. The links below point to the published contributions.

**History note:** This documentation was created on December 10, 2026. At the account owner's request, its four commits use author dates December 4, 5, 8, and 9, 2026, one commit per day. Actual committer timestamps are preserved. Those historical author dates do not represent the dates when the contribution work was performed.

## Contribution index

| Contribution | Published link |
| --- | --- |
| Pydash prefix performance PR | [pydash #523](https://github.com/dgilland/pydash/pull/523) |
| Review: mahmoud/boltons #869 | [Published review](https://github.com/mahmoud/boltons/pull/869#pullrequestreview-6271939058) |
| Review: mahmoud/boltons #871 | [Published review](https://github.com/mahmoud/boltons/pull/871#pullrequestreview-6271939757) |
| Review: Suor/funcy #240 | [Published review](https://github.com/Suor/funcy/pull/240#pullrequestreview-6271940534) |
| Review: jaraco/path #280 | [Published review](https://github.com/jaraco/path/pull/280#pullrequestreview-6271941508) |
| Review: jaraco/path #285 | [Published review](https://github.com/jaraco/path/pull/285#pullrequestreview-6271942128) |
| Review: jaraco/path #286 | [Published review](https://github.com/jaraco/path/pull/286#pullrequestreview-6271942773) |
| Review: dgilland/pydash #521 | [Published review](https://github.com/dgilland/pydash/pull/521#pullrequestreview-6271943577) |
| Review: dgilland/pydash #522 | [Published review](https://github.com/dgilland/pydash/pull/522#pullrequestreview-6271944161) |
| Review: grantjenks/python-sortedcontainers #269 | [Published review](https://github.com/grantjenks/python-sortedcontainers/pull/269#pullrequestreview-6271944806) |

## Positioned prefix matching

[pydash #523](https://github.com/dgilland/pydash/pull/523) avoids copying the rest of a string just to check a prefix at a position. The native bound is used only when both inputs are exact strings and the target is nonempty. The original slice path preserves empty-target bounds, subclass dispatch and custom protocols.

The change includes boundary and protocol tests and an Unreleased changelog entry. Tested PR head: `01526c87fc6f2be1667eb0d1a3830b232002226e`.

Local validation passed **4,073 runtime tests and doctests** with **100% statement coverage**, plus changed-file Ruff checks and formatting. Optional mypy snapshots were excluded from the runtime run. An independent oracle passed 11,874 cases on each of CPython 3.13.13 and 3.14.7. Independent patch review also checked protocol behavior on existing CPython 3.10–3.14 interpreters.

At the December 10 verification, all five [Python 3.10–3.14 CI jobs](https://github.com/dgilland/pydash/actions/runs/48444256767) passed and Coveralls reported 100%. The PR was open at publication; passing CI is not a merge.

In a local synthetic position-one probe on 1 MiB ASCII text, extra traced direct-call peak allocation fell from 1,048,617 bytes to zero. Independent interleaved timing samples measured about 14.4–14.8 microseconds before and 177–181 ns after for that workload. The common omitted-position call added roughly **6–15 ns of overhead**. These measurements and the tradeoff are disclosed in the PR and are not application-wide performance guarantees.

## Review findings

### mahmoud/boltons #871

[Make Bits.val and Bits.len read-only](https://github.com/mahmoud/boltons/pull/871#pullrequestreview-6271939757)

Published on December 10, 2026 (`2026-12-10T00:52:53Z`). Reviewed commit: `fe217bc34d1fffffe8efe6ccdf7d97ff95744437`.

19 base and 20 head mathutils tests/doctests passed. Independent probes passed for same-version protocols 2–5, construction variants, copy/deepcopy, equality, hash and intended public assignment behavior. Head failed on every old-format pickle fixture for the stated compatibility reason.

Scope: Exact base/head mathutils tests and module doctests on CPython 3.13.13. Protocol 2–5 fixtures created locally from the base class. The package-wide suite was not run.

- Pickles written before the slot rename store `val` and `len`. Loading them now tries to assign through the read-only properties and raises `AttributeError: property 'val' of 'Bits' object has no setter`. I reproduced this by saving `pickle.dumps(Bits("00000011"))` on `d31d821` and loading it on `fe217bc`. Protocols 2–5 all hit the same error. Could you add state restoration that accepts the old slot names and preserves the width, with a regression fixture written by the old class?

### Suor/funcy #240

[last() and nth() iterate dicts instead of indexing them](https://github.com/Suor/funcy/pull/240#pullrequestreview-6271940534)

Published on December 10, 2026 (`2026-12-10T00:52:58Z`). Reviewed commit: `2bb871272a54f318139b47d2b3315671eb906fba`.

295 passed on both base and head. Independent probes verified the original lookup and defaultdict mutation failures, the new sorted-iteration dict subclass regression, and unchanged sequence/iterator results. MappingProxyType and UserDict KeyErrors predate the change. Negative indices on dicts now follow islice behavior while conventional sequences retain indexing.

Scope: Exact base/head full runtime pytest suite using pinned pytest 7.4.3 and whatever 0.7 on CPython 3.13.13, plus independent mapping, sequence and iterator probes. Python <3.8 reversal fallback inspected in source; no alternate interpreter or performance tests run.

- `dict.__reversed__` follows storage order even when a subclass overrides `__iter__`. A string-keyed dict subclass that iterates in sorted order can therefore return a different key from `last()` than from `nth()`.

```python
class SortedKeys(dict):
    def __iter__(self):
        return iter(sorted(dict.keys(self)))

    def __getitem__(self, key):
        if not isinstance(key, str):
            raise TypeError("expected a string key")
        return super().__getitem__(key)

d = SortedKeys(b=1, a=2)
assert list(d) == ["a", "b"]
assert nth(1, d) == "b"
assert last(d) == "b"  # passes on base, returns "a" here
```

Could `last()` honor forward iteration when a dict subclass overrides `__iter__` but inherits `dict.__reversed__`?

### grantjenks/python-sortedcontainers #269

[Optimize copy() for SortedList, SortedKeyList, SortedDict and 2-sublist indexing](https://github.com/grantjenks/python-sortedcontainers/pull/269#pullrequestreview-6271944806)

Published on December 10, 2026 (`2026-12-10T00:53:26Z`). Reviewed commit: `c1a846e13b11f2e16b7e423ed64b7edf8d341031`.

CPython 3.13.13 macOS arm64, configured pytest/doctest collection 366 base and 368 head passed. Behavior matched in copy, indexing, slicing, and repetition probes. One reproducible memory regression at the changed SortedDict copy call, with favorable copy-time tradeoff.

Scope: Reviewed all four API-supplied diff entries, the earlier subclass-copy review, and the author’s exact-type fallback. Ran the configured pytest collection, including unit tests, stress tests, source doctests and documentation doctests, on macOS arm64 CPython 3.13.13. CI matrix, lint, packaging, and Sphinx rendering were outside this run. Independent oracles cover both copy entry points, keyed and unkeyed behavior, shallow identity, mutation isolation, negative indexes, slices, reflected and in-place repetition, and partition split/merge transitions. An initial expectation that reflected repetition preserved a custom sort key failed equally on base and head. Both inherit SortedList.__rmul__, so the probe records existing default-key behavior. This predates the patch. tracemalloc figures are medians of seven separately traced allocations with the source object allocated before tracing. Timing figures are the median of seven groups of five calls measured separately with tracing disabled. The items control changes only the dict.update call in a scratch copy of the exact PR head.

- `SortedDict.copy()` uses more peak memory for large unkeyed dictionaries in this test. I reproduced it on CPython 3.13 using the median of seven calls, with the source allocated before tracing.

```python
import tracemalloc
from sortedcontainers import SortedDict

source = SortedDict((key, None) for key in range(50_001, 0, -1))
tracemalloc.start()
result = source.copy()
print(tracemalloc.get_traced_memory()[1])
```

The peak rose from 3,934,032 B on the base to 4,376,648 B here (+11%). Changing only this call to `dict.update(that, self.items())` brought it to 3,932,672 B and passed the same copy checks. On this fixture the item view took 2.66 ms per copy versus 2.05 ms here and 2.89 ms on the base. Would you consider the item view or document the speed and memory tradeoff?

## Filesystem reviews

### jaraco/path #280

[Treat write_text newline separators as literal text](https://github.com/jaraco/path/pull/280#pullrequestreview-6271941508)

Published on December 10, 2026 (`2026-12-10T00:53:04Z`). Reviewed commit: `6d3ac1a8b1db6e7093d10811e79521a92193ca33`.

Base upstream suite 142 passed, 1 skipped; PR regression tests on base 8 failed, 8 passed; PR head suite 158 passed, 1 skipped; 99% coverage, Ruff lint and formatting passed; base probe 72/120 text cases passed, head probe 120/120 text cases passed. Platform skip was Path.startfile.

Scope: Source-level pytest with doctests, statement coverage, Ruff lint and format, and independent probes on macOS 27.2.1 arm64, CPython 3.13.13, pytest 9.2.0, Ruff 0.17.6. Source blobs verified by hash. No install or full tox, checkdocs, typing, or Windows run. Credential-free process environment, scratch HOME and TMPDIR, network denied. Initial verification harness needed access to /dev/null and a pinned NEWS.rst fixture; fixed and full suites rerun. No introduced defect found for the supported str | None separator contract. Passing bytes to write_text was already unsupported on base despite stale prose in the docstring. Binary read/write round-trip passed on both.

### jaraco/path #285

[Preserve special mode bits when removing permissions](https://github.com/jaraco/path/pull/285#pullrequestreview-6271942128)

Published on December 10, 2026 (`2026-12-10T00:53:09Z`). Reviewed commit: `ef14bb075f70a222a3e0ed1989d99067d7cee3e2`.

Base upstream suite 142 passed, 1 skipped; PR regression tests on base 3 failed; PR head suite 145 passed, 1 skipped; 99% coverage, Ruff lint and formatting passed; base probe 14/112 exact matches to /bin/chmod, head probe 112/112 exact matches to /bin/chmod. Platform skip was Path.startfile.

Scope: Source-level pytest with doctests, statement coverage, Ruff lint and format, and independent probes on macOS 27.2.1 arm64, CPython 3.13.13, pytest 9.2.0, Ruff 0.17.6. Source blobs verified by hash. No install or full tox, checkdocs, typing, or Windows run. Credential-free process environment, scratch HOME and TMPDIR, network denied. Initial verification harness needed access to /dev/null and a pinned NEWS.rst fixture; fixed and full suites rerun. No introduced defect found. The initial local sandbox stripped setuid/setgid at setup. A trusted os-only fixture verified that explicitly allowing mode-bit writes inside task-owned test temporary paths resolved this while maintaining network and user-home restrictions. Compared exact stat.S_IMODE results against the installed chmod utility. All changed modes used empty scratch files or scratch directories.

### jaraco/path #286

[Raise ValueError consistently for invalid walk error handlers](https://github.com/jaraco/path/pull/286#pullrequestreview-6271942773)

Published on December 10, 2026 (`2026-12-10T00:53:13Z`). Reviewed commit: `3a5e3127e764860a2db21cbf7db3ec34834f98c2`.

Base upstream suite 142 passed, 1 skipped; PR regression tests on base 8 failed, 1 passed; PR head suite 150 passed, 1 skipped; 99% coverage, Ruff lint and formatting passed; base probe 36/60 invalid input cases raised ValueError on iteration, head probe 60/60 invalid input cases raised ValueError on iteration. Platform skip was Path.startfile.

Scope: Source-level pytest with doctests, statement coverage, Ruff lint and format, and independent probes on macOS 27.2.1 arm64, CPython 3.13.13, pytest 9.2.0, Ruff 0.17.6. Source blobs verified by hash. No install or full tox, checkdocs, typing, or Windows run. Credential-free process environment, scratch HOME and TMPDIR, network denied. Initial verification harness needed access to /dev/null and a pinned NEWS.rst fixture; fixed and full suites rerun. No introduced defect found. Callable acceptance and deferred traversal behavior verified for all three public methods. Private aliases covered included __dict__ and __module__ in addition to the submitted regressions.

## Iteration and string reviews

### mahmoud/boltons #869

[Stop finite day ranges after out-of-range overshoots](https://github.com/mahmoud/boltons/pull/869#pullrequestreview-6271939058)

Published on December 10, 2026 (`2026-12-10T00:52:48Z`). Reviewed commit: `f8ac5eff95eabfae3b417e481e51e57fdcf37052`.

24 base and 56 head focused tests/doctests passed. The head matched an independent integer oracle in 6,288 date and 1,800 datetime cases. Base raised OverflowError in 784 date and 534 datetime cases. Normal forward/reverse month stepping, stationary steps and unbounded overflow matched baseline.

Scope: Exact base/head timeutils tests and module doctests plus independent bounded ordinal and microsecond grids, CPython 3.13.13. Same fixed timezone on paired aware datetimes. The package-wide suite and combined #688 patch were not run.

### dgilland/pydash #521

[Return False from includes for a target that cannot be in a string](https://github.com/dgilland/pydash/pull/521#pullrequestreview-6271943577)

Published on December 10, 2026 (`2026-12-10T00:53:18Z`). Reviewed commit: `fa9a0eed33dea2a05f0533cc6830148e25726ea5`.

CPython 3.13.13 macOS arm64, base 4,064 and head 4,071 passed, 100% statement coverage on both. 406-case independent matrix confirms the 63 intended behavior changes and 343 native controls.

Scope: Reviewed all three API-supplied diff entries and the PR discussion, plus membership docs and offset handling. Runtime tests and source doctests on CPython 3.13.13 only. Type-checker tests, lint, packaging, and other runtimes were outside this run. Matrix exercises plain strings, str subclasses, bytes, bytearray, memoryview, mappings, deque, lists, tuples and a sliceable custom sequence.

### dgilland/pydash #522

[Keep quoted greater-than signs inside tags in strip_tags](https://github.com/dgilland/pydash/pull/522#pullrequestreview-6271944161)

Published on December 10, 2026 (`2026-12-10T00:53:22Z`). Reviewed commit: `379057c4c1a32af7ccddc3462e5cad41433f9af0`.

CPython 3.13.13 macOS arm64, base 4,064 and head 4,067 passed, 100% statement coverage on both. 583 well-formed HTML fragments match the independent parser oracle at head, versus 150 at base.

Scope: Reviewed all four API-supplied diff entries and the PR discussion, plus the strip_tags docstring and regular expression. Runtime tests and source doctests on CPython 3.13.13 only. Type-checker tests, lint, packaging, and other runtimes were outside this run. The parser oracle covers well-formed markup. Malformed markup recovery and timing were outside this run.

