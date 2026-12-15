# Evaluation guides

Hands-on guides for running the 30-day Microsoft Agent 365 evaluation in a dev/test tenant with synthetic data. Each guide covers one use case or activity and has the same layout: prerequisites, three ways to do it (with Microsoft Scout, manually, or from Microsoft documentation), the evidence to capture, pass and fail guidance, and known limits. Several of the features involved are Preview, so names, screens and behavior can change.

The plan these guides support is in [30-Day-Plan](../30-Day-Plan/README.md). Record results in the [Scorecard](../Templates/Scorecard.md), the [Responsibility map](../Templates/Responsibility-Map.md) and the [Effort log](../Templates/Effort-Log.md).

## Index

| Guide | Use case | Success criteria | Plan days | Depends on |
|---|---|---|---|---|
| [01 Control plane integration](01-Control-Plane-Integration.md) | 1: Agent 365 with your own control plane | SC-1, SC-2, SC-3, SC-9, SC-11 | 1 to 7, 13 to 14, 18, 22 to 26 | [Data planes reference](../../Ingesting_Agent365_Data/data-planes-reference/README.md), [Plane 2 build](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md), [Reference Control Plane](../../Ingesting_Agent365_Data/reference-control-plane/README.md), [LangGraph guide](../../Setup/langgraph-agent365-kubernetes-demo/README.md), [Defender guide](../../Setup/claude-code-defender-demo/README.md) |
| [02 Discovery and shadow AI](02-Discovery-and-Shadow-AI.md) | 2: Find and identify every agent | SC-4, SC-5, SC-6, SC-15 | 8 to 14 | Guide 01, [Stage D](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-D.md), [LangGraph guide](../../Setup/langgraph-agent365-kubernetes-demo/README.md), [GSA guide](../../Setup/gsa-mcp-firewall-demo/README.md), [Defender guide](../../Setup/claude-code-defender-demo/README.md), [connected platform](../../Ingesting_Agent365_Data/reference-control-plane/connected-platform/README.md) (optional) |
| [03 Containment drills](03-Containment-Drills.md) | 3: Contain a rogue agent | SC-7, SC-8, SC-9, SC-16 | 15 to 18, 21 | Guides 01 and 02, [Stage E](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-E.md), [broker](../../Ingesting_Agent365_Data/reference-control-plane/broker/README.md), [GSA guide](../../Setup/gsa-mcp-firewall-demo/README.md), [local agent guide](../../Setup/claude-codelocal-agent/README.md), [Defender guide](../../Setup/claude-code-defender-demo/README.md) |
| [04 Data security with Purview](04-Data-Security-Purview.md) | 4: Microsoft Purview DSPM for AI | SC-10 | 5, 19 to 20 | [Purview Copilot DLP guide](../../Setup/purview-copilot-dlp-demo/README.md) |
| [05 Gate reviews](05-Gate-Reviews.md) | All | Gate 1: SC-1 to SC-3. Gate 2: SC-4 to SC-6, SC-15. Gate 3: SC-7 to SC-10, SC-16 | 6 to 7, 13 to 14, 21 | Guides 01 to 04 |
| [06 Scorecard and readout](06-Scorecard-and-Readout.md) | All | SC-1 to SC-16, directly SC-11 to SC-14 | 24 to 30 | Guides 01 to 05, tear-down sections of every Setup and Ingesting guide |

## Templates

| Template | Use |
|---|---|
| [Scorecard](../Templates/Scorecard.md) | One row per success criterion, SC-1 to SC-16, plus a table of product questions |
| [Responsibility map](../Templates/Responsibility-Map.md) | What Agent 365 provides and what your platforms keep, per capability |
| [Effort log](../Templates/Effort-Log.md) | Integration effort for SC-11 |

## Order of work

1. Build the environments in the order given in the [Setup index](../../Setup/README.md) and the [Ingesting Agent 365 data index](../../Ingesting_Agent365_Data/README.md).
2. Run guides 01 to 04 as the plan weeks reach them, and hold the gates with guide 05.
3. Close with guide 06 and tear down.

## Ground rules

- Dev/test tenant only. No production data or tenants.
- Synthetic data only.
- Targets are proposals. Agree them with your owners at kickoff and at the gates.
- Stop and confirm before any sign-in, consent, permission grant, cost or deletion, whether you work manually or with Scout.
- Mark anything you cannot confirm as Open and ask Microsoft in writing.
