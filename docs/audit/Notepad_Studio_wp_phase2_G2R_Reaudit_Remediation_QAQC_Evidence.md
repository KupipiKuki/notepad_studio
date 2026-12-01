# Notepad Studio — QA/QC evidence report for the re-audit remediation (`wp/phase2` @ `cd1989f`)

Review date: December 1, 2026 (report generated 2026-12-01T03:16:00Z; America/New_York 2026-11-30 22:16 EST).

**Decision: the two re-audit findings G2-R02 (`$<…>` span scanning) and G2-R03 (whole-word validation order) are verified FIXED on `cd1989f`, at exact-function level (20/20 probe checks, including a 792-case pattern × token × document matrix against native `String.replace`), at browser level (new `G2-R02b`/`G2-R03b` specs pass on Chromium and Firefox; full local suite 134 passed / 0 failed / 0 skipped), and by negative control (both new regressions fail on `dd62405` with the re-audit's observed outputs). The same-origin candidate→G1 rollback exercise was repeated on `cd1989f` and passed 20/20 on both browsers.** The remaining re-audit requirement is the configured remote CI run for the corrected candidate: `cd1989f` is not yet pushed (`origin/wp/phase2` is still `568e35d`; GitHub API returns 0 runs for the SHA), so that evidence is pending a push. Per project rule this report does not self-declare gate G2 — the independent G2 decision follows with the CI run.

Reviewed against: [Phase 2 G2-R independent re-audit](Notepad_Studio_Phase2_G2R_Independent_Reaudit.md) (findings on `dd62405`), prior [Phase 2 audit](Notepad_Studio_Phase2_Audit.md) and [remediation QA/QC evidence](Notepad_Studio_wp_phase2_G2R_Remediation_QAQC_Evidence.md).

## 1. Candidate identities

| Item | Verified state |
| --- | --- |
| Branch / HEAD | `wp/phase2` @ `cd1989f138ff1a02c365981b200f3fcb4996a0ba`, clean working tree before and after this review (negative-control swap restored from a byte-for-byte backup; `git status` clean apart from the untracked re-audit doc) |
| Remediation commit | `cd1989f` (2026-11-30) — "Phase 2 re-audit remediation (G2-R02/G2-R03) + origin/macro evidence"; touches only `scripts/notepad-studio.html` (+114/−53 across three hunks: `findOccurrences` comment, `getSearchQuery` validation order, `expandRegexReplacement` rewrite), `tests/phase2-search-replace.spec.js` (blob `91a52e2e…`, 23 scenarios), `tests/phase2-textfx-macro-errors.spec.js` (blob `e2e619dc…`, 14 scenarios) |
| App blob | `3d4bda0f04634bf5feffa1876316a9f0e1084018`; working-file SHA-256 `0a46ea3908606d04983a2be4e62e9cf3d3d40774f93bdf63b0aa9ef991186144` |
| Persistence code | untouched by the remediation diff (only search/replace functions and comments changed) — consistent with the rollback result below |
| Remote state | `origin/wp/phase2` = `568e35d4…`; **no CI run exists for `cd1989f`** (API `actions/runs?head_sha=cd1989f…` → `total_count: 0`) |

Environment: Windows 11 (win32 x64), Node v24.20.0, Playwright 1.65.1, local chromium-1254/1255 + firefox-1572; specs run on `file://` plus loopback HTTP origins they start themselves.

## 2. Static review of the remediation delta (`git diff dd62405..cd1989f`)

- **G2-R02** — `expandRegexReplacement` (now L2866–2920) is a hand-rolled GetSubstitution scanner: `$<…>` with a closing `>` is consumed as one token only when `occ.match.groups` exists; otherwise the literal `$<` is emitted and scanning continues inside the span (`$<x$1>` on `(a)` → `$<xa>`); `$<` without `>` is always a literal prefix. Numeric rules unchanged and now scanner-based (`$0`/`$00` literal, greedy two-digit with first-digit fallback, capture existence by count).
- **G2-R03** — `getSearchQuery` (now L2759–2777) compiles the ORIGINAL pattern with the intended `g`/`gi` flags before applying `\b(?:…)\b`, so `a)|(?:b` under whole-word+regex throws into the existing invalid-query path instead of compiling as `\b(?:a)|(?:b)\b`.
- **G2-R01 documentation** — source comment now states the actual contract: JS `/i` WITHOUT `u`, so `/s/i` does not match U+017F and `/k/i` does not match U+212A (verified in Node: both false without `u`, both true with `u`); the comment warns against silently adding `u`. Browser control added in the G2-R01 spec (ſ and U+212A fixtures assert non-equivalence, detecting an accidental flag change).
- **Tests** — new `G2-R02b` (three re-audit rows + named-capture control `(?<left>a)`/`$<$&>` → `b` + lookaround/prefix-suffix native comparison), `G2-R03b` (actionable All Tabs first, then `a)|(?:b` → `Invalid regex`, stale rows cleared, byte-identical text after Single Replace and Replace All, valid alternation/captures retained), `P2-21f` (deterministic synthetic exception at step 3 of 4 during recording, on both origins: partial replay retained `\nA \nB`, step 4 skipped, exception in error log, one Undo restores, recording continues, exactly five actions saved), and two labeled file/HTTP origin-matrix specs (snippet rendering with source-range highlight, Unicode All-Tabs navigation, freshness, exact literal/regex/Unicode replacement, zero-width + whole-word contract, malformed-input no-edit, TextFX history, bookmarks, error Copy/Dismiss).

## 3. Exact-function probes (Node v24.20.0, helpers extracted verbatim from the app file)

Method: brace-matched extraction of `parseExtendedEscapes`, `findOccurrences`, `getSearchQuery`, `expandRegexReplacement`, `buildLiteralReplacement`, `escapeRegExp`; synthetic flag DOM; native `String.replace` (first-match) as oracle.

| Candidate | Result | Failures |
| --- | --- | --- |
| `cd1989f` (current) | **20/20 PASS** | — |
| `dd62405` (re-audited) | 15/20 | exactly the three re-audit rows (`a`/`$<$&>` → `$<$&>b` vs native `$<a>b`; `(a)`/`$<x$1>` → `$<x$1>b` vs `$<xa>b`; `a`/`$<$$>` → `$<$$>b` vs `$<$>b`), the 792-case matrix, and G2-R03b (`a)|(?:b` compiled instead of invalid) |
| `a450bcf` (original audit) | 10/20 | all of the above plus the original G2-R01/R02/R03 defects |

The 20 checks on `cd1989f` include: G2-R01 regressions (`İa` fixtures, other-line hit, case-sensitive control) and the `/i`-without-`u` non-equivalence controls; 10 targeted `$<…>` cases vs native; the 792-case matrix (8 patterns × 22 replacement tokens × 6 documents, first-match native oracle) — all agree; G2-R03b invalid-pattern handling with error logging and zero hits; valid `a|b` still wrapping to `\b(?:a|b)\b` with whole-word-only matches at 2 and 6 on `x a y b z`; flags contract `g`/`gi`, no implicit `m`; capture numbering unshifted under the wrapper.

## 4. Local integrated run (independently rerun in this checkout, exact CI command)

`npx playwright test tests/phase1-save-recovery.spec.js tests/phase1-split-encoding.spec.js tests/phase2-search-replace.spec.js tests/phase2-textfx-macro-errors.spec.js --project=chromium --project=firefox --reporter=line` → **134 passed / 0 failed / 0 skipped (59.3s)** — 67 scenarios × 2 browsers (15 + 15 G1 + 23 search/replace + 14 TextFX/macro/errors), including `G2-R02b`, `G2-R03b`, `P2-21f` and both origin-matrix specs on **both** Chromium and Firefox. This matches the `cd1989f` commit message's 134/67, which itself explicitly corrects the earlier `dd62405` message's incorrect 130/65 (actual prior total 126/63, confirmed in the prior QA/QC report).

## 5. Negative control (fail-without-fix, independently reproduced)

With the `dd62405` app temporarily in place, `npx playwright test tests/phase2-search-replace.spec.js tests/phase2-textfx-macro-errors.spec.js -g "G2-R02b|G2-R03b|P2-21f" --project=chromium` → **2 failed / 1 passed**: `G2-R02b` and `G2-R03b` fail with the re-audit's observed defects (e.g. G2-R03b expected `Invalid regex`/cleared rows, got actionable matches at line 870); `P2-21f` passes on `dd62405` too — it is a committed regression for already-correct recoverable-macro behavior, not a defect fix. After restoring `cd1989f` from a byte-for-byte backup, the same three specs pass (3 passed, Chromium) and `git status` is clean.

## 6. Same-origin candidate→G1 rollback exercise, repeated on `cd1989f`

Per the re-audit ("repeat this exercise on the corrected candidate"), executed as a standalone Playwright script on fresh loopback HTTP contexts, Chromium and Firefox:

1. Served the `cd1989f` app on `http://127.0.0.1:<port>/`; seeded a two-tab workspace once (no reseeding afterwards).
2. Candidate edited tab `a` (`EDITED-BY-CANDIDATE\nSECOND LINE`), enabled Word Wrap, recorded and saved a one-step `to-upper` macro, and bookmarked line index 1 via Find → Bookmark matches; waited for autosave.
3. Retained the raw `npp_studio_state_v1` payload (SHA-256 `44d86b44ebe69a918140428667e3ec79e96665613f9f8b5967981fd982aaefa0`, identical in both browsers).
4. Swapped the server to the accepted G1 app (`9589f09aa50b2d5afb8784059431ff67c2737cfd`) at the same URL and reloaded without reseeding.

**Result: 20/20 checks PASS on both browsers** — raw payload byte-identical on G1 load (no overwrite/reseed); both tabs reopened with the candidate-saved content; `wordWrap: true` reopened; bookmark state `[1]` reopened; `macroActions: ["to-upper"]` reopened and the macro replayed successfully under the G1 app (`replay me` → `REPLAY ME`); zero page errors. Note recorded for the acceptance package: a post-load *save* re-collects bookmarks from the editor gutter, and gutter re-render after reload behaves identically in the candidate and G1 (verified on the candidate's own reload), so this is not a rollback delta.

## 7. CI verification via the GitHub API

- `actions/runs?head_sha=cd1989f138ff1a02c365981b200f3fcb4996a0ba` → `total_count: 0`; `git ls-remote origin wp/phase2` → `568e35d4…`. **The corrected candidate has no remote CI run yet; pushing `wp/phase2` will trigger `.github/workflows/playwright.yml` (push trigger, four-spec chromium+firefox matrix) and produce the required run.** Latest branch run remains [46547878262](https://github.com/KupipiKuki/notepad_studio/actions/runs/46547878262) on `568e35d`, success — predates the remediation.

## 8. Disposition per re-audit item

| Re-audit item | QC result |
| --- | --- |
| G2-R02 `$<…>` span semantics | **Fixed, verified**: probes §3 + `G2-R02b` on both browsers; negative control fails on `dd62405` |
| G2-R03 malformed pattern under whole-word | **Fixed, verified**: probes §3 + `G2-R03b` (Invalid regex, stale rows cleared, byte-identical text after Replace/Replace All); negative control fails on `dd62405` |
| G2-R01 closed; correct case-folding docs + flag control | **Done**: source comment states `/i`-without-`u` semantics (verified against Node); ſ/U+212A regression control in the G2-R01 spec; probe controls pass |
| P2-18 nontrivial undo | unchanged from prior QA/QC — green in the 134 |
| P2-21f macro exception during recording | **Committed and green** on both browsers and both origins in the 134 |
| Labeled file/HTTP origin matrix | **Committed**: two labeled origin-matrix specs (search behaviors; TextFX/bookmarks/errors) run green on file and HTTP in the 134 |
| Candidate→G1 rollback on corrected candidate | **Repeated and passed**: §6, 20/20 both browsers, payload SHA-256 `44d86b44…` |
| Correct the 130/65 figure | **Done** in the `cd1989f` commit message (states prior actual 126/63, new actual 134/67); local rerun confirms 134/134 |
| Configured CI run for the corrected candidate | **Open**: no run for `cd1989f` yet (not pushed); required for the independent G2 decision |

## 9. Non-claims and limits

- Exact-function probes are not integrated browser runs; browser claims come from the local Playwright runs only. No remote CI covers `cd1989f` until the branch is pushed.
- WebKit not run (outside the claimed matrix); no real Windows picker/OS-write validation; Phase 3+ findings and architecture gates remain out of scope.
- The rollback exercise used synthetic data on an isolated loopback origin, as prescribed; it does not validate native OS file writes.

## 10. Sources

- [Re-audit remediation commit `cd1989f`](https://github.com/KupipiKuki/notepad_studio/commit/cd1989f138ff1a02c365981b200f3fcb4996a0ba) and its [diff vs `dd62405`](https://github.com/KupipiKuki/notepad_studio/compare/dd62405d5309fbed8a8959c88d35185ae644d4c4...cd1989f138ff1a02c365981b200f3fcb4996a0ba)
- [Re-audit being verified](Notepad_Studio_Phase2_G2R_Independent_Reaudit.md) · [original Phase 2 audit](Notepad_Studio_Phase2_Audit.md) · [prior remediation QA/QC](Notepad_Studio_wp_phase2_G2R_Remediation_QAQC_Evidence.md)
- [Accepted G1 baseline](https://github.com/KupipiKuki/notepad_studio/tree/9589f09aa50b2d5afb8784059431ff67c2737cfd) used in the rollback exercise
- [CI runs for `wp/phase2`](https://api.github.com/repos/KupipiKuki/notepad_studio/actions/runs?branch=wp/phase2) — no run for `cd1989f` yet
- Workflow: [`.github/workflows/playwright.yml`](../../.github/workflows/playwright.yml)
