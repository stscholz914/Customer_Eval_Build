# Responsibility map

One row per capability. The first column is pre-filled from the [data planes reference](../../Ingesting_Agent365_Data/data-planes-reference/README.md) and the evaluation findings, as a starting point to confirm in your tenant. Complete the other columns with the owners of your registry and approval, enforcement and user-facing platforms, and link evidence from the evaluation. Several of the Agent 365 features are Preview, so re-check what each row says against current Microsoft documentation.

How to use it: [Guide 01](../Guides/01-Control-Plane-Integration.md) (first pass), [Guide 06](../Guides/06-Scorecard-and-Readout.md) (completion at plan days 25 to 26). Plan: [30-day plan](../30-Day-Plan/README.md). Principle from the plan: your runtime enforcement point stays the enforcement point; Agent 365 is a control plane and is not in the request path.

| Capability | Agent 365 provides | Your platform keeps | Interface needed | Evidence |
|---|---|---|---|---|
| Registry | Inventory of agents, their metadata, owners and platform, and aggregated usage metrics (plane 5). Read through Microsoft Graph. In the reference build the working read path was the Copilot package catalog (`/beta/copilot/admin/catalog/packages`) and agent identities; `agentRegistry/agentInstances` returned HTTP 502 | | | |
| Approval | Owner and sponsor on agent blueprints and agent identities, and block and unblock of an agent package. Whether Agent 365 exposes an approval workflow you can call unattended: Open | | | |
| Identity | Entra Agent ID is the system of record for which agent identity signed in, who created, changed or deleted it, Conditional Access results and ID Protection risk for agents (plane 1). It issues the tokens | | | |
| Policy | Policy decisions recorded by each plane: Conditional Access results and risk levels (Entra), whether runtime protection acted and which incident (Defender), which DLP policy applied and what sensitive data was involved (Purview) | | | |
| Enforcement | Entra: disabling an agent identity refuses new tokens and, in the reference test, a token issued earlier was refused by Microsoft Graph within seconds. Defender: AI agent runtime protection can block on the device. Global Secure Access: the MCP firewall can block a named tool call. Runtime interrupt for third-party agents: Open | | | |
| Monitoring | What the agent did while executing: invocation, model call, tool calls, timing and errors (plane 2, OpenTelemetry). Security detections, alerts and incidents (plane 3, Defender XDR) | | | |
| Reporting | Purview audit records and retention for the defensible record, plus eDiscovery and Communication Compliance workflows (plane 4). The Agent 365 admin center shows agents and activity. DSPM for AI shows AI activity and sensitive interactions | | | |
