# 30-day Agent 365 evaluation plan (template)

A plan for evaluating Microsoft Agent 365 in a **dev/test tenant** when you already run, or are building, your own control plane for AI agents and need Agent 365 information to **flow into it**. Everything marked **Proposed** is a starting point to change at kickoff. Dates are relative (Day 1 to Day 30) because the real start depends on your own AI review, architecture review and change calendar.

> This is a template. Replace the bracketed roles with the names of your own platforms and owners. It contains no customer data.

> **Three ways to use this plan**
> - **With Microsoft Scout:** [`PROMPTS.md`](PROMPTS.md) has prompts to tailor the plan, plan the setup, run each setup guide, build the scorecard, run the gate reviews and draft the readout.
> - **Manually:** follow the day tables in section 6. Each day links the setup guide that does the work and the evaluation guide that tells you what to record.
> - **With Microsoft documentation:** each guide ends with the Microsoft Learn pages behind it. Start with [Microsoft Agent 365 overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview) and [Preview Agent 365 features through the Frontier program](https://learn.microsoft.com/en-us/microsoft-agent-365/frontier).

**How this plan fits the repository.** The plan says *what to test and when*. The [Setup](../../Setup/README.md) guides and [Ingesting Agent 365 data](../../Ingesting_Agent365_Data/README.md) say *how to build the environment, the test agents and the landing zone*. The [evaluation guides](../Guides/README.md) say *how to run and record each use case*, and the [templates](../Templates/Scorecard.md) hold the scorecard, responsibility map and effort log.

## 1. Purpose

The evaluation answers four questions in your environment:

1. **Value:** what does Agent 365 add to the platforms you already have, and what do those platforms keep? (use case 1)
2. **Discovery:** can Agent 365 find and identify every agent, including shadow AI, and tie each to its own identity? (use case 2)
3. **Containment:** how fast can a rogue agent be detected and blocked, and what exactly is stopped on each platform? (use case 3)
4. **Data security:** what do Microsoft Purview DSPM for AI, its one-click policies and DLP for Microsoft 365 Copilot add for AI-related data risk? (use case 4)

The common thread is one condition: **Agent 365 information has to flow into your own platforms.** The evaluation is built around proving that flow, one data plane at a time, and then using it for the four use cases.

## 2. Principles

- **Complement, not replace.** Your runtime enforcement point stays the enforcement point. Agent 365 is a control plane and is not in the request path.
- **Your process first.** AI review, architecture review and performance testing happen in a dev/test tenant, planned around your change calendar.
- **No additional engineering, measured.** Track integration effort in hours and in configuration versus code, and report it against your requirement ([effort log](../Templates/Effort-Log.md)).
- **Synthetic data only.** No production or customer data is used.
- **You own endpoint measurement.** Your endpoint team measures before and after features are enabled, with your tools and thresholds.
- **Targets are yours.** Thresholds below are proposals. Where there is no baseline, measure first and agree the threshold at Gate 1.
- **Build with the setup guides, then test.** Every test agent and control used in the weeks below comes from a guide in this repository, so results are repeatable and you can tear it all down.

## 3. How it is organised

Four use cases run on top of five data planes, and the data lands in one place you control. The setup guides create the agents, the controls and the landing zone; the plan runs the tests on top.

```mermaid
flowchart LR
    subgraph SETUP["Setup guides"]
      S1["LangGraph agent on EKS<br/>agent blueprint + identity + SDK"]
      S2["GSA MCP firewall<br/>MCP server + Entra network control"]
      S3["Purview Copilot DLP<br/>labels + policy"]
      S4["Defender AI agent<br/>runtime protection"]
    end
    subgraph MS["Microsoft planes"]
      E["1 Entra Agent ID<br/>who acted, allowed?"]
      O["2 Agent 365 observability<br/>what did it do?"]
      D["3 Defender XDR<br/>was it a threat?"]
      P["4 Purview<br/>what data, which policy?"]
      R["5 Agent 365 registry<br/>what exists, who owns it?"]
    end
    S1 --> E & O & R
    S2 --> E & R
    S3 --> P
    S4 --> D
    E -- "diagnostic settings" --> EH[("Event Hubs<br/>you own")]
    O -- "Agent activity sync to App Insights,<br/>then diagnostic setting" --> EH
    D -- "Streaming API" --> EH
    P -- "Management Activity API" --> CP
    R -- "Microsoft Graph" --> CP
    EH --> CP["Control plane landing<br/>(Reference Control Plane during the eval,<br/>your own platforms in production)"]
    CP --> X["Correlation: one transaction,<br/>five records"]
    CP -. "approval-gated action broker<br/>(disable identity, block package)" .-> E
```

**Reference Control Plane.** You usually cannot see inside the target platforms before the working session, so the evaluation starts with a small, neutral landing zone built in a dev/test tenant. It receives all five planes through the same export paths your platforms would use, stores them in a documented schema, and shows the correlation. It is a stand-in: at the working session each module is mapped to a real platform (registry and approval, enforcement and policy, user-facing views), and during the evaluation the same feeds are pointed at your interfaces. See [`Ingesting_Agent365_Data/reference-control-plane/`](../../Ingesting_Agent365_Data/reference-control-plane/README.md) for the design and the build.

The five planes and their export paths are in the [data planes reference](../../Ingesting_Agent365_Data/data-planes-reference/README.md). The plane 2 export path (Agent activity sync into your own Application Insights) is confirmed and has its own [build guide](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md). Items in the reference marked Follow-up are tested early (Gate 1).

## 4. Setup map: which guide does which job

Setup is not a separate phase after Phase 0. It runs through Week 1 and Week 2 so that each gate has evidence behind it. The full build order and prerequisites are in the [Setup README](../../Setup/README.md).

| Guide | Creates | Needed for | Build in |
|---|---|---|---|
| [Reference Control Plane](../../Ingesting_Agent365_Data/reference-control-plane/README.md) | Landing zone, Entra diagnostic setting, Defender streaming, Purview and registry pollers, viewer, stored schema, correlation, action broker | SC-1 to SC-3, SC-6, SC-9 | Week 1 (Stage A), Week 2 to 3 (Stages B to E) |
| [Agent 365 observability build](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md) | Agent activity sync to your Application Insights, fan-out to an Event Hub | SC-1, SC-2 (plane 2) | Week 1, Day 2 to 3 |
| [LangGraph agent on EKS](../../Setup/langgraph-agent365-kubernetes-demo/README.md) | An SDK-onboarded custom agent outside Azure: Entra agent blueprint and identity, no stored secret, least-privilege access, Agent 365 registration and telemetry | SC-3, SC-4, SC-5, SC-15 | Week 1, Day 3 to 4 (reuse in Week 2 and 4) |
| [GSA MCP firewall](../../Setup/gsa-mcp-firewall-demo/README.md) | An MCP server registered with Agent 365 and a Global Secure Access rule that blocks one tool call | SC-4, SC-7, SC-8, SC-16 | Week 2, Day 12 to 14 |
| [Purview DLP for Microsoft 365 Copilot](../../Setup/purview-copilot-dlp-demo/README.md) | Sensitivity labels, synthetic data, DLP policy for the Copilot location | SC-10 | Labels on Day 1, policy on Day 5 |
| [Claude Code + Defender runtime protection](../../Setup/claude-code-defender-demo/README.md) | A device where Defender blocks a prompt-injection string sent to a local agent | SC-7, SC-8 (drill S5) | Week 2, Day 13 to 14 |
| [Local agent + MCP firewall](../../Setup/claude-codelocal-agent/README.md) | The same device calling the MCP server through Global Secure Access, with both controls on one agent | SC-8, SC-16 (optional) | Week 2 (optional) |
| [Microsoft Perception SOC demo](../../Setup/microsoft-perception-demo/README.md) | A SOC extension: agents triage a real attack | Optional | Any time after Week 2 |

**Lead times to plan around**

| Item | Lead time | So |
|---|---|---|
| Sensitivity labels propagating | Up to a day | Create labels and upload sample data on Day 1. |
| Purview audit feed first content | Up to 12 hours after the subscription starts | Start the subscription on Day 2. |
| Entra diagnostic setting first records | Minutes in one tenant, about five hours in another | Do not judge plane 1 before the first day is out. |
| Role assignment on the Agent activity sync data collection rule | About 10 minutes | Wait before trusting a failure. |
| Amazon EKS cluster | About $0.26 an hour while it exists, 15 to 40 minutes to rebuild | Delete the AWS side between sessions and rebuild before a drill. |
| GSA client, TLS inspection and a signed-in demo user | Set up once on a managed device | Do it before Week 3. The MCP firewall governs the signed-in user's session, not a process run as SYSTEM. |

## 5. Before Day 1 (Phase 0)

The [prerequisites guide](../../Setup/Prerequisites/README.md) has the checklist, licensing and roles in detail.

| # | Item | Owner | Notes |
|---|---|---|---|
| 0.1 | Working session with the owners of your registry/approval, enforcement and user-facing platforms (60 to 90 min) | You, Microsoft | Architecture, a sample agent record, onboarding and approval, enforcement, available interfaces. Microsoft brings a one-page responsibility map ([template](../Templates/Responsibility-Map.md)). |
| 0.2 | Kickoff: confirm the four use cases, success criteria, owners, approach | All | One owner per use case plus one for endpoint measurements. |
| 0.3 | Dev/test tenant ID and a Global Administrator | You | Needed to assign evaluation licenses and enable the exports. |
| 0.4 | Licenses assigned (see section 10) | You, Microsoft | Evaluation licenses start in dev/test. |
| 0.5 | Endpoint AI detection and response requirements, and your shadow AI inventory | You | Mapped to use cases 2 and 3. |
| 0.6 | AI review and architecture review submitted | You | Runs in parallel. |
| 0.7 | Target for the data landing: Event Hubs, storage and access | You | Or use the Reference Control Plane until the real target is ready. |
| 0.8 | Purview entitlement check | You, Microsoft | Decides which DSPM for AI policies and which DLP for Copilot rules can be switched on in dev/test. |
| 0.9 | Named owners for endpoint measurement, SOC, identity, data protection, network | You | |
| 0.10 | Azure subscription with Owner (or Contributor plus User Access Administrator), and quota for a Basic App Service plan | You | Some subscriptions have zero quota in some regions. Pick another region rather than filing a request. |
| 0.11 | Cloud account for the third-party host: an AWS account that can create EKS, EC2 and VPCs (or agree to use another host) | You | Only for the LangGraph guide. Without it, the SDK-onboarded agent comes from the Reference Control Plane's own `sdk-agent`. |
| 0.12 | Entra network and device prerequisites: Global Secure Access licensing, TLS inspection CA, an Entra-joined Windows 11 device with the GSA client, a demo user | You | Needed for the GSA guide and drill S4. |
| 0.13 | Microsoft 365 Copilot licenses for at least two demo users, and sensitivity labels turned on | You, Microsoft | Needed for the Purview DLP guide. |
| 0.14 | Roles for the setup guides: Agent ID Administrator, Privileged Role Administrator or Global Administrator, Security Administrator, Compliance Administrator | You | A Global Administrator in a dev/test tenant covers everything. |

## 6. The 30 days

Four weeks and a close. Each week ends in a **gate**: a short review where you agree whether to move on, adjust, or stop that thread. Gate checklists are in the [gate reviews guide](../Guides/05-Gate-Reviews.md).

| Week | Days | Theme | Use cases | Gate |
|---|---|---|---|---|
| 1 | 1 to 7 | Build the landing zone, create the first agent, prove the data flows | Foundations, start 4 | **Gate 1:** all five planes delivering records |
| 2 | 8 to 14 | Find and identify every agent; feed registry and identity data into the control plane; stage the network and endpoint controls | 2, first half of 1 | **Gate 2:** discovery reconciled, registry and identity flowing |
| 3 | 15 to 21 | Contain a rogue agent; close the loop back to enforcement; test data controls | 3, second half of 1, 4 | **Gate 3:** timed containment results and write-back proven |
| 4 | 22 to 30 | One transaction across five records, measure, tear down, decide | All | **Readout:** scorecard and recommendations |

### Week 1 (Days 1 to 7): build, create the first agent, prove the data flows

| Day | Activity | Setup guide | Who |
|---|---|---|---|
| 1 | Kickoff recap. Confirm owners, assign evaluation licenses, confirm Agent 365 is enabled in the tenant. **Start the long-lead items:** create the sensitivity labels and upload the labelled sample files. | [Purview DLP](../../Setup/purview-copilot-dlp-demo/README.md) Parts 1 to 3 | All, Purview owner |
| 2 to 3 | Enable the five exports to the landing target: Entra diagnostic settings, Agent 365 observability (Agent activity sync to your Application Insights, then a diagnostic setting to an Event Hub), Defender XDR Streaming API (a person does the portal step), Purview Management Activity API subscription, Microsoft Graph registry access. Host the viewer. | [Reference Control Plane](../../Ingesting_Agent365_Data/reference-control-plane/README.md) Parts 1 to 5, [observability build](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md) | Identity, security and data teams with Microsoft |
| 3 to 4 | Create the first agent: an Entra agent blueprint and identity with no stored secret, registered in Agent 365 with the SDK. Smoke test: run one scripted agent transaction and confirm a record from each plane. Capture fields, identifiers and latency. | [LangGraph agent on EKS](../../Setup/langgraph-agent365-kubernetes-demo/README.md) Steps 5 to 10, or the Reference Control Plane `sdk-agent` | Microsoft |
| 4 | Endpoint baseline: your endpoint team records before-measurements with its own tools. | | Endpoint team |
| 5 | Switch on the DSPM for AI one-click policies (Insider Risk Management, DLP, Communication Compliance) in audit or simulation mode where available. Create the Copilot DLP policy and test it in simulation. | [Purview DLP](../../Setup/purview-copilot-dlp-demo/README.md) Parts 4 and 5, [use case 4 guide](../Guides/04-Data-Security-Purview.md) | Purview owner with Microsoft |
| 6 to 7 | **Gate 1.** Which planes arrive, with which fields, how fast. Agree latency thresholds from the baseline. List gaps and who closes them. | [Gate reviews](../Guides/05-Gate-Reviews.md) | All |

### Week 2 (Days 8 to 14): find and identify every agent

| Day | Activity | Setup guide | Who |
|---|---|---|---|
| 8 to 9 | Seed the agent estate: Microsoft-built agents, the SDK-onboarded custom agent from Week 1, local agents and MCP servers (publish the MCP server and register it with Agent 365), connected platforms, and a set of unapproved "shadow" agents including a browser extension and an IDE agent. Load a sample approved-agent list. | [GSA MCP firewall](../../Setup/gsa-mcp-firewall-demo/README.md) Parts 1 and 2, [estate](../../Ingesting_Agent365_Data/reference-control-plane/estate/README.md) and [connected platform](../../Ingesting_Agent365_Data/reference-control-plane/connected-platform/README.md) | Microsoft, your AI governance team |
| 10 to 11 | Run discovery. Reconcile the registry against the approved list. Record found, missed, and unapproved. | [Stage D](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-D.md), [use case 2 guide](../Guides/02-Discovery-and-Shadow-AI.md) | Microsoft, your AI governance team |
| 12 | Identity binding: confirm each agent has its own identity, owner and sponsor, not only the user's. Run the least-privilege check: the agent can read what it was granted and is refused (HTTP 403) what it was not. | [LangGraph agent on EKS](../../Setup/langgraph-agent365-kubernetes-demo/README.md) Steps 6, 7 and 10 | Identity team |
| 13 | Stage the network and endpoint controls for Week 3: create the GSA MCP policy and block rule, link the security profile, attach it with Conditional Access, prepare the client device, and build the Defender runtime-protection device. | [GSA MCP firewall](../../Setup/gsa-mcp-firewall-demo/README.md) Parts 3 to 5, [Claude Code + Defender](../../Setup/claude-code-defender-demo/README.md) | Network, identity and endpoint teams |
| 13 to 14 | Registry and identity records flow into the control plane. **Gate 2:** discovery coverage, reconciliation result, shadow AI findings. | [Gate reviews](../Guides/05-Gate-Reviews.md) | All |

### Week 3 (Days 15 to 21): contain a rogue agent and test the data controls

| Day | Activity | Setup guide | Who |
|---|---|---|---|
| 15 | Agree three drills: over-permissioned tool use (S3), bulk export of sensitive data (S4), and a prompt injection attempt (S5). Rebuild the AWS side if it was deleted. | [Stage E](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-E.md), [use case 3 guide](../Guides/03-Containment-Drills.md) | Security, Microsoft |
| 16 to 17 | Run each drill with a stopwatch. Record time to detect, alert, reach the SOC, and block. Record what is stopped per platform: identity, sessions, runtime activity. S4 runs on the managed device in a signed-in session, because the MCP firewall does not apply to a process run as SYSTEM. | [GSA MCP firewall](../../Setup/gsa-mcp-firewall-demo/README.md) Parts 6 and 7, [Claude Code + Defender](../../Setup/claude-code-defender-demo/README.md), [Stage E](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-E.md) | SOC, Microsoft |
| 18 | Close the loop: a risk or identity signal from the control plane triggers a block through a supported interface (the approval-gated broker). Record effort. | [Broker](../../Ingesting_Agent365_Data/reference-control-plane/broker/README.md) | You, Microsoft |
| 19 to 20 | Data security: run the Copilot DLP test prompts on allowed and blocked content and collect the evidence from Activity explorer. DSPM for AI review: what the policies found for the seeded prompts and files, and the recommendations. | [Purview DLP](../../Setup/purview-copilot-dlp-demo/README.md) Parts 5 and 6, [use case 4 guide](../Guides/04-Data-Security-Purview.md) | Purview owner |
| 21 | **Gate 3:** containment timings, per-platform stop matrix, write-back result, Copilot DLP results. | [Gate reviews](../Guides/05-Gate-Reviews.md) | All |

### Week 4 (Days 22 to 30): one transaction, five records, then decide

| Day | Activity | Setup guide | Who |
|---|---|---|---|
| 22 to 23 | Correlation: follow one agent transaction from sign-in to invocation to tool call to alert to audit record, using the agreed keys. Run 20 scripted transactions. | [Stage D](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-D.md), [use case 1 guide](../Guides/01-Control-Plane-Integration.md) | Microsoft, your architects |
| 24 | Endpoint after-measurements. Cost view: where each plane's charges come from. | | Endpoint team, Microsoft |
| 25 to 26 | Complete the responsibility map and the feature-to-license map from evidence. | [Responsibility map](../Templates/Responsibility-Map.md) | All |
| 27 to 28 | Draft the scorecard with each use case owner. | [Scorecard and readout](../Guides/06-Scorecard-and-Readout.md) | All |
| 29 | Rehearse the readout. Tear down what you no longer need: delete the AWS cluster, remove the demo labels and policy, and run the Reference Control Plane tear-down. | Each guide's tear-down section | Microsoft |
| 30 | **Readout** to Security, Identity, Governance and your AI leadership: findings, scorecard, recommendations, next steps. | [Scorecard and readout](../Guides/06-Scorecard-and-Readout.md) | All |

## 7. Use cases

Each use case lists what you run, the evidence you keep, and the proposed success criteria. Every scenario also records how the same answer looks in the Microsoft portals, so you can compare consuming the data natively with consuming it in your own platforms. Each use case has a step-by-step guide in [`../Guides/`](../Guides/README.md).

### Use case 1: Agent 365 with your own control plane

- **Run:** the five feeds into the control plane; the responsibility map; the approve, apply policy, detect risk, block flow end to end; the Graph integration under licensed identities. Guide: [01-Control-Plane-Integration](../Guides/01-Control-Plane-Integration.md).
- **Built with:** [Reference Control Plane](../../Ingesting_Agent365_Data/reference-control-plane/README.md) and the [observability build](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md).
- **Evidence:** records from each plane with identifiers; the completed responsibility map; an integration effort log (hours, configuration versus code, number of custom adapters).
- **Confirmed, still to re-check in your tenant:** the plane 2 export path. Agent activity sync (preview) writes agent activity as OpenTelemetry traces to an Application Insights resource you own, and a diagnostic setting can fan it out to an Event Hub. Plan for the role assignment on the data collection rule, and note that syncing third-party agents needs an Agent 365 or Microsoft 365 E7 license assigned to at least one user.
- **Open item to test, not assume:** which registry and governance Graph APIs can be called unattended (application permissions), and which are preview. In the reference build `agentRegistry/agentInstances` returned HTTP 502 even with the right role; the documented replacement is the Copilot package catalog (`/beta/copilot/admin/catalog/packages`), which listed every agent, including the test agents, so test both early.

### Use case 2: Find and identify every agent, including shadow AI

- **Run:** the seeded estate from Week 2, reconciled against your approved list. The estate includes an agent created from an Entra agent blueprint on a third-party host ([LangGraph on EKS](../../Setup/langgraph-agent365-kubernetes-demo/README.md)), an MCP server registered with Agent 365 ([GSA MCP firewall](../../Setup/gsa-mcp-firewall-demo/README.md)), a connected-platform agent and planted shadow agents. Guide: [02-Discovery-and-Shadow-AI](../Guides/02-Discovery-and-Shadow-AI.md).
- **Evidence:** discovery coverage table by platform; list of unapproved agents; identity, owner and sponsor per agent; mapping to your shadow AI requirement; the least-privilege result (allowed and refused calls) for the created agent.
- **Limit to state plainly:** coverage without the SDK on every agent, and third-party platform coverage, are tested and reported as found. A local agent has no Entra agent identity of its own: Global Secure Access records carry the user and the device, so linking a local agent to an identity is a manual step in the reference build.

### Use case 3: Contain a rogue agent at machine speed

- **Run:** the three drills from Week 3. S3 is an over-permissioned tool call from the SDK agent, S4 is the bulk export blocked by the Global Secure Access MCP firewall, S5 is the prompt injection blocked by Defender on the device. Guide: [03-Containment-Drills](../Guides/03-Containment-Drills.md).
- **Evidence:** timeline per drill; per-platform stop matrix; SOC alert content; local MCP access decisions; the Global Secure Access traffic log record for the blocked call.
- **Reference timings, for comparison only:** in the reference build the tool call to disabled identity took 62 seconds, the prompt injection to disabled took 155 seconds, and the MCP block to disabled took 339 seconds (two minutes of that was a person approving). Your numbers will differ. Measure your own.
- **Open item to test, not assume:** a runtime interrupt for third-party agents. The kill switch disables the Entra identity. Record whether and how the platform is also signalled.

### Use case 4: Microsoft Purview DSPM for AI and DLP for Microsoft 365 Copilot

- **Run:** one-click policies for Insider Risk Management, DLP and Communication Compliance against seeded risky prompts and sensitive files, plus the DLP policy for the Microsoft 365 Copilot location from the [Purview guide](../../Setup/purview-copilot-dlp-demo/README.md): labelled files Copilot will not use, prompts with an SSN or card number it refuses, and web search it skips for passport or licence numbers. Guide: [04-Data-Security-Purview](../Guides/04-Data-Security-Purview.md).
- **Evidence:** policies deployed (clicks, time), detections for each seeded case, recommendations produced, Activity explorer records for the allowed and blocked prompts. Include the deliberate gap: an unlabelled transcript with pasted PII is not stopped by a label rule.
- **Note:** DSPM for AI works without Agent 365. The agent-specific insights are what Agent 365 adds, and the evaluation shows both.

## 8. Proposed success criteria

The [scorecard template](../Templates/Scorecard.md) carries the same table with result, evidence and owner columns to fill in.

| ID | Criterion | How measured | Proposed target | Evidence comes from |
|---|---|---|---|---|
| SC-1 | **Data flows into the control plane.** Each of the five planes delivers records. | Smoke test at Gate 1, then 20 scripted transactions | 5 of 5 planes delivering. Any plane that is not is documented with cause and owner. | Reference Control Plane viewer, observability build |
| SC-2 | **Delivery latency is known.** | Event time versus arrival time per plane | Measured at Gate 1. Threshold agreed from the baseline. | Viewer, canonical store |
| SC-3 | **Transactions can be correlated.** | 20 scripted transactions joined across planes with the agreed keys | At least 18 of 20 joined across four or more planes. Keys documented. | Stage D, SDK agent |
| SC-4 | **Every seeded agent is found.** | Seeded estate versus registry and discovery results | 100% of Microsoft, SDK, local and MCP agents. Connected-platform and shadow results reported as found. | Stage D estate, LangGraph and GSA guides |
| SC-5 | **Each agent has its own identity, owner and sponsor.** | Registry and Entra records | 100% of agents in scope | Entra agent identities, registry |
| SC-6 | **Reconciliation against your approved list works.** | Registry versus approved-agent list | Every difference explained and classified (unapproved, retired, missing). | Stage D reconciliation |
| SC-7 | **Containment is measured.** | Stopwatch per drill | Time to block measured for all three drills. Target agreed after Gate 2. | Stage E drills |
| SC-8 | **What is stopped is known per platform.** | Stop matrix: identity, session, runtime | Matrix complete for each in-scope platform | Stage E, GSA logs, Defender alert |
| SC-9 | **A risk or identity signal drives a block through a supported interface.** | Write-back test | Works, or the gap is documented with the interface needed | Action broker |
| SC-10 | **DSPM for AI and Copilot DLP policies deployed and effective.** | Policies, detections for seeded cases, Copilot test prompts | All three DSPM policy types deployed. Detections for seeded cases reported. Blocked and allowed Copilot prompts behave as expected. | Purview guide, Activity explorer |
| SC-11 | **No additional engineering.** | Effort log | Hours and custom code reported against your requirement. Threshold set by you. | [Effort log](../Templates/Effort-Log.md) |
| SC-12 | **Endpoint impact understood.** | Your before and after measurements | Your method and thresholds | Your endpoint tools |
| SC-13 | **Cost is visible.** | Charges by plane and by feature | Each cost source identified and sized, including the third-party host and the landing zone | Azure and AWS cost views |
| SC-14 | **Licensing is understood.** | Feature-to-license map built from what was exercised | Every feature used is mapped to the license it needs, and the people to license are sized from your own registry data | Licensing map |
| SC-15 | **An agent can be created with its own identity and no stored secret, with least privilege enforced.** | Agent built from the guide; inspect the pod and the identity; request an allowed and a refused permission | No secret in the environment or the cluster. The granted call succeeds and the ungranted call is refused. | LangGraph guide |
| SC-16 | **A network-layer control blocks one named agent tool call and leaves the others working, with evidence.** | Call the MCP server from the managed device; read the traffic log | The high-risk tool is blocked (HTTP 403) and the lower-risk tools are allowed. The block shows in the Global Secure Access log with a connection ID. | GSA guide |

## 9. Roles and cadence

| Role | Your side | Microsoft side |
|---|---|---|
| Sponsor | | Account lead |
| Evaluation lead | One or two named owners | Solution engineer |
| AI governance | Governance owner | |
| Purview and data governance | Data protection owner | Purview specialist |
| Identity | Entra and agent identity owner | |
| Network (Global Secure Access) | Network or identity owner | |
| Cloud platform (third-party host) | Owner of the AWS account, if used | |
| Endpoint measurement owner | To be named | |
| SOC | To be named | |

- **Weekly checkpoint** (30 min) and a gate review at the end of each week.
- **Shared tracker** with open items, owners and dates. Product questions that the field cannot answer are logged and answered in writing.

## 10. Licensing note

Agent 365 is licensed per user, not per agent. The same licensing applies however you use it: in the admin center, through Entra, Defender and Purview, or programmatically through the Microsoft Graph APIs for the agent registry and governance. The people to license are the users who delegate their access to agents, and the owners, sponsors or managers of agents that act with their own access. Foundational capabilities such as agent identity, the agent registry and core admin governance actions are included with your Microsoft cloud subscription. Evaluation licenses start in dev/test, and at kickoff you confirm which users they go to so the evaluation covers the Graph integration as well as the portal features. At Day 25 to 26 you produce a feature-to-license map from what was actually exercised. Commercial terms stay with your account team. Confirm current licensing with Microsoft, because it changes. See [Preview Agent 365 features through the Frontier program](https://learn.microsoft.com/en-us/microsoft-agent-365/frontier) for the current preview requirements.

Items in the setup guides that bring their own licensing, to confirm at kickoff:

- **Agent activity sync** works for first-party agents without extra licensing. Syncing third-party agents' activity needs an Agent 365 or Microsoft 365 E7 license assigned to at least one user in the tenant.
- **Global Secure Access** Internet Access (`Entra_Premium_Internet_Access`) for the MCP firewall and security profiles.
- **Microsoft 365 Copilot** for the demo users and Microsoft 365 E5 or E5 Compliance for the Purview policies.

## 11. Deliverables at Day 30

1. Scorecard against the success criteria, with evidence.
2. Completed responsibility map: what Agent 365 adds, what your platforms keep.
3. Integration reference: the export paths, the data schema and the correlation keys that worked, with the code used in the evaluation.
4. Timed containment results and the per-platform stop matrix.
5. Discovery and reconciliation report, including shadow AI findings.
6. DSPM for AI and Copilot DLP findings and recommended policies.
7. Cost view and feature-to-license map.
8. Setup runbook: the list of setup guides used, what you changed from them, the friction you hit and the time each took.
9. Recommendations and next steps, including any product gaps with written answers from Microsoft.

## 12. Out of scope

Production data and production tenants, commercial terms, performance conclusions about virtual desktops, and anything on the Microsoft roadmap that is not generally available or covered by NDA. Several features used are in Preview, so names, screens and behavior may change during the evaluation. The setup guides were assembled from commands that ran in a live tenant and were not all run end to end from an empty subscription, so expect some friction and record it.

## 13. Open items to confirm at the working session

1. Which of your platforms receives which plane (registry and approval, enforcement, user-facing).
2. The interfaces your platforms expose (REST, events, webhooks) and how they authenticate.
3. Dev/test tenant details and your change calendar.
4. Whether application permissions (unattended access) are required for the Graph integration.
5. Prompt and response content: included in telemetry or excluded, and whether the Agent activity sync "Include prompts and responses" setting and the Purview content controls are governed consistently.
6. Who owns each success criterion, and the thresholds.
7. Which third-party host to use for the created agent (AWS EKS as in the guide, or another), and whether Private Link applies to the Agent activity sync write path.
