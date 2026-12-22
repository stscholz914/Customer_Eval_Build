# Guide 07: What changed at Ignite 2026 (new since this build)

This guide covers what changed in Microsoft Agent 365, Microsoft Entra, Microsoft Defender and Microsoft Purview at Microsoft Ignite 2026 (17 to 20 November) and in the following weeks, and what was actually verified or configured in the reference tenant for this evaluation kit. It is a companion to Guides 01 to 03, not a replacement: read this first to see what is genuinely new, then follow the existing guides for the parts that have not changed. All findings below are from a December 2026 test tenant. Several features are Preview: names, locations and behavior can change.

Plan reference: this guide is a cross-cutting update. Re-run the relevant parts of Guides 01 to 03 once you have read this, and record anything new in the [Scorecard](../Templates/Scorecard.md) under the matching success criterion, or as a new row if nothing fits.

## Before you start

- Entra: Agent ID Administrator (or Global Administrator) to review Conditional Access policies and agent identities.
- Purview: a role that can create and view Data Loss Prevention policies (Compliance Administrator, Information Protection Admin, or Global Administrator).
- Defender: a Defender for Endpoint Plan 2, Microsoft 365 E5, Agent 365, or Microsoft 365 E7 license, and a device already onboarded to Defender for Endpoint ([Guide 02](02-Containment-Drills.md) prerequisite, or the [Claude Code and Defender guide](../../Setup/claude-code-defender-demo/README.md)).
- Everything in this guide was checked against the Microsoft Graph beta API, the Microsoft Purview portal, and PowerShell on an onboarded device. The Microsoft 365 admin center's Agent 365 Registry, Dynamic agent risk view, Agent Map and Action center were **not** independently re-verified in this pass (see Known limits).

## What is new

### Generally available

| Feature | Product | What it means for the eval |
|---|---|---|
| Local agent discovery (Claude Code, GitHub Copilot CLI, and 60+ others) on Defender-onboarded devices | Microsoft Defender | [Guide 01](01-Discovery-and-Shadow-AI.md)'s local-agent discovery is no longer Preview |
| Tools Registry (plugins, skills, MCP servers in one view) | Agent 365 | Previously called **Tools Request (Preview)** in this kit's Guide 01 seeding table. The capability and the Microsoft 365 admin center location are the same; only the name and GA status changed |
| AI agent runtime protection for local agents (Windows) | Microsoft Defender for Endpoint | Already covered by [Guide 02](02-Containment-Drills.md) and the [Claude Code and Defender guide](../../Setup/claude-code-defender-demo/README.md); no changes needed, but see the verification findings below |
| Expanded usage insights (agent overview, active users, usage metrics) for Microsoft-built agents, included with qualifying Microsoft 365 subscriptions | Agent 365 | A licensing change, not a configuration step. Premium capabilities (non-Microsoft agent management, advanced governance and security) still need Agent 365 or ME7 |

### Preview

| Feature | Product | What it means for the eval |
|---|---|---|
| Entra Agent ID for local agents, starting with GitHub Copilot CLI and Claude Code | Microsoft Entra | A discovered local agent can now get its own Entra identity, separate from the signed-in user. Needs Defender local-agent discovery (and real interactive agent activity: see Known limits) |
| Entra Agent ID for more connected platforms (Salesforce Agentforce, Amazon AgentCore, Google Vertex AI, Databricks, Snowflake, Anthropic Claude Managed Agents, OpenAI, Oracle, SAP, ServiceNow, UiPath) plus secretless authentication and a guided connection wizard | Microsoft Entra / Agent 365 | Only Amazon Bedrock AgentCore is built in this kit ([connected platform build](../../Ingesting_Agent365_Data/reference-control-plane/connected-platform/README.md)). The other platforms are new options, not yet built here |
| Entra Agent ID extended to Microsoft Autopilot | Microsoft Entra | Not built in this kit |
| Dynamic agent risk: one risk level per agent, shown in the Microsoft 365 admin center, Defender, Entra and Purview | Cross-product | Not independently verified in this pass. See Known limits |
| Conditional Access dynamic controls for agents (evaluated at the point of action, not only sign-in) and policies for an agent acting on a user's behalf | Microsoft Entra | A **report-only** template policy, **"Agents - Block ownerless agent identities"**, was found already present in the reference tenant (see Findings below). This kit had not documented it before |
| Data loss prevention for Microsoft agents and key local agents (Claude Code, Claude Desktop, GitHub Copilot CLI, the GitHub Copilot app, VS Code extensions for GitHub Copilot and Claude Code), with flexible policy scoping | Microsoft Purview | New. [Guide 03](03-Data-Security-Purview.md) only covered the Microsoft 365 Copilot DLP location before. See Findings below for a worked example |
| Security posture assessment for third-party agents (Amazon Bedrock, Google Gemini, Google Vertex AI, Anthropic Claude) in the same Defender AI agent inventory as Copilot Studio and Foundry agents | Microsoft Defender | Needs the platform connected through [Agent 365 connected platforms](https://learn.microsoft.com/microsoft-agent-365/admin/connected-platforms). Not built in this kit |
| Endpoint and network controls for local agents: Intune file/network boundaries enforced by Microsoft Execution Containers (MXC), and Global Secure Access network policies, MCP Firewall rules and visibility tailored to agent type and risk | Microsoft Intune / Microsoft Entra GSA | The kit's [GSA MCP firewall guide](../../Setup/gsa-mcp-firewall-demo/README.md) already demonstrates GSA-based MCP firewall rules. MXC-specific Intune policies are not built here |
| Local and shadow agent governance: block an unsanctioned local agent straight from the Agent registry (creates an Intune App Control for Business or VS Code/Node.js block policy) | Agent 365 | Not built in this kit. See [Understand local agents](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-local) |
| Agent Map use cases (classify agent sessions by the type of work performed) | Agent 365 | Not independently verified in this pass |
| Action center (surfaces ownerless and inactive agents for governance triage) | Agent 365 | Not independently verified in this pass |
| Copilot Cowork with the Agent 365 admin plugin (manage the AI estate in plain language, with approval before consequential actions) | Agent 365 / Copilot Cowork | Not built in this kit |
| Multi-tenant agent management | Agent 365 | Out of scope for a single-tenant eval by design |
| Agent 365 Business Analytics and Cost Management enhancements | Agent 365 | Frontier preview and FinOps-for-AI features. Out of scope for the Core eval path |

## Findings from the reference tenant (December 2026)

These are real results from this kit's reference tenant, gathered with Microsoft Graph (`servicePrincipals` with `servicePrincipalType eq 'ServiceIdentity'` and `identity/conditionalAccess/policies`), the Microsoft Purview portal, and PowerShell on the Defender-onboarded device from the [Claude Code and Defender guide](../../Setup/claude-code-defender-demo/README.md).

1. **49 agent identities already existed** in the reference tenant as `servicePrincipalType: ServiceIdentity` objects (mostly Copilot Studio agents), confirming Entra Agent ID is active tenant-wide, not something to turn on separately.
2. **A report-only Conditional Access policy already existed**: `Agents - Block ownerless agent identities` (`state: enabledForReportingButNotEnforced`). It was not created by this kit and is not referenced anywhere else in this repository, so it is most likely a Microsoft-provided template that ships with Agent 365 / Entra Agent ID. Review it in the Entra admin center under Conditional Access, decide whether to move it from report-only to enforced, and add it to [Guide 01](01-Discovery-and-Shadow-AI.md)'s identity-binding evidence.
3. **Two Microsoft-provided Purview DLP policies already existed**, also undocumented in this kit: `Agent 365 - Prevent Copilot from processing sensitive content` and `Agent 365 - Prevent email of sensitive data`. Review their rules and mode (`Mode` column on the Policies page) before building new Agent 365-scoped DLP policies, so you do not duplicate coverage.
4. **A new DLP location, `Agents (Preview)`, is available** when creating a custom DLP policy under **Enterprise applications & devices**. It supports two scoping options:
   - **Agent categories** – applies to a category of local agent. At the time of this check only one category existed: *All local agents running on user devices*. Per-agent categories (for example, just Claude Code, or just GitHub Copilot CLI) were not yet available.
   - **Specific agents** – select individual agents by name or ID.

   A working example policy, **`Eval - DLP for Local AI Agents (Preview)`**, was created in the reference tenant:
   - Location: `Agents (Preview)`, scoped to the *All local agents running on user devices* category.
   - Rule: `Content contains` → sensitive info type `All Credential Types`.
   - Activities: `Processing prompts`, `Invoking tool/MCP servers`, `Responding tool/MCP servers` (all three, scoped to *All MCP servers/tools*).
   - Action: `Audit only`.
   - Policy mode: **Run the policy in simulation mode** (the safe default; nothing is enforced and no end user sees a policy tip until you turn it on).

   To build the same thing yourself: **Data Loss Prevention > Policies > Create policy > Enterprise applications & devices > Custom policy**, name it, skip admin units, enable the `Agents (Preview)` location and choose agent coverage, add a rule with a `Content contains` condition and the sensitive info type you want to detect, select the activities above, choose `Audit only`, and leave the policy in simulation mode until you are ready to enforce it.
5. **Defender AI agent runtime protection was not yet enabled** on the reference device, even though Defender for Endpoint was already onboarded and Microsoft Defender Antivirus was in active mode. Prerequisites (Windows 11 24H2 Enterprise, build `26100.10251`; Defender Antivirus platform `4.18.26110.10`; signatures `1.467.69.0`) all exceeded the documented minimums. It was enabled with:

    ```powershell
    Set-MpPreference -AiAgentProtection Audit
    Set-MpPreference -AiAgentNetworkInspection Audit
    Get-MpPreference | Select-Object AiAgentProtection, AiAgentNetworkInspection, PromptEvidenceCollection
    # AiAgentProtection: 2 (Audit), AiAgentNetworkInspection: 2 (Audit), PromptEvidenceCollection: True
    ```

    Audit mode (not Block) matches Microsoft's own recommended phased rollout: test in Audit first, review alerts for one to two weeks, then move to Block.
6. **The demonstration benign prompt worked end to end** through the existing stub-model path (`CLAUDE_CODE_USE_FOUNDRY=1`, `ANTHROPIC_FOUNDRY_BASE_URL=http://127.0.0.1:8787/anthropic`, a placeholder API key — see [Claude Code and Defender guide](../../Setup/claude-code-defender-demo/README.md) Part 6) with no interactive sign-in, confirming the no-subscription-needed approach still works against the current Claude Code and Defender builds.
7. **Resolved: Audit mode logs alerts rather than visibly blocking, and cloud reporting is delayed by several minutes — both channels (Run Command/SYSTEM and a real interactive session) detect correctly once that delay is accounted for.** The first test (sent through Azure VM Run Command as `NT AUTHORITY\SYSTEM`) produced two alerts, `Suspicious AI prompt injection detected` and a malware block `Trojan:AIMCP/PromptInjection.A!Hook`, 3 to 6 minutes after the prompt was sent. A second test from a genuine interactive session (`AzureAD\admin-ga`, a fresh terminal from `Start-ClaudeDemo.cmd`) produced its own alert about 7 to 8 minutes later. In both cases nothing appeared on screen and the stub model's reply came back normally: that is expected in Audit mode, which allows the prompt through and only raises an informational alert. Switching `AiAgentProtection` and `AiAgentNetworkInspection` to `Block` (same `Set-MpPreference` commands, `Block` instead of `Audit`) and re-running from a fresh interactive terminal produced the expected visible block message immediately, confirmed against the live tenant. **Takeaway for Guide 02 and the Claude Code and Defender guide: always wait at least 10 minutes and check the Defender portal before concluding Audit mode "did nothing", and remember that Audit mode is silent by design — only Block mode shows anything on screen.**
8. **Claude Code and GitHub Copilot CLI need their own interactive sign-in once per device** (`/login` inside Claude Code, equivalent for GitHub Copilot CLI) before Entra Agent ID can assign them an identity from real usage. This cannot be done through Azure VM Run Command, Azure Automation, or any other non-interactive channel: it needs a person at an interactive session (RDP or console) on the device, the same way GSA client enrollment and Microsoft 365 portal sign-in do elsewhere in this kit. Budget this as a short, one-time, hands-on step per device. (The reference tenant's demo build sidesteps this entirely for the runtime-protection demonstration by using the local stub model over the Foundry code path, which needs no Claude sign-in at all — see the [Claude Code and Defender guide](../../Setup/claude-code-defender-demo/README.md) Part 6.)

## Evidence to capture

| Item | Where it comes from | Supports |
|---|---|---|
| Agent identity count and a sample identity's `servicePrincipalType` | `GET /beta/servicePrincipals?$filter=servicePrincipalType eq 'ServiceIdentity'` | SC-4, SC-5 |
| The ownerless-agent Conditional Access policy, its name, state and whether you moved it to enforced | Entra admin center, Conditional Access | SC-8 |
| The two pre-existing Agent 365 DLP policies and your new local-agent DLP policy, with mode (simulation or on) | Purview portal, Data Loss Prevention > Policies | SC-10 |
| `Get-MpPreference` output showing `AiAgentProtection`/`AiAgentNetworkInspection` state, and the prerequisite check script output | PowerShell on the onboarded device | SC-7 |
| Both the `NT AUTHORITY\SYSTEM` (Run Command) and `AzureAD\<user>` (interactive) copies of the `Suspicious AI prompt injection detected` alert, with timestamps showing the reporting delay; the visible block message and alert once the device was switched to Block mode | Defender portal, Alerts and the incident's Activities tab | SC-7 |

## Pass / fail guidance

| Criterion | Met | Not met | Open |
|---|---|---|---|
| New features reviewed against the current build | Every row in "What is new" has a status (built, verified, or explicitly out of scope) and is reflected in the scorecard | A new GA or Preview feature relevant to the success criteria was not reviewed at all | A feature's portal location could not be reached in this tenant (license or role gap) |
| Local-agent DLP demonstrated | The example policy matches sensitive content in simulation or audit mode, confirmed in the Purview portal | The `Agents (Preview)` location is missing from the policy wizard, or no agent category can be selected | Simulation results have not yet appeared (allow time after creation) |
| Runtime protection re-verified | A Defender alert appears for the test prompt (Audit mode, after up to ~10 minutes) or a visible block message and alert appear immediately (Block mode) | No Defender alert appears for either mode after waiting at least 10 minutes and confirming a fresh terminal was used | The device has not yet had an interactive session since enabling runtime protection |

## Known limits and findings

- This guide's findings came from Microsoft Graph, the Purview portal, and PowerShell on one device. The Microsoft 365 admin center's Agent 365 Registry (Dynamic agent risk, Agent Map use cases, Action center, Tools Registry's current on-screen name) was not re-opened in this pass: confirm those screens directly in your tenant before reporting their status.
- Azure VM Run Command is fine for configuration (it is how `Set-MpPreference` was applied here) and, it turns out, also fine for triggering AI agent runtime protection detection — contrary to an earlier version of this finding. It is still unsuitable for anything that needs a genuine interactive sign-in: Claude Code's or GitHub Copilot CLI's own `/login`, and GSA client enrollment, both still need a person at the console.
- **Cloud reporting delay for AI agent runtime protection alerts was 3 to 8 minutes** in this tenant (3 to 6 minutes via Run Command/SYSTEM, 7 to 8 minutes via a real interactive session). Wait at least 10 minutes and refresh the Defender portal before concluding a test produced no evidence. Audit mode never shows anything on screen by design (the prompt completes normally); Block mode shows a visible message immediately once a fresh terminal picks up the new setting.
- The "Agent categories" scoping option for the new `Agents (Preview)` DLP location had exactly one category (*All local agents running on user devices*) at the time of this check. If Microsoft ships per-agent categories later, prefer them over "Specific agents by name or ID" for easier maintenance.
- The two pre-existing Agent 365 DLP policies suggest Microsoft now seeds some default Agent 365 governance content (DLP policies, the ownerless-agent CA policy) automatically when Agent 365 is enabled, rather than requiring an admin to create it from scratch. Check your own tenant for defaults before assuming a control needs to be built.
