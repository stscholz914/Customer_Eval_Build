# Prerequisites and readiness

Everything you need in place before you start the build guides: tenant, licences, roles, tools, devices and quota. Work through this once, then use the [Setup order](../README.md) to start building. Rows marked **optional track** are only needed if you build the optional landing zone in [Ingesting Agent 365 data](../../Ingesting_Agent365_Data/README.md); you can skip them for the core evaluation.

> **Three ways to use this guide**
> - **With an AI agent of your choice (such as Microsoft Scout):** paste the [context block and readiness prompt](#with-an-ai-agent) below. The agent does a read-only check of your tenant and subscription and tells you what is missing.
> - **Manually:** use the [checklist](#readiness-checklist) and the [manual checks](#manual-checks).
> - **With Microsoft documentation:** the official pages for each prerequisite are in [Microsoft documentation](#microsoft-documentation-for-this-guide).

Use a **dev/test tenant**. Never use production. Several features used in this repository are in **Preview**, so names, screens and requirements can change.

---

## What you need, and which guide needs it

| Prerequisite | Why | Needed by |
|---|---|---|
| A **Microsoft Entra tenant** (dev/test) with **Microsoft Agent 365** available | To create agent identities and read the Agent 365 registry and telemetry | Every guide |
| **Agent 365 preview access (Frontier)**. Microsoft's current requirement is at least one Microsoft 365 E7 licence in the tenant, enrolment in the Frontier program and acceptance of the Agent 365 terms by a Global Administrator. Confirm on the [Frontier page](https://learn.microsoft.com/en-us/microsoft-agent-365/frontier). | Preview Agent 365 features | Ingesting data (optional track), Create an agent, GSA MCP firewall |
| **Agent 365 licensing for the evaluation users.** Agent 365 is licensed per user, not per agent. Syncing third-party agents' activity (Agent activity sync) needs an Agent 365 or Microsoft 365 E7 licence on at least one user. | Telemetry and governance for third-party agents | Optional track: [Observability build](../../Ingesting_Agent365_Data/plane-2-observability-build/README.md) |
| An **Azure subscription** where you are Owner (or Contributor plus User Access Administrator), and quota for a Basic App Service plan in your region | Azure OpenAI and the MCP server's App Service plan (core). Event Hubs, App Service, PostgreSQL and Application Insights (optional track). | Core: [GSA guide](../gsa-mcp-firewall-demo/README.md), [LangGraph guide](../langgraph-agent365-kubernetes-demo/README.md). Optional track: [Reference Control Plane](../../Ingesting_Agent365_Data/reference-control-plane/README.md), observability build |
| **Microsoft 365 E5 or E5 Compliance** and **Microsoft 365 Copilot** licences for at least two demo users; sensitivity labels turned on | Purview policies and the Copilot tests | [Purview DLP guide](../purview-copilot-dlp-demo/README.md) |
| **Global Secure Access** licensing (`Entra_Premium_Internet_Access`), a TLS inspection CA, a demo user and an **Entra-joined Windows 11 device** with the Global Secure Access client | MCP firewall and security profiles | [GSA MCP firewall](../gsa-mcp-firewall-demo/README.md), [local agent](../claude-codelocal-agent/README.md) |
| A **Windows VM** onboarded to **Microsoft Defender for Endpoint** | AI agent runtime protection (Preview) | [Claude Code + Defender](../claude-code-defender-demo/README.md), [Perception](../microsoft-perception-demo/README.md) |
| An **AWS account** that can create EKS, EC2 and VPCs (optional) | The third-party host for the created agent | [LangGraph on EKS](../langgraph-agent365-kubernetes-demo/README.md) |
| A **Microsoft Defender portal** user who can change Streaming API settings | The Defender export is a manual portal step | Optional track: [Reference Control Plane](../../Ingesting_Agent365_Data/reference-control-plane/README.md) Part 2 |

Commercial terms stay with your Microsoft account team. Licensing changes, so confirm the current terms before you start.

## Roles

| Role | Used for |
|---|---|
| **Global Administrator** (a dev/test tenant) | Covers everything below. In production-like tenants, split it as follows. |
| **Agent ID Administrator** (or Agent ID Developer plus ownership) | Create the agent blueprint and agent identity |
| **Privileged Role Administrator** | Grant application roles and Microsoft Graph permissions |
| **Security Administrator** | Defender Streaming API, Entra diagnostic settings |
| **Compliance Administrator** and **Information Protection Administrator** | Purview labels and DLP |
| **Owner** (or Contributor plus User Access Administrator) on the subscription | Create Azure resources and role assignments |

## Tools on the machine you build from

| Tool | Version | Used by |
|---|---|---|
| PowerShell 7 | 7.x | Almost every script |
| Azure CLI | 2.60 or later | Almost every script |
| Git | Any | Clone this repository |
| Python | 3.10 or later | Purview data generator, viewer and adapters |
| Node.js LTS | Current LTS | GSA client demo agent and Claude Code guides |
| VS Code with GitHub Copilot | Current | GSA MCP firewall demo (agent mode) |
| AWS CLI, `kubectl`, `eksctl` | Installed by the LangGraph guide's `setup-device.ps1` | LangGraph on EKS |
| An AI agent of your choice, such as Microsoft Scout (optional) | Current | Every `PROMPTS.md` |

Docker, WSL and Linux knowledge are not needed.

---

## Readiness checklist

- [ ] Dev/test tenant identified; a Global Administrator available for the setup days.
- [ ] Agent 365 enabled in the tenant; Frontier enrolment done if you need preview features.
- [ ] Evaluation licences assigned (Agent 365 or Microsoft 365 E7, Microsoft 365 Copilot for two users, Purview, Global Secure Access).
- [ ] Azure subscription with Owner access and App Service quota in your region.
- [ ] Resource providers registered: `Microsoft.Web` and `Microsoft.OperationalInsights` (core), plus `Microsoft.EventHub` (optional track).
- [ ] Machine with PowerShell 7, Azure CLI 2.60+, Git, Python 3.10+, Node.js LTS.
- [ ] Entra-joined Windows 11 device with the Global Secure Access client and TLS inspection configured (for the GSA guides).
- [ ] Windows VM onboarded to Defender for Endpoint (for the endpoint guides).
- [ ] AWS account (if you will use the LangGraph guide) or a decision to use another registered agent instead.
- [ ] A decision on the **optional track** (landing zone and control plane integration): yes or no. If yes, also confirm Event Hubs quota and a Defender portal user.
- [ ] A shared tracker for open items, owners and dates.

---

## Manual checks

Run these from PowerShell 7. They only read.

```powershell
$PSVersionTable.PSVersion                       # 7.x
az --version                                    # 2.60 or later
git --version
python --version                                # 3.10 or later
node --version                                  # current LTS

az login --tenant <TENANT_ID>
az account set --subscription "<SUBSCRIPTION_NAME_OR_ID>"
az account show --query "{tenant:tenantId, subscription:name, user:user.name}" -o table

az provider show -n Microsoft.EventHub --query registrationState -o tsv
az provider show -n Microsoft.Web --query registrationState -o tsv
az provider show -n Microsoft.OperationalInsights --query registrationState -o tsv
```

If a provider is not `Registered`, register it (this changes the subscription, so do it deliberately):

```powershell
az provider register --namespace Microsoft.EventHub
```

In the Microsoft 365 admin center, open **Agents** and confirm the Agent Registry is visible. In the Microsoft Entra admin center, confirm you can open **Agent ID**. If you cannot, check licensing and Frontier enrolment first.

Quota: if an App Service plan creation later fails with a quota error, try another region rather than filing a quota request.

---

## With an AI agent

Paste this once at the start of a new chat with your AI agent (Microsoft Scout, or any agent that can run commands and use a browser), then the readiness prompt.

```text
I am preparing to build and evaluate Microsoft Agent 365 in a dev/test tenant using the Customer_Eval_Build repository
(clone or download it into the current folder first). The prerequisites guide is Setup\Prerequisites\README.md.

Context:
- Tenant ID: <TENANT_ID> (dev/test). Subscription: <SUBSCRIPTION_NAME_OR_ID>. Region: <AZURE_REGION>.
- Demo users: <USER_UPN_1>, <USER_UPN_2>.

Ground rules: read-only unless I say otherwise; never print or store a secret in chat; sign-ins happen in the browser and I approve
them; show real command output as evidence; mark anything you cannot verify as "Open"; stop and ask before anything that costs
money, grants a permission or deletes.
Acknowledge, then wait for my next prompt.
```

```text
Do a read-only readiness check of tenant <TENANT_ID> and subscription <SUBSCRIPTION_NAME_OR_ID> against the readiness checklist in
Setup\Prerequisites\README.md. Do not create, change or delete anything. Report in one table: (a) the tools installed on this
machine and their versions, (b) the Azure subscription, my role on it and whether the providers Microsoft.EventHub, Microsoft.Web and
Microsoft.OperationalInsights are registered (Microsoft.EventHub matters only if we take the optional track), (c) which Agent 365 related licences are present and how many seats are free,
(d) whether Agent Registry is visible in the Microsoft 365 admin center and Agent ID in the Entra admin center, (e) existing Entra
diagnostic settings and where they send data (do NOT edit them), and (f) anything else that could block the guides in Setup\README.md.
Add a "what this means for the build" column and a "who must fix it" column. Mark anything you cannot check as "Open".
```

---

## Ground rules

- **Dev/test tenant only.** The scripts create resources, grant roles and create an Entra diagnostic setting.
- **Synthetic data only.** No customer or production data.
- **No secrets in the repository.** `config.ps1`, probe secret files and local configs are git-ignored. Only config examples are committed.
- **Stay in the loop** for sign-ins, MFA, the Defender portal step, and anything that grants a permission, costs money or deletes.
- **Tear down** what you do not need. Each guide has a tear-down or delete section.

## Microsoft documentation for this guide

- [Microsoft Agent 365 overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)
- [Preview Agent 365 features through the Frontier program](https://learn.microsoft.com/en-us/microsoft-agent-365/frontier) (licensing and enrolment)
- [Agent Registry in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-registry-overview)
- [What are agent identities? (Microsoft Entra Agent ID)](https://learn.microsoft.com/en-us/entra/agent-id/identity-platform/what-is-agent-id)
- [What is Global Secure Access?](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access)
- [Microsoft Purview data security and compliance protections for generative AI apps](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)
- [Onboard devices to Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/onboarding)
- [How to install the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
- [Install PowerShell 7 on Windows](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows)
- [Install the Microsoft Graph PowerShell SDK](https://learn.microsoft.com/en-us/powershell/microsoftgraph/installation)
- [Connect to Security & Compliance PowerShell](https://learn.microsoft.com/en-us/powershell/exchange/connect-to-scc-powershell)
- [Microsoft Entra Conditional Access overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
