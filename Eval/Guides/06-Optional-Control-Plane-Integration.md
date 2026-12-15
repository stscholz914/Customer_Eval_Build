# Guide 06 (optional): Control plane integration

This guide covers use case 4 of the evaluation (Optional track): prove that the five Agent 365 data planes can be delivered into a landing zone you control, show which platform keeps which responsibility, and run the end-to-end loop of approve, apply policy, detect risk and block. During the evaluation the landing zone is the Reference Control Plane, built in a dev/test tenant. The same feeds are later pointed at your own registry, enforcement and user-facing platforms. Everything here uses a dev/test tenant and synthetic data. Several of the features involved are in Preview, so names, tables and behavior can change.

Plan reference: Use case 4 (Optional track), success criteria SC-1, SC-2, SC-3, SC-9 (write-back, completed in the Optional track section of [Guide 02](02-Containment-Drills.md)) and SC-11, plan days 1 to 7 (turn on the feeds), 13 to 14 (registry and identity data), 18 (write-back), 22 to 26 (correlation and responsibility map). See the [30-day plan](../30-Day-Plan/README.md).

## When to do this guide

This guide is the Optional track and is done last, after the Core guides. The Core path of the evaluation (use cases 1, 2 and 3, scored on SC-4 to SC-8, SC-10 and SC-12 to SC-16) evaluates Agent 365 natively in the Microsoft portals and does not need anything built here.

Do this guide only if one of these applies:

- Agent 365 information must flow into your own platforms (registry and approval, enforcement, user-facing), and you want to prove the export paths, schema and latency.
- You want to follow one transaction across five records and measure the join (SC-3).
- You want commands sent back from a control plane through an approval step (SC-9).

If it is skipped:

- SC-1, SC-2, SC-3, SC-9 and SC-11 are marked "Not in scope" in the [Scorecard](../Templates/Scorecard.md). They are not failed.
- The responsibility map, the effort log and drill S3 are not needed. The Responsibility-Map and Effort-Log templates are optional.
- Nothing else in the evaluation depends on this guide. The Core path of [Guide 01](01-Discovery-and-Shadow-AI.md), [Guide 02](02-Containment-Drills.md) and [Guide 03](03-Data-Security-Purview.md) works without it, and the gates in [Guide 04](04-Gate-Reviews.md) have separate Core and Optional track checklists.

## Before you start

Complete these first. Follow the order in the [Setup index](../../Setup/README.md).

| Prerequisite | Where |
|---|---|
| Read the five-plane reference: what each plane answers, its export path and its authority | [Data planes reference](../../Ingesting_Agent365_Data/data-planes-reference/README.md) |
| Plane 2 build: Agent activity sync (Preview) to your own Application Insights, then Event Hub | [Plane 2 observability build](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md) |
| Landing zone, viewer and stored control plane (Stages A to C) | [Reference Control Plane](../../Ingesting_Agent365_Data/reference-control-plane/README.md), [Stage B](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-B.md), [Stage C](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-C.md) |
| A registered agent that produces records (the LangGraph agent, or the SDK test agent in Stage C) | [LangGraph on Kubernetes guide](../../Setup/langgraph-agent365-kubernetes-demo/README.md) |
| A device with Defender AI agent runtime protection, to produce a plane 3 detection | [Claude Code and Defender guide](../../Setup/claude-code-defender-demo/README.md) |

Roles and licensing:

- A dev/test tenant with Agent 365 enabled and an Azure subscription in it. Never use production.
- An account that can create resources in the subscription and is Global Administrator, or Privileged Role Administrator plus Security Administrator. A person with Defender portal access to change Streaming API settings. Global Administrator (or a least-privileged equivalent) to set up Agent activity sync.
- Agent 365 is licensed per user. Preview features are reached through the Frontier program and need at least one Microsoft E7 license. Syncing activity for third-party agents needs an Agent 365 or Microsoft E7 license on at least one user. Entra log retention depends on your Entra license tier (7 days on Free, 30 days on P1 and P2). Confirm current licensing with Microsoft.
- Cost of the reference environment: about 50 to 55 USD a month, almost all fixed. Defender Device tables, if streamed, are a separate and much larger driver.

## What the five feeds are

| Plane | Question it answers | Export path | Where it lands in the reference build |
|---|---|---|---|
| 1 Entra Agent ID | Which agent identity acted, and was access allowed? | Entra diagnostic setting | Event Hub `entra-agent-identity` |
| 2 Agent 365 observability | What did the agent do while executing? | Agent activity sync to Application Insights, then a diagnostic setting | Event Hub `agent365-otel-execution`; spans also appear in the Purview audit feed |
| 3 Defender XDR | Was it a threat, and did runtime protection act? | Defender Streaming API; `AgentsInfo` by advanced hunting | Event Hub `defender-agent-security` |
| 4 Purview | What data was involved and which audit record is kept? | Office 365 Management Activity API (polled) | Compliance adapter |
| 5 Agent 365 registry | What exists and who owns it? | Microsoft Graph (polled) | Inventory adapter |

Each plane keeps its own records. Nothing is merged or de-duplicated early. Start the Entra diagnostic setting at least a day before Gate 1 (Optional track), because a new setting can take hours to deliver its first record. The same data is available natively in the Microsoft portals (Entra admin center, Microsoft 365 admin center, Defender portal, Purview portal), which is what the Core path uses; this guide is about exporting it to a landing zone you own.

## Three ways to do this

### (a) With Microsoft Scout

Paste the prompts below into a Scout chat opened in the folder that holds this repository. Replace every placeholder in angle brackets first.

Prompt 1: build and smoke test the five feeds.

```text
Use the Reference Control Plane guide (Ingesting_Agent365_Data\reference-control-plane\README.md) and the plane 2 build
(Ingesting_Agent365_Data\plane-2-observability-build\README.md) in this repository. Tenant ID <TENANT_ID> is a dev/test tenant.
Subscription: <SUBSCRIPTION>. Region: <AZURE_REGION>. Unique suffix: <UNIQUE>. Test agent name prefix: <AGENT_PREFIX>.

Rules for the whole session:
- Dev/test tenant only. Synthetic data only.
- Work one Part at a time and name the Part you are on.
- Stop and ask before any sign-in, consent, role or permission grant, anything that costs money, and anything that deletes.
- Only touch the resource group, diagnostic setting and app registrations the scripts create. Do not edit existing diagnostic settings.
- Show real command output or a screenshot as evidence for each step. Never print a secret.
- Mark anything you cannot confirm as "Open" and say why.

Tasks: (1) Part 1 landing zone, then show the three hubs and the diagnostic setting. (2) Give the exact Defender portal clicks for
Part 2 and wait for a person to do them. (3) Build plane 2 as in the plane 2 guide steps 4.1 to 4.5 and wait ten minutes after the
role assignment before judging delivery. (4) Run the Stage C test agent for one scripted transaction. (5) Produce a table with one
row per plane: delivering yes or no, the fields seen, the identifiers seen, event time versus arrival time in seconds. Write "Open"
for anything not seen.
```

Prompt 2: responsibility map and effort log.

```text
Open Eval\Templates\Responsibility-Map.md and Eval\Templates\Effort-Log.md. Using only evidence gathered in this evaluation, fill the
"Evidence" column of the responsibility map with a link or a file path per capability. Do not invent entries in the "Your platform
keeps" or "Interface needed" columns: leave them blank and list the questions the platform owners must answer. Append to the effort
log one row per activity completed so far, with hours as reported by the person who did it, whether the work was configuration or code,
and the number of custom adapters created. Dev/test tenant only. Show the diff. Mark anything unknown as "Open".
```

Prompt 3: registry read path (read-only).

```text
Dev/test tenant <TENANT_ID>. Read-only. Using an application registration or managed identity (not the Azure CLI token, which lacks
the scopes), call the agent identity list and the Copilot package catalog (GET /beta/copilot/admin/catalog/packages) and also try
agentRegistry/agentInstances. Report the HTTP status and the number of items returned by each. If a call needs an application role
that is not granted, name the role and stop. Do not retry a failing call more than three times. Mark anything unconfirmed as "Open".
```

### (b) Manually

1. Landing zone for planes 1 and 3: follow Part 1 of the [Reference Control Plane guide](../../Ingesting_Agent365_Data/reference-control-plane/README.md). Copy `scripts\config.example.ps1` to `scripts\config.ps1`, replace every placeholder, then run `.\10-create-landing-zone.ps1` from `reference-control-plane\scripts`. In the portal open the namespace, then `entra-agent-identity`, then Data Explorer.
2. Defender streaming: Part 2 of the same guide. In the Defender portal go to System > Settings > Microsoft Defender XDR > Streaming API > Add, target the `defender-agent-security` hub, tick `AlertInfo`, `AlertEvidence`, `BehaviorInfo`, `BehaviorEntities`, `CloudAppEvents` and any agent table. Leave the high-volume Device tables off.
3. Plane 2: follow steps 4.1 to 4.5 of the [plane 2 build](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md). Create Application Insights with OTLP support on (only possible at creation), grant Monitoring Metrics Publisher on the data collection rule to the Agent365Observability service principal, then set up Agent activity sync in the Microsoft 365 admin center under Agents > Settings > Agent activity sync, and add the diagnostic setting to an Event Hub.
4. Create a test agent so there is something to see: Part 3 of the Reference Control Plane guide, or the blueprint and identity steps in the [LangGraph guide](../../Setup/langgraph-agent365-kubernetes-demo/README.md), Step 6.
5. Host the viewer: Part 5, `.\30-deploy-viewer.ps1`. Then store all five planes: Stage B and Stage C, `.\50-deploy-core.ps1` (see [Stage B](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-B.md) and [Stage C](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-C.md)).
6. Smoke test: run one scripted transaction with the SDK test agent exactly as in Stage C (`python agent.py --turns 3 --session rcp-tx-001` from `sdk-agent`, with the environment variables listed there). Open Agent coverage for that agent ID and record, per plane, the fields, identifiers and delay.
7. Trigger one Defender detection with the test string from the Defender guide, Part 7, and confirm the `DeviceEvents` record with `ActionType = AntivirusDetection` arrives in the hub.
8. Registry read path: in the viewer, read the registry tile. Record the HTTP status of `agentRegistry` and the count of packages from `/beta/copilot/admin/catalog/packages`.
9. Approve, apply policy, detect risk, block: deploy the broker (Part 5b, `.\40-deploy-broker.ps1`) and follow the Optional track section of [Guide 02](02-Containment-Drills.md) for the drills. Record each command as propose, approve, execute, read back.
10. Correlation (plan days 22 to 23): run 20 scripted transactions with `sdk-agent\run-transactions.py` and read the Transactions view, as in [Stage D](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-D.md).
11. Complete [Responsibility-Map.md](../Templates/Responsibility-Map.md) and keep [Effort-Log.md](../Templates/Effort-Log.md) up to date from day 1.

### (c) Microsoft documentation

- [Microsoft Agent 365 overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)
- [Agent 365 preview features (Frontier)](https://learn.microsoft.com/en-us/microsoft-agent-365/frontier)
- [Agent Registry in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-registry-overview)
- [Sync agent activity to Azure Monitor](https://learn.microsoft.com/microsoft-agent-365/admin/sync-agent-activity-azure-monitor)
- [Sign-in and audit logs for agents](https://learn.microsoft.com/en-us/entra/agent-id/sign-in-audit-logs-agents)
- [Stream Entra logs to an event hub](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-stream-logs-to-event-hub)
- [Defender XDR Streaming API](https://learn.microsoft.com/en-us/defender-xdr/streaming-api) and [to an event hub](https://learn.microsoft.com/en-us/defender-xdr/streaming-api-event-hub)
- [Office 365 Management Activity API reference](https://learn.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-reference)
- [Microsoft Graph overview](https://learn.microsoft.com/en-us/graph/overview) and [permissions overview](https://learn.microsoft.com/en-us/graph/permissions-overview)
- [Azure Event Hubs](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-about) and [diagnostic settings](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings)

## Evidence to capture

| Item | Where it comes from | Supports |
|---|---|---|
| Per-plane table: delivering, fields, identifiers, first record time | Viewer tiles and Agent coverage view for one agent | SC-1 |
| Event time versus arrival time per plane (median and worst case) | Viewer delay columns; Stage D delay table | SC-2 |
| 20 scripted transactions and the join result per plane, with the match strength | Transactions view; manifest from `run-transactions.py` | SC-3 |
| Correlation keys that worked (agent ID, blueprint ID, session ID, trace ID, `client-request-id`) | Stage D "How a transaction is followed" | SC-3 |
| Broker page: proposal, approval, read-back, Entra `Update service principal` record | Broker page and viewer Entra plane | SC-9 |
| Completed responsibility map | [Responsibility-Map.md](../Templates/Responsibility-Map.md) | Use case 4 |
| Hours, configuration versus code, custom adapters | [Effort-Log.md](../Templates/Effort-Log.md) | SC-11 |

## Pass / fail guidance

All five criteria in this guide belong to the Optional track. If the track is not run, the status is Not in scope, not Not met.

| Criterion | Met | Not met | Open |
|---|---|---|---|
| SC-1 Data flows | 5 of 5 planes delivering for the smoke test and the 20 transactions | A plane delivers nothing and no cause or owner is documented | A plane delivers but a field you need is unconfirmed, or the wait for a new setting has not elapsed |
| SC-2 Latency known | Event-to-arrival measured per plane; thresholds agreed at Gate 1 from the baseline | No measurement for one or more planes | Threshold not yet agreed |
| SC-3 Correlation | At least 18 of 20 transactions joined across four or more planes, keys documented | Fewer than 18 joined, or keys undocumented | Run incomplete because Purview records are still arriving |
| SC-9 Write-back | A signal produces a proposal, a person approves, the change reads back | Write-back fails with no documented interface need | Interface owner not yet identified |
| SC-11 No additional engineering | Hours and code reported against your requirement | No log kept | Your requirement not yet stated |

Reference results from the test tenant, for comparison only: 20 of 20 transactions joined in all five planes (three exactly, two by agent identity). Median delay from event to stored: execution 14 s, Purview 164 s, Entra 220 s. Your results will differ.

## Known limits and findings

- A new Entra diagnostic setting took 4.2 hours (to Log Analytics) and 5.3 hours (to an Event Hub) to deliver its first record in one tenant, and the hub also carried history up to 12 hours old. Nothing reports the wait. Create the setting a day ahead.
- Agent sign-ins ride inside the normal Entra sign-in categories. There is no separate agent sign-in category.
- Plane 2: Agent activity sync is Preview. OTLP support can only be turned on when the Application Insights resource is created. The sync saves and "Test connection" can pass while nothing arrives, if the Monitoring Metrics Publisher role on the data collection rule is missing. Allow about 10 minutes after the role assignment. Agent 365 keeps its own copy for 30 days.
- Plane 3: AI agent runtime protection blocks appear as `DeviceEvents` with `ActionType = AntivirusDetection`. Prompt text is not in the stream. The `AgentsInfo` inventory arrived by advanced hunting, not by stream, in the reference build. Device tables are noisy (about 75 events a minute from one idle VM). Plane 3 describes the agent, not a transaction, unless a detection occurs.
- Plane 4: the Management Activity API is tenant-wide and the first content can take up to 12 hours after a subscription starts. Filter to your agents.
- Plane 5: `agentRegistry/agentInstances` returned HTTP 502 with the right role. The replacement is the Copilot package catalog (`/beta/copilot/admin/catalog/packages`), which listed every agent including the one built for the test. Test both early. Reads were not gated by a user license in the reference test (application-only and licensed delegated callers got the same results).
- A role granted a moment ago may not work for up to a day, because managed identity tokens are cached per resource name. Change the resource string (add or drop a trailing slash) to get a fresh token.
- The Agent 365 SDK default trace sampler dropped 3 of 20 transactions in a first run. Decide the sampling policy with the owner of the evidence.
- Which Graph registry and governance APIs can be called unattended, and which are Preview: Open. Test, do not assume. Details: [FINDINGS](../../Ingesting_Agent365_Data/reference-control-plane/FINDINGS.md).
