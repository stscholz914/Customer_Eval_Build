# Guide 01: Discovery and shadow AI

This guide covers use case 1: find and identify every agent in a seeded estate, including agents nobody approved, reconcile what the Microsoft portals report against an approved-agent list, bind each agent to an identity, owner and sponsor, and check that an agent built for the evaluation holds only the permissions it needs. The Core path uses the Microsoft portals directly and a manual reconciliation. An Optional track at the end automates the estate and the reconciliation in the Reference Control Plane. All work is in a dev/test tenant with synthetic data. Several of the features involved are Preview.

Plan reference: Use case 1, success criteria SC-4, SC-5, SC-6 and SC-15 (all Core), plan days 8 to 9 (seed the estate), 10 to 11 (run discovery and reconcile), 12 (identity binding), 13 to 14 (Gate 2). See the [30-day plan](../30-Day-Plan/README.md).

## Before you start

Core path:

| Prerequisite | Where |
|---|---|
| A custom agent with its own identity and no stored secret (SC-15) | [LangGraph on Kubernetes](../../Setup/langgraph-agent365-kubernetes-demo/README.md), Steps 6 to 10 |
| An MCP server registered with Agent 365 | [GSA MCP firewall guide](../../Setup/gsa-mcp-firewall-demo/README.md), Parts 1 and 2 |
| A local agent discovered by Defender | [Claude Code and Defender guide](../../Setup/claude-code-defender-demo/README.md), Part 9 |
| Optional seed: a connected-platform agent. The build does not need the landing zone | [Connected platform build](../../Ingesting_Agent365_Data/reference-control-plane/connected-platform/README.md) |
| Gate 1 core visibility done: the first agent seen natively in each portal | [Guide 04](04-Gate-Reviews.md) |

Optional track only: [Guide 06 (optional)](06-Optional-Control-Plane-Integration.md) completed, with the stored control plane running, and [Stage D](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-D.md) deployed.

Roles and licensing:

- Entra: Agent ID Administrator (or Agent ID Developer plus ownership) and Privileged Role Administrator or Global Administrator, to create the blueprint and identity and grant the Graph permission. Azure: Owner on the subscription for the model account. AWS: an account that can create EKS clusters, if the LangGraph agent is used. Agent 365 AI Administrator (or Global Administrator) for connected platforms and to read the Agent Registry.
- The LangGraph cluster bills about 0.26 USD an hour while it exists. Delete it after the drill (see [Guide 05](05-Scorecard-and-Readout.md), tear-down).
- Registry reads were not gated by a user license in the reference test. Confirm current licensing with Microsoft.

## The seeded estate

Seed one agent of each kind. Label the roughly 30 sample agent identities that a dev/test tenant often ships with as samples, and decide at kickoff whether they are in scope.

| Kind | How to seed | Where it shows natively | Notes |
|---|---|---|---|
| Microsoft-built agents | Existing sample agents in the tenant (mostly Copilot Studio) | Microsoft 365 admin center, Agents > Registry; Entra admin center, Entra ID > Agents | Not yours. Mark them as samples |
| SDK-onboarded custom agent | LangGraph agent from the LangGraph guide | Agents > Registry (search `LangGraph`); Entra ID > Agents > Agent identities | Has its own agent identity |
| Local agent | Claude Code on the Defender VM | Agents > Local agents; advanced hunting `AgentsInfo` with `Platform == "LocalAgents"` | No Entra agent identity |
| MCP server | The demo server registered in the GSA guide, Part 2 | Agents > Tools Request (Preview) | Use the portal to confirm: `a365 develop-mcp list-servers` is unreliable |
| Connected platform agent | Amazon Bedrock AgentCore agent (optional) | Agents > All agents, status Unmanaged | No Entra identity, owner empty |
| Shadow agents | Create one agent identity that is not on the approved list (step 3 below) | Entra ID > Agents > Agent identities, then Agents > Registry | A browser-extension agent and an IDE agent: Open. No build guide in this repository seeds them. Seed your own and report each as found or not found |

The approved-agent list is a CSV with the header `agent_id, name, blueprint_id, platform, owner, sponsor, approval_status, notes`. `approval_status` is one of `approved`, `conditional`, `pending`, `revoked`, `retired`. Leave `agent_id` empty for an agent with no Entra identity. Use synthetic names.

## Three ways to do this (Core path)

### (a) With Microsoft Scout

Prompt 1: seed the estate and write the approved list.

```text
Dev/test tenant <TENANT_ID> only. Synthetic data only. Use the Microsoft portals, not scripts that need a landing zone. Rules: stop and
ask before any sign-in, consent, permission grant, anything that costs money (including an AWS cluster), and anything that deletes.
Show real command output or screenshots as evidence. Mark anything unknown as "Open".

1. In the Microsoft 365 admin center (Agents > Registry, All agents, Local agents, Tools Request) and the Entra admin center (Entra ID >
   Agents > Agent identities and Agent blueprints) list the agents already present, counting only, and mark sample agents.
2. Report which of these kinds are missing from the seeded estate: SDK custom agent, local agent, MCP server, connected platform
   agent, shadow agent. Do not create anything yet.
3. After the operator approves, write an approved-agent CSV (header: agent_id, name, blueprint_id, platform, owner, sponsor,
   approval_status, notes) for the seeded agents, with three deliberate differences: one approved agent that does not exist (missing),
   one existing agent left off the list (unapproved), and one listed as retired that is still enabled. Save the plan of differences
   separately so the result can be marked.
```

Prompt 2: run discovery and reconcile by hand.

```text
Dev/test tenant. Read-only. Browse the Microsoft 365 admin center (Agents > Registry, All agents, Local agents, Tools Request) and the
Entra admin center (Entra ID > Agents > Agent identities) and the Defender advanced hunting query for AgentsInfo where Platform ==
"LocalAgents". For every agent record the name, platform, where it was found, identity ID, owner, sponsor and status. Then compare with
<APPROVED_LIST_CSV> and classify every difference as unapproved, retired or missing, with an explanation. Compare with the plan of
deliberate differences: found, missed, and found but not planned. If the registry list can be exported in this tenant say how, otherwise
read it from the screen (Open: confirm in your tenant). Record when each agent first appeared. The operator signs in.
```

Prompt 3: identity binding and least privilege.

```text
Dev/test tenant. For every agent in scope, produce a table: agent name, agent identity ID, blueprint, owner, sponsor, platform,
whether a stored secret or certificate exists on the blueprint. Use Entra and the registry as sources and cite which. For the LangGraph
agent, run Show-NoSecrets, Show-Identity and Ask-Agent as in the LangGraph guide Step 10 and show the output. Stop and ask before
changing any permission. Report whether the ungranted call was refused (expected HTTP 403). Mark anything unknown as "Open".
```

### (b) Manually

1. Seed the estate using the guides in the first table: LangGraph Steps 6 to 8 (blueprint, identity, least-privilege grant, registration), GSA guide Part 2 (`a365 develop-mcp register-external-mcp-server`, then admin consent), Defender guide Parts 1 to 9 (local agent), and optionally the connected platform build.
2. Write the approved list as a CSV in the format above. Include a few deliberate differences so the reconciliation can be marked: an approved agent that does not exist, an existing agent that is not listed, and an agent listed as retired that is still enabled. Keep the plan of differences separate.
3. Create the shadow agent. In the Entra admin center use Entra ID > Agents > Agent identities > New agent identity (Preview) as in LangGraph Step 6b, with a name such as `Shadow Test Agent`. Do not add it to the list. Note the time of creation, then note when it first appears in Entra ID > Agents > Agent identities and when in Microsoft 365 admin center Agents > Registry.
4. Run discovery. Read each list and record every agent: Agents > Registry, All agents, Local agents, Tools Request (Preview), and the Entra agent identity list. For local agents, the Defender advanced hunting query from Part 9 of the Defender guide (`AgentsInfo | where Platform == "LocalAgents" | summarize arg_max(Timestamp, *) by AgentId`). Discovery runs on its own schedule, so allow time after first launch and note the observed delay. A connected-platform sync found its agent in about 2 minutes in the reference run.
5. Reconcile by hand. Compare the discovered list with the CSV on agent ID or name, blueprint, platform, owner, sponsor and status. Classify every difference as unapproved (found, not listed), retired (listed retired but present or enabled) or missing (listed, not found), with an explanation. Compare against the plan of differences.
6. Bind identity, owner and sponsor. In the Entra admin center open each blueprint and agent identity and read its owner and sponsor (the blueprint wizard has an Owners and Sponsors step, and a sponsor is required). Confirm the exact tab where owners and sponsors are shown in your tenant: Open. Record agents that cannot have an Entra identity (local agents, connected platform agents) with the reason.
7. Least-privilege check (SC-15). From the LangGraph guide Step 10 run `. .\scripts\config.ps1`, `. .\scripts\demo-helpers.ps1`, then `Show-NoSecrets`, `Show-Identity`, `Ask-Agent`. In Entra ID > Agents > Agent blueprints > your blueprint > Credentials confirm no secret or certificate and one federated credential.
8. After the evidence is saved, delete the shadow test agent identity if it is no longer needed (see the Learn page on deleting agent identities) and confirm it leaves the registry.
9. Record results in the [Scorecard](../Templates/Scorecard.md).

### (c) Microsoft documentation

- [Agent Registry in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-registry-overview)
- [Manage Copilot agents and integrated apps](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/manage-copilot-agents-integrated-apps)
- [What is Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/identity-platform/what-is-agent-id)
- [Create an agent blueprint](https://learn.microsoft.com/entra/agent-id/create-blueprint)
- [Create and delete agent identities](https://learn.microsoft.com/entra/agent-id/create-delete-agent-identities)
- [Entra sign-in and audit logs for agents](https://learn.microsoft.com/en-us/entra/agent-id/sign-in-audit-logs-agents)
- [Set up the agent blueprint (Agent 365)](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/registration) and [CLI setup reference](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/reference/cli/setup)
- [Workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
- [Defender for Endpoint onboarding](https://learn.microsoft.com/en-us/defender-endpoint/onboarding)

## Optional track: automated estate and reconciliation

Run this only if the control plane is built ([Guide 06 (optional)](06-Optional-Control-Plane-Integration.md)). It replaces the manual comparison with the control plane's estate and Reconciliation views and adds a timed shadow test. Without it, SC-4 to SC-6 are still measured on the Core path.

Prompt for Scout:

```text
Dev/test tenant <TENANT_ID> only. Synthetic data only. Use Ingesting_Agent365_Data\reference-control-plane\STAGE-D.md and estate\README.md.
Rules: stop and ask before any sign-in, consent, permission grant, anything that costs money, and anything that deletes. Show real
command output as evidence. Mark anything unknown as "Open".
1. Build an approved-agent list with estate\make_approved_list.py, protecting <TEST_AGENT_NAME_REGEX>, and load it with
   infra\load-seed.py as "Eval list v1". Show the plan file of planted mistakes. Remove any temporary database firewall rule afterwards
   and confirm it is gone.
2. In the Reconciliation view (or GET /api/reconcile) report how many findings of each kind were reported (shadow, revoked-active,
   pending-active, blueprint-mismatch, id-mismatch, owner-mismatch, sponsor-mismatch, not-found, approved-disabled, name-mismatch,
   platform-mismatch, approved-deleted, unverified). Compare against the plan file: planted and reported, planted and missed,
   reported and not planted (explain each).
3. Run estate\live-shadow-test.py with --sign-in after asking the operator, and report seconds from creation to each plane's first
   record and to the shadow finding. Delete the test agent only after the operator confirms.
```

Manual steps:

1. Deploy Stage D (`scripts\50-deploy-core.ps1`) and read [estate README](../../Ingesting_Agent365_Data/reference-control-plane/estate/README.md).
2. Build and load the list: `python estate\make_approved_list.py --host <db host> --user <your upn> --protect "^<test agent name>" --out approved.csv --plan plan.json`, then `python infra\load-seed.py --host <db host> --admin <your upn> --approved approved.csv --name "Eval list v1"`. Both need a temporary database firewall rule for your IP.
3. Open the Reconciliation view and compare with `plan.json`. In the reference run all 14 planted differences were reported and nothing else.
4. Live shadow test: `python estate\live-shadow-test.py --host <db host> --user <your upn> --sponsor <sponsor object id> --sign-in --delete-after`.
5. The registry and the Copilot package catalog can also be read with an application registration (`/beta/copilot/admin/catalog/packages`, role `CopilotPackages.Read.All`), as the registry poller does.

## Evidence to capture

| Item | Track | Where it comes from | Supports |
|---|---|---|---|
| Seeded estate versus discovered estate, by platform (found, missed, unapproved) | Core | Agents > Registry, All agents, Local agents, Tools Request, Entra agent identities, Defender `AgentsInfo` | SC-4 |
| Time the shadow agent was created and when it first appeared in Entra and in the registry | Core | Your notes and the portals | SC-4 |
| Manual reconciliation table: every difference classified and explained, with the plan of differences | Core | Your CSV and the portal lists | SC-6 |
| Per agent: identity ID, blueprint, owner, sponsor, platform. Agents with no Entra identity, with the reason | Core | Entra admin center, registry | SC-5 |
| `Show-NoSecrets`, `Show-Identity`, `Ask-Agent` output; blueprint Credentials page | Core | LangGraph guide Step 10 | SC-15 |
| Reconciliation view output compared with `plan.json`; seconds from creation to each plane's first record | Optional track | Control plane | SC-4, SC-6 |

## Pass / fail guidance

| Criterion | Track | Met | Not met | Open |
|---|---|---|---|---|
| SC-4 Every seeded agent is found | Core | 100% of Microsoft, SDK, local and MCP agents found. Connected-platform and shadow results reported as found | Any seeded agent in those four kinds not found | Discovery still within the sync window |
| SC-5 Own identity, owner and sponsor | Core | 100% of agents in scope, with agents that cannot have an Entra identity (local, connected platform) listed and explained | An in-scope agent with no identity, owner or sponsor and no explanation | Owner or sponsor not readable in the portal view used |
| SC-6 Reconciliation works | Core | Every difference explained and classified (unapproved, retired, missing). Every planted difference reported | A planted difference is missed, or a difference is unexplained | Approved list not yet agreed by governance |
| SC-15 Own identity, no stored secret, least privilege | Core | No secret in the environment or cluster; the granted call succeeds; the ungranted call is refused | A secret is found, or the ungranted call succeeds | Cluster not running at test time |

## Known limits and findings

- The estate is only as complete as the sources. An agent no portal has seen, and local agents that raised no Defender alert, are not listed. New test agents did not appear in Defender inventory within 14 minutes in the reference run. For this kind of agent the registry and Entra notice it.
- Local agents (such as Claude Code) have no Entra agent identity. Linking an alert to a registered identity automatically is Open.
- A connected-platform agent (Amazon Bedrock AgentCore) appears as Unmanaged, with no Entra identity and no owner, and no Entra, Defender or Purview records. Check first that an AWS Organizations service control policy does not deny AgentCore in your Region.
- Reference timings for a new agent (Optional track build): Entra audit record in about 142 to 156 seconds, registry record in about 202 to 205 seconds. The portals' own delay: Open, record what is observed.
- A deleted agent leaves no registry record in the reference control plane's read, and the Entra removal record is the evidence. Registry snapshots show the last recorded change. Blueprint principals are not agent instances.
- `agentRegistry/agentInstances` returned HTTP 502 in the reference tenant. The package catalog is the working Graph read path.
- Telemetry from the LangGraph agent reaching the Agent 365 portal screens was not confirmed in that guide. The exporter reporting no errors is what is proven. Preview the screens before showing them.
- Optional track: the registry poller reads every 10 minutes, so the worst case for a shadow finding is the poll interval plus the Entra audit delay. Owners and sponsors need the `User.ReadBasic.All` read role to show names instead of object IDs.
- **Since this guide was written**, local agent discovery in Microsoft Defender went GA, Entra Agent ID started covering local agents (Claude Code, GitHub Copilot CLI), and the "Tools Request (Preview)" seeding step below was renamed Tools Registry and is now GA. A report-only Conditional Access policy, `Agents - Block ownerless agent identities`, was also found already present in the reference tenant without anyone in this kit creating it. See [Guide 07](07-Whats-New-Ignite-2026.md) for the full list and what was verified.
