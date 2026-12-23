# Notepad Studio — QA/QC evidence report for the Phase 2 G2-R01..R03 remediation (`wp/phase2` @ `dd62405`)

Review date: December 1, 2026 (report generated 2026-12-01T01:35:00Z; America/New_York 2026-11-30 20:35 EST).

**Decision: the three blocking audit findings G2-R01, G2-R02 and G2-R03 are verified FIXED on the remediation head `dd62405`, at both exact-function level (37/37 probe checks against the helpers extracted verbatim from the candidate source, native JS as oracle) and integrated browser level (new G2-R01/R02/R03 specs pass on Chromium and Firefox; full local suite 126 passed / 0 failed / 0 skipped).** The new regressions fail on the audited pre-remediation candidate `a450bcf` with exactly the audit's observed defects (negative control). Two §4 evidence items remain open (expanded HTTP origin matrix; candidate→G1 rollback exercise) and no remote CI run exists for `dd62405` yet (the commit is local; remote `wp/phase2` is still `568e35d`). Per project rule this report does not self-declare gate G2 — independent re-audit decides.

## 1. Candidate identities

| Item | Verified state |
| --- | --- |
| Branch / HEAD | `wp/phase2` @ `dd62405d5309fbed8a8959c88d35185ae644d4c4`, clean working tree before and after this review (negative-control swap restored from a byte-for-byte backup; `git status` clean) |
| Remediation commit | `dd62405` (2026-11-30) — "Phase 2 remediation (G2-R01..R03)"; touches only `scripts/notepad-studio.html` (+47/−25), `tests/phase2-search-replace.spec.js` (+174), `tests/phase2-textfx-macro-errors.spec.js` (+37) |
| App blob | `da85abc7b4e4505db24283a91eb11270fee9b43a` (SHA-256 of working file `b8325b937401ce2cca4093b423c06d5ca4111bdc62a016ea915bc258f1342677`) |
| Search/replace spec blob | `db825274a1f4595e32d3af23c10abfa06b29304d` (21 scenarios) |
| TextFX/macro/error spec blob | `5b2f51b19a74e1b0007a2ed82caf0606a5216530` (12 scenarios) |
| G1 specs | unchanged (`ab5ec9cc…`, `421b9a2c…`; 15 + 15) |
| Audited pre-remediation candidate | `a450bcf67581d2adb0138ea123aa64bfca093476`, app blob `c2db0232…` — used only for the negative control |
| Remote state | `origin/wp/phase2` = `568e35d4…`; `dd62405` not yet pushed, so **no remote CI run exists for it** (GitHub API: `actions/runs?head_sha=dd62405…` → `total_count: 0`) |

Environment: Windows 11 (win32 x64), Node v24.20.0, Playwright 1.65.1, local browsers chromium-1254/1255 + firefox-1572, specs run on `file://` plus a loopback HTTP origin where the spec starts one.

## 2. Static review of the remediation delta (`git diff a450bcf..dd62405`)

- **G2-R01** — `findOccurrences` literal branch (now L2714–2731): case-insensitive literal search runs `new RegExp(escapeRegExp(needle), 'gi'|'g')` via `matchAll` against the **original** text, so `start`/`length`/line/ch are always original-text coordinates. The unsound `src.toLowerCase()`/`indexOf` folded-index reuse is gone. All consumers (count, navigation, All Tabs, selected Replace, Replace All via `buildLiteralReplacement`) share these ranges. Documented contract change: case-insensitive literal now uses JS `/i` simple Unicode case folding (e.g. U+017F folds for `s`); noted in the code comment — this is the standard regex semantics the audit's "required correction" allowed.
- **G2-R02** — `expandRegexReplacement` (now L2852–2885) implements GetSubstitution: capture existence decided by capture **count** (`occ.match.length - 1`), `$0`/`$00` literal, greedy two-digit token with first-digit-plus-literal fallback (`$10` with one group → `$1`+`'0'`, with no group 1 → fully literal), `$<name>` empty when a `groups` object exists but lacks the name, literal only when the pattern has no named groups at all. Replace All still delegates to native `src.replace`, unchanged.
- **G2-R03** — `getSearchQuery` (now L2754–2758): whole-word regex wraps as `\b(?:pattern)\b`; the noncapturing group keeps user capture numbering unshifted. `g`/`gi`/no-implicit-`m` contract preserved. Literal whole-word path (`\b` + escaped + `\b`, `literalReplacement: true`) unchanged.
- **Tests** — new `G2-R01`, `G2-R02`, `G2-R03` browser specs; `P2-18` now uses a document-changing TextFX sort (`b\na` → `a\nb`) with one-Undo/one-Redo assertions; new `P2-21e` covers replay-during-recording state restoration; `P2-18` split-pane tail fixed to a no-mutation Replace All.

## 3. Exact-function probes (Node v24.20.0, helpers extracted verbatim from `scripts/notepad-studio.html` @ `dd62405`)

Method: brace-matched extraction of `parseExtendedEscapes`, `findOccurrences`, `getSearchQuery`, `expandRegexReplacement`, `buildLiteralReplacement`, `escapeRegExp` from the candidate file, `eval`'d with a synthetic flag DOM; native `String.replace` / `/i` matchAll as independent oracle. Not an integrated browser run.

**Result: 37/37 checks PASS** on `dd62405`:

- G2-R01 (7 checks): `İa`/`a` → start 1 len 1, output `İX`; `İa`/`İ` → start 0 len 1, output `Xa`; `İa\nza`/`a` → hits at 1 and 4 (other-line hit after the expanding char), output `İX\nzX`; case-sensitive `A` control → 0; ordinary folding `Ab AB`/`a` → 0,3; 5 needles agree with the native `/i` oracle on a mixed Unicode doc; case-sensitive literal keeps exact indexOf semantics.
- G2-R02 (22 token cases, Single Replace vs native first-match oracle, all agree): the audit's four failing fixtures (`(a)`/`$2`→`$2b`, `(a)`/`$0`→`$0b`, `a`/`$10`→`$10b`, `(?<left>a)`/`$<missing>`→`b`) plus `$1` control, `$00`, `$01`, `$$`, `$&`, `` $` ``, `$'`, `$<left>` with and without a named-groups object, existing-but-unmatched `(a)|(b)` → `[a|]`, optional named group unmatched → empty, `(a)(b)`/`$20` → `b0` (two-digit fallback), 10-group `$10` → `j`, `$1$2`, prefix/match/suffix combo, `$99`, `$9`.
- G2-R03 (8 checks): compiled source is exactly `\b(?:a|b)\b`; `aX Xb` with `a|b` word+regex → **0 matches** (audit fixture); `x a y b z` → matches at 2 and 6; captures unshifted (`(a)x|(c)` → `$1=a`, `$2=undefined`); lookaround pattern bounded correctly; flags `gi`/`g`, no implicit `m`; literal whole-word and extended-escape paths unchanged.

**Probe sensitivity control:** the identical probe run against the extracted helpers of the audited candidate `a450bcf` fails **14/37** — all three G2-R01 coordinate fixtures, the four audit G2-R02 fixtures plus `$00`/`$1$2`/`$99`/`$9`, and both G2-R03 alternation checks — reproducing the audit's defects. The probe therefore detects the original failures and credits the fix.

## 4. Local integrated run (independently rerun in this checkout, exact CI command)

`npx playwright test tests/phase1-save-recovery.spec.js tests/phase1-split-encoding.spec.js tests/phase2-search-replace.spec.js tests/phase2-textfx-macro-errors.spec.js --project=chromium --project=firefox --reporter=line` → **126 passed / 0 failed / 0 skipped (52.4s, 10 workers)** — 63 scenarios × 2 browsers (15 + 15 G1 + 21 search/replace + 12 TextFX/macro/errors), including `G2-R01`, `G2-R02`, `G2-R03`, `P2-18`, `P2-21e` on **both** Chromium and Firefox.

**Count discrepancy recorded:** the remediation commit message claims "130 passed (65 scenarios × 2)". The actual, rerun total is **126 (63 × 2)** = 118 prior + 8 new (4 new scenarios × 2 browsers). Per the audit's instruction to record actual totals rather than a target, 126/63 is the verified figure; the commit message's 130/65 is inaccurate and should be corrected when the commit is pushed/amended.

## 5. Negative control (fail-without-fix, independently reproduced)

With the audited app (`git show a450bcf:scripts/notepad-studio.html`) temporarily in place, `npx playwright test tests/phase2-search-replace.spec.js tests/phase2-textfx-macro-errors.spec.js -g "G2-R0|P2-21e" --project=chromium` → **3 failed / 1 passed**:

- `G2-R01` fails with the folded-coordinate defect (`sel.from` = `{line:0, ch:2}` instead of `{line:0, ch:1}`);
- `G2-R02` fails with `$2` producing `b` instead of `$2b`;
- `G2-R03` fails with `2 matches` instead of `No matches` on `aX Xb` / `a|b` word+regex;
- `P2-21e` passes on `a450bcf` too — it is a coverage addition for already-implemented try/finally behavior, not a defect regression.

After restoring the candidate from a byte-for-byte backup, the same 4 specs pass (4 passed, Chromium), and `git status` is clean.

## 6. CI verification via the GitHub API

- No workflow run exists for `dd62405` (`actions/runs?head_sha=dd62405…` → 0); the branch has not been pushed. The workflow `.github/workflows/playwright.yml` triggers on `push` to `wp/phase2` and runs exactly the four-spec chromium+firefox command used above, so a push of `dd62405` will produce the remote evidence.
- Latest branch run: [46547878262](https://github.com/KupipiKuki/notepad_studio/actions/runs/46547878262), `568e35d`, run #21, `completed`/`success` (2026-12-01) — predates the remediation commit and therefore does not cover it.

## 7. Disposition per audit item

| Audit item | QC result |
| --- | --- |
| G2-R01 Unicode case-fold offsets | **Fixed, verified**: probes §3 (7/7) + browser spec on both browsers; count, navigation, selected Replace, Replace All, other-line hit and case-sensitive control all asserted; All Tabs consumes the same `findOccurrences` ranges (engine-level verified; the new spec does not click All Tabs for the Unicode fixture — minor residual UI-level gap) |
| G2-R02 Single Replace token contract | **Fixed, verified**: 22/22 token cases agree with native oracle; browser spec asserts Single Replace and Replace All outputs incl. controls |
| G2-R03 whole-word alternation | **Fixed, verified**: `\b(?:…)\b` compiled form, zero embedded matches, valid-word navigation, exact selected/All replacement, unshifted captures, lookaround case |
| §4 P2-18 meaningful undo | **Addressed**: nontrivial sort (`b\na`→`a\nb`) with one Undo + one Redo + independent tab history; green on both browsers |
| §4 macro recording-on restoration | **Addressed** by new P2-21e (mid-recording replay restores recording state, keeps recording, does not self-append); multi-step-before-failure remains covered by P2-20/P2-21b |
| §4 expanded file/HTTP origin matrix | **Still open**: the origin-matrix spec is unchanged (occurrence counts + ampersand no-match on both origins only); no HTTP highlighting/replacement/TextFX/macro/undo/error coverage added |
| §4 candidate→G1 rollback exercise | **Still open**: no same-origin candidate-save → G1-restore-without-reseed exercise was run or recorded |
| G1 compatibility | Persistence code untouched by the remediation diff; all 30 G1 scenarios green within the 126 |

## 8. Non-claims and limits

- Exact-function probes are not integrated browser runs; browser claims above come from the local Playwright runs only. No remote CI run covers `dd62405` yet.
- WebKit not run (not in the claimed matrix); no real Windows picker/OS-write validation; Phase 3+ findings and architecture gates remain out of scope, as in the audit.
- The case-insensitive literal contract is now JS `/i` simple case folding (documented in the code comment); this is intentionally slightly broader than the old `toLowerCase` comparison for a few code points (e.g. U+017F).

## 9. Sources

- [Remediation commit `dd62405`](https://github.com/KupipiKuki/notepad_studio/commit/dd62405d5309fbed8a8959c88d35185ae644d4c4) and its [app diff](https://github.com/KupipiKuki/notepad_studio/compare/a450bcf67581d2adb0138ea123aa64bfca093476...dd62405d5309fbed8a8959c88d35185ae644d4c4)
- [Audited candidate `a450bcf`](https://github.com/KupipiKuki/notepad_studio/tree/a450bcf67581d2adb0138ea123aa64bfca093476) (negative control)
- [Phase 2 audit](https://github.com/KupipiKuki/notepad_studio/blob/dd62405d5309fbed8a8959c88d35185ae644d4c4/docs/audit/Notepad_Studio_Phase2_Audit.md) — findings G2-R01..R03 and §4
- [Prior Phase 2 QA/QC evidence](https://github.com/KupipiKuki/notepad_studio/blob/dd62405d5309fbed8a8959c88d35185ae644d4c4/docs/audit/Notepad_Studio_wp_phase2_QAQC_Evidence.md)
- [CI run list for `wp/phase2`](https://api.github.com/repos/KupipiKuki/notepad_studio/actions/runs?branch=wp/phase2) — latest run [46547878262](https://github.com/KupipiKuki/notepad_studio/actions/runs/46547878262) on `568e35d`, success; no run for `dd62405` yet
- Workflow: [`.github/workflows/playwright.yml`](https://github.com/KupipiKuki/notepad_studio/blob/dd62405d5309fbed8a8959c88d35185ae644d4c4/.github/workflows/playwright.yml)
