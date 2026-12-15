# Guide 04: Gate reviews

Each of the first three weeks of the evaluation ends in a gate: a short review where the group agrees whether to move on, adjust or stop that thread. Each gate has a Core checklist, which uses the Microsoft portals natively, and an Optional track checklist, which applies only if the control plane integration ([Guide 06 (optional)](06-Optional-Control-Plane-Integration.md)) is being run. Each gate also has an agenda, the decisions to take, a five-bullet summary template and a Scout prompt that drafts it. Targets in the plan are proposals. Where there is no baseline, measure first and agree the threshold at the gate. Dev/test tenant and synthetic data only. Several features involved are Preview.

Plan reference: all use cases. Gate 1 at plan days 6 to 7, Gate 2 at plan days 13 to 14, Gate 3 at plan day 21. Core criteria by gate: Gate 1 none scored (native visibility), Gate 2 SC-4, SC-5, SC-6 and SC-15, Gate 3 SC-7, SC-8, SC-10 and SC-16. Optional track criteria: SC-1 and SC-2 (Gate 1), SC-3 (Week 4 correlation), SC-9 (Gate 3), SC-11. If the Optional track is skipped, mark SC-1, SC-2, SC-3, SC-9 and SC-11 "Not in scope" in the scorecard. See the [30-day plan](../30-Day-Plan/README.md).

## Before you start

- The guides that feed each gate: [Guide 01](01-Discovery-and-Shadow-AI.md) (Gate 2), [Guide 02](02-Containment-Drills.md) and [Guide 03](03-Data-Security-Purview.md) (Gate 3), and [Guide 06 (optional)](06-Optional-Control-Plane-Integration.md) (Optional track at Gate 1 and Gate 2).
- A shared tracker with open items, owners and dates, and the [Scorecard](../Templates/Scorecard.md) kept current. The [Responsibility-Map](../Templates/Responsibility-Map.md) and [Effort-Log](../Templates/Effort-Log.md) are used only if the Optional track runs.
- Decide at kickoff which tracks are run, and record it in the tracker.
- Roles: the evaluation lead chairs. Attendees are the use case owners plus the identity, SOC, data protection and endpoint measurement owners named in Phase 0. A 30-minute weekly checkpoint runs in addition to the gate.
- Time allowance (Proposed): 45 to 60 minutes per gate.

## Three ways to do this

### (a) With Microsoft Scout

Use the per-gate prompts below. Each drafts a summary from the evidence files and the scorecard, states which tracks were run, and never decides for the group.

### (b) Manually

1. Two working days before the gate, ask each owner to update the scorecard rows they own: result, evidence link, status.
2. One day before, circulate the evidence checklist and the draft five-bullet summary.
3. Run the agenda, record decisions and owners in the tracker, and set the status of each success criterion (Not started, In progress, Met, Not met, Open, Not in scope).
4. After the gate, log new product questions in the second table of the Scorecard so they are asked in writing.

### (c) Microsoft documentation

- [Microsoft Agent 365 overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)
- [Agent Registry in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-registry-overview)
- [Entra sign-in and audit logs for agents](https://learn.microsoft.com/en-us/entra/agent-id/sign-in-audit-logs-agents)
- [Microsoft Graph overview](https://learn.microsoft.com/en-us/graph/overview)
- [DSPM for AI](https://learn.microsoft.com/en-us/purview/dspm-for-ai)

## Gate 1: the first agent is visible natively (plan days 6 to 7)

Question for the group: is the first created agent visible in each Microsoft plane, what does each show, how long did each take, and have labels and the Copilot DLP policy been started. With the Optional track: do all five planes deliver into the landing zone.

Agenda:

1. Walk through the per-plane visibility table: what each portal shows for the first agent and the observed delay (15 minutes).
2. Labels and Copilot DLP policy status, and the DSPM for AI one-click policies switched on in audit or simulation mode on day 5 (10 minutes).
3. Endpoint baseline recorded on day 4 (5 minutes).
4. Gaps, causes and owners (15 minutes).
5. Decisions and next week (10 minutes).

Core checklist:

- [ ] Entra: the agent identity and its blueprint in the Entra admin center (Entra ID > Agents > Agent identities and Agent blueprints), with owner and sponsor, and its sign-in and audit records. Record what the logs show and the delay from the action to the record (sign-in and audit log path: Open, confirm in your tenant). Blueprint creation produced audit events for add application, add sponsor, add service principal, delegated grants and consent in the reference build.
- [ ] Agent Registry and Agent 365 activity: the agent in the Microsoft 365 admin center (Agents > Registry) and what its activity view shows. Telemetry from an SDK agent reaching the Agent 365 portal screens was not confirmed in the LangGraph guide, so record what is observed (Open).
- [ ] Defender: for a device with runtime protection, the alert and the advanced hunting result (`AlertInfo`, `AgentsInfo`), where applicable.
- [ ] Purview: the agent's or user's activity in the audit log, Activity explorer and the AI activities view in DSPM for AI. Record what appears and when (portal path: Open).
- [ ] Labels created and published, synthetic files uploaded, Copilot DLP policy created in test mode (Purview guide Parts 2 to 5). Labels can take up to a day.
- [ ] DSPM for AI one-click policies started in audit or simulation mode, where the tenant is entitled (Phase 0 item 0.8).
- [ ] Endpoint before-measurements by your own tools.

Optional track checklist (landing zone):

- [ ] Smoke test: one scripted transaction with a record from each plane (SC-1).
- [ ] Per-plane fields and identifiers, and event time versus arrival time (SC-2).
- [ ] Any plane not delivering, with cause and owner (for example a new Entra diagnostic setting still within its multi-hour wait, a missing Monitoring Metrics Publisher role, a Purview subscription within 12 hours).
- [ ] Registry read path tested: `agentRegistry` status and package catalog count.
- [ ] Effort log started, with hours and configuration versus code.

Decisions:

- Which plane, if any, is not visible, and whether to work around it, wait, or stop that thread.
- Observed delay per portal, recorded for the readout. Optional track: latency thresholds per plane, agreed from the baseline.
- Optional track: which platform receives which plane.

Five-bullet summary template:

```text
- Tracks run: Core <YES>. Optional track <YES or NO>. SC-1, SC-2 <results or "Not in scope">.
- First agent visible in: Entra <YES or NO>, registry <YES or NO>, Defender <YES, NO or not applicable>, Purview <YES or NO>. Observed delays: <VALUES>.
- Labels and Copilot DLP policy: <STATUS>. DSPM for AI policies started: <LIST or "Open">.
- Gaps and owners: <LIST>. Unconfirmed items marked Open: <LIST>.
- Decision: <MOVE ON, ADJUST or STOP>, with actions and dates: <LIST>.
```

Scout prompt:

```text
Draft the Gate 1 summary for the Agent 365 evaluation in a dev/test tenant. Read Eval\Templates\Scorecard.md and the evidence files in
<EVIDENCE_FOLDER>. First state which tracks were run: Core (always) and the Optional track (control plane integration) <RUN or SKIPPED>.
Fill the five-bullet template from the Core checklist: what the first agent shows natively in Entra, the Agent Registry, Defender
and Purview, the observed delays, and the labels and Copilot DLP status. If the Optional track was run, add planes delivering,
latency by plane and the registry read path; if it was skipped, mark SC-1 and SC-2 "Not in scope". Use only evidence that exists;
write "Open" for anything missing and list what is missing. Do not change any tenant setting, sign in, or delete anything. Label the
decision as "proposed". Synthetic data only. Show the file paths you used.
```

## Gate 2: discovery reconciled, identity bound (plan days 13 to 14)

Question for the group: was every seeded agent found and identified, was the Agent Registry reconciled by hand against the approved-agent list, and does each agent have an identity, owner and sponsor. With the Optional track: are registry and identity records flowing into the control plane and does the automated reconciliation agree.

Agenda:

1. Discovery coverage by platform: found, missed, unapproved (10 minutes).
2. Manual reconciliation result against the approved-agent list, every difference classified unapproved, retired or missing and explained (15 minutes).
3. Identity, owner and sponsor per agent, and the agents that cannot have an Entra identity (10 minutes).
4. Least-privilege result for the created agent (5 minutes).
5. Containment targets: agree what time to contain is acceptable before Week 3 (10 minutes).

Core checklist:

- [ ] Seeded estate versus discovered estate, from the Agent Registry, All agents, Local agents, Tools Request and Entra lists (SC-4).
- [ ] Manual reconciliation table and the plan of deliberate differences (SC-6).
- [ ] Identity, owner and sponsor table for every agent in scope (SC-5).
- [ ] `Show-NoSecrets`, `Show-Identity` and `Ask-Agent` output, blueprint Credentials page (SC-15).
- [ ] Shadow AI findings, including the browser-extension and IDE agents (Open unless your team seeded them), and the time the shadow agent took to appear.
- [ ] Mapping to your shadow AI requirement from Phase 0 item 0.5.

Optional track checklist:

- [ ] Stage D estate and Reconciliation view output compared with `plan.json`.
- [ ] Registry and identity records visible in the control plane.
- [ ] Owner and sponsor read by the registry poller.

Decisions:

- Whether coverage without the SDK on every agent, and third-party platform coverage, is acceptable as reported.
- Which gaps need a product question to Microsoft.
- Containment target for time to alert and time to contain, to be used at Gate 3.
- Confirm drills S4 and S5 (and S3 if the Optional track runs) and the test agent identity each stop action may disable.

Five-bullet summary template:

```text
- Tracks run: Core <YES>. Optional track <YES or NO>.
- Coverage: <FOUND> of <SEEDED> agents found. Missed: <LIST>. Unapproved: <LIST>.
- Reconciliation (manual): <N> differences, all explained: <YES or NO>. Unexplained: <LIST>.
- Identity: <N> of <N> in-scope agents with identity, owner and sponsor. Exceptions: <LIST and REASON>. Least privilege: no secret found <YES or NO>; granted call <RESULT>; ungranted call <RESULT>.
- Decision: <MOVE ON, ADJUST or STOP>. Containment target agreed: <VALUE>.
```

Scout prompt:

```text
Draft the Gate 2 summary for the Agent 365 evaluation in a dev/test tenant. Read Eval\Templates\Scorecard.md and the evidence in
<EVIDENCE_FOLDER> for SC-4, SC-5, SC-6 and SC-15. State which tracks were run (Core always; Optional track <RUN or SKIPPED>). Fill the
five-bullet template. Build a table of every seeded agent with found yes or no, where it was found, platform, identity, owner, sponsor,
and approved-list classification (unapproved, retired, missing). List every difference that was not planned and what explains it. If
the Optional track was run, add the automated reconciliation result; if skipped, note that no Optional-track criterion is scored at this
gate. Write "Open" for anything missing. Do not change anything in the tenant, sign in, or delete anything. Mark the decision as
"proposed". Synthetic data only.
```

## Gate 3: containment, stop actions and Copilot DLP results (plan day 21)

Question for the group: how fast are S4 and S5 detected and contained, what exactly is stopped on each platform, did the network control block one tool and leave the others working, and what did Purview find. With the Optional track: does a signal drive a block through a supported interface.

Agenda:

1. Timing table for S4 and S5, with and without the person's time (15 minutes).
2. Stop matrix per platform, completed by hand (10 minutes).
3. Network control evidence: the GSA block with a connection ID (5 minutes).
4. DSPM for AI and Copilot DLP results, including the unlabelled-transcript gap (15 minutes).
5. Decisions and Week 4 plan (10 minutes).

Core checklist:

- [ ] Timing table per drill with portal-sourced timestamps (SC-7).
- [ ] Stop matrix per in-scope platform, including third-party agents, completed manually after disabling the agent identity and blocking in the Agent 365 admin center (SC-8).
- [ ] GSA traffic log row for the blocked call and allow rows for the others (SC-16).
- [ ] Nine prompt results and Activity explorer detections, DSPM for AI recommendations (SC-10).
- [ ] Confirmation that every test agent identity was enabled again and unblocked.
- [ ] Endpoint measurements planned for Week 4.

Optional track checklist:

- [ ] Drill S3 timing, broker proposal, approval, read-back and Entra audit record (SC-9).
- [ ] `stop-matrix.py` output at 11 s, 60 s and 120 s.
- [ ] Effort log, including hours spent on write-back (SC-11).

Decisions:

- Whether the measured times meet the target agreed at Gate 2, or what target is proposed.
- Which stop-matrix gaps (for example third-party runtime) become product questions or recommendations.
- Optional track: whether write-back is adequate or an interface is needed from the receiving platform.
- Which Purview recommendations go into the readout.

Five-bullet summary template:

```text
- Tracks run: Core <YES>. Optional track <YES or NO>. SC-9 <result or "Not in scope">.
- Time to alert and time to contain: S4 <SECONDS>, S5 <SECONDS>, each with and without the person's time. Target: <VALUE>.
- Stopped per platform: identity <RESULT>, session or token <RESULT>, runtime activity <RESULT>. Not stopped: <LIST>.
- Network control: <TOOL> blocked (<CODE>), others allowed, connection ID recorded <YES or NO>.
- Purview: policy types deployed <LIST>; detections for <N> of <N> seeded cases; gap reproduced <YES or NO>.
```

Scout prompt:

```text
Draft the Gate 3 summary for the Agent 365 evaluation in a dev/test tenant. Read Eval\Templates\Scorecard.md and the drill evidence in
<EVIDENCE_FOLDER> for SC-7, SC-8, SC-10 and SC-16. State which tracks were run (Core always; Optional track <RUN or SKIPPED>). Fill the
five-bullet template. Recompute the time gaps from the recorded UTC timestamps and show the arithmetic. State plainly that reference
timings are reference-only and the measured times are from one run per drill. If the Optional track was run, add SC-9, S3 and the
stop-matrix read-back; if skipped, mark SC-9 "Not in scope". Write "Open" for anything missing. Do not change anything in the tenant,
sign in, or delete anything. Mark the decision as "proposed". Synthetic data only.
```

## Known limits and findings

- Gate timings depend on source delays outside the evaluation team's control: Purview audit content up to 12 hours the first time, a Defender alert about a minute, and the Global Secure Access log about 220 seconds in the reference run. Optional track: a new Entra diagnostic setting can take hours to deliver. Do not judge a plane that is inside its wait.
- Labels can take up to a day to propagate and policies about an hour, which affects when Purview results can be judged.
- The exact portal paths for Entra sign-in and audit logs, the registry activity view, and the disable and block controls are not documented in this repository: confirm them in your tenant and record them (Open).
- The registry call `agentRegistry/agentInstances` returned HTTP 502 in the reference tenant. The Copilot package catalog (`/beta/copilot/admin/catalog/packages`) is the working read path (Optional track).
- The device in the reference environment was shut down nightly by automatic shutdown. Check it is running before a gate that depends on a live drill.
- Reference results and timings in the guides are reference-only. Gate decisions use your own measured results.
