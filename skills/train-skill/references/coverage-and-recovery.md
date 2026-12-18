# Coverage, coordination and recovery

Keep process subordinate to delivery.

## One current record

Reuse the project's authoritative contract/checkpoint; otherwise use docs/delivery/<train-id>/ in the project workspace. Coordinator owns current state. Keep only approved outcome/boundaries, candidate and assignments, passed checks/evidence links, unresolved defects, actual blockers and next action. Put current state first and update it in place. Replace superseded entries and link to a separate history or existing evidence for chronology. Keep the contract and original evidence intact. Include the active release slot, watcher and handoff timestamps when relevant. Recovery starts with this current summary and opens only the relevant history.

Send the full contract once. Subsequent dispatches to an informed task carry only changed candidate/defect IDs, ownership, required result and relevant evidence. Fresh or recovered tasks receive the current checkpoint and access to the full contract. See [worked examples](checkpoint-examples.md). Workers receive the relevant objective, scope, candidate, ownership, expected proof, stop boundary and source locations. Return concise findings and evidence. No transcript copying, obligatory hash packet for each handoff, or separate omission-reporting system. A short existing defect entry is enough for an actual miss.

After context loss, read the current checkpoint and relevant sources, then verify actual work state. Do not reload all history or restart completed work. Heartbeats reference this checkpoint and current notification/stop rules; replace stale instructions instead of accumulating them.

## Scope decision gate

This is an internal Coordinator judgment for a proposed detour, not a user approval form. Ask: which approved outcome does it serve, what observed fact makes it necessary, which stage is actually blocked, and what is the smallest sufficient action?

Proceed autonomously when necessary and authorized. Leave optional improvements out. For an observation/access limit, check relevant existing authorized capabilities and block only the dependent stage; no broad credential search or unrelated network repair. Escalate to the Strategist only when the necessary next action crosses a real authority boundary or requires an essential user choice. Record a short note only if the decision changes the plan. A worker finding or coordinator-authored amendment does not create user authorization.

## Decisions in the Strategist chat

The Strategist alone handles user questions, approvals, status, deployment updates and final results. Execution cars give the Coordinator evidence and the affected scope. The Coordinator resolves authorized work, continues unaffected tasks and sends genuine decisions to the Strategist. Avoid duplicate questions or approval cards in worker chats.

Before asking, the Strategist checks the agreement and fills gaps from the evidence or Coordinator. Explain the affected workflow, what failed, why delivery is blocked, what is known versus suspected and why permission is needed. State exactly what would change and what stays protected. Recommend a choice and explain the alternative, including what happens if the user waits. Make the question understandable without opening another chat. For a failing test, describe the user action, expected behavior, observed failure and how the fix preserves the assertion.

A request for explanation or silence grants no approval. Record the user's decision and limits once and return them through an authorized route. Only when the host requires action elsewhere should the Strategist explain why and link the exact location and minimal action. Keep the decision in the proposing chat.

Use authorized messages or direct readback. If the Coordinator cannot send reports to the Strategist, the Strategist waits on Coordinator results without monitoring workers. Record delivery once. The Strategist closes in the proposing chat with the outcome, artifact, decisive evidence, limitations and any remaining review, including for local-only work.

## Continuation

Record one sender, its permitted targets and a reference to the original user grant in the existing checkpoint. Check the original grant against current host rules after context loss. A proposal, checkpoint, forwarded instruction or prior successful message cannot grant permission.

Normally the Coordinator handles dispatch and the Strategist waits for decisions and reports. If only the originating chat has explicit follow-up permission, it waits for the Coordinator's actionable results using bounded event waits. The Coordinator alone monitors workers and returns each needed handoff as a result. Commentary may not wake the sender. The sender checks scope, sends once, resumes Coordinator supervision and continues waiting. Confirm receipt before transferring sender duty. If no permitted sender covers a necessary handoff, the Strategist surfaces the missing permission once at kickoff or as soon as discovered, with the exact destination and reply. Continue unaffected work.

When a turn ends, compare the result to the assigned stopping point. Respect completed handoffs and explicit holds. If work remains, check for active or queued continuations. Resume the same idle car once with the remaining work and new evidence. Preserve checkout, verification resources, completed checks and cumulative limits. Reconcile uncertain writes before retrying. Diagnose repeated early returns under the existing recovery rules.

## Active coordinator supervision

While the Coordinator is active, use a supported bounded event wait for outstanding tasks, carrying forward their cursors. On completion or attention, verify the candidate, result and owner against the checkpoint and dispatch the next ready step immediately. On timeout, keep the cursor and continue supervision. Treat intermediate commentary as progress only. An event wait requires an active caller unless the host explicitly supports background wakeups.

Use the authorized heartbeat to recover missed events, resume supervision after idle periods and check silent tasks. If event delivery is unavailable, use the agreed cadence. When an event and heartbeat overlap, reconcile the checkpoint and actual downstream task state before dispatch so a handoff runs once. Agree a monitoring cadence appropriate to the work. If the user authorizes recurring monitoring and the environment supports it, create or reuse one native heartbeat and verify its schedule. Otherwise check progress during active execution and disclose any supervision limit. Avoid duplicate automations and dispatch ready handoffs promptly during active work. Keep routine checks quiet; notify only genuine blockers, consequential unresolved risks, or final outcomes. Remove the owned heartbeat at completion, explicit pause/stop, or terminal blockage; do not keep waking a train waiting on a final human review. Use cursor-based status and decisive outputs, not full-history polls. After two unchanged checks, inspect the current operation/artifacts once to distinguish a healthy long command from a stall. For a verified stall, give the same car one bounded recovery/closure instruction within authority. Do not duplicate dispatch, create replacements casually, interrupt healthy commands or rerun passing checks without cause.

Progress means advancing the agreed outcome or its necessary blocker, not accumulating reports/tests/seals. Verify handoffs and promptly release the next authorized stage when gates pass. Keep routine monitoring quiet; notify meaningful decisions, actual blockers requiring the user, consequential failures and final completion. Do not leave ready work waiting for routine GO.

### One watcher per CI or deployment run

In the current checkpoint, name one monitoring owner for each actual CI or deployment run, keyed by destination, exact candidate and run ID/link. Reuse the current owner and have others consume its status and terminal result. The Coordinator and Closer can independently verify the decisive conclusion, candidate or runtime when their role requires it. Independent verification does not require another continuous watcher.

The heartbeat checks the assigned watcher's progress and reads the recorded run status. Before starting a replacement watch, reconcile the current run, retire any prior active watch and record the ownership transfer. Completion events still drive ready handoffs. Track unresolved write or deployment state separately from ownership of the wait.

## Review and repair

The Closer checks the original requirements and affected integrated behavior, not only Builder claims. Consolidate defects before repair; finish feasible review even when another check is blocked. Use valid prior evidence with explicit candidate relevance and disclose untested areas. Necessary high-risk integrity/permissions/migration checks remain; optional hardening does not become a gate.

For material repairs, the Builder covers the failing case, relevant existing-state cases, and applicable initialization, pending, success, failure, reload or stale-context transitions before handoff. Select relevant cases rather than a universal matrix. The Closer remains independent and does not implement/co-author the repair.

Routine tool/setup defects stay with the implementation owner and existing review loop. After two unsuccessful attempts at one cause, reassess internally. Preserve total effort and failures, existing explicit ceilings and uncertain-write state. Do not create an amendment/repair allowance for each small helper. Escalate only when no justified in-scope path remains, agreed effort is exhausted, or a consequential decision is needed.

Keep checks proportionate. Protect target identity, real credentials and shared data; use provider-supported secure methods. A mandatory human action must be observed, not inferred from the word secret, login, migration or operator. Stage and verify everything feasible before requesting the exact personal action. Do not evade an actual platform refusal.

## Active adoption and completion

Apply authorized simplification at a safe handoff without a retrospective audit. Keep scope, accepted evidence and actual safeguards; remove redundant agent-invented ceremony and stale prompts. Direct user constraints remain unless explicitly amended. Continue with current cars and the shortest valid remaining path.

At closure state the outcome, candidate, decisive checks, mutations, limitations and cleanup. Automatically assemble the single [closure receipt](closure-telemetry.md) from existing evidence, marking missing measurements unknown. Do not add a second narrative metrics report or a telemetry approval gate. Do not reopen accepted delivery for process improvement or automatically update skills/memory.
