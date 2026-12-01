# Notepad Studio Phase 2 G2 acceptance

Decision date November 30, 2026 (America/New_York)

**G2 PASS for `wp/phase2` at `a33f45177d25a03642b3ccbe2a94f48422a3a073` in the tested scope.** The re-audit’s G2-R02 and G2-R03 product findings are closed. The cumulative suite, both-origin Phase 2 checks and same-origin rollback passed independently. [Phase 2 handoff](../Notepad_Studio_Phase2_Coder_Handoff.md#9-deliverables-and-review-sequence) · [Independent re-audit](Notepad_Studio_Phase2_G2R_Independent_Reaudit.md) · [Latest QA/QC evidence](Notepad_Studio_wp_phase2_G2R_Reaudit_Remediation_QAQC_Evidence.md)

Both CI attempts concluded successfully with one retry-dependent G1 P09 scenario each. An independent diagnostic reproduced intermittent Chromium `file://` workspace storage unavailability on both the accepted G1 app and the Phase 2 app, before either app’s startup code ran. This is an inherited limit on file-origin persistence. [First CI job](https://github.com/KupipiKuki/notepad_studio/actions/runs/46568910813/job/142374831367)

## Accepted candidate

| Item | Verified identity |
| --- | --- |
| Remediation commit | `cd1989f138ff1a02c365981b200f3fcb4996a0ba` |
| Pushed and CI-tested head | `a33f45177d25a03642b3ccbe2a94f48422a3a073` on `wp/phase2` |
| Commits after remediation | `3595f4d` and `a33f451` add the QA/QC and independent re-audit records. Application, tests, dependencies and workflow match `cd1989f`. |
| App blob and working-file SHA-256 | `3d4bda0f04634bf5feffa1876316a9f0e1084018` and `0a46ea3908606d04983a2be4e62e9cf3d3d40774f93bdf63b0aa9ef991186144` |
| Phase 2 spec blobs | `91a52e2f287b7c12092fad3d85a79c97a66ee935` (search/replace) and `e2e619dcf07448ee60f4d85ea3bf679f5f43a051` (TextFX/macro/errors) |
| CI workflow blob | `ee3b6fa48b19b8c82f2640f1face9e66478a6be2` |
| Accepted G1 rollback baseline | `9589f09aa50b2d5afb8784059431ff67c2737cfd`, app blob `3393b0f2acd0a2662f3467adcc84ed1c041eb9db` |

## Findings and verification

| Item | Independent disposition |
| --- | --- |
| G2-R01 original Unicode coordinates | **Closed.** The cumulative suite confirms exact UTF-16 ranges and replacement outputs around U+0130, with `i` without `u` controls for U+017F and U+212A. |
| G2-R02 Single Replace | **Closed.** The three `$<…>` fixtures match native replacement in both browser projects and origins. The extracted helper matched a native sticky regex oracle in 68,800 comparisons, including 46,870 later-occurrence substitutions. The prior app failed all three original re-audit inputs. |
| G2-R03 whole-word regex validation | **Closed.** The original pattern is validated before wrapping. `a)\|(?:b` is rejected, stale rows clear, and both Replace actions preserve `aX Xb`. Valid whole-word alternation, lookaround and capture numbering passed. The prior helper compiled the malformed pattern. |
| P06–P08 and B01 | **Passed** on both origins in Chromium and Firefox. The search checks cover exact counts, coordinates, replacement output, safe DOM snippets, navigation and result freshness. |
| P12–P13 and P15 | **Passed** on both origins in Chromium and Firefox. The checks cover recoverable exceptions after two productive macro steps, recording restoration, undo/redo, bookmarks and error Copy/Dismiss. Clipboard write fidelity and rejection are verified at the browser API boundary. |
| G1 compatibility and rollback | Both accepted G1 specs are byte-identical to `9589f09`. The independent cumulative suite passed. The file-origin reload limitation is detailed below. Candidate-to-G1 rollback passed over loopback HTTP in both browsers. |

~~~text
npx playwright test tests/phase1-save-recovery.spec.js tests/phase1-split-encoding.spec.js tests/phase2-search-replace.spec.js tests/phase2-textfx-macro-errors.spec.js --project=chromium --project=firefox
~~~

On Windows with Node 24.20.0 and Playwright 1.65.1, the auditor reran the configured suite and recorded **134 passed, 0 failed, 0 skipped** (57.5 seconds). There were 30 carried G1 and 37 Phase 2 scenarios per browser. Three committed Phase 2 scenarios explicitly exercise both origins. A supplemental run used temporary copies of the other 34 Phase 2 scenarios with only the launch URL changed to loopback HTTP and passed all **68 browser results** (1.8 minutes). Together these runs exercise every Phase 2 scenario on file and HTTP in Chromium and Firefox. [Search spec](../../tests/phase2-search-replace.spec.js) · [TextFX, macro and error spec](../../tests/phase2-textfx-macro-errors.spec.js)

The independent rollback retained the exact `npp_studio_state_v1` string written by the candidate. The accepted G1 app reopened it on the same URL without reseeding. Both edited tabs, Word Wrap, a line bookmark and the recorded macro reopened. The macro replayed and the bookmark persisted through the next save. Synthetic payloads are retained locally under `test-results/phase2-closure-rollback/`. Chromium SHA-256 `ad4ce749c0c18c4d16431a5cd1d4cb23f182a79f1ac1f59433b10d86e054941c`. Firefox SHA-256 `544d640068aeff8bd2167dccf043cfa791f8da2dc5e3e74b944ca140d2f3da30`. [Rollback requirement](../remediation/Notepad_Studio_Phase2_Implementation_Record.md#7-rollback) · [G1 acceptance](Notepad_Studio_G1_Acceptance.md)

## CI and inherited file storage limitation

| Run `46568910813` | Verified job log |
| --- | --- |
| Attempt 1, job `142374831367` | **133 passed, 1 flaky**. Chromium P09 expected one stored tab after reload and found two. It passed on retry. [Job](https://github.com/KupipiKuki/notepad_studio/actions/runs/46568910813/job/142374831367) · [Playwright report](https://github.com/KupipiKuki/notepad_studio/actions/runs/46568910813/artifacts/15449860503) |
| Attempt 2, job `142377174928` | **133 passed, 1 flaky**. Chromium P09 reopened the original text after split edits. The first attempt and first retry failed. The second retry passed. [Job](https://github.com/KupipiKuki/notepad_studio/actions/runs/46568910813/job/142377174928) · [Playwright report](https://github.com/KupipiKuki/notepad_studio/actions/runs/46568910813/artifacts/15449926104) |

The auditor ran 20 additional Chromium repetitions of the committed P09 scenario without retries. All passed. A diagnostic then recorded the exact single-tab workspace before reload and sampled storage through a Playwright init script before the app ran. The committed CI fixture seeds the original workspace when the key is absent. The audit reproduced that fixture outcome when the Chromium storage key and seed marker were both absent. The CI artifact captures the two-tab result, and the key’s value before application boot was measured in the independent diagnostic. [P09 spec](../../tests/phase1-split-encoding.spec.js) · [First CI job](https://github.com/KupipiKuki/notepad_studio/actions/runs/46568910813/job/142374831367)

Both jobs checked out the pushed SHA and ran the configured four-spec Chromium/Firefox command. The job logs identify the retry-dependent scenarios. The workflow succeeded on both attempts, with no unresolved failures or skips. The previous QA/QC note about CI pending reflected the state before the push.

A second diagnostic used a URL fragment to permit seeding during the first navigation only. It removed the fragment before reload and asserted that the fixture could not reseed, even if browser storage became unavailable. It waited for the single-tab save, then another 600 ms before reload, approximating the committed test’s wait.

| Chromium split-close diagnostic | Accepted G1 `9589f09` | Phase 2 `a33f451` |
| --- | --- | --- |
| `file://` | 11/12 exact reopens, 1 missing key before app startup | 11/12 exact reopens, 1 missing key before app startup |
| Loopback HTTP | 12/12 exact reopens | 12/12 exact reopens |

In both missing-key trials, the page showed starter tabs because no workspace was available at load. A separate, one-time-seeded same-tab edit diagnostic passed 16/16 per version and origin, including the dirty saved snapshot and exact reopened edits. The available CI traces show the P09 test outcomes. The browser’s pre-startup storage read was recorded in the local diagnostics.

The missing-key behavior occurred at the browser storage boundary on both app versions. Phase 2 search and replacement changes leave the G1 persistence routines intact. Reopen fidelity was verified on loopback HTTP. Chromium `file://` workspace persistence remains subject to the observed availability problem. Carry this limit into the release handoff. [WHATWG URL Standard on file origins](https://url.spec.whatwg.org/#origin)

## Follow-up

- Harden P09 so the fixture can seed only the first navigation even when both browser storage areas are missing. Keep the exact pre/post-reload bytes and tab IDs in the assertion evidence. Retain the file-origin diagnostic and use loopback HTTP for the deterministic persistence regression. If durable Chromium file-origin workspaces are a release requirement, investigate that storage path before making the claim.
- Correct the G2-R01 source comment. The former lowercase comparison equated Kelvin sign U+212A with `k`. Long s U+017F did not equal `s` under that comparison. Unicode-aware regex uses simple case folding. The current `i` without `u` behavior and its regression control are correct. [ECMAScript Canonicalize](https://tc39.es/ecma262/multipage/text-processing.html#sec-runtime-semantics-canonicalize-ch)

Existing G1 limits cover native Windows picker dialogs, OS permission grants, native filesystem writes, WebKit and full four-browser coverage. Unmarked UTF-16 remains unsupported, and inputs larger than 2 MiB are refused under the accepted open policy. The G2 decision covers Phase 2 and the evidence above. [G1 limits](Notepad_Studio_G1_Acceptance.md#limits-carried-forward)
