# Scorecard

Record one row per success criterion. Targets are proposals: agree them at kickoff and at the gates. Fill Result with numbers or a plain statement, Evidence link with a relative path to the evidence file, and Status with one of: Not started, In progress, Met, Not met, Open. Use Open when evidence is missing or the answer depends on Microsoft. Guidance for each criterion is in the matching guide: SC-1 to SC-3 in [Guide 01](../Guides/01-Control-Plane-Integration.md), SC-4 to SC-6 and SC-15 in [Guide 02](../Guides/02-Discovery-and-Shadow-AI.md), SC-7 to SC-9 and SC-16 in [Guide 03](../Guides/03-Containment-Drills.md), SC-10 in [Guide 04](../Guides/04-Data-Security-Purview.md), SC-11 to SC-14 in [Guide 06](../Guides/06-Scorecard-and-Readout.md). Plan: [30-day plan](../30-Day-Plan/README.md).

## Success criteria

| ID | Criterion | How measured | Proposed target | Result | Evidence link | Owner | Status |
|---|---|---|---|---|---|---|---|
| SC-1 | Data flows into the control plane. Each of the five planes delivers records. | Smoke test at Gate 1, then 20 scripted transactions | 5 of 5 planes delivering. Any plane that is not is documented with cause and owner. | | | | Not started |
| SC-2 | Delivery latency is known. | Event time versus arrival time per plane | Measured at Gate 1. Threshold agreed from the baseline. | | | | Not started |
| SC-3 | Transactions can be correlated. | 20 scripted transactions joined across planes with the agreed keys | At least 18 of 20 joined across four or more planes. Keys documented. | | | | Not started |
| SC-4 | Every seeded agent is found. | Seeded estate versus registry and discovery results | 100% of Microsoft, SDK, local and MCP agents. Connected-platform and shadow results reported as found. | | | | Not started |
| SC-5 | Each agent has its own identity, owner and sponsor. | Registry and Entra records | 100% of agents in scope | | | | Not started |
| SC-6 | Reconciliation against your approved list works. | Registry versus approved-agent list | Every difference explained and classified (unapproved, retired, missing). | | | | Not started |
| SC-7 | Containment is measured. | Stopwatch per drill | Time to block measured for all three drills. Target agreed after Gate 2. | | | | Not started |
| SC-8 | What is stopped is known per platform. | Stop matrix: identity, session, runtime | Matrix complete for each in-scope platform | | | | Not started |
| SC-9 | A risk or identity signal drives a block through a supported interface. | Write-back test | Works, or the gap is documented with the interface needed | | | | Not started |
| SC-10 | DSPM for AI policies deployed and effective. | Policies, detections for seeded cases | All three policy types deployed. Detections for seeded cases reported. | | | | Not started |
| SC-11 | No additional engineering. | Effort log | Hours and custom code reported against your requirement. Threshold set by you. | | | | Not started |
| SC-12 | Endpoint impact understood. | Your before and after measurements | Your method and thresholds | | | | Not started |
| SC-13 | Cost is visible. | Charges by plane and by feature | Each cost source identified and sized | | | | Not started |
| SC-14 | Licensing is understood. | Feature-to-license map built from what was exercised | Every feature used is mapped to the license it needs, and the people to license are sized from your own registry data | | | | Not started |
| SC-15 | An agent can be created with its own identity and no stored secret, with least privilege enforced. | Agent built from the LangGraph guide; inspect the pod and the identity; request an allowed and a refused permission | No secret in the environment or the cluster, granted call succeeds, ungranted call refused | | | | Not started |
| SC-16 | A network-layer control blocks one named agent tool call and leaves the others working, with evidence. | Call the MCP server from the managed device; read the traffic log | High-risk tool blocked (HTTP 403), lower-risk tools allowed, block visible in the Global Secure Access log with a connection ID | | | | Not started |

## Product questions

Log every question the field cannot answer and send it to Microsoft in writing. Record the answer when it arrives.

| Question | Plane | Asked on | Answered on | Answer |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

## Status count

| Status | Count |
|---|---|
| Not started | 16 |
| In progress | 0 |
| Met | 0 |
| Not met | 0 |
| Open | 0 |
