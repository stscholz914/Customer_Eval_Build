# Setup: build the Agent 365 evaluation environment

The build guides for a Microsoft Agent 365 evaluation, in the order to do them. Each guide is a complete, repeatable build with its source files and a `PROMPTS.md` for [Microsoft Scout](../README.md#three-ways-to-use-this-repository), and each one includes manual steps and the Microsoft documentation behind them.

By the end you will have:

- a **landing zone** that receives all five Agent 365 data planes, with a live viewer to prove it ([Ingesting Agent 365 data](../Ingesting_Agent365_Data/README.md)),
- an **agent created the Agent 365 way**: an Entra agent blueprint and identity, no stored secret, least-privilege access, registered and observable,
- **controls** on that agent: Entra Global Secure Access on its tool calls, Purview on the data it can reach, Defender on the device it runs on,
- the evidence that the [30-day evaluation](../Eval/30-Day-Plan/README.md) needs.

> Use a dev/test tenant. These are evaluation aids, not production guidance. Several features are in Preview.

---

## Setup order

| Step | Guide | What you build | Planes it feeds | Time and cost |
|---|---|---|---|---|
| 0 | [Prerequisites](Prerequisites/README.md) | Tenant, licences, roles, tools, devices, quota | | A few hours to gather, longer if licences are not yet assigned |
| 1 | [Ingesting Agent 365 data](../Ingesting_Agent365_Data/README.md): [Reference Control Plane](../Ingesting_Agent365_Data/reference-control-plane/README.md) and [observability build](../Ingesting_Agent365_Data/plane-2-observability-build/README.md) | The landing zone (Event Hubs, Entra diagnostic setting, Defender streaming, Purview and registry pollers), a hosted live viewer, and Agent activity sync to your own Application Insights | All five | About 42 minutes for the core scripts from a fresh clone, plus waiting for the first records. Event Hubs Standard about $1 a day, viewer App Service about $13 a month. |
| 2 | [Create an agent: LangGraph on EKS](langgraph-agent365-kubernetes-demo/README.md) | An open-source agent with an Entra agent blueprint and identity, no stored secret, least-privilege access, Agent 365 registration and telemetry | 1 Entra, 2 observability, 5 registry | 2 to 3 hours first time, about 15 to 40 minutes to rebuild. About $0.26 an hour for the cluster while it exists, about $0 after you delete it. |
| 3 | [Network control: GSA MCP firewall](gsa-mcp-firewall-demo/README.md) | An MCP server registered with Agent 365 and a Global Secure Access rule that blocks one bulk-export tool call (HTTP 403) while three other tools keep working | 1 Entra (Global Secure Access logs), 5 registry | App Service plan. Needs Global Secure Access licensing, TLS inspection and a managed device. |
| 4 | [Data protection: Purview DLP for Microsoft 365 Copilot](purview-copilot-dlp-demo/README.md) | Sensitivity labels, synthetic sample data and a DLP policy so Copilot refuses labelled files and prompts with an SSN or card number | 4 Purview | About 2 hours plus up to a day for labels to propagate. No new Azure or AWS resources. |
| 5 | [Endpoint control: Claude Code + Defender](claude-code-defender-demo/README.md) | A Windows VM where Defender for Endpoint blocks a prompt-injection string sent to a local agent (Preview) | 3 Defender | A Windows VM. Deallocate it when done. |
| 6 | [Both controls on one agent: local agent + MCP firewall](claude-codelocal-agent/README.md) (optional) | The same VM calls the MCP server through Global Secure Access: three tools allowed, the export blocked, and Defender still blocks the prompt injection | 1, 3 | Builds on steps 3 and 5. |
| 7 | [SOC extension: Microsoft Perception](microsoft-perception-demo/README.md) (optional) | A real, safe attack on a VM and cloud sample alerts for Perception's agents to triage and investigate | 3 Defender | About 2 hours. Perception is billed pay as you go per session. |

**Start the long-lead items first.** The Purview labels (step 4, Parts 1 to 3) can take up to a day to propagate, the Purview audit feed up to 12 hours after its subscription starts, and the first Entra records can take hours. Kick these off on Day 1 and do the rest while they settle.

## How the steps map to the evaluation

| Guide | Used in the 30-day plan | Success criteria |
|---|---|---|
| Ingesting Agent 365 data | Week 1, Days 2 to 3, and Weeks 2 to 4 (Stages B to E) | SC-1, SC-2, SC-3, SC-6, SC-9 |
| LangGraph on EKS | Week 1, Days 3 to 4, and Week 2, Day 12 | SC-3, SC-4, SC-5, SC-15 |
| GSA MCP firewall | Week 2, Days 8 to 9 and 13, and Week 3 drill S4 | SC-4, SC-7, SC-8, SC-16 |
| Purview DLP for Copilot | Week 1, Days 1 and 5, and Week 3, Days 19 to 20 | SC-10 |
| Claude Code + Defender | Week 2, Day 13, and Week 3 drill S5 | SC-7, SC-8 |
| Local agent + MCP firewall | Optional, Week 3 | SC-8, SC-16 |
| Perception | Optional | none |

When the environment is ready, go to the [30-day evaluation plan](../Eval/30-Day-Plan/README.md) and the [evaluation guides](../Eval/Guides/README.md).

## Which guide proves which control

| Question | Control | Guide |
|---|---|---|
| Can an agent get its own identity without a stored secret, and be refused what it was not granted? | Entra agent identity and federated credential | LangGraph on EKS |
| Can the network refuse one dangerous tool call and leave the safe ones working? | Global Secure Access MCP firewall | GSA MCP firewall |
| Can Copilot be stopped from using labelled data and sensitive prompts? | Purview DLP for Microsoft 365 Copilot | Purview DLP |
| Can the device refuse a malicious prompt to a local agent? | Defender for Endpoint AI agent runtime protection | Claude Code + Defender |
| Does all of it show up somewhere you control? | Landing zone and viewer | Ingesting Agent 365 data |

---

## Ground rules for every guide

- **Dev/test tenant only.** Nothing here is for production data.
- **Synthetic data only.** No customer data.
- **No secrets in the repository.** `config.ps1`, probe secret files and local configs are git-ignored. Only config examples are committed.
- **Stay in the loop** for sign-ins, MFA, the Defender portal step and anything that grants a permission, costs money or deletes.
- **Tear down** what you do not need. Each guide has a tear-down or delete section.
- **The scripts were assembled from commands that ran in a live tenant** and were parse-checked, but they have not all been run end to end from an empty subscription. Each guide says where to expect friction.

## Microsoft documentation

Each guide lists the Microsoft Learn pages behind its steps near the top. The common starting points are:

- [Microsoft Agent 365 overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)
- [Preview Agent 365 features through the Frontier program](https://learn.microsoft.com/en-us/microsoft-agent-365/frontier)
- [What are agent identities? (Microsoft Entra Agent ID)](https://learn.microsoft.com/en-us/entra/agent-id/identity-platform/what-is-agent-id)
- [Configure the Global Secure Access MCP firewall](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-mcp-firewall)
- [Microsoft Purview DLP for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about)
- [Configure Microsoft Defender for Endpoint AI agent runtime protection](https://learn.microsoft.com/en-us/defender-endpoint/configure-ai-agent-runtime-protection)
