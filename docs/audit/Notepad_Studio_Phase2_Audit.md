# Notepad Studio — Phase 2 independent audit

Review date: November 26, 2026 (America/New_York).

**Decision: HOLD G2.** The implementation is a substantial improvement and the frozen candidate's CI log records 118 passed. Independent exact-function probes nevertheless reproduce three in-scope correctness defects: incorrect Unicode case-insensitive literal ranges, inconsistent regex replacement tokens between Single Replace and Replace All, and whole-word regex alternation matching embedded words. Required origin/rollback evidence also remains incomplete.

This is a read-only application review. No repository source, test, workflow, branch or Git ref was changed. New probes and this report were written only to the planning workspace. No merge, deployment or Phase 3 work was performed.

## 1. Frozen identities and evidence reviewed

| Item | Verified identity |
| --- | --- |
| Repository / candidate branch | KupipiKuki/notepad_studio / wp/phase2 |
| Reviewed head | `a450bcf67581d2adb0138ea123aa64bfca093476` |
| Application change commit | `aec6ed60e496fa2a4201f88e1e1d1fd253c42a89` |
| Candidate app blob | `c2db0232d91627f7090c8961b6e962212864f294` |
| Search/replace spec blob | `5c43d83ad2e21b8aee861c631d818d59d2e97f48` |
| TextFX/macro/error spec blob | `2310b4cacb041286785dbd47473da86c6f269e5f` |
| Accepted G1 parent | `9589f09aa50b2d5afb8784059431ff67c2737cfd` |
| Accepted G1 app blob | `3393b0f2acd0a2662f3467adcc84ed1c041eb9db` |

The branch is five commits ahead of the accepted G1 parent, zero behind. The later commits after aec6ed6 change QA/implementation documentation only; application, tests and workflow are code-identical to the tested implementation commit. Docs-only G1/handoff additions precede the application change and do not replace the accepted source baseline.

Read the pinned Phase 2 implementation record, QA/QC report, both Phase 2 specs, relevant changed source, committed handoff and workflow evidence. Source references below always refer to frozen head a450bcf.

## 2. Verification credited and limits

| Verification | Outcome / attribution |
| --- | --- |
| QA/QC local cumulative run | QA reports 118 passed / 0 failed / 0 skipped; 59 scenarios × Chromium/Firefox |
| Implementation-commit CI | [45858617482](https://github.com/KupipiKuki/notepad_studio/actions/runs/45858617482), aec6ed6; decoded log independently checked: 118 passed (2.2m) |
| Exact reviewed-head CI | [45870456419](https://github.com/KupipiKuki/notepad_studio/actions/runs/45870456419), a450bcf; completed/success; decoded log independently checked: 118 passed (2.6m) |
| Source test inventory | 15 save/recovery + 15 split/encoding + 18 search/replace + 11 TextFX/macro/error scenarios = 59; two browser projects = 118 results |
| Independent product probes | Exact candidate functions under Node v24.20.0, synthetic inputs/boundaries; three failure classes reproduced; native JS replacement used as an independent oracle |
| Fresh browser run by this reviewer | Not performed; local browser and negative-control claims remain attributed to QA/QC |
| G1 critical function comparison | buildWorkspaceData, persistState, loadState, sanitizePersistedTab, restoreRecoveryGuardAfterReload, preserveRecoveryPayload, decodeFileBuffer, openFileWithPolicy, saveFileNativeOrFallback, completeNativeSave and saveActiveFile match the accepted G1 source |

The current CI run includes the 60 existing G1 results (30 scenarios × two browsers). A green current suite is valid evidence for those assertions, but it does not disprove the untested failing inputs below. No browser failure is invented from a function-level probe.

## 3. Blocking product findings

### G2-R01 — P1: Unicode lowercasing changes offsets and match lengths, corrupting literal replacements

**Source:** findOccurrences L2714–2727. The case-insensitive literal path lowercases the entire document and query, obtains indexes in those folded strings, then treats them as original-source indexes. It also uses the folded target's length as the original match length. Unicode lowercasing can change UTF-16 length; U+0130 (İ) becomes i plus a combining dot.

Independent exact-helper results, literal mode, case-insensitive, whole-word off:

| Original document | Search | Expected original range/output with replacement X | Actual candidate range/output |
| --- | --- | --- | --- |
| `İa` (İ = U+0130) | `a` | start 1, length 1; `İX` | start 2, length 1, end ch 3 (past document end); `İaX` |
| `İa` | `İ` | start 0, length 1; `Xa` | start 0, length 2; `X` — unrelated a is removed |

These results come directly from findOccurrences + buildLiteralReplacement, the exact helpers used by Replace All. Source review also shows those incorrect ranges drive navigation, All Tabs and selected Replace. The probe does not claim a real browser click was performed.

**Impact:** both the exact-coordinate and exact-output G2 requirements fail. An ASCII query can be affected simply because another character earlier in the document expands during case conversion. The emoji-only UTF-16 coordinate test does not exercise this condition.

**Required correction:** match against original text with correct original ranges, or maintain a sound mapping from the transformed text back to original offsets and match lengths. Do not use lowercased-string positions directly. Preserve/document the case-insensitive matching contract across all consumers.

**Retest:** both exact fixtures above through count, navigation, All Tabs, selected Replace and Replace All; include a hit after the expanding character on another line and a case-sensitive control. Assert original text/coordinates and unaffected prefix/suffix, not just equal counts between consumers sharing the same bug.

### G2-R02 — P1: Single Replace does not implement the declared JavaScript replacement-token contract

**Source:** expandRegexReplacement L2834–2855, called by replaceMatch L2887–2891. Replace All instead uses native src.replace at L2906–2910. The custom helper conflates out-of-range group numbers with unmatched existing groups, accepts $0 as match group zero, and leaves missing named groups literal when a named-group object exists.

For source `ab`, selecting its matched a, these independent exact-helper/native-oracle comparisons fail:

| Regex pattern | Replacement | Expected Single Replace and native Replace All | Candidate Single Replace |
| --- | --- | --- | --- |
| `(a)` | `$2` | `$2b` | `b` |
| `(a)` | `$0` | `$0b` | `ab` |
| `a` (no groups) | `$10` | `$10b` | `0b` |
| `(?<left>a)` | `$<missing>` | `b` | `$<missing>b` |

Control `(a)` with `$1` agrees (`ab`). The production paths therefore disagree only for uncovered token cases; this is not a blanket claim that ordinary captures fail.

The existing P2-06 test explicitly expects an unknown numeric token to remain literal, but exercises Replace All only, which already delegates to the native engine. P2-05 exercises valid groups through Single Replace. Neither validates the failing helper semantics.

**Required correction:** make Single Replace follow the same native JavaScript substitution semantics promised by the record, including numeric group existence vs unmatched captures, zero/leading-zero tokens, valid two-digit fallback and named-group availability. Reuse one sound substitution mechanism where possible; do not change Replace All's correct expectations to match the custom helper.

**Retest:** compare actual Single Replace and Replace All UI outputs with independently computed native expectations for missing groups, optional unmatched existing groups, $0/$00/$01, one/two-digit captures, missing named groups with and without a named-group object, $$, $&, prefix and suffix tokens. Keep valid capture, literal replacement and lookaround-context fixtures.

### G2-R03 — P1: Whole-word regex alternation is not bounded as one expression

**Source:** getSearchQuery L2747–2753 adds word-boundary strings directly around the user pattern. Pattern a|b receives a boundary only before a and only after b; each alternative lacks the other boundary.

Independent probe of the exact getSearchQuery and findOccurrences functions, with synthetic query-control boundaries:

- Document: `aX Xb`.
- Search: `a|b`; regex ON and whole-word ON, case-insensitive.
- Expected: zero whole-word matches.
- Actual: two matches, start 0 and start 4 (embedded a and b).

**Required correction:** apply whole-word boundaries to a correctly grouped full pattern without shifting user capture numbering (for example, appropriate noncapturing grouping). Preserve the declared g/gi/no-implicit-m contract.

**Retest:** both flags enabled for alternation, grouped captures and lookarounds; embedded-word exclusion, valid separate words and exact selected/All replacement output. A literal-only whole-word fixture is not sufficient for this combination.

## 4. QA evidence gaps to complete with the correction cycle

These are verification gaps, not independently reproduced additional application failures.

### Required file/HTTP coverage

The implementation record says all ordinary Phase 2 cases run on file URLs and only one core origin-matrix scenario runs on HTTP. At search spec L609, that scenario checks occurrence counts and an ampersand query with no matches; it does not exercise actual HTTP snippet highlighting, replacement, TextFX, macros, undo/bookmarks or error actions.

Handoff §7 required Phase 2 behavior coverage on both file and loopback HTTP where supported. HTTP support is already demonstrated by the suite. Expand the new-spec matrix meaningfully on both supported origins, or identify any genuinely blocked cases and their reason explicitly for gate disposition. Do not present a narrow counts/no-results control as full origin parity.

### Required candidate-to-G1 rollback exercise

Implementation record §7 asks QA to reverify a candidate-saved workspace under the restored G1 app without reseeding. The QA report credits an empty persistence-code diff and green G1 specs but records no execution of that rollback exercise. Schema compatibility is supporting evidence, not the requested test.

On an isolated same-origin HTTP workspace, let the candidate save edited tabs, preferences, macro actions and bookmarks; retain the stored raw payload; then serve/navigate the accepted G1 app on that same origin without fixture reseeding. Record reopened values and preservation. Do not substitute re-running G1 specs that seed their own fresh state.

### Meaningful operation-history and exception assertions

P2-18's TextFX undo check sorts the single-line value delta, a no-op, so it does not demonstrate undo of a changed TextFX document. Use a nontrivial transform such as sorting b/newline/a, then assert one Undo and Redo and independent tab history. Include a macro with more than one productive step before a failure, and the handoff's unexpected-exception/recording-on restoration case. Retain exact recording-state, action-list and recoverability assertions.

## 5. Credited changes and review scope

The shared occurrence architecture, safe element/text-node rendering, complete result replacement/invalidation hooks, left-to-right extended escaping, failure-signaling macro helpers, listener-driven error rows and reported bookmarked-line policy are useful changes and remain credited. The source and committed regressions support those covered behaviors.

The independent G1 acceptance at 9589f09 is not revoked. The frozen G1 app is still accepted in its documented scope. This Phase 2 candidate does not pass G2 because the new search/replacement contract has the reproduced failures above. Existing G1 tests remain unchanged and green in current CI; no new recovery/open/save finding is alleged here.

Native Windows picker/permission UI and true native OS writes, WebKit/full four-browser coverage, Phase 3 diff work, Studio Bus changes, print and architecture gates remain outside this review's validated scope. No accepted environmental limitation is relabeled as a pass.

## 6. Required next handoff

Correct G2-R01–R03 on the Phase 2 branch, add regressions for the failing cases, and complete the required evidence above. Freeze one corrected application/spec candidate; run all existing intended G1 and Phase 2 assertions plus the added cases on Chromium/Firefox with the declared origin coverage; retain current-head CI logs and exact output/coordinate evidence. Counts may grow: record actual totals rather than preserving 118 as a target.

QA/QC should distinguish its local rerun, negative controls, function probes, API-boundary tests and remote CI evidence. Keep failures/blocked cases visible. Independent re-audit then decides G2; no source fix was made by this review.

## 7. Pinned source references

- [Literal occurrence offsets](https://github.com/KupipiKuki/notepad_studio/blob/a450bcf67581d2adb0138ea123aa64bfca093476/scripts/notepad-studio.html#L2714)
- [Query whole-word wrapping](https://github.com/KupipiKuki/notepad_studio/blob/a450bcf67581d2adb0138ea123aa64bfca093476/scripts/notepad-studio.html#L2747)
- [Single replacement expansion](https://github.com/KupipiKuki/notepad_studio/blob/a450bcf67581d2adb0138ea123aa64bfca093476/scripts/notepad-studio.html#L2834)
- [Single Replace caller](https://github.com/KupipiKuki/notepad_studio/blob/a450bcf67581d2adb0138ea123aa64bfca093476/scripts/notepad-studio.html#L2872)
- [Replace All native branch](https://github.com/KupipiKuki/notepad_studio/blob/a450bcf67581d2adb0138ea123aa64bfca093476/scripts/notepad-studio.html#L2897)
- [Implementation and rollback record](https://github.com/KupipiKuki/notepad_studio/blob/a450bcf67581d2adb0138ea123aa64bfca093476/docs/remediation/Notepad_Studio_Phase2_Implementation_Record.md)
- [QA/QC report](https://github.com/KupipiKuki/notepad_studio/blob/a450bcf67581d2adb0138ea123aa64bfca093476/docs/audit/Notepad_Studio_wp_phase2_QAQC_Evidence.md)
- [Handoff requirements](https://github.com/KupipiKuki/notepad_studio/blob/a450bcf67581d2adb0138ea123aa64bfca093476/docs/Notepad_Studio_Phase2_Coder_Handoff.md)

## 8. Reproduction materials

The appendices contain exact candidate helper probes, their observed outputs and integrity checksums. Run the .cjs probes with Node. They assert the observed defects, not desired fixed behavior. Expected replacement results come from native JS replacement or fixed original-text coordinates. No fixtures expose user data, and neither probe modifies the repository or browser storage.

## Appendix — search-probe-results.json

```json
{
  "candidate": "a450bcf67581d2adb0138ea123aa64bfca093476",
  "method": "Exact candidate helpers, synthetic inputs, native JS replacement oracle; not an integrated browser run",
  "unicode": [
    {
      "src": "─░a",
      "needle": "a",
      "expectedStart": 1,
      "expectedLength": 1,
      "expectedOutput": "─░X",
      "actualHits": [
        {
          "start": 2,
          "length": 1,
          "line": 0,
          "ch": 2,
          "endCh": 3
        }
      ],
      "actualOutput": "─░aX"
    },
    {
      "src": "─░a",
      "needle": "─░",
      "expectedStart": 0,
      "expectedLength": 1,
      "expectedOutput": "Xa",
      "actualHits": [
        {
          "start": 0,
          "length": 2,
          "line": 0,
          "ch": 0,
          "endCh": 2
        }
      ],
      "actualOutput": "X"
    }
  ],
  "replacements": [
    {
      "src": "ab",
      "pattern": "(a)",
      "replacement": "$2",
      "actualSingle": "b",
      "actualReplaceAll": "$2b",
      "expectedNative": "$2b",
      "agrees": false
    },
    {
      "src": "ab",
      "pattern": "(a)",
      "replacement": "$0",
      "actualSingle": "ab",
      "actualReplaceAll": "$0b",
      "expectedNative": "$0b",
      "agrees": false
    },
    {
      "src": "ab",
      "pattern": "a",
      "replacement": "$10",
      "actualSingle": "0b",
      "actualReplaceAll": "$10b",
      "expectedNative": "$10b",
      "agrees": false
    },
    {
      "src": "ab",
      "pattern": "(?<left>a)",
      "replacement": "$<missing>",
      "actualSingle": "$<missing>b",
      "actualReplaceAll": "b",
      "expectedNative": "b",
      "agrees": false
    },
    {
      "src": "ab",
      "pattern": "(a)",
      "replacement": "$1",
      "actualSingle": "ab",
      "actualReplaceAll": "ab",
      "expectedNative": "ab",
      "agrees": true
    }
  ]
}
```

## Appendix — query-flags-results.json

```json
{
  "candidate": "a450bcf67581d2adb0138ea123aa64bfca093476",
  "method": "Exact query normalization and occurrence helpers; synthetic flag DOM; no browser integration claim",
  "text": "aX Xb",
  "search": "a|b",
  "wholeWord": true,
  "regex": true,
  "compiled": "\\ba|b\\b",
  "actual": [
    {
      "start": 0,
      "length": 1
    },
    {
      "start": 4,
      "length": 1
    }
  ],
  "expected": []
}
```

## Appendix — search-probe.cjs

```javascript
  function findOccurrences(text, query) {
    const src = String(text == null ? '' : text);
    const lines = src.split('\n');
    const lineStarts = new Array(lines.length);
    let offset = 0;
    for (let i = 0; i < lines.length; i++) {
      lineStarts[i] = offset;
      offset += lines[i].length + 1;
    }

    function toPos(index) {
      let lo = 0, hi = lines.length - 1;
      while (lo < hi) {
        const mid = (lo + hi + 1) >> 1;
        if (lineStarts[mid] <= index) lo = mid; else hi = mid - 1;
      }
      return { line: lo, ch: index - lineStarts[lo] };
    }

    const occurrences = [];
    if (!query || query.type === 'invalid') return occurrences;

    if (query.type === 'regex') {
      const re = new RegExp(query.re.source, query.re.flags.indexOf('g') !== -1 ? query.re.flags : query.re.flags + 'g');
      const matches = src.matchAll(re);
      for (const m of matches) {
        const from = toPos(m.index);
        const to = toPos(m.index + m[0].length);
        occurrences.push({
          start: m.index, length: m[0].length, match: m,
          line: from.line, ch: from.ch, endLine: to.line, endCh: to.ch,
          text: lines[from.line] || ''
        });
      }
    } else {
      const needle = String(query.needle);
      const hay = query.caseFold ? src.toLowerCase() : src;
      const target = query.caseFold ? needle.toLowerCase() : needle;
      if (target.length) {
        let idx = hay.indexOf(target);
        while (idx !== -1) {
          const from = toPos(idx);
          const to = toPos(idx + target.length);
          occurrences.push({
            start: idx, length: target.length, match: null,
            line: from.line, ch: from.ch, endLine: to.line, endCh: to.ch,
            text: lines[from.line] || ''
          });
          idx = hay.indexOf(target, idx + target.length);
        }
      }
    }
    return occurrences;
  }
  function expandRegexReplacement(occ, src, replacement) {
    return String(replacement).replace(/\$(\$|&|`|'|<[^>]*>|\d{1,2})/g, function(all, tok) {
      if (tok === '$') return '$';
      if (tok === '&') return occ.match[0];
      if (tok === '`') return src.slice(0, occ.start);
      if (tok === "'") return src.slice(occ.start + occ.length);
      if (tok.charAt(0) === '<') {
        const name = tok.slice(1, -1);
        if (occ.match.groups && Object.prototype.hasOwnProperty.call(occ.match.groups, name)) {
          const g = occ.match.groups[name];
          return g === undefined ? '' : g;
        }
        return all; // no such named group: kept literal, per JS semantics
      }
      if (tok.length === 2 && occ.match[parseInt(tok, 10)] === undefined) {
        // $10 with no group 10: JS falls back to group 1 plus a literal '0'
        const g1 = occ.match[parseInt(tok.charAt(0), 10)];
        return (g1 === undefined ? '' : g1) + tok.charAt(1);
      }
      const g = occ.match[parseInt(tok, 10)];
      return g === undefined ? '' : g;
    });
  }
  function buildLiteralReplacement(src, occurrences, replaceText) {
    // One pass over the immutable snapshot; inserted text is never searched
    // again (P08: replacing 'a' with 'aa' on 'a' is exactly one replacement).
    let out = '';
    let last = 0;
    occurrences.forEach(function(o) {
      out += src.slice(last, o.start);
      out += replaceText;
      last = o.start + o.length;
    });
    out += src.slice(last);
    return out;
  }

const assert=require('node:assert/strict');
const unicode=[
 {src:'\u0130a',needle:'a',expectedStart:1,expectedLength:1,expectedOutput:'\u0130X'},
 {src:'\u0130a',needle:'\u0130',expectedStart:0,expectedLength:1,expectedOutput:'Xa'}
].map(c=>{
 const hits=findOccurrences(c.src,{type:'literal',needle:c.needle,caseFold:true});
 const output=buildLiteralReplacement(c.src,hits,'X');
 return {...c,actualHits:hits.map(o=>({start:o.start,length:o.length,line:o.line,ch:o.ch,endCh:o.endCh})),actualOutput:output};
});
const replacements=[
 {src:'ab',pattern:'(a)',replacement:'$2'},
 {src:'ab',pattern:'(a)',replacement:'$0'},
 {src:'ab',pattern:'a',replacement:'$10'},
 {src:'ab',pattern:'(?<left>a)',replacement:'$<missing>'},
 {src:'ab',pattern:'(a)',replacement:'$1'}
].map(c=>{
 const q={type:'regex',re:new RegExp(c.pattern,'g'),literalReplacement:false};
 const occ=findOccurrences(c.src,q)[0];
 const expanded=expandRegexReplacement(occ,c.src,c.replacement);
 const actualSingle=c.src.slice(0,occ.start)+expanded+c.src.slice(occ.start+occ.length);
 const expectedNative=c.src.replace(new RegExp(c.pattern,'g'),c.replacement);
 return {...c,actualSingle,actualReplaceAll:expectedNative,expectedNative,agrees:actualSingle===expectedNative};
});
assert.equal(unicode[0].actualOutput,'\u0130aX');
assert.equal(unicode[1].actualOutput,'X');
assert.ok(replacements.slice(0,4).every(c=>!c.agrees));
assert.equal(replacements[4].agrees,true);
console.log(JSON.stringify({candidate:'a450bcf67581d2adb0138ea123aa64bfca093476',method:'Exact candidate helpers, synthetic inputs, native JS replacement oracle; not an integrated browser run',unicode,replacements},null,2));


```

## Appendix — query-flags-probe.cjs

```javascript
  function getSearchQuery() {
    let text = document.getElementById('frFindInput').value;
    if (!text) return null;

    const isCase = document.getElementById('frCaseBtn').classList.contains('active');
    const isWord = document.getElementById('frWordBtn').classList.contains('active');
    const isExt = document.getElementById('frExtBtn').classList.contains('active');
    const isRegex = document.getElementById('frRegexBtn').classList.contains('active');

    if (isExt && !isRegex) {
      text = parseExtendedEscapes(text);
    }

    if (isRegex) {
      try {
        let pattern = text;
        if (isWord) pattern = '\\b' + pattern + '\\b';
        // P08 contract: g for all occurrences, i for case folding; no implicit
        // multiline flag — patterns can still express multiline matches via \n.
        return { type: 'regex', re: new RegExp(pattern, isCase ? 'g' : 'gi'), literalReplacement: false };
      } catch (e) {
        logError('Regex', e.message, text);
        return { type: 'invalid', message: e.message };
      }
    }
    if (isWord) {
      const escaped = escapeRegExp(text);
      // Internal regex for whole-word occurrence semantics only; replacement
      // text stays literal (P08: no accidental regex $-expansion).
      return { type: 'regex', re: new RegExp('\\b' + escaped + '\\b', isCase ? 'g' : 'gi'), literalReplacement: true };
    }
    return { type: 'literal', needle: text, caseFold: !isCase };
  }
  function parseExtendedEscapes(str) {
    let out = '';
    for (let i = 0; i < str.length; i++) {
      const c = str.charAt(i);
      if (c === '\\' && i + 1 < str.length) {
        const n = str.charAt(i + 1);
        if (n === 'n') { out += '\n'; i++; continue; }
        if (n === 'r') { out += '\r'; i++; continue; }
        if (n === 't') { out += '\t'; i++; continue; }
        if (n === '0') { out += '\0'; i++; continue; }
        if (n === '\\') { out += '\\'; i++; continue; }
      }
      out += c;
    }
    return out;
  }
  function escapeRegExp(str) {
    return str.replace(/[-\/\\^$*+?.()|[\]{}]/g, '\\$&');
  }
  function findOccurrences(text, query) {
    const src = String(text == null ? '' : text);
    const lines = src.split('\n');
    const lineStarts = new Array(lines.length);
    let offset = 0;
    for (let i = 0; i < lines.length; i++) {
      lineStarts[i] = offset;
      offset += lines[i].length + 1;
    }

    function toPos(index) {
      let lo = 0, hi = lines.length - 1;
      while (lo < hi) {
        const mid = (lo + hi + 1) >> 1;
        if (lineStarts[mid] <= index) lo = mid; else hi = mid - 1;
      }
      return { line: lo, ch: index - lineStarts[lo] };
    }

    const occurrences = [];
    if (!query || query.type === 'invalid') return occurrences;

    if (query.type === 'regex') {
      const re = new RegExp(query.re.source, query.re.flags.indexOf('g') !== -1 ? query.re.flags : query.re.flags + 'g');
      const matches = src.matchAll(re);
      for (const m of matches) {
        const from = toPos(m.index);
        const to = toPos(m.index + m[0].length);
        occurrences.push({
          start: m.index, length: m[0].length, match: m,
          line: from.line, ch: from.ch, endLine: to.line, endCh: to.ch,
          text: lines[from.line] || ''
        });
      }
    } else {
      const needle = String(query.needle);
      const hay = query.caseFold ? src.toLowerCase() : src;
      const target = query.caseFold ? needle.toLowerCase() : needle;
      if (target.length) {
        let idx = hay.indexOf(target);
        while (idx !== -1) {
          const from = toPos(idx);
          const to = toPos(idx + target.length);
          occurrences.push({
            start: idx, length: target.length, match: null,
            line: from.line, ch: from.ch, endLine: to.line, endCh: to.ch,
            text: lines[from.line] || ''
          });
          idx = hay.indexOf(target, idx + target.length);
        }
      }
    }
    return occurrences;
  }

const assert=require('node:assert/strict');
const document={getElementById:id=>({value:id==='frFindInput'?'a|b':'',classList:{contains:()=>id==='frWordBtn'||id==='frRegexBtn'}})};
const logError=()=>{};
const query=getSearchQuery();
const text='aX Xb';
const actual=findOccurrences(text,query).map(o=>({start:o.start,length:o.length}));
const expected=[...text.matchAll(/\b(?:a|b)\b/gi)].map(m=>({start:m.index,length:m[0].length}));
assert.equal(actual.length,2);assert.equal(expected.length,0);
console.log(JSON.stringify({candidate:'a450bcf67581d2adb0138ea123aa64bfca093476',method:'Exact query normalization and occurrence helpers; synthetic flag DOM; no browser integration claim',text,search:'a|b',wholeWord:true,regex:true,compiled:query.re.source,actual,expected},null,2));


```

## Appendix — Evidence checksums

```json
[
  {
    "name": "search-probe.cjs",
    "bytes": 5096,
    "sha256": "47251e63f739f1c71b2bee78bc16d86a1522fb041b8c6ad8eff25fd9df4496f1"
  },
  {
    "name": "query-flags-probe.cjs",
    "bytes": 4777,
    "sha256": "c43cadcb06d2cadd3239dd72da2e4fd5dbc70044007528425051f2fc8e7e0b80"
  },
  {
    "name": "search-probe-results.json",
    "bytes": 1977,
    "sha256": "d7afdd860dd7f6d4e9428bc3bcde669db74d695415ea0793978a5a5617a67164"
  },
  {
    "name": "query-flags-results.json",
    "bytes": 433,
    "sha256": "79808685b6fef014a68b9e04f6e07b852e68c87cc71c12db69b9ab7aaaf41482"
  }
]
```
