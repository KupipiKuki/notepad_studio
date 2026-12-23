# Notepad Studio Phase 2 remediation re-audit

Review date November 30, 2026 (America/New_York)

**Gate G2 remains on HOLD.** The original Unicode coordinate failure is resolved, and the original replacement-token and valid whole-word alternation fixtures now pass. Independent browser checks found two remaining defects. Single Replace still disagrees with native replacement for certain token combinations, and whole-word mode can turn an invalid regex into a working search that edits the document. The cumulative suite passed and the candidate-to-G1 rollback passed. The full supported-origin matrix and CI for the corrected candidate remain required. [Phase 2 audit](Notepad_Studio_Phase2_Audit.md) · [Coder handoff](../Notepad_Studio_Phase2_Coder_Handoff.md) · [Remediation QA/QC evidence](Notepad_Studio_wp_phase2_G2R_Remediation_QAQC_Evidence.md)

## Candidate and evidence

| Reviewed item | Verified identity or result |
| --- | --- |
| Branch and remediation commit | `wp/phase2` at `dd62405d5309fbed8a8959c88d35185ae644d4c4` |
| QA/QC evidence commit | `4bdaefe110e179eaaa3ce46ebdae92aac39a8106` adds only the evidence report after `dd62405`. Application, test, dependency and workflow content is identical. |
| Application blob | `da85abc7b4e4505db24283a91eb11270fee9b43a`. Working file SHA-256 `b8325b937401ce2cca4093b423c06d5ca4111bdc62a016ea915bc258f1342677`. |
| Phase 2 test blobs | `db825274a1f4595e32d3af23c10abfa06b29304d` (search/replace), `5b2f51b19a74e1b0007a2ed82caf0606a5216530` (TextFX/macro/errors) |
| Configured workflow blob | `ee3b6fa48b19b8c82f2640f1face9e66478a6be2` |
| Accepted rollback baseline | `9589f09aa50b2d5afb8784059431ff67c2737cfd`, app blob `3393b0f2acd0a2662f3467adcc84ed1c041eb9db` |
| Independent cumulative run | **126 passed, 0 failed, 0 skipped** (46.9 s). The 63 scenarios comprise 15 save/recovery, 15 split/encoding, 21 search/replace and 12 TextFX/macro/error scenarios, each run in Chromium and Firefox. Both G1 specs match the accepted baseline. |
| Independent targeted probes | Exact app helpers under Node and Playwright UI checks against the candidate app. Both product findings reproduced on Chromium and Firefox, on `file://` and loopback HTTP. Focused Unicode All Tabs, macro exception and rollback checks are detailed below. |
| QA/QC evidence | QA/QC reports 37 passing helper checks, 126 browser passes and three expected G2 regression failures on the pre-remediation app `a450bcf`. Independent helper checks also reproduced the four original G2-R02 failures on `a450bcf` and confirmed their correction on `dd62405`. |
| Remote CI | GitHub resolved `wp/phase2` to `568e35d4a30331e5e7abf7c1bf58e5a265c7aef4` and returned “No commit found” for `dd62405`. The reported run on the prior head has a successful test job. [Prior workflow run](https://github.com/KupipiKuki/notepad_studio/actions/runs/46547878262) |

The independent run used Node 24.20.0, Playwright 1.65.1, Chromium revision 1255 and Firefox revision 1572 on Windows. The application, test specs and configured browser projects matched the frozen candidate. The independent run used a terminal reporter. Use **126 / 63** when referring to this candidate. The `dd62405` commit message’s **130 / 65** figure is incorrect. The next implementation and QA/QC records should explicitly correct that figure and report the new candidate’s actual totals. [Configured workflow](../../.github/workflows/playwright.yml)

~~~text
npx playwright test tests/phase1-save-recovery.spec.js tests/phase1-split-encoding.spec.js tests/phase2-search-replace.spec.js tests/phase2-textfx-macro-errors.spec.js --project=chromium --project=firefox
~~~

## Product findings

### G2-R01 closed for this candidate — Original Unicode coordinates

The literal search now computes offsets and lengths against the original document. Exact helper checks reproduced the expected replacements `İX` and `Xa` for searches `a` and `İ` in `İa`. In `İa\nza` the two `a` hits start at UTF-16 offsets 1 and 4. Independent All Tabs clicks selected `a` at line 1, columns 1–2 and `İ` at line 0, columns 0–1, using zero-based coordinates. The All Tabs checks passed on both browsers and origins. [Occurrence engine](../../scripts/notepad-studio.html) · [Committed search spec](../../tests/phase2-search-replace.spec.js)

Correct the description of case-insensitive literal matching in the source comment and QA/QC record. The candidate uses JavaScript `i` without `u`. Searching for `s` in U+017F returns zero matches under the actual flags. Searching for `k` in U+212A also returns zero, where the previous lowercasing comparison matched. Document these case-equivalence semantics and add an explicit control to prevent an accidental flag change.

### G2-R02 open, P1 — Single Replace consumes valid tokens inside literal text

In `expandRegexReplacement` (line 2852), the tokenizer consumes the entire `$<…>` span even when the pattern has no named captures. Native substitution emits the literal `$<` prefix in this case and continues scanning, so tokens later in that span still expand. The four original audit fixtures match native replacement on the remediation candidate. The following additional cases reproduced through the app on both browsers and origins. The source document is `ab` and the selected match is `a`. [Application source](../../scripts/notepad-studio.html) · [ECMAScript GetSubstitution](https://tc39.es/ecma262/multipage/text-processing.html#sec-getsubstitution)

| Pattern | Replacement | Single Replace observed | Replace All and native expected |
| --- | --- | --- | --- |
| `a` | `$<$&>` | `$<$&>b` | `$<a>b` |
| `(a)` | `$<x$1>` | `$<x$1>b` | `$<xa>b` |
| `a` | `$<$$>` | `$<$$>b` | `$<$>b` |

**Required correction.** Make token consumption depend on named-capture availability, or use an equivalent native substitution mechanism that preserves the selected occurrence and full-document context. If the pattern has no named captures, keep scanning after the literal `$<` prefix. If named captures exist and the token has a closing `>`, consume the complete token. Preserve numeric fallback, unmatched captures, prefix/suffix tokens and literal-mode behavior.

**Closure test.** Add browser regressions comparing exact selected Replace and Replace All output to native `String.replace` for all three rows. Include a named-capture control such as `(?<left>a)` with `$<$&>`, which produces `b`, and a later selected match with lookaround or prefix/suffix context. Retain the original four failing fixtures and valid capture controls.

### G2-R03 open, P1 — Whole-word wrapping can make malformed regex input executable

In `getSearchQuery` (line 2738), the whole-word wrapper is applied before validation. Input `a)|(?:b` throws a syntax error when compiled on its own. The wrapper produces `\b(?:a)|(?:b)\b`, which compiles with only one boundary per alternative. On `aX Xb` with Regex and Whole Word enabled, the app reported **2 matches** and Replace All with `W` changed the document to `WX XW`. The expected result is **Invalid regex** and unchanged text. This reproduced on both browsers and origins. Ordinary `a|b` correctly returns zero on the same text. [Application source](../../scripts/notepad-studio.html) · [Committed search spec](../../tests/phase2-search-replace.spec.js)

**Required correction.** Validate the original pattern with the intended flags before adding the noncapturing wrapper. Route syntax errors through the existing invalid-query handling. Apply both boundaries to the validated full expression and preserve capture numbering and the `g`/`gi`, no implicit `m` contract.

**Closure test.** Start with actionable All Tabs results, then enter `a)|(?:b` with Regex and Whole Word enabled. Assert **Invalid regex**, stale rows cleared, no selectable hits, and byte-for-byte unchanged text after Single Replace and Replace All. Retain the valid `a|b`, numbered-capture, and lookaround cases with whole-word mode enabled.

## Evidence gaps and independent checks

- **P2-18 operation history.** The committed scenario now sorts `b\na` to `a\nb` and verifies one Undo, one Redo and independent tab history. It passed in the cumulative run. [TextFX, macro and error spec](../../tests/phase2-textfx-macro-errors.spec.js)
- **P2-20/P2-21 macro failure.** The committed P2-21e scenario covers successful replay with recording on. P2-20 and P2-21b cover handled failures after one preceding step. Independent browser checks exercised the missing combination on both origins and browsers. During recording, replay uppercased and sorted `b\na \n`, then hit a synthetic editor exception at step 3 of 4 (trim whitespace). The document retained `\nA \nB`, the fourth action was skipped, the exception was logged, one Undo restored the input, and recording continued. After one additional action and Stop Macro, storage contained exactly the four recorded actions plus the new action. Commit a deterministic version of this regression in the Phase 2 suite. [Macro implementation](../../scripts/notepad-studio.html) · [TextFX, macro and error spec](../../tests/phase2-textfx-macro-errors.spec.js)
- **File and HTTP matrix still open.** The committed HTTP scenario asserts occurrence counts and an ampersand query with zero results. The independent targeted HTTP runs add Unicode All Tabs row text and navigation, replacement and macro exception evidence. The next candidate still needs committed, labeled browser/origin coverage for the handoff behaviors, including actual snippet rendering and freshness, exact replacement, TextFX, bookmarks and history, and error Copy/Dismiss. Report each supported browser/origin result and identify any blocked fixture with its cause. [Required matrix](../Notepad_Studio_Phase2_Coder_Handoff.md#7-test-implementation-and-ci)
- **Candidate-to-G1 rollback passed for `dd62405`.** In fresh loopback HTTP contexts on both browsers, the candidate saved two edited tabs, Word Wrap, a bookmark on line index 1 and macro action `to-upper` under `npp_studio_state_v1`. The server then served the accepted G1 app at the same URL and the page reloaded with the same storage and without reseeding. The raw workspace matched byte for byte on load. Both tabs and Word Wrap reopened, the macro replayed successfully, and the bookmark persisted through a subsequent save. The synthetic pre-rollback payloads are retained locally under the ignored directory `test-results/phase2-independent-rollback/`. Chromium SHA-256 `90f1739b46571e361352801a8cf06a73592975c31a21917f0631dd260d91fbef`. Firefox SHA-256 `17c82bbcb4c52275df144cc536db9e5d1ab83d9028c0f10382154c5aeec98d10`. Repeat this exercise on the corrected candidate for the acceptance package. [Rollback requirement](../remediation/Notepad_Studio_Phase2_Implementation_Record.md#7-rollback) · [Accepted G1 review](Notepad_Studio_G1_Acceptance.md)

## Required handoff for G2

1. Correct G2-R02 and G2-R03 and add the browser regressions described above. Correct the literal-matching documentation, preserve the Unicode-coordinate fixtures, add the macro exception regression, and complete the supported-origin coverage.
2. Freeze one corrected code/test/workflow candidate. QA/QC should rerun the cumulative Chromium/Firefox suite and same-origin G1 rollback, and record actual outcomes, exact document outputs, the browser/origin breakdown and the retained rollback payload. Show that the two new regression fixtures detect the defects on `dd62405`.
3. Obtain the configured GitHub Actions run for the corrected candidate. Record the tested SHA, source/test/workflow identities, run and job links, and actual log totals. Submit that evidence for the independent G2 decision.

The accepted G1 baseline retains its documented limits. Native Windows picker and permission UI, true native OS writes, and WebKit/full four-browser coverage remain unvalidated. [G1 acceptance](Notepad_Studio_G1_Acceptance.md)
