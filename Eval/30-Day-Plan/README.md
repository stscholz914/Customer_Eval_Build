# 30-day Agent 365 evaluation plan (template)

A plan for evaluating Microsoft Agent 365 in a **dev/test tenant**. Everything marked **Proposed** is a starting point to change at kickoff. Dates are relative (Day 1 to Day 30) because the real start depends on your own AI review, architecture review and change calendar.

> This is a template. Replace the bracketed roles with the names of your own platforms and owners. It contains no customer data.

> **Three ways to use this plan**
> - **With an AI agent of your choice (such as Microsoft Scout):** [`PROMPTS.md`](PROMPTS.md) has prompts to tailor the plan, plan the setup, run each setup guide, build the scorecard, run the gate reviews and draft the readout.
> - **Manually:** follow the day tables in section 6. Each day links the setup guide that does the work and the evaluation guide that tells you what to record.
> - **With Microsoft documentation:** each guide ends with the Microsoft Learn pages behind it. Start with [Microsoft Agent 365 overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview) and [Preview Agent 365 features through the Frontier program](https://learn.microsoft.com/en-us/microsoft-agent-365/frontier).

## Choose your path: Core and Optional track

The plan has two tracks. Everything you need to answer the evaluation questions is in the **Core** path. The **Optional track** is for organisations that need Agent 365 information to **flow into their own platforms** (a registry, an enforcement platform, a SIEM) and want to prove it.

| | Core | Optional track |
|---|---|---|
| **What you do** | Create an agent with its own Entra identity, then evaluate Agent 365 **natively in the Microsoft portals**: the Agent Registry and Agent 365 activity in the Microsoft 365 admin center, Entra, Defender and Purview. Find and identify every agent, run the containment drills, and test the data controls. | Build a landing zone (the Reference Control Plane as a stand-in, or your own platforms), export the five data planes into it, correlate one transaction across five records, automate reconciliation, and write a containment command back through an approval-gated broker. |
| **Use cases** | 1 Discovery, 2 Containment (drills S4 and S5), 3 Data security | 4 Control plane integration, and drill S3 |
| **Success criteria** | SC-4, SC-5, SC-6, SC-7, SC-8, SC-10, SC-12, SC-13, SC-14, SC-15, SC-16 | SC-1, SC-2, SC-3, SC-9, SC-11 |
| **Setup** | [Prerequisites](../../Setup/Prerequisites/README.md), then the [Setup guides](../../Setup/README.md) | [Ingesting Agent 365 data](../../Ingesting_Agent365_Data/README.md) (optional) |
| **Evaluation guides** | [Guides 01 to 05](../Guides/README.md) | [Guide 06 (optional)](../Guides/06-Optional-Control-Plane-Integration.md), plus the Optional track sections of guides 01, 02 and 04 |

Skipping the Optional track is a normal choice. If you skip it, mark SC-1, SC-2, SC-3, SC-9 and SC-11 **Not in scope** in the [scorecard](../Templates/Scorecard.md). The Optional track items appear in every table below in a separate row or column so you can see exactly what you are leaving out.

**How this plan fits the repository.** The plan says *what to test and when*. The [Setup](../../Setup/README.md) guides say *how to build the test agents and controls*. [Ingesting Agent 365 data](../../Ingesting_Agent365_Data/README.md) says *how to build the optional landing zone*. The [evaluation guides](../Guides/README.md) say *how to run and record each use case*, and the [templates](../Templates/Scorecard.md) hold the scorecard, responsibility map and effort log.

## 1. Purpose

The evaluation answers these questions in your environment:

1. **Discovery (use case 1):** can Agent 365 find and identify every agent, including shadow AI, and tie each to its own identity?
2. **Containment (use case 2):** how fast can a rogue agent be detected and blocked, and what exactly is stopped on each platform?
3. **Data security (use case 3):** what do Microsoft Purview DSPM for AI, its one-click policies and DLP for Microsoft 365 Copilot add for AI-related data risk?
4. **Value with your own platforms (use case 4, Optional track):** what does Agent 365 add to the platforms you already have, and what do those platforms keep, when its information flows into them?

Across the Core path one condition holds: **every claim has a record behind it**, taken from the Microsoft portals. In the Optional track the extra condition is that **Agent 365 information has to flow into your own platforms**, proven one data plane at a time.

## 2. Principles

- **Complement, not replace.** Your runtime enforcement point stays the enforcement point. Agent 365 is a control plane and is not in the request path.
- **Native first, integration optional.** Evaluate in the Microsoft portals first. Build the landing zone only if you need the data in your own platforms.
- **Your process first.** AI review, architecture review and performance testing happen in a dev/test tenant, planned around your change calendar.
- **No additional engineering, measured (Optional track).** Track integration effort in hours and in configuration versus code, and report it against your requirement ([effort log](../Templates/Effort-Log.md)).
- **Synthetic data only.** No production or customer data is used.
- **You own endpoint measurement.** Your endpoint team measures before and after features are enabled, with your tools and thresholds.
- **Targets are yours.** Thresholds below are proposals. Where there is no baseline, measure first and agree the threshold at Gate 1.
- **Build with the setup guides, then test.** Every test agent and control used in the weeks below comes from a guide in this repository, so results are repeatable and you can tear it all down.

## 3. How it is organised

The setup guides create the agents and the controls. The evaluation reads the result in the Microsoft portals (Core). If you take the Optional track, the same data also flows into a landing zone you own.

```mermaid
flowchart LR
    subgraph SETUP["Setup guides (Core)"]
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
    E & O & D & P & R --> PORTALS["Read natively in the Microsoft portals<br/>(Core path)"]
    E -. "diagnostic settings" .-> EH[("Event Hubs<br/>you own")]
    O -. "Agent activity sync to App Insights,<br/>then diagnostic setting" .-> EH
    D -. "Streaming API" .-> EH
    P -. "Management Activity API" .-> CP
    R -. "Microsoft Graph" .-> CP
    EH -.-> CP["Optional track: control plane landing<br/>(Reference Control Plane, or your own platforms)"]
    CP -.-> X["Correlation: one transaction,<br/>five records"]
    CP -. "approval-gated action broker" .-> E
```

Solid lines are the Core path. Dashed lines are the Optional track.

**Reference Control Plane (Optional track).** If your own platforms are not yet available to receive data, the Optional track starts with a small, neutral landing zone built in a dev/test tenant. It receives all five planes through the same export paths your platforms would use, stores them in a documented schema, and shows the correlation. It is a stand-in: at the working session each module is mapped to a real platform (registry and approval, enforcement and policy, user-facing views), and during the evaluation the same feeds are pointed at your interfaces. See [`Ingesting_Agent365_Data/reference-control-plane/`](../../Ingesting_Agent365_Data/reference-control-plane/README.md).

The five planes and their export paths are in the [data planes reference](../../Ingesting_Agent365_Data/data-planes-reference/README.md), which is worth reading on the Core path too, because it explains what each portal view is showing. Items in the reference marked Follow-up are tested early (Gate 1).

## 4. Setup map: which guide does which job

Setup runs through Week 1 and Week 2 so that each gate has evidence behind it. The full build order and prerequisites are in the [Setup README](../../Setup/README.md).

| Guide | Track | Creates | Needed for | Build in |
|---|---|---|---|---|
| [LangGraph agent on EKS](../../Setup/langgraph-agent365-kubernetes-demo/README.md) | Core | An SDK-onboarded custom agent outside Azure: Entra agent blueprint and identity, no stored secret, least-privilege access, Agent 365 registration and telemetry | SC-4, SC-5, SC-15 | Week 1, Day 2 to 4 (reuse in Week 2 and 4) |
| [GSA MCP firewall](../../Setup/gsa-mcp-firewall-demo/README.md) | Core | An MCP server registered with Agent 365 and a Global Secure Access rule that blocks one tool call | SC-4, SC-7, SC-8, SC-16 | Week 2, Day 8 to 14 |
| [Purview DLP for Microsoft 365 Copilot](../../Setup/purview-copilot-dlp-demo/README.md) | Core | Sensitivity labels, synthetic data, DLP policy for the Copilot location | SC-10 | Labels on Day 1, policy on Day 5 |
| [Claude Code + Defender runtime protection](../../Setup/claude-code-defender-demo/README.md) | Core | A device where Defender blocks a prompt-injection string sent to a local agent | SC-7, SC-8 (drill S5) | Week 2, Day 13 to 14 |
| [Local agent + MCP firewall](../../Setup/claude-codelocal-agent/README.md) | Core, optional extra | The same device calling the MCP server through Global Secure Access, with both controls on one agent | SC-8, SC-16 | Week 2 |
| [Microsoft Perception SOC demo](../../Setup/microsoft-perception-demo/README.md) | Extra | A SOC extension: agents triage a real attack | None | Any time after Week 2 |
| [Reference Control Plane](../../Ingesting_Agent365_Data/reference-control-plane/README.md) | **Optional track** | Landing zone, Entra diagnostic setting, Defender streaming, Purview and registry pollers, viewer, stored schema, correlation, action broker | SC-1, SC-2, SC-3, SC-9, SC-11, drill S3 | Week 1 (Stage A), Week 2 to 3 (Stages B to E) |
| [Agent 365 observability build](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md) | **Optional track** | Agent activity sync to your Application Insights, fan-out to an Event Hub | SC-1, SC-2 (plane 2) | Week 1, Day 2 to 3 |

**Lead times to plan around**

| Item | Track | Lead time | So |
|---|---|---|---|
| Sensitivity labels propagating | Core | Up to a day | Create labels and upload sample data on Day 1. |
| GSA client, TLS inspection and a signed-in demo user | Core | Set up once on a managed device | Do it before Week 3. The MCP firewall governs the signed-in user's session, not a process run as SYSTEM. |
| Amazon EKS cluster | Core | About $0.26 an hour while it exists, 15 to 40 minutes to rebuild | Delete the AWS side between sessions and rebuild before a drill. |
| Native portal views of agent activity and audit records | Core | Not stated in the guides. Measure and record it at Gate 1. | Do not judge a plane before the first day is out. |
| Purview audit feed subscription (Management Activity API) first content | Optional track | Up to 12 hours after the subscription starts | Start the subscription on Day 2. |
| Entra diagnostic setting first records in the landing zone | Optional track | Minutes in one tenant, about five hours in another | Do not judge plane 1 in the landing zone before the first day is out. |
| Role assignment on the Agent activity sync data collection rule | Optional track | About 10 minutes | Wait before trusting a failure. |

## 5. Before Day 1 (Phase 0)

The [prerequisites guide](../../Setup/Prerequisites/README.md) has the checklist, licensing and roles in detail. Rows marked Optional track can be skipped if you skip that track.

| # | Item | Track | Owner | Notes |
|---|---|---|---|---|
| 0.1 | Working session with the owners of your registry/approval, enforcement and user-facing platforms (60 to 90 min) | Core | You, Microsoft | Architecture, a sample agent record, onboarding and approval, enforcement, available interfaces. In the Optional track Microsoft brings a one-page responsibility map ([template](../Templates/Responsibility-Map.md)). |
| 0.2 | Kickoff: confirm the use cases, which track(s) you are running, success criteria, owners, approach | Core | All | One owner per use case plus one for endpoint measurements. |
| 0.3 | Dev/test tenant ID and a Global Administrator | Core | You | Needed to assign evaluation licenses and create agent identities. |
| 0.4 | Licenses assigned (see section 10) | Core | You, Microsoft | Evaluation licenses start in dev/test. |
| 0.5 | Endpoint AI detection and response requirements, and your shadow AI inventory | Core | You | Mapped to use cases 1 and 2. |
| 0.6 | AI review and architecture review submitted | Core | You | Runs in parallel. |
| 0.7 | Target for the data landing: Event Hubs, storage and access | Optional track | You | Or use the Reference Control Plane until the real target is ready. |
| 0.8 | Purview entitlement check | Core | You, Microsoft | Decides which DSPM for AI policies and which DLP for Copilot rules can be switched on in dev/test. |
| 0.9 | Named owners for endpoint measurement, SOC, identity, data protection, network | Core | You | |
| 0.10 | Azure subscription with Owner (or Contributor plus User Access Administrator), and quota for a Basic App Service plan | Core | You | Needed for the MCP server and Azure OpenAI. Some subscriptions have zero quota in some regions. Pick another region rather than filing a request. The Optional track also needs it for Event Hubs and the viewer. |
| 0.11 | Cloud account for the third-party host: an AWS account that can create EKS, EC2 and VPCs (or agree to use another host) | Core | You | Only for the LangGraph guide. Without it, use another registered agent, or the Reference Control Plane's `sdk-agent` (Optional track). |
| 0.12 | Entra network and device prerequisites: Global Secure Access licensing, TLS inspection CA, an Entra-joined Windows 11 device with the GSA client, a demo user | Core | You | Needed for the GSA guide and drill S4. |
| 0.13 | Microsoft 365 Copilot licenses for at least two demo users, and sensitivity labels turned on | Core | You, Microsoft | Needed for the Purview DLP guide. |
| 0.14 | Roles for the setup guides: Agent ID Administrator, Privileged Role Administrator or Global Administrator, Security Administrator, Compliance Administrator | Core | You | A Global Administrator in a dev/test tenant covers everything. |

## 6. The 30 days

Four weeks and a close. Each week ends in a **gate**: a short review where you agree whether to move on, adjust, or stop that thread. Gate checklists, for both tracks, are in the [gate reviews guide](../Guides/04-Gate-Reviews.md). In the day tables, **Core** rows are the path everyone follows and **Optional** rows are the Optional track.

| Week | Days | Theme | Use cases | Gate |
|---|---|---|---|---|
| 1 | 1 to 7 | Create the first agent and see it natively in each Microsoft plane | Foundations, start 3 | **Gate 1 (Core):** first agent visible natively in each plane. **(Optional track):** all five planes delivering into the landing zone |
| 2 | 8 to 14 | Find and identify every agent; stage the network and endpoint controls | 1 | **Gate 2 (Core):** discovery reconciled manually. **(Optional track):** automated reconciliation and registry and identity feeds |
| 3 | 15 to 21 | Contain a rogue agent; test the data controls | 2, 3 | **Gate 3 (Core):** timed drills S4 and S5, stop matrix, Copilot DLP results. **(Optional track):** drill S3 and broker write-back |
| 4 | 22 to 30 | Repeat, measure, tear down, decide | All | **Readout:** scorecard and recommendations |

### Week 1 (Days 1 to 7): create the first agent and see it natively

| Day | Track | Activity | Setup guide | Who |
|---|---|---|---|---|
| 1 | Core | Kickoff recap. Confirm owners, assign evaluation licenses, confirm Agent 365 is enabled in the tenant and the Agent Registry is visible. **Start the long-lead items:** create the sensitivity labels and upload the labelled sample files. | [Purview DLP](../../Setup/purview-copilot-dlp-demo/README.md) Parts 1 to 3 | All, Purview owner |
| 2 to 4 | Core | Create the first agent: an Entra agent blueprint and identity with no stored secret, registered in Agent 365 with the SDK. | [LangGraph agent on EKS](../../Setup/langgraph-agent365-kubernetes-demo/README.md) Steps 5 to 10 | Microsoft |
| 2 to 3 | Optional | Enable the five exports to the landing target: Entra diagnostic settings, Agent 365 observability (Agent activity sync to your Application Insights, then a diagnostic setting to an Event Hub), Defender XDR Streaming API (a person does the portal step), Purview Management Activity API subscription, Microsoft Graph registry access. Host the viewer. | [Reference Control Plane](../../Ingesting_Agent365_Data/reference-control-plane/README.md) Parts 1 to 5, [observability build](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md) | Identity, security and data teams with Microsoft |
| 3 to 4 | Core | Smoke test natively: run the agent and confirm it in each Microsoft plane (Entra identity and sign-in and audit logs, Agent Registry and Agent 365 activity in the Microsoft 365 admin center, Defender and Purview where it applies). Record what each shows, the identifiers and the delay. | [Gate reviews](../Guides/04-Gate-Reviews.md) (Gate 1 core checklist), [data planes reference](../../Ingesting_Agent365_Data/data-planes-reference/README.md) | Microsoft |
| 3 to 4 | Optional | Smoke test in the landing zone: run one scripted agent transaction and confirm a record from each plane. Capture fields, identifiers and latency. | [Guide 06 (optional)](../Guides/06-Optional-Control-Plane-Integration.md), Reference Control Plane `sdk-agent` | Microsoft |
| 4 | Core | Endpoint baseline: your endpoint team records before-measurements with its own tools. | | Endpoint team |
| 5 | Core | Switch on the DSPM for AI one-click policies (Insider Risk Management, DLP, Communication Compliance) in audit or simulation mode where available. Create the Copilot DLP policy and test it in simulation. | [Purview DLP](../../Setup/purview-copilot-dlp-demo/README.md) Parts 4 and 5, [use case 3 guide](../Guides/03-Data-Security-Purview.md) | Purview owner with Microsoft |
| 6 to 7 | Core | **Gate 1 (Core).** Is the first agent visible in each plane, with which identifiers, and how fast? Agree latency expectations from what you observed. List gaps and who closes them. | [Gate reviews](../Guides/04-Gate-Reviews.md) | All |
| 6 to 7 | Optional | **Gate 1 (Optional track).** Which planes arrive in the landing zone, with which fields, how fast. List gaps and who closes them. | [Gate reviews](../Guides/04-Gate-Reviews.md) | All |

### Week 2 (Days 8 to 14): find and identify every agent

| Day | Track | Activity | Setup guide | Who |
|---|---|---|---|---|
| 8 to 9 | Core | Seed the agent estate: Microsoft-built agents, the SDK-onboarded custom agent from Week 1, local agents and MCP servers (publish the MCP server and register it with Agent 365), and a set of unapproved "shadow" agents. Prepare a sample approved-agent list (a CSV). | [GSA MCP firewall](../../Setup/gsa-mcp-firewall-demo/README.md) Parts 1 and 2, [use case 1 guide](../Guides/01-Discovery-and-Shadow-AI.md) | Microsoft, your AI governance team |
| 8 to 9 | Optional | Seed the planted estate and load the approved-agent list into the landing zone. Add a connected-platform agent. | [Estate](../../Ingesting_Agent365_Data/reference-control-plane/estate/README.md), [connected platform](../../Ingesting_Agent365_Data/reference-control-plane/connected-platform/README.md) | Microsoft, your AI governance team |
| 10 to 11 | Core | Run discovery in the Agent Registry. Reconcile the registry against the approved list by hand. Record found, missed, and unapproved. | [Use case 1 guide](../Guides/01-Discovery-and-Shadow-AI.md) | Microsoft, your AI governance team |
| 10 to 11 | Optional | Run the automated estate reconciliation. | [Stage D](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-D.md) | Microsoft, your AI governance team |
| 12 | Core | Identity binding: confirm each agent has its own identity, owner and sponsor, not only the user's. Run the least-privilege check: the agent can read what it was granted and is refused (HTTP 403) what it was not. | [LangGraph agent on EKS](../../Setup/langgraph-agent365-kubernetes-demo/README.md) Steps 6, 7 and 10 | Identity team |
| 13 | Core | Stage the network and endpoint controls for Week 3: create the GSA MCP policy and block rule, link the security profile, attach it with Conditional Access, prepare the client device, and build the Defender runtime-protection device. | [GSA MCP firewall](../../Setup/gsa-mcp-firewall-demo/README.md) Parts 3 to 5, [Claude Code + Defender](../../Setup/claude-code-defender-demo/README.md) | Network, identity and endpoint teams |
| 13 to 14 | Core | **Gate 2 (Core):** discovery coverage, manual reconciliation result, shadow AI findings, identity, owner and sponsor per agent. | [Gate reviews](../Guides/04-Gate-Reviews.md) | All |
| 13 to 14 | Optional | **Gate 2 (Optional track):** registry and identity records flowing into the landing zone, automated reconciliation result. | [Gate reviews](../Guides/04-Gate-Reviews.md) | All |

### Week 3 (Days 15 to 21): contain a rogue agent and test the data controls

| Day | Track | Activity | Setup guide | Who |
|---|---|---|---|---|
| 15 | Core | Agree the drills: bulk export of sensitive data (S4) and a prompt injection attempt (S5). Rebuild the AWS side if it was deleted. | [Use case 2 guide](../Guides/02-Containment-Drills.md) | Security, Microsoft |
| 15 | Optional | Add drill S3, over-permissioned tool use, which needs the SDK agent and the broker rules. | [Stage E](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-E.md) | Security, Microsoft |
| 16 to 17 | Core | Run each drill with a stopwatch. Record time to detect, alert, reach the SOC, and block, using timestamps from the portals. Perform the stop action by hand (disable the agent identity in the Entra admin center, block the agent in the Agent 365 admin center) and record what is stopped per platform: identity, sessions, runtime activity. S4 runs on the managed device in a signed-in session, because the MCP firewall does not apply to a process run as SYSTEM. | [GSA MCP firewall](../../Setup/gsa-mcp-firewall-demo/README.md) Parts 6 and 7, [Claude Code + Defender](../../Setup/claude-code-defender-demo/README.md), [use case 2 guide](../Guides/02-Containment-Drills.md) | SOC, Microsoft |
| 16 to 17 | Optional | Run drill S3 and time all three drills through the approval-gated broker. | [Stage E](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-E.md) | SOC, Microsoft |
| 18 | Core | Review the stop matrix: for each platform, record what disabling the identity and blocking the agent did and did not stop. | [Use case 2 guide](../Guides/02-Containment-Drills.md) | You, Microsoft |
| 18 | Optional | Close the loop: a risk or identity signal from the control plane triggers a block through a supported interface (the approval-gated broker). Record effort. | [Broker](../../Ingesting_Agent365_Data/reference-control-plane/broker/README.md) | You, Microsoft |
| 19 to 20 | Core | Data security: run the Copilot DLP test prompts on allowed and blocked content and collect the evidence from Activity explorer. DSPM for AI review: what the policies found for the seeded prompts and files, and the recommendations. | [Purview DLP](../../Setup/purview-copilot-dlp-demo/README.md) Parts 5 and 6, [use case 3 guide](../Guides/03-Data-Security-Purview.md) | Purview owner |
| 21 | Core | **Gate 3 (Core):** containment timings for S4 and S5, per-platform stop matrix, Copilot DLP results. | [Gate reviews](../Guides/04-Gate-Reviews.md) | All |
| 21 | Optional | **Gate 3 (Optional track):** drill S3 timing, write-back result. | [Gate reviews](../Guides/04-Gate-Reviews.md) | All |

### Week 4 (Days 22 to 30): repeat, measure, then decide

| Day | Track | Activity | Setup guide | Who |
|---|---|---|---|---|
| 22 to 23 | Core | Repeat the created agent's transactions and confirm they appear in each portal view as in Week 1. Note anything that changed. | [Gate reviews](../Guides/04-Gate-Reviews.md) | Microsoft, your architects |
| 22 to 23 | Optional | Correlation: follow one agent transaction from sign-in to invocation to tool call to alert to audit record, using the agreed keys. Run 20 scripted transactions. | [Stage D](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-D.md), [Guide 06 (optional)](../Guides/06-Optional-Control-Plane-Integration.md) | Microsoft, your architects |
| 24 | Core | Endpoint after-measurements. Cost view: where each charge comes from. | | Endpoint team, Microsoft |
| 25 to 26 | Core | Complete the feature-to-license map from evidence. In the Optional track also complete the responsibility map. | [Responsibility map](../Templates/Responsibility-Map.md) | All |
| 27 to 28 | Core | Draft the scorecard with each use case owner. | [Scorecard and readout](../Guides/05-Scorecard-and-Readout.md) | All |
| 29 | Core | Rehearse the readout. Tear down what you no longer need: delete the AWS cluster, remove the demo labels and policy, and, if you built the Optional track, run the Reference Control Plane tear-down. | Each guide's tear-down section | Microsoft |
| 30 | Core | **Readout** to Security, Identity, Governance and your AI leadership: findings, scorecard, recommendations, next steps. | [Scorecard and readout](../Guides/05-Scorecard-and-Readout.md) | All |

## 7. Use cases

Each use case lists what you run, the evidence you keep, and the proposed success criteria. Every scenario also records how the same answer looks in the Microsoft portals, so you can compare consuming the data natively with consuming it in your own platforms. Each use case has a step-by-step guide in [`../Guides/`](../Guides/README.md). Use cases 1 to 3 are the Core path; use case 4 is the Optional track.

### Use case 1 (Core): Find and identify every agent, including shadow AI

- **Run:** the seeded estate from Week 2, reconciled against your approved list in the Agent Registry. The estate includes an agent created from an Entra agent blueprint on a third-party host ([LangGraph on EKS](../../Setup/langgraph-agent365-kubernetes-demo/README.md)), an MCP server registered with Agent 365 ([GSA MCP firewall](../../Setup/gsa-mcp-firewall-demo/README.md)) and planted shadow agents. Guide: [01-Discovery-and-Shadow-AI](../Guides/01-Discovery-and-Shadow-AI.md). Optional track: a connected-platform agent and the automated reconciliation.
- **Evidence:** discovery coverage table by platform; list of unapproved agents; identity, owner and sponsor per agent; mapping to your shadow AI requirement; the least-privilege result (allowed and refused calls) for the created agent.
- **Limit to state plainly:** coverage without the SDK on every agent, and third-party platform coverage, are tested and reported as found. A local agent has no Entra agent identity of its own: Global Secure Access records carry the user and the device, so linking a local agent to an identity is a manual step in the reference build.

### Use case 2 (Core): Contain a rogue agent at machine speed

- **Run:** the drills from Week 3. S4 is the bulk export blocked by the Global Secure Access MCP firewall, S5 is the prompt injection blocked by Defender on the device. Optional track: S3, an over-permissioned tool call from the SDK agent, and timing all three through the approval-gated broker. Guide: [02-Containment-Drills](../Guides/02-Containment-Drills.md).
- **Evidence:** timeline per drill; per-platform stop matrix; SOC alert content; local MCP access decisions; the Global Secure Access traffic log record for the blocked call.
- **Reference timings, for comparison only:** in the reference build (using the broker) the tool call to disabled identity took 62 seconds, the prompt injection to disabled took 155 seconds, and the MCP block to disabled took 339 seconds (two minutes of that was a person approving). Manual stops will differ. Measure your own.
- **Open item to test, not assume:** a runtime interrupt for third-party agents. The kill switch disables the Entra identity. Record whether and how the platform is also signalled.

### Use case 3 (Core): Microsoft Purview DSPM for AI and DLP for Microsoft 365 Copilot

- **Run:** one-click policies for Insider Risk Management, DLP and Communication Compliance against seeded risky prompts and sensitive files, plus the DLP policy for the Microsoft 365 Copilot location from the [Purview guide](../../Setup/purview-copilot-dlp-demo/README.md): labelled files Copilot will not use, prompts with an SSN or card number it refuses, and web search it skips for passport or licence numbers. Guide: [03-Data-Security-Purview](../Guides/03-Data-Security-Purview.md).
- **Evidence:** policies deployed (clicks, time), detections for each seeded case, recommendations produced, Activity explorer records for the allowed and blocked prompts. Include the deliberate gap: an unlabelled transcript with pasted PII is not stopped by a label rule.
- **Note:** DSPM for AI works without Agent 365. The agent-specific insights are what Agent 365 adds, and the evaluation shows both.

### Use case 4 (Optional track): Agent 365 with your own control plane

Do this only if Agent 365 information must flow into your own platforms, or you want one-transaction correlation and write-back. If you skip it, mark SC-1, SC-2, SC-3, SC-9 and SC-11 Not in scope.

- **Run:** the five feeds into the control plane; the responsibility map; the approve, apply policy, detect risk, block flow end to end; the Graph integration under licensed identities. Guide: [Guide 06 (optional)](../Guides/06-Optional-Control-Plane-Integration.md).
- **Built with:** [Reference Control Plane](../../Ingesting_Agent365_Data/reference-control-plane/README.md) and the [observability build](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md).
- **Evidence:** records from each plane with identifiers; the completed responsibility map; an integration effort log (hours, configuration versus code, number of custom adapters).
- **Confirmed, still to re-check in your tenant:** the plane 2 export path. Agent activity sync (preview) writes agent activity as OpenTelemetry traces to an Application Insights resource you own, and a diagnostic setting can fan it out to an Event Hub. Plan for the role assignment on the data collection rule, and note that syncing third-party agents needs an Agent 365 or Microsoft 365 E7 license assigned to at least one user.
- **Open item to test, not assume:** which registry and governance Graph APIs can be called unattended (application permissions), and which are preview. In the reference build `agentRegistry/agentInstances` returned HTTP 502 even with the right role; the documented replacement is the Copilot package catalog (`/beta/copilot/admin/catalog/packages`), which listed every agent, including the test agents, so test both early.

## 8. Proposed success criteria

The [scorecard template](../Templates/Scorecard.md) carries the same table with result, evidence and owner columns to fill in. Mark Optional track criteria **Not in scope** if you skip that track.

| ID | Track | Criterion | How measured | Proposed target | Evidence comes from |
|---|---|---|---|---|---|
| SC-1 | Optional | **Data flows into the control plane.** Each of the five planes delivers records. | Smoke test at Gate 1, then 20 scripted transactions | 5 of 5 planes delivering. Any plane that is not is documented with cause and owner. | Reference Control Plane viewer, observability build |
| SC-2 | Optional | **Delivery latency is known.** | Event time versus arrival time per plane | Measured at Gate 1. Threshold agreed from the baseline. | Viewer, canonical store |
| SC-3 | Optional | **Transactions can be correlated.** | 20 scripted transactions joined across planes with the agreed keys | At least 18 of 20 joined across four or more planes. Keys documented. | Stage D, SDK agent |
| SC-4 | Core | **Every seeded agent is found.** | Seeded estate versus the Agent Registry and discovery results | 100% of Microsoft, SDK, local and MCP agents. Third-party platform and shadow results reported as found. | Agent Registry, LangGraph and GSA guides (Stage D estate in the Optional track) |
| SC-5 | Core | **Each agent has its own identity, owner and sponsor.** | Registry and Entra records | 100% of agents in scope | Entra agent identities, Agent Registry |
| SC-6 | Core | **Reconciliation against your approved list works.** | Registry versus approved-agent list, compared by hand (automated in the Optional track) | Every difference explained and classified (unapproved, retired, missing). | Agent Registry, approved list (Stage D reconciliation in the Optional track) |
| SC-7 | Core | **Containment is measured.** | Stopwatch per drill, timestamps from the portals | Time to block measured for drills S4 and S5 (and S3 in the Optional track). Target agreed after Gate 2. | Portals, GSA logs, Defender alert (Stage E drills in the Optional track) |
| SC-8 | Core | **What is stopped is known per platform.** | Stop matrix: identity, session, runtime | Matrix complete for each in-scope platform | GSA logs, Defender alert, Entra, Agent 365 admin center |
| SC-9 | Optional | **A risk or identity signal drives a block through a supported interface.** | Write-back test | Works, or the gap is documented with the interface needed | Action broker |
| SC-10 | Core | **DSPM for AI and Copilot DLP policies deployed and effective.** | Policies, detections for seeded cases, Copilot test prompts | All three DSPM policy types deployed. Detections for seeded cases reported. Blocked and allowed Copilot prompts behave as expected. | Purview guide, Activity explorer |
| SC-11 | Optional | **No additional engineering.** | Effort log | Hours and custom code reported against your requirement. Threshold set by you. | [Effort log](../Templates/Effort-Log.md) |
| SC-12 | Core | **Endpoint impact understood.** | Your before and after measurements | Your method and thresholds | Your endpoint tools |
| SC-13 | Core | **Cost is visible.** | Charges by feature and by resource | Each cost source identified and sized, including the third-party host (and the landing zone, if built) | Azure and AWS cost views |
| SC-14 | Core | **Licensing is understood.** | Feature-to-license map built from what was exercised | Every feature used is mapped to the license it needs, and the people to license are sized from your own registry data | Licensing map |
| SC-15 | Core | **An agent can be created with its own identity and no stored secret, with least privilege enforced.** | Agent built from the guide; inspect the pod and the identity; request an allowed and a refused permission | No secret in the environment or the cluster. The granted call succeeds and the ungranted call is refused. | LangGraph guide |
| SC-16 | Core | **A network-layer control blocks one named agent tool call and leaves the others working, with evidence.** | Call the MCP server from the managed device; read the traffic log | The high-risk tool is blocked (HTTP 403) and the lower-risk tools are allowed. The block shows in the Global Secure Access log with a connection ID. | GSA guide |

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
| Platform integration (Optional track) | Owners of the registry, enforcement and user-facing platforms | |

- **Weekly checkpoint** (30 min) and a gate review at the end of each week.
- **Shared tracker** with open items, owners and dates. Product questions that the field cannot answer are logged and answered in writing.

## 10. Licensing note

Agent 365 is licensed per user, not per agent. The same licensing applies however you use it: in the admin center, through Entra, Defender and Purview, or programmatically through the Microsoft Graph APIs for the agent registry and governance. The people to license are the users who delegate their access to agents, and the owners, sponsors or managers of agents that act with their own access. Foundational capabilities such as agent identity, the agent registry and core admin governance actions are included with your Microsoft cloud subscription. Evaluation licenses start in dev/test, and at kickoff you confirm which users they go to so the evaluation covers the portal features, and the Graph integration if you take the Optional track. At Day 25 to 26 you produce a feature-to-license map from what was actually exercised. Commercial terms stay with your account team. Confirm current licensing with Microsoft, because it changes. See [Preview Agent 365 features through the Frontier program](https://learn.microsoft.com/en-us/microsoft-agent-365/frontier) for the current preview requirements.

Items in the setup guides that bring their own licensing, to confirm at kickoff:

- **Global Secure Access** Internet Access (`Entra_Premium_Internet_Access`) for the MCP firewall and security profiles.
- **Microsoft 365 Copilot** for the demo users and Microsoft 365 E5 or E5 Compliance for the Purview policies.
- **Agent activity sync (Optional track)** works for first-party agents without extra licensing. Syncing third-party agents' activity needs an Agent 365 or Microsoft 365 E7 license assigned to at least one user in the tenant.

## 11. Deliverables at Day 30

Core:

1. Scorecard against the Core success criteria, with evidence.
2. Timed containment results (drills S4 and S5) and the per-platform stop matrix.
3. Discovery and reconciliation report, including shadow AI findings and identity, owner and sponsor per agent.
4. DSPM for AI and Copilot DLP findings and recommended policies.
5. Cost view and feature-to-license map.
6. Setup runbook: the list of setup guides used, what you changed from them, the friction you hit and the time each took.
7. Recommendations and next steps, including any product gaps with written answers from Microsoft.

Optional track:

8. Completed responsibility map: what Agent 365 adds, what your platforms keep.
9. Integration reference: the export paths, the data schema and the correlation keys that worked, with the code used in the evaluation, and the effort log.
10. Drill S3 timing and the write-back result.

## 12. Out of scope

Production data and production tenants, commercial terms, performance conclusions about virtual desktops, and anything on the Microsoft roadmap that is not generally available or covered by NDA. Several features used are in Preview, so names, screens and behavior may change during the evaluation. The setup guides were assembled from commands that ran in a live tenant and were not all run end to end from an empty subscription, so expect some friction and record it.

## 13. Open items to confirm at the working session

1. Which track(s) you are running: Core only, or Core plus the Optional track.
2. Which of your platforms receives which plane (registry and approval, enforcement, user-facing), and the interfaces they expose (REST, events, webhooks) and how they authenticate. Optional track.
3. Dev/test tenant details and your change calendar.
4. Whether application permissions (unattended access) are required for the Graph integration. Optional track.
5. Prompt and response content: included in telemetry or excluded, and whether the Agent activity sync "Include prompts and responses" setting and the Purview content controls are governed consistently.
6. Who owns each success criterion, and the thresholds.
7. Which third-party host to use for the created agent (AWS EKS as in the guide, or another), and whether Private Link applies to the Agent activity sync write path.
