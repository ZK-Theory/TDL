# Weekly Research-System Review: Resolution Packet

**Review date:** 2026-12-01. The scheduled `weekly-system-review` task ran on time (Tuesday).

**Canonical source:** `C:\Users\steph\.claude\skill-observations\log.md`. After this review it holds 338 entries, 32 of
them OPEN (OPEN, ESCALATED or PARTIALLY, per the lint).

**Scope:** every OPEN observation in the shared log, across the five trees named by the 2026-09-25 and 2026-10-02 owner
decisions: TDL, MathUni, the Counting Lives vault, codex_workflow and zktheoryweb. The other four were read only.
zktheoryweb merged PR 56 on 2026-11-25, which archived its reporting business (Group J). MathUni has no commit since
2026-11-24. Counting Lives and codex_workflow have no file changed since then. **One tree outside the five appears in
the log:** zk-lean (`C:\Users\steph\zk-lean`), with two OPEN entries. That is a scope finding (Group N).

**Decision owner:** Stephen

**Operating rule (unchanged since 2026-08-09):** approval authorizes a bounded verify-then-fix campaign on a reviewed
branch. It does not authorize direct changes to `main`, silent gate weakening, or acceptance without the named
controls.

> **The headline: the last two packets merged with no decision recorded.** #438 merged on 2026-11-25 and #452 on
> 2026-11-26. No box is ticked in either, and neither the PR threads nor `03-decisions-and-open-questions.md` holds a
> ruling. Their applied skill edits reached `main` that way, which settles what Group M was raised for, but the 13
> groups' decisions have no record, so this packet carries them again. Earlier packets were decided in one line each:
> you approved the 2026-11-03 packet as recommended on 2026-11-08, and on 2026-11-10 you asked for that week's groups
> to be resolved. **One line on this PR does the same job.**
>
> **One item is approved and waits on you, not on a decision.** B1, adding `suite-verdict` to ruleset 20822054, was
> approved with the 2026-11-03 packet on 2026-11-08. The last two packets asked for it again as a decision. They
> should not have; this one lists it as your action (Group B).
>
> **New this week:**
> - The writer-lock flake turned the nightly red on 2026-11-25. That is three lanes in 15 days: the queue, a PR run and
>   now a nightly (Group C).
> - zktheoryweb retired its snapshot system. That closes two entries and leaves one owner check of a Netlify store
>   (Group J).
> - zk-lean is a sixth tree. Cross-checking its gate entries against TDL found the same audit hole, latent, in TDL's
>   own Lean acceptor (Group N).

**What this review changed.**
- **Record (observation log):**
  - **Closed 2 entries** on verified evidence: zktheoryweb PR 56 deleted what each one governed (table below).
  - **Added 10 dated Progress notes** to carried entries.
  - **Logged 4 observations:** three OPEN (the zk-lean scope finding and the TDL Lean acceptor, both Group N, and the
    B1 miss, Group M) and one SKILL-lane entry, applied in this PR and ACTIONED.
  - **Archived 5 entries** to `archive/log-2026-12-01.md`: the four skill edits applied in #438 and #452, now on `main`,
    and the shallow-checkout entry closed on 2026-11-24.
- **Repo skill (applied in this PR, SKILL lane):** `lean-proof` 1.1.0. Step 3 of "Loop-and-verify" now says to give
  each theorem its fully qualified name and count one axiom line per name, because an error line means the theorem was
  never audited. Mirrored to `.claude/skills/` by `tools/sync_agent_skills.py`; `--check` reports every skill IDENTICAL
  and `pack pins: 12 checked, 0 drifted`.
- **Not changed:** research-observer, the scheduled task, anything on the GATE, INVARIANT or PROCESS lanes, and
  nothing in the other trees. Everything below is a recommendation.

The pre-review log is at `~/.claude/skill-updates/2026-12-01/log/log.md.before`, and the logs before the second and third
edits are `log.md.before-2` and `log.md.before-3` beside it.

## Where the last two packets stand

Re-resolved against `origin/main` (`b25dd011`). Five PRs merged since 2026-11-24 (#438, #449, #451, #452, #453), all
documents or skill text. No code under `research_system/`, `tools/`, `.claude/hooks/` or `.githooks/` changed.

| Group | State now |
|---|---|
| A. Cancelled contexts, bypass reason line | Carried. 1 bypass this week (#452); no stale `merge-admission` context |
| B. Suite lane not required | **Approved 2026-11-08; your ruleset edit is not made.** S8 (fold the twin) still a decision |
| C. Writer-lock release | Carried, and recurred on the 2026-11-25 nightly |
| D. W9 census and read paths | Carried. No W9 code merged; the WP9.5 code handover (#453) has no PR yet |
| E. Worktree setup | Carried. No recurrence seen |
| F. Claim discipline, round 3 | Carried. No design note revised |
| G. Fail-opens and other shells | Carried. No fail-open receipt this week |
| H. Commits that reach no PR | Carried. No recurrence |
| I. zktheoryweb map | **Closed.** PR 56 deleted the map and the rule |
| J. zktheoryweb deploy and retire checks | J1 **closed** (no edge function left). J2 is now a one-off check of the store |
| K. Design-note review loop | Carried. K2 happened again in practice |
| L. Two guards that pass without covering | Carried. Unchanged |
| M. Applied edits wait on decisions | Control met by merging; the decisions are what is now unrecorded |
| Four skill edits from #438 and #452 | On `main`; their entries archived |

## How to use this packet

Reply on this PR with one line: "approve as recommended", or group letters with a choice each. Ticked boxes work too.
An approved group first re-resolves each of its observations against current `main`. If one is already compliant or
superseded, the campaign records the evidence and closes it. If it is still valid, it builds the named mechanism with
its negative control. A merge with no reply records nothing, and the next review carries the groups again (Group M
proposes what happens after that).

Groups A, D to H, K and L are unchanged proposals. They are summarized here with this week's evidence, and their full
text, with every control, is in the 2026-11-24 packet (`docs/plans/strategy/system-review-2026-11-24-decision-report.md`,
on `main`). Groups B, C, J, M and N changed and are written out in full.

## Decision summary

"Packets" counts the reviews that have carried the group, this one included.

| Group | OPEN | Packets | Recommended resolution | Decision |
|---|---:|---:|---|---|
| A. Stale cancelled contexts and the bypass reason line | 2 | 3 | A4 check-runs helper; keep the reason line with a `wip` short form | `[ ]` approve A4, rule on A5 · `[ ]` A5 only · `[ ]` defer · `[ ]` decline |
| B. The suite lane is not required | 2 | 10 | **Your action:** the B1 ruleset edit (approved). Decision: fold the twin entry (S8) | `[ ]` B1 done · `[ ]` withdraw B1 · and S8: `[ ]` approve · `[ ]` decline |
| C. The writer-lock release raises after its work is done | 2 | 4 | C1 defect task with a forced two-writer test; C2 flake-verdict line | `[ ]` approve C1+C2 · `[ ]` C2 only · `[ ]` defer · `[ ]` decline |
| D. W9 census and read-path coverage | 4 | 3 | D1, D2, D4; your ruling on D3 | `[ ]` approve D1–D4 · `[ ]` some (name which) · `[ ]` defer · `[ ]` decline |
| E. Session and worktree setup that no one runs | 4 | 3 | One SessionStart line (E1, E3) and a pre-commit refusal (E2) | `[ ]` approve E1–E3 · `[ ]` E1+E3 only · `[ ]` defer · `[ ]` decline |
| F. Design-note claim discipline, round 3 | 3 | 3 | Two checklist entries; a template line for selector scripts | `[ ]` approve F1–F3 · `[ ]` F1+F2 only · `[ ]` defer · `[ ]` decline |
| G. Agent guards: fail-opens and other shells | 2 | 3 | Keep each fail-open's cause; widen the matchers to the MCP shells | `[ ]` approve G1+G2 · `[ ]` G2 only · `[ ]` defer · `[ ]` decline |
| H. Commits that reach no PR | 2 | 3 | A pre-push refusal; "pending by content" in the register lint; your ruling on H3 | `[ ]` approve H1–H3 · `[ ]` H1+H2 only · `[ ]` defer · `[ ]` decline |
| J. zktheoryweb: counts the archive left behind | 1 | 2 | J3: delete the `snapshot-opens` store once, then close | `[ ]` J3 done · `[ ]` defer · `[ ]` decline (keep the counts) |
| K. The design-note review loop | 2 | 2 | K1–K3; K2 is already practice | `[ ]` approve K1–K3 · `[ ]` some (name which) · `[ ]` defer · `[ ]` decline |
| L. Two guards that pass without covering | 2 | 2 | Widen the notation pattern (L1); put handovers under the readiness guard (L2(a)) | `[ ]` L1 + L2(a) · `[ ]` L1 + L2(b) · `[ ]` defer · `[ ]` decline |
| M. How a packet's decisions get recorded and read back | 2 | 2 | M2 (merge as record, decide by a one-line reply), M3 (park after three packets), M4 (a Decision field the lint reads) | `[ ]` approve M2–M4 · `[ ]` M2+M4 only · `[ ]` M1 · `[ ]` defer |
| N. zk-lean, a sixth tree, and two Lean acceptors | 4 | 1 | N1(a) add zk-lean to the scope; N2 in zk-lean; N3(a) fix TDL's acceptor | `[ ]` N1(a)+N2+N3(a) · `[ ]` N1(b)+N3(a) · `[ ]` N3(b) instead of N3(a) · `[ ]` defer |
| This review's 3 closures | — | — | Keep them closed | `[ ]` keep · `[ ]` reopen (name which) |
| The `lean-proof` edit | — | — | Merge it with this PR | `[ ]` keep · `[ ]` revert |

Total: 2 + 2 + 2 + 4 + 4 + 3 + 2 + 2 + 1 + 2 + 2 + 2 + 4 = **32**.

---

## A — Stale cancelled contexts and the bypass reason line (2, carried)

`2026-11-17-cancelled-required-check-run-keeps-prs-out-of-the-queue`,
`2026-11-13-gh-pr-checks-rollup-misstates-a-rerun-check`.

**Defect.** A cancelled `merge-admission` run leaves a CANCELLED context that `gh pr checks` prints as `fail`.
CONVENTIONS (2026-11-08) asks each bypass to state its reason, and none has.

**This week.** `tools/check_bypass_merges.py --days 7` reports 1 bypassed update to `main` (#452, 2026-11-26) with 6
problems: no reason line, and 5 required checks that finished green 1 to 10 minutes after the merge. #438 went through
the merge queue. The only cancelled context on #452's head is CodeRabbit's. Reported as counts, per your statement of
2026-11-21.

**Proposed action (unchanged).** A4: a `tools/` command that prints every run of each check name on a head, with event
and conclusion, for Evidence lines to cite. A5, your call: keep the reason line with `Bypass reason: wip` as a short
form, drop it for owner bypasses, or leave it as written. (A2 was declined on 2026-11-21.)

**Controls.** A4 on `d8cb0514` lists three `merge-admission` runs, two cancelled and one success. A5 (if kept): the
audit accepts `Bypass reason: wip` and still reports a bypass with no line.

**Recommended decision:** approve A4, and keep the line with the `wip` short form.

**Decision:** `[ ]` approve A4, rule on A5 · `[ ]` A5 only · `[ ]` defer · `[ ]` decline

---

## B — The suite lane is not required (2): approved, waiting on your edit

`2026-10-02-full-suite-red-on-main-unseen`, `2026-10-03-shared-seam-change-merged-without-its-dependents`.

**Defect.** `suite-verdict` is not a required check, so a queue entry can merge with the suite red.

**Decision record.** You approved the 2026-11-03 packet (#412) as recommended on 2026-11-08. Its Group A1 was this
ruleset edit, recorded then as "Stephen's own edit". The 2026-11-17 and 2026-11-24 packets put it to you again as
"approve B1". That was wrong: the review restated a decided item as pending, which the skill's step 1 says to check
for. This packet lists it as your action, and logs the miss in Group M
(`2026-12-01-packets-asked-an-approved-limb-again-as-a-decision`).

**This week.**
- Ruleset 20822054 is unchanged. It was last updated on 2026-09-11, and its required contexts are
  `contract-and-session-currency`, `require-active-currency-workflow`, `merge-admission` and `admission-controls`.
- The nightly was red once, on 2026-11-25 (the writer-lock flake, Group C), and green from 2026-11-26 to 2026-11-30.
- #438's `merge_group` suite run passed before it merged.

**Your action (B1).** In the repository's Settings, open Rules, then Rulesets, then ruleset 20822054. Under "Require
status checks to pass", add `suite-verdict` and save. Readback:

```powershell
gh api repos/ZK-Theory/TDL/rulesets/20822054 --jq '[.rules[].parameters.required_status_checks[]?.context]'
```

**Sequencing.** With the writer-lock flake unfixed, a required `suite-verdict` will sometimes eject a queue entry whose
affected tests include the T2 runtime tests. Group C1 removes the cause. Doing B1 with or after C1 avoids the ejections;
doing it now makes them visible.

**Still a decision (S8).** Close the twin entry, `2026-10-03-shared-seam-change-merged-without-its-dependents`, into
the full-suite entry. Its PR-time selection has been live since #329, and every Progress note since 2026-11-03 says
"closes with the full-suite entry".

**Controls.** B1: the readback lists `suite-verdict`, and the next queue entry reports it as required.

**Recommended:** make the edit when C1 lands (or now, if you would rather see the ejections), and approve S8.

**Decision:** `[ ]` B1 done · `[ ]` withdraw B1 · and S8: `[ ]` approve · `[ ]` decline

---

## C — The writer-lock release raises after its work is done (2): recurred

`2026-11-10-nightly-writer-lock-flake-closes-its-own-issue-untriaged`,
`2026-11-10-flake-verdicts-need-in-process-repeats-on-both-trees`.

**Defect.** The releaser in `research_system/store/anchor.py` (lines 1727 to 1731) re-checks the lock's name after
deleting its own file, and raises `ConflictError("writer lock name was replaced during exact generation deletion")` when
a contender has already taken the name. The locked work has finished by then, so a successful operation is reported as a
conflict. In-process repeats reproduced it at 1 in 600 on one head and 3 in 600 on its base (2026-11-17).

**This week: a third lane in 15 days.**
- The 2026-11-25 nightly (run 45590604212, shard 8, at `1d3c80fb`) failed
  `test_t2_authority_lock_domain_wins_before_revocation[IssueCostGrant]` with that error. The 2026-11-24 nightly had
  passed at the same commit.
- Earlier hits: a queue entry on 2026-11-10 (#422) and #439's PR run on 2026-11-20.
- Issue #454 opened at 12:13Z. The nightly's issue policy (#425) closed it on the next green night, 2026-11-26, with
  one comment: "Green again at 35c69b97". That commit changed only skill text and a review packet. No one triaged it.
- The policy did what it was built to do. It keeps an issue open when its 14-day window holds two red nightlies, and
  this window held one. It counts nightly issues only, so the queue and PR hits are invisible to it.
- `anchor.py` is unchanged on `main`.

**Proposed action (unchanged).**
- **C1.** A defect task (`tda-diagnosing-computational-defects`): force the order with two writers in one process on
  Windows, then fix the release check. It goes through the queue with the affected-test selection.
- **C2.** A flake-verdict line in `tda-diagnosing-computational-defects`: a "flake" verdict on a red required check
  cites in-process repeats on the head and on the base, with counts.

The issue policy needs no change if C1 lands, since the cause goes. If C1 is deferred, a cheaper stopgap is to let the
policy count the error message across lanes. This packet does not propose that.

**Controls.** C1: the forced order reproduces the `ConflictError` on current `main`; after the fix, the same test shows
the first writer releasing cleanly and the second writer's lock intact. C2: the next flake verdict carries both counts.

**Recommended decision:** approve C1 and C2. C1 also clears the way for B1.

**Decision:** `[ ]` approve C1+C2 · `[ ]` C2 only · `[ ]` defer · `[ ]` decline

---

## D — W9 census and read-path coverage (4, carried)

`2026-11-11-review-census-probed-only-the-named-evasions`, `2026-11-11-ars-legacy-show-failed-on-every-proposal-since-wp9-3-1`,
`2026-11-10-fallback-to-no-check-on-load-failure`, `2026-11-10-scope-item-missing-with-no-record-entry`.

**Defect.**
- The runtime census follows `ImportFrom` aliases and plain `Assign` only.
- No test runs every `ars legacy` read command.
- An unreadable foundation file skips the binding check.
- No check holds a package record to its split list.

**This week.** Unchanged. No W9 code has merged since WP9.4-2. The WP9.5 code handover (#453, 2026-11-24) has no PR yet,
so D2's test would land before or with it.

**Proposed action (unchanged).** D1: reuse the service census's name-binding resolver. D2: one read-only CLI test over
every `ars legacy` read command. D3: your ruling on the foundation skip (a control, or a known limit). D4: defer the
scope lint to the Gate 7+ intake list with a new row.

**Controls.** D1: `AnnAssign`, walrus and call-time `partial` fixtures, each failing today. D2: a reducer that stores a
datetime fails it.

**Recommended decision:** approve D1, D2 and D4, and rule on D3.

**Decision:** `[ ]` approve D1–D4 · `[ ]` some (name which) · `[ ]` defer · `[ ]` decline

---

## E — Session and worktree setup that no one runs (4, carried)

`2026-11-11-app-worktree-runs-the-main-checkouts-hooks-until-the-gate-is-run`,
`2026-11-11-fresh-worktree-uv-sync-omits-pytest`, `2026-11-13-fresh-worktree-pytest-absence-recurred`,
`2026-11-19-vault-bound-session-ran-in-a-cloud-container`.

**Defect.** A session finds out only when it needs them that its `core.hooksPath` resolves into another checkout, that
its venv lacks pytest, or that the vault and the `results/` inputs are absent.

**This week.** No recurrence seen; no worktree session besides this review's ran. This review provisioned its worktree
with `uv sync --locked --all-extras` (with `TEMP` redirected), checked that pytest and yaml import, and ran
`install-git-hooks.py`, by hand. Nothing checks any of the four conditions.

**Proposed action (unchanged).** E1: the SessionStart check (`tools/hook_currency.py`) reports an outside hooksPath or a
venv without pytest. E2: `.githooks/pre-commit` refuses when the resolved hook directory is outside the worktree. E3:
the same SessionStart line reports a missing vault path or missing `results/` inputs.

**Controls.** Fixture worktrees for each condition are reported, and a provisioned one is quiet; E2's absolute-hooksPath
fixture's commit is refused.

**Recommended decision:** approve E1 to E3.

**Decision:** `[ ]` approve E1–E3 · `[ ]` E1+E3 only · `[ ]` defer · `[ ]` decline

---

## F — Design-note claim discipline, round 3 (3, carried)

`2026-11-11-note-claimed-a-tool-prints-what-its-inputs-cannot-determine`,
`2026-11-13-review-summary-list-dropped-a-reading-its-own-table-marks`,
`2026-11-16-extractor-rule-specified-twice-without-a-run-on-the-governed-files`.

**Defect.** Three lessons from the WP9.3 and WP9.4 notes have no text on `main`: an output claim not checked against the
tool's inputs, a summary list that dropped a table row, and an extractor rule never run on the governed files.

**This week.** No design note was revised. The claims checklist on `main` now holds the two entries applied in #452
("Prescribed corrections", "Elided quotations"); F1 would sit beside them.

**Proposed action (unchanged).** F1: checklist entry "Output claims". F2: generate the "For Stephen" register-lines list
from the readings table, or state that the two were compared. F3: a design-note template line requiring a selector
section to link its script and census output.

**Controls.** F1 and F2 are text, evidenced by the next design-note review. F3: revision 2 of the WP9.4 note fails the
template line.

**Recommended decision:** approve F1 to F3.

**Decision:** `[ ]` approve F1–F3 · `[ ]` F1+F2 only · `[ ]` defer · `[ ]` decline

---

## G — Agent guards: fail-opens and other shells (2, carried)

`2026-11-17-commit-state-guard-fails-open-and-discards-the-cause`,
`2026-11-17-shell-guards-do-not-match-the-mcp-shell-tools`.

**Defect.** `commit-state-guard` fails open now and then, and its launcher discards the cause. Both git-safety guards
match `Bash|PowerShell` only, so the MCP shell tools reach git unguarded.

**This week.** No `FAILOPEN` receipt since 2026-11-21T14:43Z: read with `grep -a`, the main checkout's log holds 1,353
receipts from 2026-11-24 on, and no worktree log has one. The quiet week says nothing about the cause, which is still
not kept. The matchers (`.claude/settings.json` lines 36 and 83) are unchanged.

**Proposed action (unchanged).** G1: the launcher records the exception's last line, and the weekly review tallies
fail-opens per hook. G2: widen both matchers to the MCP shell tools, or deny git and gh through those tools.

**Controls.** G1: a payload that makes the Python raise records its exception type. G2: an
`mcp__terminal__run_in_terminal` payload carrying `git commit --no-verify` is denied, and the Bash form still is.

**Recommended decision:** approve G1 and G2.

**Decision:** `[ ]` approve G1+G2 · `[ ]` G2 only · `[ ]` defer · `[ ]` decline

---

## H — Commits that reach no PR (2, carried)

`2026-11-17-review-fixes-pushed-after-their-pr-merged`,
`2026-11-17-register-lint-flags-branches-carrying-an-open-prs-register-bytes`.

**Defect.** A push to a branch whose PR has merged reaches no PR, CI or review. The register lint reports a branch
carrying an open PR's register text as stranded.

**This week.** No recurrence. The five PRs merged since 2026-11-24 each have their branch tip at the merged head.
`check_register_reachability.py` reports 428 unmerged branches, 0 stranded and 0 pending; with no open PR, H2's case did
not arise.

**Proposed action (unchanged).** H1: `.githooks/pre-push` refuses a push to a branch with a merged PR and no open one.
H2: the register lint reports blobs equal to an open PR head's as pending. H3, your call: may a PR under independent
review enter the queue before the review's disposition is on its head?

**Controls.** H1: a push passes with an open PR and is refused with only a merged PR. H2: a fixture branch with an open
PR head's blob is pending; one that differs is still stranded.

**Recommended decision:** approve H1 and H2, and rule on H3.

**Decision:** `[ ]` approve H1–H3 · `[ ]` H1+H2 only · `[ ]` defer · `[ ]` decline

---

## J — zktheoryweb: counts the archive left behind (1)

`2026-11-19-snapshot-retire-needs-netlify-creds-not-provisioned`. Checked read-only.

**What changed.** zktheoryweb PR 56 (`35d62ed`, 2026-11-25) archived the reporting business. It removed:
- the snapshot links (`public/s/`);
- the privacy notice, which had promised that a link's open count is deleted with the link;
- the edge function that recorded opens;
- the retire and open-count scripts, including `--prune-counts`;
- `@netlify/blobs` and `tools/snapshots/`.

That deleted what Group I and J1 were about, so both entries are closed (table below).

**Defect now.** The 2026-11-19 retirement of wave 1 (9 tokens) ran with `--skip-counts`, because no session had the
Netlify credentials. Nothing in the repository or the log records whether those counts, or the counts of the links the
archive retired, were deleted from the Netlify Blobs store `snapshot-opens`. No tool left in the tree can delete them.
Nothing writes to the store any more, so the J2 build warning has nothing to guard.

**Proposed action.** **J3 (replaces J2):** open the site's Blobs in the Netlify UI and delete the `snapshot-opens` store
(or confirm it is empty). Then reply with the date, and the next review closes the entry. The tooling to prune
selectively is recoverable from `b74f270` if you want to keep some counts.

**Control.** The Netlify UI shows no `snapshot-opens` store, or shows it empty.

**Recommended decision:** J3. It is a one-off owner check, and it keeps the deletion promise the site made.

**Decision:** `[ ]` J3 done · `[ ]` defer · `[ ]` decline (keep the counts)

---

## K — The design-note review loop (2, carried)

`2026-11-22-review-loop-briefs-prescribe-unreviewed-designs`,
`2026-11-20-ellipsis-over-governing-rule-dropped-a-requirement` (its change-log limb).

**Defect.** Follow-up briefs prescribed mechanisms that no one attacked before the author built them; a change log
credited a correction to a review that never made it.

**This week.** K2 happened again in practice. The exemption addendum's review (2026-11-24) returned REWORK REQUIRED
(0 Blocking, 2 Major). Its owner questions went to you and were decided as P-090 item 5 before the follow-up brief, which
writes your decisions in rather than a mechanism the reviewer designed. No round has run since.

**Proposed action (unchanged).** K1: a brief that prescribes a mechanism gets a short adversarial pass first, or labels
it "candidate: attack it". K2: after two rounds whose Majors fall in one subsystem, put the subsystem to you as a
decision. K3: a credited correction cites the review's committed line.

**Controls.** Text items; the evidence is the next note loop.

**Recommended decision:** approve K1 to K3. K2 is already practice, and approving it makes it the rule.

**Decision:** `[ ]` approve K1–K3 · `[ ]` some (name which) · `[ ]` defer · `[ ]` decline

---

## L — Two guards that pass without covering (2, carried)

`2026-11-24-notation-guard-misses-the-unicode-subscript-the-papers-use`,
`2026-11-24-dispatch-readiness-guard-watches-a-path-dispatch-no-longer-takes`.

**Defect.** The notation guard denies ASCII `W_1` but allows Unicode `W₁`, the form the papers write, and ignores
MultiEdit's edits and script writes. The readiness guard watches `.apm/bus/`, which no dispatch has used since July;
dispatch now goes through the handover briefs.

**This week.** Unchanged. `git grep` finds no `W₁` in `papers/` outside `papers/shared/` on `origin/main`. The newest bus
`task.md` is still dated 2026-07-16.

**Proposed action (unchanged).** L1: widen the notation pattern to `W₁`, read `edits[]`, and add the check to
pre-commit over staged `papers/` files. L2, your call: (a) extend the readiness guard to `handoffs/*-handover-*.md`; or
(b) record that handovers are not dispatches and narrow or retire the guard.

**Controls.** L1: a `W₁` payload and a MultiEdit `W_1` payload are each denied; `W₂` and `W₁₂` are allowed. L2(a): a
handover without a readiness block is denied, one with a passing block is allowed, and a follow-up brief is allowed.

**Recommended decision:** approve L1 and L2(a).

**Decision:** `[ ]` L1 + L2(a) · `[ ]` L1 + L2(b) · `[ ]` defer · `[ ]` decline

---

## M — How a packet's decisions get recorded and read back (2)

`2026-11-24-applied-skill-edits-wait-on-the-packets-decisions`,
`2026-12-01-packets-asked-an-approved-limb-again-as-a-decision` (new).

**What changed.** The entry was raised because #438's applied skill edits waited on its decisions. Both packets have
since merged, so the edits are on `origin/main` (`35c69b97`, `b25dd011`) and the entry's control is met. That is M2 in
practice: the packet merged as a record. But M2 assumed the decisions would follow, and they have not been recorded.

**Defect now.** Merging a packet ends the surface its boxes were on, and nothing records whether the merge meant "seen",
"approved as recommended" or neither. A merge cannot be read as approval under the operating rule, so the review carries
every group again. Groups A and D to H are now in their third packet with no ruling, C in its fourth, and B's two
entries in their ninth and tenth. Each week the packet grows and the same text is reviewed again.

The reverse also happens: a ruling that was recorded gets missed. B1's approval of 2026-11-08 sits in a narrative
Progress note on one entry, and the 2026-11-17 and 2026-11-24 packets offered it again as a decision. Step 1 has told
the review to search the decision record since obs 2026-10-20-progress-notes-restated-a-decided-item-as-pending. That is
prose, and two runs in a row missed it.

**Proposed action.**
- **M2 (formalize).** Packets merge as records. Decisions come as a reply on the PR, before or after the merge: one line
  ("approve as recommended", or letters with choices). The next review searches the PR thread for it.
- **M3 (new).** A group with no ruling after three packets moves to a short "Parked" table in the next packet: one line
  per group, naming the event that brings it back (a recurrence or new evidence). Its entries stay OPEN and stay in the
  ledger. Parking is a deferral with a reason, not a decline. A reply at any time takes it back out.
- **M4 (new).** The campaign that acts on a ruling writes it on each affected entry as a structured line,
  `**Decision (YYYY-MM-DD):** <limb> approved|declined|deferred — <where recorded>`. `--packet` prints each OPEN
  entry's Decision lines beside its ledger group, and fails when the decision summary offers a choice on a limb an
  entry already records as decided.
- M1 (two PRs a week) is no longer needed: a merged packet ships its edits.

**Controls.** M2: the next packet's "Where the last packets stand" quotes the reply or says there was none. M3: with no
ruling on this packet, the 2026-12-08 packet parks A and C to H (19 entries) in one table, unless one of them recurs,
and the ledger still passes `--packet`. M4: a fixture log with a Decision line approving B1 and a packet offering
"approve B1" fails `--packet`; the same packet listing B1 as your action passes.

**Recommended decision:** approve M2, M3 and M4. This review applies none of them: they change the research-observer
skill, the scheduled task and a lint, which are your decisions.

**Decision:** `[ ]` approve M2–M4 · `[ ]` M2+M4 only · `[ ]` M1 · `[ ]` defer

---

## N — zk-lean, a sixth tree, and two Lean acceptors (4, new)

`2026-12-01-zk-lean-tree-outside-the-review-scope`, `2026-11-25-zk-lean-accept-sorry-build-check-never-fires`,
`2026-11-25-zk-lean-gate-blind-to-statement-props-and-mutations-dir`,
`2026-12-01-lean-acceptor-axiom-audit-reads-an-unparseable-line-as-no-axioms`.

**Defect.**
- **Scope.** zk-lean (`C:\Users\steph\zk-lean`, GitHub `ZK-Theory/zk-lean`, first commit 2026-11-25) holds Lean
  certificates and their acceptance gate, `scripts/accept.ps1`. Two OPEN entries target that gate. The review's scope
  names five trees and not this one, and this review found it only by searching the disk. The lint's reachability and
  close-condition checks resolve TDL only.
- **zk-lean's gate (read-only check).** Revisions 2 and 3 of `accept.ps1` are committed on its `origin/main` (`5bde7a2`,
  `4581e4c`). The sorry warning is matched with any quote style, comments are stripped before the token scan, and any
  error line in the axiom audit fails the run.
  - No negative-control fixture is tracked, so the first entry's close condition is unmet.
  - The second entry's gaps are recorded in `docs/accept-gate-todo.md` (`eda5f4c`) and still open. A `Statement`-style
    Prop gets no coverage check. `ZkLean/Mutations/` gets no token scan or axiom audit. The new `ZkLean/Witnesses/` is
    unscanned.
- **TDL's own acceptor has the same hole, latent.** `tools/check_lean_proof.py` implements the 05a `lean_proof` evidence
  class.
  - `parse_axiom_set` returns the empty set, which `check_axioms` reads as "no axioms", for any line that holds neither
    `does not depend on any axioms` nor a bracketed list.
  - `print_axioms` discards `lean`'s exit code.
  - `_decl_head` does not track `namespace`.
  - A read-only probe on Lean 4.36 printed `'S2.foo' does not depend on any axioms` for a namespaced theorem's qualified
    name. For the same theorem printed bare, it printed an `Unknown constant` error with the name in backticks, and
    `lean` exited 1.
  - The splitter searches for the name in straight quotes, so it finds no line and reports "no #print axioms output":
    the run fails closed, but only because of how Lean 4.36 quotes the name. A message that used straight quotes would
    be read as a clean theorem.
  - `test_parse_axiom_set` covers only well-formed lines, and the splitter is marked `pragma: no cover`.
- `lean-proof` names only TDL's acceptor. This review added a line to its step 3, so an orchestrator now counts one axiom
  line per theorem (applied, SKILL lane).

**Proposed action.**
- **N1. Your scope call.** (a) Add zk-lean to the scope table in research-observer and to the task's SCOPE paragraph as
  a report-only tree, with its path and remote. Or (b) its entries leave the shared log for the zk-lean thread, recorded
  in both.
- **N2. In zk-lean, through its own PR (report-only here).** First, one fixture per existing limb of `accept.ps1`: a
  build-output `sorry`, a `sorry` that appears only in a comment (must not trip), and an axiom audit of an unknown name.
  Then fix the two known gaps, each with a fixture that trips only it.
- **N3. Your call on TDL's acceptor.** (a) Fix it: `parse_axiom_set` returns `None` for an unrecognised line and
  `check_axioms` rejects it; a nonzero `lean` exit fails; theorems are audited by qualified name. Or (b) retire it as
  S2-pilot tooling and point `lean-proof` at zk-lean's gate. (b) changes how the 05a evidence class is accepted, so it
  is an ARS decision as well.

**Controls.**
- N1(a): the next review's step 0 reads zk-lean's `origin/main` from the scope table.
- N2: each fixture trips only its own limb, and the clean tree passes.
- N3(a): a fake toolchain returning `error: unknown constant 'foo'` for `foo` is rejected; a nonzero exit is rejected; a
  theorem inside `namespace S2` is audited as `S2.foo`.

**Recommended decision:** N1(a), N2 and N3(a). N3(a) is small, keeps the 05a acceptor sound whatever Lean version runs
it, and does not need the ARS question settled first.

**Decision:** `[ ]` N1(a)+N2+N3(a) · `[ ]` N1(b)+N3(a) · `[ ]` N3(b) instead of N3(a) · `[ ]` defer

---

## This review's closures

Each closing Status names its evidence, and the two closures keep their previous Status as a `Prior status:` line. They
stay in full text until the next review.

| Entry | Status | Evidence |
|---|---|---|
| `2026-11-17-zktheoryweb-org-to-link-map-tracked-despite-rule` | CLOSED (superseded) | zktheoryweb PR 56, `35d62ed`: removed `tools/snapshots/charity_snapshot_links.csv` and `docs/snapshots.md`; `git ls-tree -r origin/main` lists no such CSV. The map stays in history at `b74f270`, kept on purpose. Reopens if the business returns |
| `2026-11-17-edge-bundle-passed-locally-but-manifest-validation-failed-on-netlify` | CLOSED (superseded) | Same PR removed the only edge function; its `origin/main` tracks no file under `netlify/`. Reopens with the next edge function |
| `2026-12-01-lean-proof-axiom-check-reads-a-missing-line-as-clean` | ACTIONED (SKILL) | This PR: `lean-proof` 1.1.0, step 3 |

The third reopens if you revert this PR's edit.

## Simplification sweep

- **Two entries closed because their subject was deleted.** The other zktheoryweb entry shrinks from a build mechanism
  to a one-off check.
- **Fold the twin.** S8's entry (Group B) is in its ninth packet, and every note since 2026-11-03 says it closes with
  its sibling.
- **Park what is not being decided.** M3 would move A and C to H (19 entries) into one table next week if this packet
  gets no ruling. This packet already shortens the unchanged ones to summaries.
- **Two Lean acceptors.** TDL's `check_lean_proof.py` and zk-lean's `accept.ps1` do the same audit. N3 decides whether
  both stay.
- **A guard to retire, perhaps.** If L2 goes (b), `dispatch-readiness-guard` and the bus-based APM skills
  (`apm-communication`, `apm-4-check-tasks`, `apm-5-check-reports`) become candidates to retire.
- **Archival keeps the log flat.** 5 entries archived. The OPEN count is 32: last week's 29, plus the two zk-lean
  entries logged on 2026-11-25 and the three this review logged, less the two it closed.
- **No skill is proposed for removal.** `lean-proof` grew by four lines.

---

## Completeness ledger

Computed, not assembled. Every OPEN id comes from `observation_log_lint.parse` over the live log after this review's
edits, and the table is checked with `tools/observation_log_lint.py <log> --packet <this file>`.

| Group | Count | IDs |
|---|---:|---|
| A | 2 | 2026-11-17-cancelled-required-check-run-keeps-prs-out-of-the-queue · 2026-11-13-gh-pr-checks-rollup-misstates-a-rerun-check |
| B | 2 | 2026-10-02-full-suite-red-on-main-unseen · 2026-10-03-shared-seam-change-merged-without-its-dependents |
| C | 2 | 2026-11-10-nightly-writer-lock-flake-closes-its-own-issue-untriaged · 2026-11-10-flake-verdicts-need-in-process-repeats-on-both-trees |
| D | 4 | 2026-11-11-review-census-probed-only-the-named-evasions · 2026-11-11-ars-legacy-show-failed-on-every-proposal-since-wp9-3-1 · 2026-11-10-fallback-to-no-check-on-load-failure · 2026-11-10-scope-item-missing-with-no-record-entry |
| E | 4 | 2026-11-11-app-worktree-runs-the-main-checkouts-hooks-until-the-gate-is-run · 2026-11-11-fresh-worktree-uv-sync-omits-pytest · 2026-11-13-fresh-worktree-pytest-absence-recurred · 2026-11-19-vault-bound-session-ran-in-a-cloud-container |
| F | 3 | 2026-11-11-note-claimed-a-tool-prints-what-its-inputs-cannot-determine · 2026-11-13-review-summary-list-dropped-a-reading-its-own-table-marks · 2026-11-16-extractor-rule-specified-twice-without-a-run-on-the-governed-files |
| G | 2 | 2026-11-17-commit-state-guard-fails-open-and-discards-the-cause · 2026-11-17-shell-guards-do-not-match-the-mcp-shell-tools |
| H | 2 | 2026-11-17-review-fixes-pushed-after-their-pr-merged · 2026-11-17-register-lint-flags-branches-carrying-an-open-prs-register-bytes |
| J | 1 | 2026-11-19-snapshot-retire-needs-netlify-creds-not-provisioned |
| K | 2 | 2026-11-22-review-loop-briefs-prescribe-unreviewed-designs · 2026-11-20-ellipsis-over-governing-rule-dropped-a-requirement |
| L | 2 | 2026-11-24-notation-guard-misses-the-unicode-subscript-the-papers-use · 2026-11-24-dispatch-readiness-guard-watches-a-path-dispatch-no-longer-takes |
| M | 2 | 2026-11-24-applied-skill-edits-wait-on-the-packets-decisions · 2026-12-01-packets-asked-an-approved-limb-again-as-a-decision |
| N | 4 | 2026-12-01-zk-lean-tree-outside-the-review-scope · 2026-11-25-zk-lean-accept-sorry-build-check-never-fires · 2026-11-25-zk-lean-gate-blind-to-statement-props-and-mutations-dir · 2026-12-01-lean-acceptor-axiom-audit-reads-an-unparseable-line-as-no-axioms |
| **Total** | **32** | |

---

## Lint and ledger check

| When | Tool | Result |
|---|---|---|
| Before this review's edits | `observation_log_lint.py --reachability . --close-conditions . --intake <list>` at `b25dd011` | `334 observation(s): 31 OPEN`. Reachability: 37 hashes, 0 stranded, 4 not commits here. Close conditions: 0 naming PRs (7 name none). Intake: 5 checked, 0 without a row |
| After the edits | same | `338 observation(s): 32 OPEN`. Reachability: 41 hashes, 0 stranded, 6 not commits here (the new two are zk-lean's and zktheoryweb's). Close conditions: 0 naming PRs (7 name none). Intake: 5 checked, 0 without a row |
| Register reachability | `check_register_reachability.py --repo .` | 428 unmerged branches, 0 stranded, 0 pending (no open PR) |
| Bypass audit | `check_bypass_merges.py --days 7` | 1 bypassed update (#452), 6 problems: no reason line, and 5 required checks green 1 to 10 minutes after the merge. Group A |
| After the edits, `--packet` on this file | `observation_log_lint.py <log> --packet <this file>` | see the PR's test plan |

The close-condition check resolves TDL PRs only. The one close condition naming another tree, on
`2026-11-25-zk-lean-accept-sorry-build-check-never-fires` ("close when [fixtures] exist in a committed zk-lean tree"),
was checked by hand: unmet.

The log was edited in three passes, each by a script that refused to write unless:
- the log matched the bytes it had read (a backup taken first);
- the id order was unchanged, with new entries appended at the end;
- the OPEN set changed by exactly the intended ids;
- every entry not named in the edit was unchanged apart from whitespace;
- the lint's structural checks came back clean.

The log is written back as UTF-8 with its BOM and CRLF throughout. The two entries appended on 2026-11-25 had LF endings,
and now have CRLF. **Archival:** the five entries named above moved verbatim to `archive/log-2026-12-01.md`, each with a
stub in `log.md`. DEFERRED entries stay in the log, since the `--intake` check reads them.

## Skills pass

**Inventory.**
- 79 skills under `.agents/skills/`. The only changes on `main` since 2026-11-24 are #438's and #452's
  (`adversarial-design-review` and `writing-plans-extras` 1.7.0, and the claims checklist).
- This PR takes `lean-proof` from 1.0.0 to 1.1.0. `sync_agent_skills.py --check` reports every synced skill IDENTICAL
  and `pack pins: 12 checked, 0 drifted`. `git grep` finds no pack pin on `lean-proof` in `.research-system`, and no
  binding in `tests`, `contracts` or `.github` beyond `tools/skill_sync_state.json`.
- The research-observer and `weekly-system-review` instructions were followed as written. M and N1 would change both.

**Cross-check of every OPEN group against the skills.**
- **A, B, H:** none. `tda-agent-safety-guardrails` covers agent bypasses; this week's was yours.
- **C:** `tda-diagnosing-computational-defects` (C2's line, C1's method).
- **D:** `contract-first-tdd` already asks for negative controls; D1 and D2 are tests.
- **E:** `using-git-worktrees-extras` holds the venv rule; `vault-sync` and `tda-handoff` the vault close-out. E is
  their gate.
- **F, K:** `adversarial-design-review` and its checklist (F1, F2, K1, K3), and the design-note template (F3).
- **G:** `tda-agent-safety-guardrails` could name the MCP shells once G2 lands.
- **J:** none; it is a Netlify action.
- **L:** `wasserstein-audit` already scans `papers/` for both `W₁` and `W_1`; the guard lags it.
- **M:** research-observer's steps 0 and 7.
- **N:** `lean-proof`. Its step 3 told the orchestrator to confirm the axiom set with `#print axioms` but not that an
  error line means no audit. The probe showed the error. The fix is applied in this PR, logged as
  `2026-12-01-lean-proof-axiom-check-reads-a-missing-line-as-clean`. `spike` needs nothing: for a proof spike it covers
  scratch-versus-promoted separation, not the audit.

**The SKILL-lane entries.** None was OPEN when the review started. The cross-check found one, and it is applied. No
SKILL-lane entry was escalated or skipped. The other skill text proposed in this packet (C2, F1, F2, K1, K3) sits on the
PROCESS and GATE lanes and waits for your decision.

**Compliance against the active cross-cutting principles.**
- The `lean-proof` line follows principle 11, that a pass/fail oracle must be shown to discriminate. An axiom scan that
  finds no `sorryAx` does not separate "clean" from "not audited" unless each name's line is counted. It also follows
  principle 9: the failure it describes was watched, in the probe, before the line was written.
- Group B's correction follows principle 8: the "awaiting decision" row decayed once the 2026-11-08 approval was on
  record, and the last two packets did not re-resolve it.
- Nothing adds, weakens or removes a gate.

## Gate-liveness spot check

Two gates no review has spot-checked before:

1. **The nightly's known-failures baseline** (`tools/research_system_baseline.py`, the "Hold the shard to the
   known-failures baseline" step of `research-system-suite.yml`).
   - Negative controls: `tests/tools/test_research_system_ci_tools.py`. It covers a listed failure that passes; an
     unlisted failure or error that fails; a listed entry that now passes, which fails; an empty report, which fails;
     every shard judged by the baseline; and a test outcome reaching the step. The lane runs this file as its own
     controls.
   - Positive signal: every shard prints `N tests, k failed, baseline 3 entries`.
   - Watched failure on live data: on 2026-11-25 an unlisted failure (the writer-lock flake) failed shard 8 and
     `suite-verdict`, while the three listed failures in the same shard were held.
   - Coverage: every shard's report passes through it.
   - The three listed entries are the WP6.3 assurance-pack residue, kept by your decision of 2026-10-05 until the next
     superseding pack revision. No such revision has come in eight weeks. That is your known limit, not a finding.
2. **The sweep-cadence watchdog** (`check_merge_admission.py sweep-cadence`, a job in
   `ars-artefact-currency-watchdog.yml`).
   - Negative controls: nine tests in `tests/tools/test_merge_admission.py` (21 cases), run by admission-controls.
   - Positive signal: a verdict in the step summary on every daily, push and PR run.
   - Watched failure on live data: on 2026-11-26 GitHub left the `*/5` sweep cron unrun from 05:30Z to 15:42Z. The
     watchdog went red at 13:59Z ("508 min old, over the 480-minute bound"), and again on #452's PR and push runs. It
     went green on 2026-11-27 with no change to `main`.
   - It is informational by design, so the red blocked nothing. No PR was waiting on the sweep.

The two control files passed in this review's worktree: **61 and 21 cases**. `install-git-hooks.py` reports every
required hook present and executable in `.githooks`. The probes were reads only. The Lean probe ran `lean` on a scratch
file in this session's scratchpad. Receipts were read with `grep -a`.

**Gates seen firing on live data this week:**
- **The suite lane and its baseline:** red on the 2026-11-25 flake.
- **The sweep-cadence watchdog:** red on a 10-hour cron gap.
- **The red-nightly issue policy (#425):** opened #454 and closed it by its rule (Group C).
- **The bypass audit:** 1 bypass, 6 problems.
- **SessionStart hook-currency:** reported the main checkout behind `origin/main` as of its last fetch, with no hook
  file changed, which was true.

**Suite runtime.** Nightly wall time ran 92 to 134 minutes. The longest was 2026-11-25, with the flake's shard at 100
minutes. Last week's longest shard was 130 minutes. No growth, so nothing to escalate.

## Coverage question

"Did anything go wrong this week that no gate, contract or invariant caught?" Yes:

| What went wrong | Caught by | Observation |
|---|---|---|
| The writer-lock flake reddened the nightly; its issue closed with no triage | the suite; the issue policy saw one nightly episode | `2026-11-10-nightly-writer-lock-flake-closes-its-own-issue-untriaged` (C) |
| Two packets merged with no decision recorded, and an approved item was asked again as a decision | this review's step 0 and the decision record | `2026-11-24-applied-skill-edits-wait-on-the-packets-decisions` and `2026-12-01-packets-asked-an-approved-limb-again-as-a-decision` (M) |
| zktheoryweb removed the prune tooling while the deletion promise for retired counts was unverified | nothing | `2026-11-19-snapshot-retire-needs-netlify-creds-not-provisioned` (J) |
| A sixth tree's entries entered the log with no path in the review's scope | this review, by searching the disk | `2026-12-01-zk-lean-tree-outside-the-review-scope` (N) |
| TDL's Lean acceptor reads an unparseable axiom line as clean, held closed only by Lean's quoting | this review's cross-check and probe | `2026-12-01-lean-acceptor-axiom-audit-reads-an-unparseable-line-as-no-axioms` (N) |

The acceptor entry is the nearest to an invariant: an audit whose fallback value is the passing value. Its check is
N3(a)'s negative controls, so it stays a GATE item rather than a battery item.

## This review's actions

1. Found the previous packets (#438 and #452, both merged without a recorded decision) and re-resolved their groups
   against `origin/main` (`b25dd011`) and the decision record. That found B1's approval of 2026-11-08.
2. Ran `git fetch origin` and the step-1 checks before and after the edits: the observation-log lint with
   `--reachability`, `--close-conditions` and `--intake`, the register-reachability lint and the bypass audit.
3. Read:
   - the ruleset;
   - the nightly runs, their shard results and the baseline;
   - #454 and the issue policy;
   - the watchdog's failing run;
   - the fail-open receipts in the main and worktree logs;
   - the merged PRs' branch tips;
   - the WP9.5 addendum brief.
4. Read zktheoryweb `origin/main` and PR 56 for Groups I and J, and zk-lean `origin/main` for Group N. Checked MathUni,
   Counting Lives and codex_workflow for new material (none).
5. Cross-checked every OPEN group against the skills, read `tools/check_lean_proof.py`, and ran one read-only Lean 4.36
   probe on a scratch file.
6. Spot-checked two gates and ran their control files (61 and 21 cases passed).
7. Created this branch from `origin/main` in the linked worktree `.claude/worktrees/system-review-2026-12-01`. Copied
   `.env`, provisioned the worktree with `uv sync --locked --all-extras`, and checked the hooks.
8. Edited `lean-proof` in `.agents/skills/`, then synced and checked the mirror.
9. Closed 2 entries, added 10 Progress notes, logged 4 observations and archived 5, through three checked scripts.
   Backups are in `~/.claude/skill-updates/2026-12-01/log/`.
10. Updated `last-review-date.txt` to `2026-12-01`.
11. Opened this packet as a PR.
