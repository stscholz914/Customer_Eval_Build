# Guide 05: Gate reviews

Each of the first three weeks of the evaluation ends in a gate: a short review where the group agrees whether to move on, adjust or stop that thread. This guide gives, for each gate, the agenda, the evidence checklist, the decisions to take, a five-bullet summary template and a Scout prompt that drafts the summary from the evidence. Targets in the plan are proposals. Where there is no baseline, measure first and agree the threshold at the gate. Dev/test tenant and synthetic data only. Several features involved are Preview.

Plan reference: all use cases. Gate 1 at plan days 6 to 7, Gate 2 at plan days 13 to 14, Gate 3 at plan day 21, covering success criteria SC-1 to SC-3 (Gate 1), SC-4 to SC-6 and SC-15 (Gate 2) and SC-7 to SC-10 and SC-16 (Gate 3). See the [30-day plan](../30-Day-Plan/README.md).

## Before you start

- The guides that feed each gate: [Guide 01](01-Control-Plane-Integration.md) (Gate 1), [Guide 02](02-Discovery-and-Shadow-AI.md) (Gate 2), [Guide 03](03-Containment-Drills.md) and [Guide 04](04-Data-Security-Purview.md) (Gate 3).
- A shared tracker with open items, owners and dates, and the [Scorecard](../Templates/Scorecard.md), [Responsibility-Map](../Templates/Responsibility-Map.md) and [Effort-Log](../Templates/Effort-Log.md) templates, kept current.
- Roles: the evaluation lead chairs. Attendees are the use case owners plus the identity, SOC, data protection and endpoint measurement owners named in Phase 0. A 30-minute weekly checkpoint runs in addition to the gate.
- Time allowance (Proposed): 45 to 60 minutes per gate.

## Three ways to do this

### (a) With Microsoft Scout

Use the per-gate prompts below. Each drafts a summary from the evidence files and the scorecard, and never decides for the group.

### (b) Manually

1. Two working days before the gate, ask each owner to update the scorecard rows they own: result, evidence link, status.
2. One day before, circulate the evidence checklist and the draft five-bullet summary.
3. Run the agenda, record decisions and owners in the tracker, and set the status of each success criterion (Not started, In progress, Met, Not met, Open).
4. After the gate, log new product questions in the second table of the Scorecard so they are asked in writing.

### (c) Microsoft documentation

- [Microsoft Agent 365 overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)
- [Agent Registry in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-registry-overview)
- [Microsoft Graph overview](https://learn.microsoft.com/en-us/graph/overview)
- [DSPM for AI](https://learn.microsoft.com/en-us/purview/dspm-for-ai)

## Gate 1: all five planes delivering (plan days 6 to 7)

Question for the group: does each plane deliver records, with which fields, how fast, and who closes the gaps.

Agenda:

1. Walk through the per-plane table: delivering, fields, identifiers, first record time (10 minutes).
2. Latency: measured event-to-arrival per plane, and the endpoint baseline recorded on day 4 (10 minutes).
3. DSPM for AI one-click policies switched on in audit or simulation mode on day 5 (5 minutes).
4. Gaps, causes and owners (15 minutes).
5. Decisions and next week (10 minutes).

Evidence checklist:

- [ ] Smoke test: one scripted transaction with a record from each plane (SC-1).
- [ ] Per-plane fields and identifiers, and event time versus arrival time (SC-2).
- [ ] Any plane not delivering, with cause and owner (for example a new Entra diagnostic setting still within its multi-hour wait, a missing Monitoring Metrics Publisher role, a Purview subscription within 12 hours).
- [ ] Registry read path tested: `agentRegistry` status and package catalog count.
- [ ] Endpoint before-measurements by your own tools.
- [ ] Effort log started, with hours and configuration versus code.

Decisions:

- Latency thresholds per plane, agreed from the baseline.
- Whether to proceed with the plane that is not delivering, work around it, or stop that thread.
- Which platform receives which plane (registry and approval, enforcement, user-facing), if now known.

Five-bullet summary template:

- Planes delivering: <N> of 5. Not delivering: <PLANE and CAUSE and OWNER>.
- Latency (median, worst case) by plane: <VALUES>. Agreed thresholds: <VALUES or "to set">.
- Fields and identifiers confirmed: <LIST>. Unconfirmed: <LIST marked Open>.
- Registry read path: <WORKING PATH and STATUS>. Preview items to watch: <LIST>.
- Decision: <MOVE ON, ADJUST or STOP>, with actions and dates: <LIST>.

Scout prompt:

```text
Draft the Gate 1 summary for the Agent 365 evaluation in a dev/test tenant. Read Eval\Templates\Scorecard.md, Eval\Templates\Effort-Log.md
and the evidence files in <EVIDENCE_FOLDER>. Fill the five-bullet template: planes delivering, latency by plane, fields and identifiers
confirmed, registry read path, and the proposed decision. Use only evidence that exists; write "Open" for anything missing and list
what is missing. Do not change any tenant setting, sign in, or delete anything. Do not decide for the group: label the decision as
"proposed". No customer data; synthetic data only. Show the file paths you used.
```

## Gate 2: discovery reconciled, registry and identity flowing (plan days 13 to 14)

Question for the group: was every seeded agent found and identified, and do registry and identity records reach the control plane.

Agenda:

1. Discovery coverage by platform: found, missed, unapproved (10 minutes).
2. Reconciliation result against the approved list, every difference explained (15 minutes).
3. Identity, owner and sponsor per agent, and the agents that cannot have an Entra identity (10 minutes).
4. Least-privilege result for the created agent (5 minutes).
5. Containment targets: agree what time to block is acceptable before Week 3 (10 minutes).

Evidence checklist:

- [ ] Seeded estate versus discovered estate (SC-4).
- [ ] Reconciliation output versus the plan of planted differences (SC-6).
- [ ] Identity, owner and sponsor table for every agent in scope (SC-5).
- [ ] `Show-NoSecrets`, `Show-Identity` and `Ask-Agent` output, blueprint Credentials page (SC-15).
- [ ] Shadow AI findings, including the browser-extension and IDE agents (Open unless your team seeded them).
- [ ] Registry and identity records visible in the control plane.
- [ ] Mapping to your shadow AI requirement from Phase 0 item 0.5.

Decisions:

- Whether coverage without the SDK on every agent, and third-party platform coverage, is acceptable as reported.
- Which gaps need a product question to Microsoft.
- Containment target for time to block, to be used at Gate 3.
- Confirm drills S3, S4 and S5 and the agent identities each may disable.

Five-bullet summary template:

- Coverage: <FOUND> of <SEEDED> agents found. Missed: <LIST>. Unapproved: <LIST>.
- Reconciliation: <N> differences, all explained: <YES or NO>. Unexplained: <LIST>.
- Identity: <N> of <N> in-scope agents with identity, owner and sponsor. Exceptions: <LIST and REASON>.
- Least privilege: no secret found <YES or NO>; granted call <RESULT>; ungranted call <RESULT>.
- Decision: <MOVE ON, ADJUST or STOP>. Containment target agreed: <VALUE>.

Scout prompt:

```text
Draft the Gate 2 summary for the Agent 365 evaluation in a dev/test tenant. Read Eval\Templates\Scorecard.md and the evidence in
<EVIDENCE_FOLDER> for SC-4, SC-5, SC-6 and SC-15. Fill the five-bullet template. Build a table of every seeded agent with found yes
or no, platform, identity, owner, sponsor, and approved-list classification. List every reconciliation finding that was not planted and
what explains it. Write "Open" for anything missing. Do not change anything in the tenant, sign in, or delete anything. Mark the
decision as "proposed". Synthetic data only.
```

## Gate 3: containment, write-back and Copilot DLP results (plan day 21)

Question for the group: how fast is a rogue agent contained, what exactly is stopped on each platform, does a signal drive a block through a supported interface, and what did Purview find.

Agenda:

1. Timing table for S3, S4 and S5, with and without the wait for a person (15 minutes).
2. Stop matrix per platform (10 minutes).
3. Write-back result and the interface needed where it did not work (10 minutes).
4. Network control evidence: the GSA block with a connection ID (5 minutes).
5. DSPM for AI and Copilot DLP results, including the unlabelled-transcript gap (10 minutes).
6. Decisions and Week 4 plan (10 minutes).

Evidence checklist:

- [ ] Timing table per drill (SC-7).
- [ ] Stop matrix per in-scope platform, including third-party agents (SC-8).
- [ ] Broker proposal, approval, read-back and Entra audit record (SC-9).
- [ ] GSA traffic log row for the blocked call and allow rows for the others (SC-16).
- [ ] Nine prompt results and Activity explorer detections (SC-10).
- [ ] Confirmation that every test agent identity was enabled again.
- [ ] Effort log, including hours spent on write-back.

Decisions:

- Whether the measured times meet the target agreed at Gate 2, or what target is proposed.
- Which stop-matrix gaps (for example third-party runtime) become product questions or recommendations.
- Whether write-back is adequate or an interface is needed from the receiving platform.
- Which Purview recommendations go into the readout.

Five-bullet summary template:

- Time to block: S3 <S>, S4 <S>, S5 <S>, each with and without the wait for a person. Target: <VALUE>.
- Stopped per platform: identity <RESULT>, session or token <RESULT>, runtime activity <RESULT>. Not stopped: <LIST>.
- Write-back: <WORKS or GAP>. Interface needed: <VALUE>. Effort: <HOURS>.
- Network control: <TOOL> blocked (<CODE>), others allowed, connection ID recorded <YES or NO>.
- Purview: policy types deployed <LIST>; detections for <N> of <N> seeded cases; gap reproduced <YES or NO>.

Scout prompt:

```text
Draft the Gate 3 summary for the Agent 365 evaluation in a dev/test tenant. Read Eval\Templates\Scorecard.md and the drill evidence in
<EVIDENCE_FOLDER> for SC-7, SC-8, SC-9, SC-10 and SC-16. Fill the five-bullet template. Recompute the time gaps from the recorded UTC
timestamps and show the arithmetic. State plainly that reference timings are reference-only and the measured times are from one run
per drill. Write "Open" for anything missing. Do not change anything in the tenant, sign in, or delete anything. Mark the decision as
"proposed". Synthetic data only.
```

## Known limits and findings

- Gate timings depend on source delays outside the evaluation team's control: a new Entra diagnostic setting can take hours to deliver, Purview audit content up to 12 hours the first time, and the Global Secure Access log about 220 seconds in the reference run. Do not judge a plane that is inside its wait.
- Labels can take up to a day to propagate and policies about an hour, which affects when Purview results can be judged.
- The registry call `agentRegistry/agentInstances` returned HTTP 502 in the reference tenant. The Copilot package catalog (`/beta/copilot/admin/catalog/packages`) is the working read path. Report whichever works at Gate 1.
- The device and the control plane in the reference environment were shut down nightly by automatic shutdown. Check they are running before a gate that depends on a live drill.
- Reference results and timings in the guides are reference-only. Gate decisions use your own measured results.
