# Review: the Atomic substrate plan's delivery strategy (2026-11-27)

Reviews the [governing plan](../plans/atomic-substrate-adoption-2026-11-12.md), its
[T1/T2 tracer specification](../plans/atomic-bullet-tracer-2026-11-15.md), the
[status ledger](../plans/atomic-substrate-status.md) and the
[execution journal](../plans/atomic-reconciliation-execution-2026-11-19.md), at root
`111b2f50`, intentd `27e1957`, cloudlands-fe `55a341ba`. The earlier
[architecture review](atomic-substrate-plan-review-2026-11-12.md) is not repeated here.

## Verdict

The section 12 delivery spine is the right strategy: one real, repeatable scenario per
stage (T1 Git-derived query, T2 native writing, T3 confirm/adopt/recover, T4 parallel
agents, T5 qualification and pilot), each with an observable exit condition, while the
safety invariants apply whenever they are exercised. Keep it.

What failed is execution against that strategy. Two weeks after the plan, no stage has
passed a single real run. T1's code was complete by 19 November, yet every attempt
stopped at environment setup (a denied socket bind in the agent's sandbox). Meanwhile
roughly 27,000 lines of plan, ledger, delivery map and validation JSON accumulated. The
plan is "feature by feature" in its spine, but in practice the bookkeeping, not the
scenario, became the unit of progress.

## What is practical and should stay

- **Tracer-first ordering (12.2, 12.3).** It forces the first failing seam to surface
  early instead of building broad component lanes. Only three tickets are active.
- **Git-first evidence and read-only knowledge before native authority (D9, D10).** The
  first user value (task → change → explainable query) needs no source-authority change.
- **Honest pass semantics (12.1).** A scripted provider, empty query or setup failure
  cannot become a pass. This is why the T1 report has `qualifiedRealT1Pass`.
- **Full-scope bundles retained (12.9).** Later stages cannot silently drop requirements.

## Problems, in order of cost

1. **Execution environment was never treated as a prerequisite ticket.** T1 needs a host
   with local IPC; T2 needs a Linux runtime with unprivileged namespaces and pidfd. Both
   were discovered as blockers by running, then recorded as blockers, and work moved to
   other lanes. An environment is a T1/T2 ticket, not a footnote. T2 still has no
   admitted runtime: macOS cannot satisfy it and the Docker attempt failed at bubblewrap.
2. **Evidence bookkeeping outgrew the work.** 361 hash-protected definitions, a 677-line
   status ledger mixing historical and current receipts, and a journal with three
   generations of "current" make the cursor hard to find. A protected-prose guard also
   makes the plan expensive to amend when a real run teaches something.
3. **User value arrives only at T5.** The read-only knowledge layer on Git workspaces
   (D10) is the earliest shippable feature, but it sits inside the T5 bundle. After T1
   passes, it can be a Labs feature without native authority.
4. **Fork divergence tax.** The work lives on own-fork mains; each upstream refresh costs
   a reconciliation pass (three so far). Upstreamable, inert slices (neutral VCS
   contracts, seam lint, the Git evidence ledger) should land upstream behind flags early,
   so the fork carries only the active tracer.
5. **T1's third ticket is unfinished.** No cloudlands-fe code exposes the tracer report
   from the task/evidence UI; only the CLI report exists.

## Strategy

1. **Run T1 now, where it can run.** Build the pinned tracer and host fresh, run the real
   scenario with an authenticated provider, and fix the first failing seam at its cause.
   Record the real result, pass or fail, as the single current cursor.
2. **Finish T1's UI ticket**, which surfaces the same report from the task evidence view.
3. **Provision the T2 runtime as a ticket before T2 code:** a Linux x64 VM or CI runner
   with user namespaces enabled. Without it, T2 cannot start honestly.
4. **Promote the read-only knowledge layer on Git to the first Labs feature** after T1,
   in parallel with T2's runtime work. It reuses T1's import/query/association path.
5. **Collapse the cursor.** Keep one short "current cursor" section at the top of the
   status ledger; move dated receipts below it as history.
6. **Upstream inert slices** opportunistically, to shrink each reconciliation.

## Execution record

Strategy step 1 is done: T1 passed its first real codex run on 28 November after five
seam fixes. Fourteen attempts each surfaced the next failing seam, which supports the
review's main point: the run, not the ledger, finds the work. Its command, evidence and
fixes are in the [status ledger](../plans/atomic-substrate-status.md#current-cursor-28-november-2026).
The next step is strategy step 2, the task/evidence UI ticket.
