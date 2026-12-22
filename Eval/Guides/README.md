# Evaluation guides

Hands-on guides for running the 30-day Microsoft Agent 365 evaluation in a dev/test tenant with synthetic data. Each guide covers one use case or activity and has the same layout: prerequisites, three ways to do it (with an AI agent of your choice such as Microsoft Scout, manually, or from Microsoft documentation), the evidence to capture, pass and fail guidance, and known limits. Several of the features involved are Preview, so names, screens and behavior can change.

The plan these guides support is in [30-Day-Plan](../30-Day-Plan/README.md). Record results in the [Scorecard](../Templates/Scorecard.md).

## Two tracks

| Track | What it is | Criteria |
|---|---|---|
| Core | Evaluate Agent 365 natively in the Microsoft portals (Entra admin center, Microsoft 365 admin center, Defender portal, Purview portal, Global Secure Access). No landing zone needed. Guides 01 to 05. | SC-4, SC-5, SC-6, SC-7, SC-8, SC-10, SC-12, SC-13, SC-14, SC-15, SC-16 |
| Optional track | Integrate with your own control plane: build a landing zone (the Reference Control Plane as a stand-in, or your own platforms), export the five planes, correlate one transaction, automate reconciliation, and send commands back through an approval-gated broker. Guide 06, plus Optional track sections in guides 01 and 02. | SC-1, SC-2, SC-3, SC-9, SC-11 |

If the Optional track is skipped, mark SC-1, SC-2, SC-3, SC-9 and SC-11 "Not in scope" in the scorecard. Nothing in the Core path depends on it.

## Index

| Guide | Track | Use case | Success criteria | Plan days | Depends on |
|---|---|---|---|---|---|
| [01 Discovery and shadow AI](01-Discovery-and-Shadow-AI.md) | Core (automation is an Optional track section) | 1: Find and identify every agent | SC-4, SC-5, SC-6, SC-15 | 8 to 14 | [LangGraph guide](../../Setup/langgraph-agent365-kubernetes-demo/README.md), [GSA guide](../../Setup/gsa-mcp-firewall-demo/README.md), [Defender guide](../../Setup/claude-code-defender-demo/README.md), [connected platform](../../Ingesting_Agent365_Data/reference-control-plane/connected-platform/README.md) (optional seed). Optional track: Guide 06, [Stage D](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-D.md) |
| [02 Containment drills](02-Containment-Drills.md) | Core (S3 and broker are an Optional track section) | 2: Contain a rogue agent | SC-7, SC-8, SC-16 (Core), SC-9 (Optional track) | 15 to 18, 21 | [GSA guide](../../Setup/gsa-mcp-firewall-demo/README.md), [local agent guide](../../Setup/claude-codelocal-agent/README.md), [Defender guide](../../Setup/claude-code-defender-demo/README.md). Optional track: [Stage E](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-E.md), [broker](../../Ingesting_Agent365_Data/reference-control-plane/broker/README.md) |
| [03 Data security with Purview](03-Data-Security-Purview.md) | Core | 3: Microsoft Purview DSPM for AI | SC-10 | 5, 19 to 20 | [Purview Copilot DLP guide](../../Setup/purview-copilot-dlp-demo/README.md) |
| [04 Gate reviews](04-Gate-Reviews.md) | Core and Optional track checklists | All | Gate 1: native visibility (Optional track: SC-1, SC-2). Gate 2: SC-4 to SC-6, SC-15. Gate 3: SC-7, SC-8, SC-10, SC-16 (Optional track: SC-9) | 6 to 7, 13 to 14, 21 | Guides 01 to 03 (Guide 06 for the Optional track) |
| [05 Scorecard and readout](05-Scorecard-and-Readout.md) | Core (Optional track rows only if run) | All | SC-1 to SC-16, directly SC-12 to SC-14 (Core) and SC-11 (Optional track) | 24 to 30 | Guides 01 to 04, tear-down sections of the Setup and Ingesting guides that were built |
| [06 (optional) Control plane integration](06-Optional-Control-Plane-Integration.md) | Optional track | 4: Agent 365 with your own control plane | SC-1, SC-2, SC-3, SC-9, SC-11 | 1 to 7, 13 to 14, 18, 22 to 26 | [Data planes reference](../../Ingesting_Agent365_Data/data-planes-reference/README.md), [Plane 2 build](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md), [Reference Control Plane](../../Ingesting_Agent365_Data/reference-control-plane/README.md), [LangGraph guide](../../Setup/langgraph-agent365-kubernetes-demo/README.md), [Defender guide](../../Setup/claude-code-defender-demo/README.md) |
| [07 What changed at Ignite 2026](07-Whats-New-Ignite-2026.md) | Cross-cutting update, read alongside 01 to 03 | All | No new criteria; updates evidence for SC-4, SC-5, SC-7, SC-8, SC-10 | Any time after Gate 1 | Guides 01 to 03, [Claude Code and Defender guide](../../Setup/claude-code-defender-demo/README.md) |

## Templates

| Template | Track | Use |
|---|---|---|
| [Scorecard](../Templates/Scorecard.md) | Core | One row per success criterion, SC-1 to SC-16, with a Track column and a status value Not in scope, plus a table of product questions |
| [Responsibility map](../Templates/Responsibility-Map.md) | Optional track (usable on the Core path if wanted) | What Agent 365 provides and what your platforms keep, per capability |
| [Effort log](../Templates/Effort-Log.md) | Optional track | Integration effort for SC-11. May be skipped |

## Order of work

1. Build the environments in the order given in the [Setup index](../../Setup/README.md). The Reference Control Plane and observability builds in the [Ingesting Agent 365 data index](../../Ingesting_Agent365_Data/README.md) are needed only for the Optional track.
2. Core path: run guides 01 to 03 as the plan weeks reach them, and hold the gates with guide 04 using the Core checklists. At Gate 1, confirm the first agent is visible natively in each Microsoft portal.
3. Before Gate 3 or the readout, read [guide 07](07-Whats-New-Ignite-2026.md) once: it covers what changed in Agent 365, Entra, Defender and Purview since this kit was last updated, and what was actually re-verified in the reference tenant, so you are not scoring against a stale feature list.
4. Close the Core path with guide 05 (scorecard and readout) and tear down only what was built.
5. Optional extra: if the evaluation must also prove that Agent 365 information flows into your own platforms, run [guide 06 (optional)](06-Optional-Control-Plane-Integration.md). It needs the landing zone, so start it early (it covers plan days 1 to 7 and later), add the Optional track sections of guides 01 and 02, and use the Optional track checklists in guide 04. Score its five criteria in guide 05. If it is not run, mark them Not in scope.

## Ground rules

- Dev/test tenant only. No production data or tenants.
- Synthetic data only.
- Targets are proposals. Agree them with your owners at kickoff and at the gates.
- Stop and confirm before any sign-in, consent, permission grant, cost or deletion, whether you work manually or with an AI agent.
- Mark anything you cannot confirm as Open and ask Microsoft in writing.
