# Guide 02: Discovery and shadow AI

This guide covers use case 2: find and identify every agent in a seeded estate, including agents nobody approved, reconcile what the registry and the other planes report against an approved-agent list, bind each agent to an identity, owner and sponsor, and check that an agent built for the evaluation holds only the permissions it needs. All work is in a dev/test tenant with synthetic data. Several of the features involved are in Preview.

Plan reference: Use case 2, success criteria SC-4, SC-5, SC-6 and SC-15, plan days 8 to 9 (seed the estate), 10 to 11 (run discovery and reconcile), 12 (identity binding), 13 to 14 (registry and identity data flowing, Gate 2). See the [30-day plan](../30-Day-Plan/README.md).

## Before you start

| Prerequisite | Where |
|---|---|
| Guide 01 completed: the five feeds delivering and the stored control plane running (Stage B and C) | [Guide 01](01-Control-Plane-Integration.md) |
| Stage D deployed: estate, approved-agent list and reconciliation | [Stage D](../../Ingesting_Agent365_Data/reference-control-plane/STAGE-D.md), [estate README](../../Ingesting_Agent365_Data/reference-control-plane/estate/README.md) |
| A custom agent with its own identity and no stored secret (SC-15) | [LangGraph on Kubernetes](../../Setup/langgraph-agent365-kubernetes-demo/README.md), Steps 6 to 10 |
| An MCP server registered with Agent 365 | [GSA MCP firewall guide](../../Setup/gsa-mcp-firewall-demo/README.md), Parts 1 and 2 |
| A local agent discovered by Defender | [Claude Code and Defender guide](../../Setup/claude-code-defender-demo/README.md), Part 9 |
| Optional: a connected-platform agent | [Connected platform build](../../Ingesting_Agent365_Data/reference-control-plane/connected-platform/README.md) |

Roles and licensing:

- Entra: Agent ID Administrator (or Agent ID Developer plus ownership) and Privileged Role Administrator or Global Administrator, to create the blueprint and identity and grant the Graph permission. Azure: Owner on the subscription for the model account. AWS: an account that can create EKS clusters, if the LangGraph agent is used. Agent 365 AI Administrator (or Global Administrator) for connected platforms.
- The LangGraph cluster bills about 0.26 USD an hour while it exists. Delete it after the drill (see [Guide 06](06-Scorecard-and-Readout.md), tear-down).
- Registry reads were not gated by a user license in the reference test. Confirm current licensing with Microsoft.

## The seeded estate

Seed one agent of each kind. Label the roughly 30 sample agent identities that a dev/test tenant often ships with as samples, and decide at kickoff whether they are in scope.

| Kind | How to seed | Where it should show | Notes |
|---|---|---|---|
| Microsoft-built agents | Existing sample agents in the tenant (mostly Copilot Studio) | Agent identities and Copilot package catalog | Not yours. Mark them as samples |
| SDK-onboarded custom agent | LangGraph agent from the LangGraph guide, or the SDK test agent from Stage C | Registry, Entra, Purview audit feed, spans | Has its own agent identity |
| Local agent | Claude Code on the Defender VM | Microsoft 365 admin center Agents > Local agents; `AgentsInfo` with `Platform == "LocalAgents"` | No Entra agent identity. Enters the estate from Defender alert evidence |
| MCP server | The demo server registered in the GSA guide, Part 2 | Microsoft 365 admin center Agents > Tools Request (Preview) | Use the portal to confirm: `a365 develop-mcp list-servers` is unreliable |
| Connected platform agent | Amazon Bedrock AgentCore agent (optional) | All agents, status Unmanaged | No Entra identity, owner empty. Registry and activity read only |
| Shadow agents | Create an agent identity that is not on the approved list with `estate\live-shadow-test.py` | Entra audit, registry, reconciliation | A browser-extension agent and an IDE agent: Open. No build guide in this repository seeds them. Seed your own and report each as found or not found |

The approved-agent list is a CSV with the header `agent_id, name, blueprint_id, platform, owner, sponsor, approval_status, notes`. `approval_status` is one of `approved`, `conditional`, `pending`, `revoked`, `retired`. Leave `agent_id` empty for an agent with no Entra identity. Use synthetic names.

## Three ways to do this

### (a) With Microsoft Scout

Prompt 1: seed the estate and build the approved list.

```text
Dev/test tenant <TENANT_ID> only. Synthetic data only. Use Ingesting_Agent365_Data\reference-control-plane\STAGE-D.md and
estate\README.md. Rules: stop and ask before any sign-in, consent, permission grant, anything that costs money (including an AWS
cluster), and anything that deletes. Show real command output as evidence. Mark anything unknown as "Open".

1. List the agent kinds already present (identities, blueprints, packages), counting only, and mark sample agents.
2. Report which of these kinds are still missing from the seeded estate: SDK custom agent, local agent, MCP server, connected
   platform agent, shadow agent. Do not create anything yet.
3. After the operator approves, build an approved-agent list with estate\make_approved_list.py, protecting <TEST_AGENT_NAME_REGEX>, and load it
   with infra\load-seed.py as "Eval list v1". Show the plan file of planted mistakes. Remove any temporary database firewall rule
   afterwards and confirm it is gone.
```

Prompt 2: run discovery and reconcile.

```text
Dev/test tenant. Read-only except where stated. Using the control plane Reconciliation view (or GET /api/reconcile), report for each
finding kind (shadow, revoked-active, pending-active, blueprint-mismatch, id-mismatch, owner-mismatch, sponsor-mismatch, not-found,
approved-disabled, name-mismatch, platform-mismatch, approved-deleted, unverified) how many were reported. Compare against the plan
file: planted and reported, planted and missed, reported and not planted (explain each). Then run estate\live-shadow-test.py with
--sign-in after asking the operator, and report seconds from creation to each plane's first record and to the shadow finding. Delete the test
agent only after the operator confirms, wait for the Entra removal record and show the estate marks it deleted. Mark unknowns as "Open".
```

Prompt 3: identity binding and least privilege.

```text
Dev/test tenant. For every agent in scope, produce a table: agent name, agent identity ID, blueprint, owner, sponsor, platform,
whether a stored secret or certificate exists on the blueprint. Use Entra and the registry as sources and cite which. For the LangGraph
agent, run Show-NoSecrets, Show-Identity and Ask-Agent as in the LangGraph guide Step 10 and show the output. Stop and ask before
changing any permission. Report whether the ungranted call was refused (expected HTTP 403). Mark anything unknown as "Open".
```

### (b) Manually

1. Seed the estate using the guides in the table above: LangGraph Steps 6 to 8 (blueprint, identity, least-privilege grant, registration), GSA guide Part 2 (`a365 develop-mcp register-external-mcp-server`, then admin consent), Defender guide Parts 1 to 9 (local agent), and optionally the connected platform build.
2. Build the approved list. For the control plane, run `python estate\make_approved_list.py --host <db host> --user <your upn> --protect "^<test agent name>" --out approved.csv --plan plan.json`, then `python infra\load-seed.py --host <db host> --admin <your upn> --approved approved.csv --name "Eval list v1"`. Both need a temporary database firewall rule for your IP. Without the control plane, write the CSV by hand.
3. Allow time for discovery. In the reference build the registry poller reads every 10 minutes, the Defender `AgentsInfo` poller every 5 minutes, and a new agent's Entra audit record arrived in about 142 to 156 seconds. A connected-platform sync found its agent in about 2 minutes. Local agent discovery runs on its own schedule, so allow time after first launch.
4. Reconcile. Control plane: open the Reconciliation view. Manual: compare Microsoft 365 admin center Agents > Registry, All agents and Local agents against the CSV. Classify every difference as unapproved, retired or missing, with an explanation.
5. Bind identity, owner and sponsor. In the Entra admin center, Entra ID > Agents > Agent blueprints and Agent identities, open each object and read its owner and sponsor (confirm the exact tab in your tenant). The registry poller reads the same through Graph and needs the `User.ReadBasic.All` read role to return names instead of object IDs.
6. Least-privilege check (SC-15). From the LangGraph guide Step 10 run `. .\scripts\config.ps1`, `. .\scripts\demo-helpers.ps1`, then `Show-NoSecrets`, `Show-Identity`, `Ask-Agent`. In Entra ID > Agents > Agent blueprints > your blueprint > Credentials confirm no secret or certificate and one federated credential.
7. Live shadow test: `python estate\live-shadow-test.py --host <db host> --user <your upn> --sponsor <sponsor object id> --sign-in --delete-after`. Run it twice if you want to compare a hand-built run with a scripted run.
8. Record results in the [Scorecard](../Templates/Scorecard.md).

### (c) Microsoft documentation

- [Agent Registry in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-registry-overview)
- [Manage Copilot agents and integrated apps](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/manage-copilot-agents-integrated-apps)
- [What is Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/identity-platform/what-is-agent-id)
- [Create an agent blueprint](https://learn.microsoft.com/entra/agent-id/create-blueprint)
- [Create and delete agent identities](https://learn.microsoft.com/entra/agent-id/create-delete-agent-identities)
- [Set up the agent blueprint (Agent 365)](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/registration) and [CLI setup reference](https://learn.microsoft.com/en-us/microsoft-agent-365/developer/reference/cli/setup)
- [Workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
- [Microsoft Graph permissions overview](https://learn.microsoft.com/en-us/graph/permissions-overview)
- [Defender for Endpoint onboarding](https://learn.microsoft.com/en-us/defender-endpoint/onboarding)

## Evidence to capture

| Item | Where it comes from | Supports |
|---|---|---|
| Seeded estate versus discovered estate, by platform (found, missed, unapproved) | Estate view, admin center lists | SC-4 |
| Shadow findings with severity (medium: enabled, no activity; high: active in last 7 days) | Reconciliation view | SC-4, SC-6 |
| Reconciliation output compared with the plan of planted differences | Reconciliation view and `plan.json` | SC-6 |
| Per agent: identity ID, blueprint, owner, sponsor, platform | Entra admin center, registry poller | SC-5 |
| Agents with no Entra identity, listed with the reason | Local and connected-platform agents | SC-5 |
| `Show-NoSecrets`, `Show-Identity`, `Ask-Agent` output; blueprint Credentials page | LangGraph guide Step 10 | SC-15 |
| Seconds from creation to first record per plane and to the shadow finding | `live-shadow-test.py` | SC-4 |

## Pass / fail guidance

| Criterion | Met | Not met | Open |
|---|---|---|---|
| SC-4 Every seeded agent is found | 100% of Microsoft, SDK, local and MCP agents found. Connected-platform and shadow results reported as found | Any seeded agent in those four kinds not found | Discovery still within the polling or sync window |
| SC-5 Own identity, owner and sponsor | 100% of agents in scope, with agents that cannot have an Entra identity (local, connected platform) listed and explained | An in-scope agent with no identity, owner or sponsor and no explanation | Owner or sponsor not readable because `User.ReadBasic.All` is not granted |
| SC-6 Reconciliation works | Every difference explained and classified. Reference run: all 14 planted differences reported and nothing else | A planted difference is missed, or a finding is unexplained | Approved list not yet agreed by governance |
| SC-15 Own identity, no stored secret, least privilege | No secret in the environment or cluster; the granted call succeeds; the ungranted call is refused | A secret is found, or the ungranted call succeeds | Cluster not running at test time |

## Known limits and findings

- The estate is only as complete as the planes. An agent no plane has seen, and local agents that raised no Defender alert, are not in it. New test agents did not appear in Defender inventory within 14 minutes in the reference run. For this kind of agent the registry and Entra notice it, and plane 3 does not.
- Local agents (such as Claude Code) have no Entra agent identity. A rule that contains one must name the identity to contain. Linking an alert to a registered identity automatically is Open.
- A connected-platform agent (Amazon Bedrock AgentCore) appears as Unmanaged, with no Entra identity and no owner, and no Entra, Defender or Purview records. Check first that an AWS Organizations service control policy does not deny AgentCore in your Region.
- A deleted agent leaves no registry record. The estate marks it deleted from the Entra `Remove service principal` audit record, so plane 1 must be delivering.
- Registry records are snapshots stored when something changes. An agent disabled and re-enabled with no other change shows its older state until the next change. Blueprint principals are left out of the estate.
- `agentRegistry/agentInstances` returned HTTP 502. The package catalog is the working read path.
- Telemetry from the LangGraph agent reaching the Agent 365 portal screens was not confirmed in the guide. The exporter reporting no errors is what is proven. Preview the screens before showing them.
- The reference shadow test reported a new agent about 3.5 minutes after creation. The worst case is the poll interval plus the Entra audit delay.
