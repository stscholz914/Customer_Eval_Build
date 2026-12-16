# Ingesting Agent 365 data

Everything about getting Microsoft Agent 365 data **out of Microsoft 365 and into a place you control**: what the five data planes are, how to export each one, a verified build for the observability plane, and a full reference implementation (the **Reference Control Plane**) that stands up a landing zone and a live viewer across all five planes in your own tenant.

> **Three ways to use these guides**
> - **With an AI agent of your choice (such as Microsoft Scout):** every folder has a `PROMPTS.md`. Paste the context block, then the one-prompt build or the stage prompts.
> - **Manually:** every folder has a `README.md` with numbered steps, scripts and a troubleshooting table.
> - **With Microsoft documentation:** each guide lists the Microsoft Learn pages behind its steps. Start with [Agent activity sync to Azure Monitor](https://learn.microsoft.com/microsoft-agent-365/admin/sync-agent-activity-azure-monitor) and [Stream Microsoft Defender XDR events to Azure Event Hubs](https://learn.microsoft.com/en-us/defender-xdr/streaming-api-event-hub).

Use a dev/test tenant. This section is an **optional track** of [Setup](../Setup/README.md) and feeds use case 4 and the Optional-track criteria of the [30-day evaluation](../Eval/30-Day-Plan/README.md).

> **Optional.** You only need this section if Agent 365 information must flow into your own platforms (a registry, an enforcement platform, a SIEM) or you want to correlate one transaction across five records and write a containment command back. The core evaluation reads each plane natively in the Microsoft portals and does not depend on anything here. If you skip it, mark SC-1, SC-2, SC-3, SC-9 and SC-11 **Not in scope** in the [scorecard](../Eval/Templates/Scorecard.md). The [data planes reference](data-planes-reference/README.md) is still recommended reading, because it explains what each portal view shows.

---

## What is in here

| Folder | What it is | Main products | Start here |
|---|---|---|---|
| **Data planes reference** | The five separate Microsoft data sources that describe an agent (identity, execution, security, compliance, inventory): why each is its own plane, how to export it, what is authoritative for which question, and how to correlate them. Includes an editable diagram and what a real tenant showed. | Microsoft Entra Agent ID, Agent 365 observability, Defender XDR, Purview, Agent 365 registry, Event Hubs, Microsoft Graph | [`data-planes-reference/`](data-planes-reference/README.md) |
| **Agent 365 observability build (plane 2)** | A verified build for Agent activity sync (preview): agent runs, tool calls and model calls stream as OpenTelemetry traces to an Application Insights resource you own, then fan out to an Event Hub. | Agent 365 Agent activity sync, Application Insights (native OTLP ingestion), Azure Monitor, Event Hubs | [`plane-2-observability-build/`](plane-2-observability-build/README.md) |
| **Reference Control Plane** | A neutral landing zone that receives all five planes, plus a **hosted live viewer** behind Entra sign-in that shows each plane's state, volume, delay and records. Uses a managed identity, so no secrets. Scripts build, host and tear it down. A stored canonical schema, transaction correlation, estate reconciliation and an optional approval-gated **action broker** that sends commands back (disable an agent identity, block an Agent 365 package, tag a Defender incident, report-only Conditional Access). | Azure Event Hubs, Entra diagnostic settings, Defender Streaming API, Office 365 Management Activity API, Microsoft Graph, App Service, PostgreSQL, managed identity | [`reference-control-plane/`](reference-control-plane/README.md) |

## The five planes at a glance

| Plane | Question it answers | How it gets to you |
|---|---|---|
| 1 Entra Agent ID | Who acted, and was it allowed? | Entra diagnostic setting to Event Hubs. Global Secure Access MCP traffic is added from Microsoft Graph. |
| 2 Agent 365 observability | What did the agent do? | Agent activity sync to your Application Insights, then a diagnostic setting to Event Hubs. Spans also arrive through the Purview audit feed. |
| 3 Defender XDR | Was it a threat? | Defender Streaming API to Event Hubs |
| 4 Purview | What data, and which policy? | Office 365 Management Activity API (polled) |
| 5 Agent 365 registry | What exists, and who owns it? | Microsoft Graph (polled) |

Each plane keeps its own records. Nothing is merged or de-duplicated early.

## Suggested order

1. Read the [data planes reference](data-planes-reference/README.md) so the model is clear (30 minutes).
2. Build the landing zone and viewer from the [Reference Control Plane](reference-control-plane/README.md), Parts 1 to 5. Start the Entra diagnostic setting and the Purview subscription first: they are the slowest to deliver.
3. Build the [observability plane](plane-2-observability-build/README.md) and point it at the same Event Hubs namespace.
4. Create the test agent in [Setup step 1](../Setup/langgraph-agent365-kubernetes-demo/README.md) (or use any registered agent) and watch records arrive in the viewer.
5. Continue with the Reference Control Plane Stages B to E (stored schema, all five adapters, correlation and reconciliation, containment loop) as the evaluation reaches them.
6. Read [`FINDINGS.md`](reference-control-plane/FINDINGS.md) for what each plane actually delivered and the product questions that came out of it.

## Good to know

- **These are evaluation aids, not production guidance.** They show data flowing, not a hardened reference design.
- **Several features are in Preview.** Treat findings as observations from a November and December 2026 test tenant and re-check them.
- **No secrets are stored.** The hosted viewer reads with a managed identity. `config.ps1`, probe secret files and local configs are git-ignored.
- **Cost.** Event Hubs Standard runs about $1 a day plus ingress, the viewer's App Service about $13 a month. Defender Device tables can be the real cost driver at scale. `scripts/90-teardown.ps1` removes everything the scripts create.
- **Not all stages were re-run end to end.** The Reference Control Plane README says what was and was not re-run, and where to expect friction.
