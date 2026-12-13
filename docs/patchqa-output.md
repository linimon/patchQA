# Interpreting patchQA output, and the 2026 run in numbers

<!-- DRAFT v2 (2026-12) by GenericRikka, docs-from-runs branch.
     Not yet proposed as a PR. Sources: doit.2026.all.out (run of
     2026-11-16), blocklist (repo copy + 20260627 snapshot), hands-on
     reproduction logs 2026-12, bugmeister guidance.
     v2: verdict-vs-truth distinction, cohort-relative phrasing,
     evidence tags, reproduction runbook. -->

## What patchQA does

`testPatchQA.py` queries Bugzilla for open PRs that carry patch
attachments; `doOneBugReport` then fetches the newest attachment of
each and checks whether it applies to the current tree. The working
invocation is recorded on the first line of the 2026 run output:

    ./testPatchQA.py "bugParms = &f1=attachments.ispatch&v1=1&f2=creation_ts&o1=equals&o2=greaterthaneq&v2=2026-01-01&f3=creation_ts&o3=lessthan&v3=2027-01-01&query_format=advanced&resolution=---"

## Reported verdicts over time

All figures in this section are **tool-reported verdicts**, not
independently verified outcomes (see "Reported vs. verified" below).

| run      | scope                                              | examined | reported applied | reported share |
|----------|----------------------------------------------------|----------|------------------|----------------|
| 20250218 | PRs since 2024-01-01 with patches, except In Progress | 766  | 600              | 90.2% (as written in README; methodology unclear, see note) |
| 20261116 | PRs created 2026 with patches, any open resolution | 1051 | 983              | 93.5% |

Note on the 2025 row: the README's "766/(600-91) implies 90.2%" does
not reproduce arithmetically: 600/766 = 78.3%, 600/(766-91) = 88.9%.
The historical numbers are preserved as recorded; the denominator is
unclear pending maintainer clarification.

2026 cohort breakdown of the 1051: reported applied 983 (93.5%),
reported did not apply 48 (4.6%), no valid patches found 13 (1.2%),
unable to reason 7 (0.7%). The two runs used different scopes (the 2026
query does not exclude In Progress and covers 2026-01-01 onward), so
treat them as a series, not a like-for-like comparison.

### Reported vs. verified

The 93.5% figure measures the share of positive *verdicts*, not the
accuracy of the algorithm. Verified counterexample: PR 301399 was
reported "patch did not apply" while in fact it had partially applied
(and applies fully by hand with `patch -p1`). Conversely, "patch
applied" can hide one or two lines of drift (known limitation). Treat
"reported applied" as an upper bound on clean applicability, not as
ground truth.

## Output decoder

Evidence tags: **[Observed]** = independently reproduced, PRs cited;
**[Guidance]** = maintainer guidance, consistent with observations;
**[Suspected]** = consistent with observations, not comprehensively
verified.

- **"premature end of source file ... at hunk N"** (patch_ng ERROR)
  [Guidance]: usually just means "patch did not apply". The patch
  itself is often fine; common causes are drift, an older-version
  target, or a stray `.orig` file in the local tree.
- **"unable to reason about patches: [Errno 2] No such file or
  directory ..."** [Guidance]: the algorithm is confused by a *new* file
  being added (or an old one deleted). Usually a false positive.
- **"source/target file does not exist" naming a `.orig` path**
  [Guidance]: a `make makepatch`-style diff; applies once applied
  manually or after removing the `.orig` string from the patchfile.
  [Suspected]: removing `.orig` is not universally safe; verify by hand.
- **"no valid patches were found."** [Guidance]: often context diffs
  rather than `git diff` output.
- **"patch did not apply."** [Observed]: ambiguous; cannot distinguish
  can't-locate, can't-hunk, or partial application. 301399 was reported
  this way while partially applying.
- **Sibling-directory diffs** (e.g. `foo.orig/` vs `foo/`, no
  category prefix) [Observed]: locate failure; apply clean by hand
  from the correct root. Verified: 301412 and 301413 apply with
  `patch -p0` from `cad/`.

## The blocklist

- Purpose: a skip-list so known-failing PRs are not rescanned.
  Intended to block, but not yet enforced.
- Format: `PR#<TAB>note`, reverse order (newest first); `#`-prefixed
  entries are kept as historical notes.
- Doubles as a working ledger with per-PR communication notes.
- Vocabulary actually used (20260627 snapshot): premature EOF 83,
  makepatch 66, ENOEXIST 42, sent-email 24, mix-of-src-and-ports
  15, controversy 9, needs-rebase 9, plus free-text notes.

## Known limitations

- "patch did not apply" conflates three situations; silent partial
  application has been observed [Observed: 301399].
- "patch applied" does not prove correctness: one or two lines of
  drift go unnoticed [Guidance].
- Sibling-dir and extracted-dir patches locate the wrong root or
  none at all [Observed: 301412, 301413].
- Raw query strings crash (JSON "Expecting value" error) [Observed].
- Patches touching both src/ and ports/ (exp-run style) are not
  handled [Guidance].

## Reproducing and investigating a verdict

1. Record the attachment ID and its checksum.
2. Record the source/ports tree revision used.
3. Identify the expected patch root.
4. Test against a clean, isolated working tree.
5. Record whether all hunks applied.
6. Compare the manual result with the patchQA verdict.
7. Preserve any discrepancy as a regression case.

## On the diminishing-returns question

The README asks whether it is easier to ask committers to edit
patches themselves than to keep tweaking the code. The 2026 cohort
gives the per-class picture:

| failure class                    | suggested intervention                     | evidence |
|----------------------------------|--------------------------------------------|----------|
| incorrect patch root             | improve path resolution                    | Observed (301412/301413) |
| new/deleted-file confusion       | improve patch interpretation               | Guidance |
| unsupported diff format          | detect, report, or support the format      | Guidance |
| partial application              | isolated, atomic patch attempts            | Observed (301399) |
| genuine source drift             | human review                               | Guidance |

The 2026 cohort contains 68 non-success verdicts. If a substantial
proportion can be classified automatically, the remaining manual
review workload for this cohort could be reduced to tens of PRs.

## Submitting patches the tool can check

- Use `git diff` output, not context diffs.
- For ports: generate files/ patches with `make makepatch`
  (Porter's Handbook, slow-porting).
- `git format-patch` carries the commit metadata needed for
  attribution when a fix is relayed onward.

## Proposed next step (for discussion)

A three-way verdict per PR — applies / does not apply / uncertain —
with the uncertain bucket small enough for human review would make
the output directly usable for triage, and could seed the poudriere
CI spec requested in the Bugmeister ActionItems. In the 2026 cohort
the uncertain bucket would be on the order of tens of PRs, not
hundreds.
