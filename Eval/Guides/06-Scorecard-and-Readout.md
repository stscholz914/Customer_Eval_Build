# Guide 06: Scorecard and Day 30 readout

This guide covers the close of the evaluation: filling the scorecard from evidence, building the cost view and the feature-to-license map, preparing the Day 30 readout, assembling the deliverables, and tearing the environment down so it stops costing money. Dev/test tenant and synthetic data only. Several features used are Preview, so state that in the readout.

Plan reference: All use cases, success criteria SC-11 to SC-14 directly and SC-1 to SC-16 for the scorecard, plan days 24 (endpoint after-measurements, cost view), 25 to 26 (responsibility map and feature-to-license map), 27 to 28 (draft the scorecard), 29 (rehearse), 30 (readout). See the [30-day plan](../30-Day-Plan/README.md).

## Before you start

- Gates 1 to 3 held ([Guide 05](05-Gate-Reviews.md)) and the evidence from [Guide 01](01-Control-Plane-Integration.md) to [Guide 04](04-Data-Security-Purview.md) collected.
- The templates in use: [Scorecard](../Templates/Scorecard.md), [Responsibility-Map](../Templates/Responsibility-Map.md), [Effort-Log](../Templates/Effort-Log.md).
- Roles: use case owners, the endpoint measurement owner (provides before and after measurements with your own tools and thresholds), and the sponsor audience named in the plan (Security, Identity, Governance and AI leadership).
- Licensing and commercial terms stay with your account team. Confirm current licensing with Microsoft, because it changes.

## Three ways to do this

### (a) With Microsoft Scout

Prompt 1: fill the scorecard from evidence.

```text
Open Eval\Templates\Scorecard.md. For each success criterion SC-1 to SC-16, read the evidence in <EVIDENCE_FOLDER> and fill: result
(a short factual statement with numbers), evidence link (a relative file path), and a proposed status (Met, Not met or Open) using the
pass and fail guidance in the matching guide under Eval\Guides. Leave owner as it is. Never mark Met without evidence you can cite; use
Open and list what is missing. Add every unanswered product question to the second table. Dev/test tenant, synthetic data only. Do
not change anything in the tenant. Show a diff of the file and a count of criteria by status.
```

Prompt 2: cost view and feature-to-license map.

```text
Build two tables for the Day 30 readout from the evaluation evidence. (1) Cost view: for each plane and feature exercised, the cost
source, the approximate monthly or hourly cost with its basis, and whether it is fixed or volume-driven. Use the cost notes in
Ingesting_Agent365_Data\reference-control-plane\STAGE-B.md and README.md Part 7, and the LangGraph guide cost section, and add any
actual figures from <COST_EXPORT_OR_PORTAL_VIEW>. (2) Feature-to-license map: every feature actually exercised, the license named in
the guide that introduced it, and a "confirm with Microsoft" column. Dev/test tenant only. Read-only. Stop and ask before signing in
to any portal. Show your sources. Mark anything you cannot ground as "Open". Do not state a price that is not in a source.
```

Prompt 3: draft the readout.

```text
Draft the Day 30 readout as ten slides in Markdown (title, three to five bullets, and a speaker note per slide), following the outline in
Eval\Guides\06-Scorecard-and-Readout.md. Use only the completed Scorecard, Responsibility-Map, Effort-Log and the evidence folder
<EVIDENCE_FOLDER>. State which features are Preview. Put reference results from the Reference Control Plane documents in a separate
clearly labelled "reference only" note, never in the results. Synthetic data only; no names of people or customers. Mark unknowns as
"Open".
```

Prompt 4: tear down.

```text
Prepare the tear-down of the Agent 365 evaluation in dev/test tenant <TENANT_ID>. Using the checklist in
Eval\Guides\06-Scorecard-and-Readout.md, list for each guide the exact command or portal step from that guide's tear-down section and
what it will not remove. Do not run anything yet. Ask for confirmation per item. For each confirmed item run it, then prove it with a
command that shows the resource is gone (for example az group exists, the AWS cost check from the LangGraph guide). Stop and ask
before anything that deletes. Remind the operator of the manual items. Mark anything not verified as "Open".
```

### (b) Manually

1. Fill the scorecard. For each row of [Scorecard.md](../Templates/Scorecard.md) write the result as a number or a plain statement, link the evidence file, and set the status using the pass and fail table of the guide that owns the criterion: SC-1 to SC-3 in Guide 01, SC-4 to SC-6 and SC-15 in Guide 02, SC-7 to SC-9 and SC-16 in Guide 03, SC-10 in Guide 04.
2. SC-11: total the [Effort-Log](../Templates/Effort-Log.md) hours, split configuration from code, and count custom adapters. Report against your requirement.
3. SC-12: the endpoint team compares its before measurements (plan day 4) with its after measurements (plan day 24), using its own method and thresholds.
4. SC-13: build the cost view (below).
5. SC-14: build the feature-to-license map (below) and size the people to license from your own registry data.
6. Complete the [Responsibility-Map](../Templates/Responsibility-Map.md): for each capability, what Agent 365 provides, what your platform keeps, the interface needed, and the evidence.
7. Log unanswered product questions in the Scorecard's second table and send them in writing.
8. Rehearse the readout on day 29, then present on day 30.

### (c) Microsoft documentation

- [Microsoft Agent 365 overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)
- [Agent 365 preview features (Frontier)](https://learn.microsoft.com/en-us/microsoft-agent-365/frontier)
- [Agent Registry in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-registry-overview)
- [Sync agent activity to Azure Monitor](https://learn.microsoft.com/microsoft-agent-365/admin/sync-agent-activity-azure-monitor)
- [Global Secure Access overview](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access)
- [DSPM for AI](https://learn.microsoft.com/en-us/purview/dspm-for-ai)
- [Azure Event Hubs](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-about)
- [Azure Monitor diagnostic settings](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings)
- [Microsoft Sentinel overview](https://learn.microsoft.com/en-us/azure/sentinel/overview)

## Cost view (SC-13)

Identify each cost source and size it. Approximate list prices from the reference build; verify in the Azure pricing calculator for your region and agreement.

| Source | Plane or feature | Approximate cost | Fixed or volume |
|---|---|---|---|
| Event Hubs Standard, 1 throughput unit | Planes 1 to 3 landing | about 1 USD a day (about 22 USD a month) plus ingress | Mostly fixed |
| App Service plan B1 (viewer, broker, core share it) | Control plane hosting | about 13 USD a month | Fixed |
| PostgreSQL Flexible Server Burstable B1ms, 32 GB | Stored control plane (Stage B) | about 16 to 20 USD a month | Fixed |
| Whole reference environment | All | about 50 to 55 USD a month | Almost entirely fixed |
| Log Analytics and Application Insights ingestion | Plane 2, Entra via Log Analytics route | Billed by volume. About 1,000 records and 4 MB a day was cents a month at list price in one tenant | Volume |
| Defender Device tables, if streamed | Plane 3 | The cost driver at scale. One idle VM produced about 75 events a minute. Size it before quoting | Volume |
| Agent activity sync | Plane 2 | No cost on the Microsoft 365 side for the feature itself; Azure ingestion and retention are billed to your subscription | Volume |
| Amazon EKS cluster (LangGraph agent) | Agent for SC-15 | about 0.26 USD an hour while it exists, about 0 after deletion | Time |
| Amazon Bedrock AgentCore and read-only IAM user | Connected platform | AWS charges. Confirm in your account | Open |
| Azure OpenAI | LangGraph agent | Cents for a demo | Volume |

Store sizing: about 6 KB per record in the control plane database (raw, canonical and indexes). Multiply records a day by 6 KB.

## Feature-to-license map (SC-14)

Build this from what was exercised. The license column quotes the guide that introduced the feature. Confirm current licensing with Microsoft.

| Feature exercised | License named in the guides | Confirm |
|---|---|---|
| Agent 365 registry, agent identity, core admin governance actions | Foundational capabilities are included with the Microsoft cloud subscription (plan licensing note). Agent 365 is licensed per user | Which users to license, sized from registry data: users who delegate access to agents, and owners, sponsors or managers of agents that act with their own access |
| Agent 365 Preview features | Reached through the Frontier program. At least one Microsoft E7 license | Open: your tenant's entitlement |
| Agent activity sync for third-party agents | Agent 365 or Microsoft E7 on at least one user. First-party agents need no extra license | Open |
| Entra audit and sign-in retention | Free tier 7 days, P1 and P2 30 days | Your Entra tier |
| Conditional Access and ID Protection for agents | Included in the E7 SKU of the reference tenant | Open for other SKUs |
| Global Secure Access Internet Access, TLS inspection, MCP firewall | `Entra_Premium_Internet_Access` | Open |
| Defender AI agent runtime protection | Defender for Endpoint Plan 2, Microsoft 365 E5, Agent 365 or Microsoft 365 E7 | Open |
| Purview DLP for Copilot and DSPM for AI | Microsoft 365 E5 (or E5 Compliance), plus Microsoft 365 Copilot licenses for the demo users | Phase 0 item 0.8 entitlement answer |
| Microsoft Graph registry and package catalog reads | In the reference test, not gated by a user license (application-only and licensed delegated callers returned the same) | Open: re-test in your tenant |

## Day 30 readout outline (ten slides)

1. Purpose and scope: four questions, dev/test tenant, synthetic data, Preview features called out.
2. Method: five planes, the Reference Control Plane as a stand-in, 30 days and three gates.
3. Scorecard at a glance: SC-1 to SC-16 counts by status, with the Open items named.
4. Use case 1, control plane integration: five feeds, latency, correlation, responsibility map and effort (SC-1 to SC-3, SC-9, SC-11).
5. Use case 2, discovery and shadow AI: coverage by platform, reconciliation, identity binding, least privilege (SC-4 to SC-6, SC-15).
6. Use case 3, containment: timing per drill, stop matrix, write-back, network control (SC-7 to SC-9, SC-16).
7. Use case 4, data security: DSPM for AI policies, nine prompts, the labelling gap (SC-10).
8. Effort, endpoint impact, cost and licensing (SC-11 to SC-14).
9. Gaps and product questions, with the answers received in writing and those still Open.
10. Recommendations and next steps: what Agent 365 adds, what your platforms keep, what to build or buy next.

## Deliverables at Day 30

1. Scorecard against the success criteria, with evidence ([Scorecard.md](../Templates/Scorecard.md)).
2. Completed responsibility map ([Responsibility-Map.md](../Templates/Responsibility-Map.md)).
3. Integration reference: export paths, data schema and correlation keys that worked, with the code used.
4. Timed containment results and the per-platform stop matrix.
5. Discovery and reconciliation report, including shadow AI findings.
6. DSPM for AI findings and recommended policies.
7. Cost view and feature-to-license map.
8. Recommendations and next steps, including product gaps with written answers from Microsoft.

## Tear-down checklist

Run this after the readout, or whenever the evaluation pauses for more than a few days. Delete only resources this evaluation created. Each item points at the tear-down section of the guide that built it.

| Done | Environment | Where to find the steps | Manual extras |
|---|---|---|---|
| [ ] | Reference Control Plane (resource group, Entra diagnostic setting, app registrations) | [Part 7 of the Reference Control Plane guide](../../Ingesting_Agent365_Data/reference-control-plane/README.md), `.\90-teardown.ps1` (type the resource group name) | Delete the Defender Streaming API setting in the Defender portal. If Stage C changed the `AIAgentsInfo` category, restore the settings you saved. Delete the probe secret file. The script does not remove Purview subscriptions, incident tags or any `RCP-Quarantine` Conditional Access policy. Cost left should be about 0 |
| [ ] | Plane 2 build (Application Insights, diagnostic setting, Event Hub, sync) | Section 9, Tear it down, of the [plane 2 build](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md) | Delete the sync in the Microsoft 365 admin center under Agents > Settings > Agent activity sync |
| [ ] | Connected platform agent (Amazon Bedrock AgentCore) | Step 5 of the [connected platform build](../../Ingesting_Agent365_Data/reference-control-plane/connected-platform/README.md): delete the connection in the admin center, then run `90-teardown-agentcore-demo.ps1` | Delete the key file |
| [ ] | LangGraph agent on Amazon EKS | The section Keep the cost down: delete it and set it up again in the [LangGraph guide](../../Setup/langgraph-agent365-kubernetes-demo/README.md): `.\scripts\62-delete-eks.ps1`, then `.\scripts\62-delete-eks.ps1 -VerifyOnly` and confirm the AWS cost is about 0 | The Entra blueprint, agent identity, registry entry and Azure OpenAI account are kept by the script. Delete them if the evaluation is over |
| [ ] | Defender VM and local agent | The section Stop the meter in the [Claude Code and Defender guide](../../Setup/claude-code-defender-demo/README.md): `az vm deallocate -g <RESOURCE_GROUP> -n <VM_NAME>` | Delete the VM if it is no longer needed. Resolve or classify the open Defender incident. The [local agent guide](../../Setup/claude-codelocal-agent/README.md) runs on the same VM |
| [ ] | GSA MCP firewall build (App Service, Agent 365 registration, GSA policy, profile, Conditional Access) | The [GSA guide](../../Setup/gsa-mcp-firewall-demo/README.md) has no tear-down section. Open: remove what Parts 1 to 4 created and confirm in your tenant | The App Service plan and web app, the three Entra applications from registration, the MCP policy and rule, the security profile, the Conditional Access policy, and the orphaned connector if registration failed |
| [ ] | Purview Copilot DLP build | The section Remove the demo in the [Purview guide](../../Setup/purview-copilot-dlp-demo/README.md): `.\90-remove-demo.ps1` as a dry run, then `-Confirm` | Delete the SharePoint site and empty its recycle bin. Labels are left in place on purpose. Remove any DSPM for AI one-click policies created for the evaluation, in the Purview portal (Open: confirm the path) |
| [ ] | Optional: Microsoft Perception demo | The section Reset and tear down in the [Perception guide](../../Setup/microsoft-perception-demo/README.md) | |

Afterwards confirm in the Azure portal cost view that charges have stopped, and that no test agent identity is left disabled or enabled unintentionally.

## Evidence to capture

| Item | Where it comes from | Supports |
|---|---|---|
| Completed scorecard with an evidence link on every row | [Scorecard.md](../Templates/Scorecard.md) | SC-1 to SC-16 |
| Effort totals: hours, configuration versus code, custom adapters | [Effort-Log.md](../Templates/Effort-Log.md) | SC-11 |
| Endpoint before and after measurements and method | Endpoint team's tools | SC-12 |
| Cost view with the source of each charge | Azure and AWS cost views, this guide | SC-13 |
| Feature-to-license map | This guide, completed from what was exercised | SC-14 |
| Written product questions and answers | Scorecard second table | Readout slide 9 |

## Pass / fail guidance

| Criterion | Met | Not met | Open |
|---|---|---|---|
| SC-11 No additional engineering | Hours and custom code reported against your requirement, threshold set by you | No log, or the log is incomplete | Requirement not yet stated |
| SC-12 Endpoint impact understood | Your before and after measurements, with your method and thresholds | No after measurement | Method not agreed |
| SC-13 Cost visible | Each cost source identified and sized | A plane or feature has no cost source | A source cannot be sized (for example Defender Device table volume at your scale) |
| SC-14 Licensing understood | Every feature used mapped to its license, people to license sized from your registry data | A feature used has no license mapping | Confirmation from Microsoft pending |

Where a result is Not met or Open, state the cause and the interface or answer needed. Do not rewrite a target after the fact; propose a new one and record why.

## Known limits and findings

- Reference results (20 of 20 transactions joined, 62 s, 155 s and 339 s containment, 14 of 14 planted reconciliation findings, about 50 to 55 USD a month) come from one run in a test tenant. Show them as reference only, never as your results.
- Prices are approximate list prices and change. Defender Device table volume, not storage, is the cost driver to size.
- Licensing changes. Foundational capabilities are included with the Microsoft cloud subscription and Agent 365 is licensed per user. Commercial terms stay with your account team.
- Several features are Preview. Names, screens and behavior may change during the evaluation, and the readout should say so.
- Out of scope: production data and tenants, commercial terms, performance conclusions about virtual desktops, and anything on the Microsoft roadmap that is not generally available or covered by NDA.
