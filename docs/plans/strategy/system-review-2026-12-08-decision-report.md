# Weekly Research-System Review: Resolution Packet

**Review date:** 2026-12-08. The scheduled `weekly-system-review` task ran on time (Tuesday).

**Canonical source:** `C:\Users\steph\.claude\skill-observations\log.md`. After this review it holds 341 entries, 34 of
them OPEN (OPEN, ESCALATED or PARTIALLY, per the lint).

**Scope:** every OPEN observation in the shared log, across the five trees named by the 2026-09-25 and 2026-10-02 owner
decisions (TDL, MathUni, the Counting Lives vault, codex_workflow, zktheoryweb), plus zk-lean, read because the
2026-12-01 packet named its path (N1 is still your call). The other trees were read only.
- **TDL:** `main` is unchanged since 2026-11-26 (`b25dd011`). No PR merged this week.
- **zk-lean:** 15 commits and six merged PRs on its `main` from 2026-12-04 to 2026-12-08 (Group N).
- **MathUni, Counting Lives, codex_workflow, zktheoryweb:** no commit and no changed file since the last review.
- The one entry logged since 2026-12-01 targets scripts in the TDA vault's `10-AI-Frontier-Research/sat-track/`, which
  is TDL's record, not a new tree (Group O).

**Decision owner:** Stephen

**Operating rule (unchanged since 2026-08-09):** approval authorizes a bounded verify-then-fix campaign on a reviewed
branch. It does not authorize direct changes to `main`, silent gate weakening, or acceptance without the named
controls.

> **The headline: #455 got no reply, so this packet decides both weeks.** The 2026-12-01 packet has been open for seven
> days. Nothing on its thread, in `03-decisions-and-open-questions.md` or in the vault records a ruling. Its applied
> `lean-proof` 1.1.0 edit is waiting on it, which is the defect Group M was raised for.
>
> **Recommended:** merge #455 as a record (it ships the `lean-proof` edit), and reply on this PR with one line:
> "approve as recommended". **Every limb in this packet now has a recommended answer**, D3 and H3 included (CodeRabbit's
> finding on #455), so that one line settles every group.
>
> **Two things wait on you, not on a decision:**
> - **#456, the red-nightly issue, needs a person.** The writer-lock flake turned the 2026-12-05 nightly red: its fourth
>   lane in 26 days. The issue policy left #456 open for triage, as designed (Group C).
> - **B1, the ruleset edit approved on 2026-11-08,** is still not made (Group B).
>
> **New this week:** two entries. A Zenodo packaging script died at its last step on a missing `zip` (Group O; the skill
> side is applied here). The commit-prefix hook never sees the PR titles that become `main`'s commit subjects (Group P,
> from the gate spot check).

**What this review changed.**
- **Record (observation log):**
  - **Added 8 dated Progress notes** to carried entries (B, C, M, N, O).
  - **Logged 2 observations:** one OPEN (Group P) and one SKILL-lane entry, applied in this PR and ACTIONED.
  - **Archived 2 entries** to `archive/log-2026-12-08.md`: the two zktheoryweb entries closed on 2026-12-01.
  - Converted the 2026-12-07 entry's LF line endings to CRLF, like the rest of the log.
- **Repo skill (applied in this PR, SKILL lane):** `tda-resource-preflight` 1.3.0. Step 5 now asks for a check of every
  tool, input and output path before the first expensive step, including those only the last step uses, and the
  Completion Checklist gains the matching line. Mirrored to `.claude/skills/` by `tools/sync_agent_skills.py`; `--check`
  reports every skill IDENTICAL and `pack pins: 12 checked, 0 drifted`.
- **Not changed:** research-observer, the scheduled task, anything on the GATE, INVARIANT or PROCESS lanes, and
  nothing in the other trees. Everything below is a recommendation.

The pre-review log is at `~/.claude/skill-updates/2026-12-08/log/log.md.before`.

## Where the last packets stand

Re-resolved against `origin/main` (`b25dd011`), zk-lean `origin/main` (`95f7ce0`) and the decision record.

| Group | State now |
|---|---|
| #455 (2026-12-01 packet) | **Open, no reply.** Its three bot findings are answered by this packet (Group M) |
| A. Cancelled contexts, bypass reason line | Carried. 0 bypasses this week |
| B. Suite lane not required | **Approved 2026-11-08; your ruleset edit is not made.** S8 still a decision |
| C. Writer-lock release | **Recurred** on the 2026-12-05 nightly; #456 open for triage |
| D. W9 census and read paths | Carried. No W9 code merged; the WP9.5 code handover still has no PR |
| E. Worktree setup | Carried. No worktree session ran this week besides this review's |
| F. Claim discipline, round 3 | Carried. No design note revised |
| G. Fail-opens and other shells | Carried. No fail-open receipt since 2026-11-21 |
| H. Commits that reach no PR | Carried. No PR merged, so no case arose |
| J. zktheoryweb counts | Carried. No reply on J3 |
| K. Design-note review loop | Carried. No round ran |
| L. Two guards that pass without covering | Carried. Unchanged |
| M. How decisions get recorded | **Recurred:** #455's applied edit waits on its decisions |
| N. zk-lean and two Lean acceptors | **Changed in zk-lean:** `accept.ps1` revisions 4 and 5; gaps and fixtures as before |

## How to use this packet

Reply on this PR with one line: "approve as recommended", or group letters with a choice each. Ticked boxes work too.
An approved group first re-resolves each of its observations against current `main`. If one is already compliant or
superseded, the campaign records the evidence and closes it. If it is still valid, it builds the named mechanism with
its negative control. A merge with no reply records nothing, and the next review carries the groups again.

Groups B, C, M and N changed and are written out in full, as are the new groups O and P. Groups A, D to H, J, K and L
are unchanged; they are summarized in one table, and their full text, with every control, is in the 2026-11-24 packet
(`docs/plans/strategy/system-review-2026-11-24-decision-report.md`, on `main`) and in #455.

## Decision summary

"Packets" counts the reviews that have carried the group, this one included.

| Group | OPEN | Packets | Recommended resolution | Decision |
|---|---:|---:|---|---|
| A. Stale cancelled contexts and the bypass reason line | 2 | 4 | A4 check-runs helper; A5: keep the reason line with a `wip` short form | `[ ]` as recommended · `[ ]` A4 only · `[ ]` defer · `[ ]` decline |
| B. The suite lane is not required | 2 | 11 | **Your action:** B1 (approved), with or after C1. Decision: S8, fold the twin entry | `[ ]` B1 done · `[ ]` withdraw B1 · and S8: `[ ]` approve · `[ ]` decline |
| C. The writer-lock release raises after its work is done | 2 | 5 | C1 defect task; C2 flake-verdict line; triage #456 against C1 | `[ ]` approve C1+C2 · `[ ]` C2 only · `[ ]` defer · `[ ]` decline |
| D. W9 census and read-path coverage | 4 | 4 | D1, D2, D4; **D3: fail closed** on an unreadable foundation file, with a control | `[ ]` as recommended · `[ ]` D3 as a known limit instead · `[ ]` defer · `[ ]` decline |
| E. Session and worktree setup that no one runs | 4 | 4 | One SessionStart line (E1, E3) and a pre-commit refusal (E2) | `[ ]` approve E1–E3 · `[ ]` E1+E3 only · `[ ]` defer · `[ ]` decline |
| F. Design-note claim discipline, round 3 | 3 | 4 | Two checklist entries; a template line for selector scripts | `[ ]` approve F1–F3 · `[ ]` F1+F2 only · `[ ]` defer · `[ ]` decline |
| G. Agent guards: fail-opens and other shells | 2 | 4 | Keep each fail-open's cause; widen the matchers to the MCP shells | `[ ]` approve G1+G2 · `[ ]` G2 only · `[ ]` defer · `[ ]` decline |
| H. Commits that reach no PR | 2 | 4 | H1 pre-push refusal; H2 "pending by content"; **H3: no**, a reviewed PR waits for the disposition on its head | `[ ]` as recommended · `[ ]` H3 yes instead · `[ ]` defer · `[ ]` decline |
| J. zktheoryweb: counts the archive left behind | 1 | 3 | J3: delete the `snapshot-opens` store once, then close | `[ ]` J3 done · `[ ]` defer · `[ ]` decline (keep the counts) |
| K. The design-note review loop | 2 | 3 | K1–K3; K2 is already practice | `[ ]` approve K1–K3 · `[ ]` some (name which) · `[ ]` defer · `[ ]` decline |
| L. Two guards that pass without covering | 2 | 3 | Widen the notation pattern (L1); put handovers under the readiness guard (L2(a)) | `[ ]` L1 + L2(a) · `[ ]` L1 + L2(b) · `[ ]` defer · `[ ]` decline |
| M. How a packet's decisions get recorded and read back | 2 | 3 | M2, M3 (per limb, S8 included), M4; merge #455 as a record | `[ ]` approve M2–M4 · `[ ]` M2+M4 only · `[ ]` defer |
| N. zk-lean, a sixth tree, and two Lean acceptors | 4 | 2 | N1(a) add zk-lean to the scope; N2 in zk-lean; N3(a) fix TDL's acceptor | `[ ]` N1(a)+N2+N3(a) · `[ ]` N1(b)+N3(a) · `[ ]` N3(b) instead of N3(a) · `[ ]` defer |
| O. The packaging scripts check no tools first | 1 | 1 | O1: a tool preflight in both scripts before the Path B deposit | `[ ]` O1 · `[ ]` defer · `[ ]` decline |
| P. The commit prefix is unchecked on the path to `main` | 1 | 1 | P1: a PR-title check | `[ ]` P1 · `[ ]` known limit · `[ ]` defer |
| This review's archival | — | — | Keep the two zktheoryweb entries archived | `[ ]` keep · `[ ]` restore |
| The `tda-resource-preflight` edit | — | — | Merge it with this PR | `[ ]` keep · `[ ]` revert |

Total: 2 + 2 + 2 + 4 + 4 + 3 + 2 + 2 + 1 + 2 + 2 + 2 + 4 + 1 + 1 = **34**.

---

## B — The suite lane is not required (2): approved, waiting on your edit

`2026-10-02-full-suite-red-on-main-unseen`, `2026-10-03-shared-seam-change-merged-without-its-dependents`.

**Defect.** `suite-verdict` is not a required check, so a queue entry can merge with the suite red.

**This week.** Ruleset 20822054 is unchanged: last updated 2026-09-11, requiring `contract-and-session-currency`,
`require-active-currency-workflow`, `merge-admission` and `admission-controls`. No PR merged, so no queue entry was
exposed. The nightly was red once (2026-12-05, Group C).

**Your action (B1, approved 2026-11-08).** In the repository's Settings, open Rules, then Rulesets, then ruleset
20822054. Under "Require status checks to pass", add `suite-verdict` and save. Readback:

```powershell
gh api repos/ZK-Theory/TDL/rulesets/20822054 --jq '[.rules[].parameters.required_status_checks[]?.context]'
```

**Sequencing.** While the writer-lock flake is unfixed, a required `suite-verdict` will sometimes eject a queue entry.
Doing B1 with or after C1 avoids that.

**Still a decision (S8).** Close the twin entry into the full-suite entry. Its PR-time selection has been live since
#329, and every Progress note since 2026-11-03 says it closes with its sibling.

**Recommended:** make the edit when C1 lands, and approve S8.

**Decision:** `[ ]` B1 done · `[ ]` withdraw B1 · and S8: `[ ]` approve · `[ ]` decline

---

## C — The writer-lock release raises after its work is done (2): recurred, and #456 is open

`2026-11-10-nightly-writer-lock-flake-closes-its-own-issue-untriaged`,
`2026-11-10-flake-verdicts-need-in-process-repeats-on-both-trees`.

**Defect.** The releaser in `research_system/store/anchor.py` re-checks the lock's name after deleting its own file, and
raises `ConflictError("writer lock name was replaced during exact generation deletion")` when a contender has already
taken the name. The locked work has finished by then, so a successful operation is reported as a conflict.

**This week: a fourth lane in 26 days, on a different test.**
- The 2026-12-05 nightly (run 47503854767, shard 2, at `b25dd011`) failed
  `test_wp6_1_scope_task_authority.py::test_cross_store_revocation_wins_first_rejects_without_domain_mutation_and_retries`
  with that error. The baseline step reported it as a new failure. The nights before and after, at the same commit,
  were green.
- Earlier hits: a queue entry (2026-11-10), #439's PR run (2026-11-20) and the 2026-11-25 nightly.
- Issue #456 opened. On the green nights of 2026-12-06 and 2026-12-07, the issue policy (#425) commented and **left it
  open**, because #454 and #456 are two red episodes in 14 days. That limb worked as designed, the first time it has
  fired on live data. No person has triaged #456.
- `anchor.py` is unchanged on `main`.

**Proposed action (unchanged).**
- **C1.** A defect task (`tda-diagnosing-computational-defects`): force the order with two writers in one process on
  Windows, then fix the release check. It goes through the queue with the affected-test selection.
- **C2.** A flake-verdict line in `tda-diagnosing-computational-defects`: a "flake" verdict on a red required check
  cites in-process repeats on the head and on the base, with counts.
- **Your triage of #456:** one comment naming C1 as the cause's owner. The issue closes when C1 merges.

**Controls.** C1: the forced order reproduces the `ConflictError` on current `main`; after the fix, the same test shows
the first writer releasing cleanly and the second writer's lock intact. C2: the next flake verdict carries both counts.

**Recommended decision:** approve C1 and C2. C1 also clears the way for B1.

**Decision:** `[ ]` approve C1+C2 · `[ ]` C2 only · `[ ]` defer · `[ ]` decline

---

## M — How a packet's decisions get recorded and read back (2): recurred

`2026-11-24-applied-skill-edits-wait-on-the-packets-decisions`,
`2026-12-01-packets-asked-an-approved-limb-again-as-a-decision`.

**Defect.** A packet's applied skill edits share its PR with its open decisions, so the edits wait until someone rules.
Merging ends the surface the boxes were on and records nothing.

**This week.**
- #455 has been open seven days with no reply, so `lean-proof` 1.1.0 has not reached `main`. This is the defect the
  first entry was raised for.
- #455's three bot findings, and how this packet answers them:
  - **CodeRabbit:** D3 and H3 asked you to rule with no recommended answer, so "approve as recommended" could not settle
    them. **Fixed here:** D3 recommends failing closed, and H3 recommends "no".
  - **Codex (ledger):** the PR's recorded `--packet` result predated the last log edit. **Stale:** the PR body now records
    32 OPEN and 338 entries, and #455's ledger, run against today's log, misses only the entry logged on 2026-12-07.
  - **Codex (S8):** M3's parking control left out S8. **Fixed here:** M3 is now stated per limb.

**Proposed action.**
- **M2.** Packets merge as records. Decisions come as a reply on the PR, before or after the merge, in one line. The
  next review searches the PR thread for it.
- **M3 (restated per limb).** A limb with no ruling after three packets moves to a short "Parked" table in the next
  packet. Each row names the event that brings the limb back (a recurrence or new evidence). Its entries stay OPEN and
  in the ledger. S8 parks with the groups. Parking is a deferral with a reason, not a decline.
- **M4.** The campaign that acts on a ruling writes it on each affected entry as
  `**Decision (YYYY-MM-DD):** <limb> approved|declined|deferred — <where recorded>`. `--packet` prints each OPEN
  entry's Decision lines beside its ledger group, and fails when the decision summary offers a choice on a limb an
  entry already records as decided.
- **For #455 now:** merge it as a record. Its decisions are carried here.

**Controls.** M2: the next packet's "Where the last packets stand" quotes the reply or says there was none. M3: with no
ruling on this packet, the next one parks every limb at three packets or more, except any that recurred, and the
ledger still passes `--packet`. M4: a fixture log with a Decision line approving B1 and a packet offering "approve B1"
fails `--packet`; the same packet listing B1 as your action passes.

**Recommended decision:** approve M2, M3 and M4, and merge #455. This review applies none of them: they change the
research-observer skill, the scheduled task and a lint, which are your decisions.

**Decision:** `[ ]` approve M2–M4 · `[ ]` M2+M4 only · `[ ]` defer

---

## N — zk-lean, a sixth tree, and two Lean acceptors (4): zk-lean moved

`2026-12-01-zk-lean-tree-outside-the-review-scope`, `2026-11-25-zk-lean-accept-sorry-build-check-never-fires`,
`2026-11-25-zk-lean-gate-blind-to-statement-props-and-mutations-dir`,
`2026-12-01-lean-acceptor-axiom-audit-reads-an-unparseable-line-as-no-axioms`.

**Defect (unchanged).** zk-lean is in the log but not in the review's scope. Its gate, `scripts/accept.ps1`, has no
negative-control fixtures and leaves directories unscanned. TDL's own Lean acceptor, `tools/check_lean_proof.py`,
reads an unparseable `#print axioms` line as "no axioms".

**This week (read-only, zk-lean `origin/main` at `95f7ce0`).**
- **Revision 4** (`c8e598f`, 2026-12-04) added a "rung-5-N" lane: proof files listed in `docs/native-lane.json`,
  pinned by sha256 and approved by you, may use `native_decide`. Axioms are now checked per theorem. On 2026-12-05 the
  lane's only entry was retired when a kernel-only proof replaced it, so `entries` is empty and the lane code is idle.
- **Revision 5** (`a10129c`, 2026-12-06, written by Gemini and approved by you) audits every `ZkLean/Proofs/*.lean` file
  on its own. Its code fails on a nonzero `lean` exit, on any error line, on a theorem with no audit line, on a skipped
  file and on a full-versus-per-file mismatch. That is the fail-closed shape N3(a) proposes for TDL's acceptor.
- **Still open in zk-lean.** No fixture is tracked, so the first entry's close condition is unmet. The gate still reads
  only `ZkLean/Proofs` and `ZkLean/Statements`, and coverage is still prefix-based. `docs/accept-gate-todo.md` added two
  items: `ZkLean/Bridge/` and `ZkLean/Rcyc/` are unscanned too, and the lane has no negative control.
- **What the unscanned set now holds.** `ZkLean/Rcyc/` holds the SAT bridge and LRAT import behind the k=7 and k=8
  kernel proofs. The per-theorem axiom audit reaches those modules transitively, so a `sorry`, a `native_decide` or a
  declared axiom there that a proof depends on would still show. Mutation lemmas, which no proof uses, stay unaudited.
- **TDL's acceptor** is unchanged on `main`.
- **Scope.** zk-lean was the busiest tree this week. This review read it only because the last packet named its path.

**Proposed action.**
- **N1. Your scope call.** (a) Add zk-lean to the scope table in research-observer and to the task's SCOPE paragraph as
  a report-only tree, with its path and remote. Or (b) its entries leave the shared log for the zk-lean thread,
  recorded in both.
- **N2. In zk-lean, through its own PR (report-only here).** One fixture per existing limb of `accept.ps1`. Then fix the
  known gaps (Statement-style Props; `Mutations/`, `Bridge/` and `Rcyc/` unscanned), each with a fixture that trips
  only it. For the idle lane, either give it its two planned fixtures or remove the lane code until a lane is needed
  again. Removing it is the simpler choice.
- **N3. Your call on TDL's acceptor.** (a) Fix it: `parse_axiom_set` returns `None` for an unrecognised line and
  `check_axioms` rejects it; a nonzero `lean` exit fails; theorems are audited by qualified name. Or (b) retire it as
  S2-pilot tooling and point `lean-proof` at zk-lean's gate, which is an ARS decision as well.

**Controls.**
- N1(a): the next review's step 0 reads zk-lean's `origin/main` from the scope table.
- N2: each fixture trips only its own limb, and the clean tree passes.
- N3(a): a fake toolchain returning `error: unknown constant 'foo'` for `foo` is rejected; a nonzero exit is rejected; a
  theorem inside `namespace S2` is audited as `S2.foo`.

**Recommended decision:** N1(a), N2 (removing the idle lane) and N3(a).

**Decision:** `[ ]` N1(a)+N2+N3(a) · `[ ]` N1(b)+N3(a) · `[ ]` N3(b) instead of N3(a) · `[ ]` defer

---

## O — The packaging scripts check no tools first (1, new)

`2026-12-07-packaging-script-no-tool-preflight`.

**Defect.** `finish_package.sh` ran about 13 minutes of xz compression and per-file hash checks on 2026-12-07, then
stopped at its step 8 on `zip: command not found`, and the rerun repeated the expensive steps. Neither it nor
`build_package.sh` checks its tools before starting.

**Where it lives.** `C:\Users\steph\Documents\TDA-Research\10-AI-Frontier-Research\sat-track\zenodo\rcyc-nm-k3\`, in the
TDA vault, outside git. The scripts build the Zenodo deposit for zk-lean's R_cyc(NM, K3) certificates. The run did
finish: zk-lean's `docs/RCYC-README.md` cites the deposit as DOI 10.5281/zenodo.24954491 (v1.0.0). **The scripts will
run again** for Path B's v1.1.0 deposit, and as of today neither has a preflight.

**Applied here (SKILL lane).** `tda-resource-preflight` 1.3.0 tells a TDL launch to check its cheap dependencies first.
That reaches TDL sessions only. The script was written in the zk-lean thread, which does not load TDL's skills.

**Proposed action (report-only here).** **O1:** before the Path B packaging run, add to step 0 of both scripts
`for t in xz tar zip python3 sha256sum; do command -v "$t" >/dev/null || die "missing tool: $t"; done`, or replace the
three `zip` calls with Python's `zipfile`, which the scripts already depend on.

**Control.** Run in a shell where `zip` is absent, the script stops at step 0 and names `zip`, within a second.

**Recommended decision:** O1. It is a few lines, and the next run is already planned.

**Decision:** `[ ]` O1 · `[ ]` defer · `[ ]` decline

---

## P — The commit prefix is unchecked on the path to `main` (1, new)

`2026-12-08-commit-prefix-unchecked-on-the-path-to-main`.

**Defect.** The prefix check in `.githooks/commit-msg` is live: 12 negative-control cases in
`tests/tools/test_commit_msg_hooks.py`, run by the required `admission-controls` job, and receipts in each worktree's
log. But it sees only commits made in a local checkout. Every commit on `main` is made by GitHub when a PR merges. The
repository squash-merges with `squash_merge_commit_title: COMMIT_OR_PR_TITLE`, so a PR with more than one commit lands
under its PR title, and nothing reads a PR title.

**Evidence that it has not bitten.** All 174 commits on `origin/main` since 2026-09-01 carry a valid prefix. The rule
holds on that path by practice.

**Proposed action.** **P1:** one workflow step on `pull_request` (types including `edited`) that fails when the title
lacks a `[RESULT|DECISION|NEGATIVE|PIPELINE|DATA|EXPLORE]` prefix. It stays advisory unless you add it to the ruleset.
The alternative is to record the path as a known limit beside the hook.

**Control.** A fixture event with an unprefixed title fails the step, and one with `[EXPLORE] SYS: x` passes.

**Recommended decision:** P1. It is cheap and puts the check on the path the subject takes.

**Decision:** `[ ]` P1 · `[ ]` known limit · `[ ]` defer

---

## Carried groups, unchanged

The defects, actions and controls are as written in the 2026-11-24 packet and #455. This week's state is in the table
above. Every limb now has a recommended answer.

| Group | Entries | Defect, in one line | Recommended |
|---|---|---|---|
| A | `2026-11-17-cancelled-required-check-run-keeps-prs-out-of-the-queue`, `2026-11-13-gh-pr-checks-rollup-misstates-a-rerun-check` | A cancelled required run leaves a CANCELLED context that `gh pr checks` prints as `fail`; no bypass states its reason | A4: a `tools/` command listing every run of each check name on a head. A5: keep the reason line, with `Bypass reason: wip` as a short form |
| D | `2026-11-11-review-census-probed-only-the-named-evasions`, `2026-11-11-ars-legacy-show-failed-on-every-proposal-since-wp9-3-1`, `2026-11-10-fallback-to-no-check-on-load-failure`, `2026-11-10-scope-item-missing-with-no-record-entry` | The runtime census follows only `ImportFrom` and plain `Assign`; no test runs every `ars legacy` read command; an unreadable foundation file skips the binding check; no check holds a package record to its split list | D1, D2, D4 as written. **D3: fail closed.** A foundation file that cannot be read refuses, with a control that runs an old checkout after an advance with that file unreadable. Deciding whether the case is reachable costs more than closing it |
| E | `2026-11-11-app-worktree-runs-the-main-checkouts-hooks-until-the-gate-is-run`, `2026-11-11-fresh-worktree-uv-sync-omits-pytest`, `2026-11-13-fresh-worktree-pytest-absence-recurred`, `2026-11-19-vault-bound-session-ran-in-a-cloud-container` | A session finds an outside `core.hooksPath`, a venv without pytest, or a missing vault only when it needs them | E1 and E3: one SessionStart line; E2: pre-commit refuses an outside hook directory |
| F | `2026-11-11-note-claimed-a-tool-prints-what-its-inputs-cannot-determine`, `2026-11-13-review-summary-list-dropped-a-reading-its-own-table-marks`, `2026-11-16-extractor-rule-specified-twice-without-a-run-on-the-governed-files` | Three design-note lessons have no text on `main` | F1 checklist entry "Output claims"; F2 generate or compare the "For Stephen" list; F3 a template line for selector scripts |
| G | `2026-11-17-commit-state-guard-fails-open-and-discards-the-cause`, `2026-11-17-shell-guards-do-not-match-the-mcp-shell-tools` | `commit-state-guard` fails open and discards the cause; the git-safety guards do not match the MCP shell tools | G1: record each fail-open's exception; G2: widen both matchers |
| H | `2026-11-17-review-fixes-pushed-after-their-pr-merged`, `2026-11-17-register-lint-flags-branches-carrying-an-open-prs-register-bytes` | A push to a merged PR's branch reaches no PR; the register lint calls an open PR's bytes stranded | H1, H2 as written. **H3: no.** A PR under independent review enters the queue only once the review's disposition is on its head, which is how #428's fixes went astray |
| J | `2026-11-19-snapshot-retire-needs-netlify-creds-not-provisioned` | Nothing records whether the retired links' open counts were deleted from the Netlify Blobs store `snapshot-opens` | J3: delete the store (or confirm it is empty) in the Netlify UI, then reply with the date |
| K | `2026-11-22-review-loop-briefs-prescribe-unreviewed-designs`, `2026-11-20-ellipsis-over-governing-rule-dropped-a-requirement` | Follow-up briefs prescribed designs no one attacked; a change log credited a correction to a review that never made it | K1, K2 (already practice), K3 |
| L | `2026-11-24-notation-guard-misses-the-unicode-subscript-the-papers-use`, `2026-11-24-dispatch-readiness-guard-watches-a-path-dispatch-no-longer-takes` | The notation guard misses `W₁` and script writes; the readiness guard watches a path dispatch no longer takes | L1; L2(a), handovers under the readiness guard |

**Decisions:** as in the Decision summary.

---

## This review's archival

| Entry | Status | Evidence |
|---|---|---|
| `2026-11-17-zktheoryweb-org-to-link-map-tracked-despite-rule` | CLOSED (superseded), archived | Closed on 2026-12-01: zktheoryweb PR 56 (`35d62ed`) removed the map and the rule. Moved verbatim to `archive/log-2026-12-08.md`, with a stub in `log.md` |
| `2026-11-17-edge-bundle-passed-locally-but-manifest-validation-failed-on-netlify` | CLOSED (superseded), archived | Closed on 2026-12-01: the same PR removed the only edge function. Moved the same way |
| `2026-12-08-resource-preflight-omits-cheap-dependency-checks` | ACTIONED (SKILL) | This PR: `tda-resource-preflight` 1.3.0 |

The 2026-12-01 `lean-proof` entry stays in full text: its edit is on #455, which has not merged. DEFERRED entries stay in
the log, since the `--intake` check reads them.

## Simplification sweep

- **Two entries archived**, both closed last week because their subject was deleted.
- **Merge #455** and its `lean-proof` entry archives next week.
- **Remove zk-lean's idle lane** (N2): no lane is in use since 2026-12-05, and removing the code is simpler than
  testing it. A future lane comes back with its fixtures.
- **Park what is not being decided** (M3): with no ruling here, most carried limbs would park next week.
- **Fold the twin** (S8, Group B), in its eleventh packet.
- **Two Lean acceptors.** N3 decides whether TDL keeps its own.
- **No skill is proposed for removal.** `tda-resource-preflight` grew by nine lines.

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
| O | 1 | 2026-12-07-packaging-script-no-tool-preflight |
| P | 1 | 2026-12-08-commit-prefix-unchecked-on-the-path-to-main |
| **Total** | **34** | |

---

## Lint and ledger check

| When | Tool | Result |
|---|---|---|
| Before this review's edits | `observation_log_lint.py --reachability . --close-conditions . --intake <list>` at `b25dd011` | `339 observation(s): 33 OPEN`. Reachability: 41 hashes, 0 stranded, 6 not commits here. Close conditions: 0 naming PRs (7 name none). Intake: 5 checked, 0 without a row |
| After the edits | same | `341 observation(s): 34 OPEN`. Reachability: 43 hashes, 0 stranded, 10 not commits here (the new ones are zk-lean's). Close conditions: 0 naming PRs (7 name none). Intake: 5 checked, 0 without a row |
| Register reachability | `check_register_reachability.py --repo .` | 430 unmerged branches, 0 stranded, 0 pending in open PRs |
| Bypass audit | `check_bypass_merges.py --days 7` | 0 bypassed updates to `main`, 0 problems |
| #455's ledger against today's log | `observation_log_lint.py <log> --packet <#455's packet>` | Fails on exactly one id, `2026-12-07-packaging-script-no-tool-preflight`, logged after #455 |
| This packet, against the final log | `observation_log_lint.py <log> --packet <this file>` | `ledger matches the 34 OPEN observation(s)` |

The close-condition check resolves TDL PRs only. The one close condition naming another tree, on
`2026-11-25-zk-lean-accept-sorry-build-check-never-fires` ("close when [fixtures] exist in a committed zk-lean tree"),
was checked by hand: unmet.

The log was edited once, by a script that refused to write unless:
- the log matched the bytes it had read (a backup taken first);
- the id order was unchanged, with the two new entries appended at the end;
- the OPEN set grew by exactly the new GATE entry;
- every noted entry kept its old text as a prefix, and every other entry not archived was unchanged apart from
  whitespace;
- the lint's structural checks came back clean.

The log is written back as UTF-8 with its BOM and CRLF throughout.

## Skills pass

**Inventory.**
- 79 skills under `.agents/skills/`. None changed on `main` since 2026-11-26. #455 holds `lean-proof` 1.1.0, unmerged.
- This PR takes `tda-resource-preflight` from 1.2.0 to 1.3.0. `sync_agent_skills.py --check` reports every synced skill
  IDENTICAL and `pack pins: 12 checked, 0 drifted`. `git grep` finds no pack pin on it in `.research-system` and no
  binding in `tests`, `contracts`, `.github` or `tools` beyond `tools/skill_sync_state.json`. #455 changes a different
  line of that file, so the two PRs do not conflict.
- The research-observer and `weekly-system-review` instructions were followed as written. M and N1 would change both.

**Cross-check of every OPEN group against the skills.** Groups A to N map as in #455; nothing in those skills changed.
The new entries:
- **O:** `tda-resource-preflight` sized workers, memory, disk and wall time, and had no line on a run's tools. That is
  the gap, applied in this PR and logged as `2026-12-08-resource-preflight-omits-cheap-dependency-checks`.
  `reproducibility-package-review` covers regenerating results, not building an archive, and `paper-repo-extract` mints
  its DOI through the GitHub integration, with no archive build. Neither needs a change.
- **P:** `commit-log` drafts commit messages. It could also say that a PR title follows the same rule, but with 174 of
  174 commits compliant, a skill line adds nothing a check would not. Not proposed.

**The SKILL-lane entries.** None was OPEN when the review started. The cross-check found one, and it is applied. No
SKILL-lane entry was escalated or skipped. The other skill text proposed in this packet (C2, F1, F2, K1, K3) sits on the
PROCESS and GATE lanes and waits for your decision.

**Compliance against the active cross-cutting principles.**
- The new line follows principle 9, a gate is a measured claim with a watched failure: the failure it describes was
  watched, on 2026-12-07, before the line was written. It also fits the system's "silent absence" principle: a missing
  tool should announce itself before the work, not after it.
- It sits in the skill's own Procedure step and Checklist, in their voice, and leaves the WSL section (principle 4)
  untouched.
- Nothing adds, weakens or removes a gate.

## Gate-liveness spot check

Two gates no packet has spot-checked before:

1. **`.githooks/commit-msg`** (prefix, BOM and template checks, and the results-under-another-prefix advisory).
   - Negative controls: `tests/tools/test_commit_msg_hooks.py`, 12 cases. They cover a missing prefix (rejected), a
     BOM (rejected), the template marker lines (rejected), a `PXX` placeholder (rejected), merges (allowed) and both
     advisory outcomes. The required `admission-controls` job runs the file.
   - Positive signal: every run appends a `hook=commit-msg-results` receipt to the checkout's own receipt log. The main
     checkout has none, because commits are made in worktrees: the 2026-12-01 review's worktree holds 2, for example.
   - Liveness: `install-git-hooks.py` reports `commit-msg` present and executable in `.githooks` in this worktree.
   - **Coverage: a finding.** The hook never sees the subjects `main` actually gets, which GitHub writes from PR titles
     (Group P).
2. **The red-nightly issue policy** (`tools/nightly_issue_policy.py`, #425, in `research-system-suite.yml`).
   - Negative controls: `tests/tools/test_nightly_issue_policy.py`, 10 cases, run by `admission-controls`. They include
     "a second red episode in the window stays open" and "episodes older than the window do not count".
   - Positive signal and watched firing on live data: on 2026-12-06 and 2026-12-07 it commented on #456 and left it
     open ("red episode 2 in 14 days"). That is the first live firing of that limb.
   - Coverage: it counts nightly issues only, so the queue and PR hits stay invisible to it (Group C).

The two control files passed in this review's worktree: **22 cases** (12 and 10). The probes were reads only. Receipts
were read with `grep -a`.

**Gates seen firing on live data this week:**
- **The suite lane and its baseline:** "new failure (not in baseline)" on the 2026-12-05 flake.
- **The red-nightly issue policy:** opened #456 and kept it open twice.
- **The sweep-cadence watchdog:** red on three runs (the 2026-12-01 PR run and the 2026-12-03 and 2026-12-04 dailies),
  each reporting the newest sweep 577 to 714 minutes old against the 480-minute bound. The `*/5` sweep cron ran 1 to 4
  times a day all week (18 runs from 2026-12-01 to 2026-12-08). The watchdog is informational, and no PR was waiting
  on a sweep.
- **The bypass audit:** 0 bypasses.
- **SessionStart:** the review-staleness line ("last ran 2026-12-01 (7 days ago)") and hook-currency (tree in force
  `1fba78aa`, `main` level with `origin/main`), both true.

**Suite runtime.** Nightly wall time ran 91 to 133 minutes, the longest on 2026-12-06. Last week's range was 92 to 134
minutes. No growth, so nothing to escalate.

## Coverage question

"Did anything go wrong this week that no gate, contract or invariant caught?"

| What went wrong | Caught by | Observation |
|---|---|---|
| The writer-lock flake reddened the nightly a second time in 14 days | the suite and its baseline; the issue policy kept #456 open, but no person has triaged it | `2026-11-10-nightly-writer-lock-flake-closes-its-own-issue-untriaged` (C) |
| A packaging run died at its last step on a missing tool and had to be redone | nothing | `2026-12-07-packaging-script-no-tool-preflight` (O); skill side applied |
| zk-lean added a relaxation lane to its acceptance gate with no negative control, then idled it a day later | nothing; its to-do list records it | `2026-11-25-zk-lean-gate-blind-to-statement-props-and-mutations-dir` (N) |
| #455's applied skill edit waited a week on undecided groups | this review's step 0 | `2026-11-24-applied-skill-edits-wait-on-the-packets-decisions` (M) |

Each maps to an existing entry. None is a numerical or statistical failure, so none goes to the invariant battery.

## This review's actions

1. Found the previous packet (#455, open, no reply) and re-resolved its groups against `origin/main` (`b25dd011`), the
   decision record, the vault and #455's thread, including its three bot findings.
2. Ran `git fetch origin` and the step-1 checks before and after the edits: the observation-log lint with
   `--reachability`, `--close-conditions` and `--intake`, the register-reachability lint and the bypass audit.
3. Read:
   - the ruleset;
   - the nightly runs, the failing shard's log and #456;
   - the sweep-cadence watchdog's failing runs;
   - the fail-open receipts in the main and worktree logs;
   - zk-lean `origin/main`, `accept.ps1` revisions 4 and 5, `docs/accept-gate-todo.md` and `docs/native-lane.json`;
   - the packaging scripts in the TDA vault.
   Checked MathUni, Counting Lives, codex_workflow and zktheoryweb for new material (none).
4. Cross-checked every OPEN group against the skills.
5. Spot-checked two gates and ran their control files (22 cases passed).
6. Created this branch from `origin/main` in the linked worktree `.claude/worktrees/system-review-2026-12-08`. Copied
   `.env`, provisioned the worktree with `uv sync --locked --all-extras` (with `TEMP` redirected), and checked the hooks.
7. Edited `tda-resource-preflight` in `.agents/skills/`, then synced and checked the mirror.
8. Added 8 Progress notes, logged 2 observations and archived 2, through one checked script. The backup is in
   `~/.claude/skill-updates/2026-12-08/log/`.
9. Updated `last-review-date.txt` to `2026-12-08`.
10. Opened this packet as a PR.
