# Customer Eval Build

Build and evaluate **Microsoft Agent 365** in a dev/test tenant. This repository is a complete, customer-facing guide in two parts:

- **Setup:** everything to build the environment: prerequisites, an agent created with its own Entra identity and no stored secret, and the Entra, Purview and Defender controls around it.
- **Evaluation:** a 30-day plan, step-by-step guides for each use case and gate, and templates for the scorecard and readout. The core evaluation reads Agent 365 natively in the Microsoft portals.
- **Optional track, Ingesting Agent 365 data:** a landing zone that receives all five Agent 365 data planes into a place you own, with a live viewer, correlation and an approval-gated action broker. Build it only if Agent 365 information must flow into your own platforms.

Every guide comes with the source files it needs (scripts, config examples, sample data), **copy-paste prompts for an AI agent of your choice** (such as Microsoft Scout) so the agent can do the work while you approve the sign-ins, **manual instructions** you can follow yourself, and **links to the Microsoft documentation** behind each step.

> Use a dev/test tenant and synthetic data only. These are evaluation aids, not production guidance. Several features are in Preview, so names, tables and requirements can change.

---

## Where to start

| If you want to... | Go to |
|---|---|
| Check licences, roles, tools and devices | [`Setup/Prerequisites`](Setup/Prerequisites/README.md) |
| Build the environment, in order | [`Setup`](Setup/README.md) |
| Understand the five Agent 365 data planes, or (optional) ingest them into your own platforms | [`Ingesting_Agent365_Data`](Ingesting_Agent365_Data/README.md) |
| Plan and run the evaluation | [`Eval`](Eval/README.md) and the [30-day plan](Eval/30-Day-Plan/README.md) |

## Recommended order

1. **Prerequisites.** [Prerequisites and readiness](Setup/Prerequisites/README.md): tenant, licences, roles, tools, devices.
2. **Create an agent and put controls around it.** [Setup](Setup/README.md) steps 1 to 6: LangGraph agent on EKS, Global Secure Access MCP firewall, Purview DLP for Microsoft 365 Copilot, Defender runtime protection, and the optional local-agent and SOC extensions.
3. **Evaluate.** [Evaluation guidance](Eval/README.md): the 30-day plan, the use-case guides, gate reviews and templates. The core path reads each Agent 365 plane natively in the Microsoft portals.
4. **Optional: ingest the data.** [Ingesting Agent 365 data](Ingesting_Agent365_Data/README.md): read the data planes reference (recommended for everyone), and build the Reference Control Plane and the observability plane only if Agent 365 information must flow into your own platforms. The matching evaluation guide is [Guide 06 (optional)](Eval/Guides/06-Optional-Control-Plane-Integration.md).

Start the long-lead items on Day 1: Purview labels can take up to a day to propagate. If you take the optional track, the Purview audit feed can take up to 12 hours and the first Entra records in the landing zone can take hours.

## What is in the repository

| Folder | What it is |
|---|---|
| [`Setup/`](Setup/README.md) | Prerequisites and the build guides: [LangGraph agent on EKS](Setup/langgraph-agent365-kubernetes-demo/README.md), [GSA MCP firewall](Setup/gsa-mcp-firewall-demo/README.md), [Purview DLP for Copilot](Setup/purview-copilot-dlp-demo/README.md), [Claude Code + Defender](Setup/claude-code-defender-demo/README.md), [local agent + MCP firewall](Setup/claude-codelocal-agent/README.md) and [Microsoft Perception](Setup/microsoft-perception-demo/README.md) |
| [`Ingesting_Agent365_Data/`](Ingesting_Agent365_Data/README.md) | The [data planes reference](Ingesting_Agent365_Data/data-planes-reference/README.md) (recommended reading) and, as an **optional track**, the [observability build](Ingesting_Agent365_Data/plane-2-observability-build/README.md) and the [Reference Control Plane](Ingesting_Agent365_Data/reference-control-plane/README.md) (landing zone, live viewer, correlation, action broker) |
| [`Eval/`](Eval/README.md) | The [30-day plan](Eval/30-Day-Plan/README.md) with a Core path and an Optional track, the [use-case and gate guides](Eval/Guides/README.md) and the [templates](Eval/Templates/Scorecard.md) |

## Three ways to use this repository

**1. With an AI agent of your choice (the easy way).** Every guide has a `PROMPTS.md` next to it: copy-paste prompts for any AI agent that can run commands and use a browser, such as Microsoft Scout, so it does the work while you approve the sign-ins. The prompts are plain instructions, so you are not tied to one product: use the agent you already have and are approved to use.

1. Get this repository onto the machine your agent runs on (clone it, or download the ZIP) so the agent can read the guides and the scripts the prompts refer to.
2. Open the `PROMPTS.md` for your guide. Replace every placeholder (`<ANGLE_BRACKETS>` or `[BRACKETS]`) with your own values.
3. Paste the context block or one-shot prompt into a new chat with your agent. Use the stage prompts to go one stage at a time, or to repeat a single stage later.
4. Stay in the loop for **sign-ins, MFA approvals, the Defender portal step**, and anything that grants a permission, costs money or deletes. The prompts tell the agent to stop and ask.

**2. Manually.** Every guide has a `README.md` with prerequisites, numbered steps, the expected result of each step and a troubleshooting table. Replace every `<PLACEHOLDER>` with your own values, follow the Parts in order and use the verification steps to check each one worked before moving on.

**3. With Microsoft documentation.** Every guide lists the Microsoft Learn pages behind its steps at the top. Start with the [Microsoft Agent 365 overview](https://learn.microsoft.com/en-us/microsoft-agent-365/overview) and [Preview Agent 365 features through the Frontier program](https://learn.microsoft.com/en-us/microsoft-agent-365/frontier).

**Ground rules:** use a dev/test tenant, never paste secrets into the chat, and ask your agent to show real command output as evidence.

---

## Good to know

- **Evaluation aids, not production guidance.** They show data flowing, controls working and a plan running, not a hardened reference design.
- **Several features are in Preview.** Behaviour, names, tables and requirements can change. Findings are observations from a November and December 2026 test tenant, so re-check them.
- **Only use them where you are authorised to test.** Several guides deliberately use strings or traffic that look like attacks, create resources, grant read-only roles and create an Entra diagnostic setting.
- **All data is synthetic.** No customer data is used or needed.
- **No secrets are stored here.** The hosted viewer reads with a managed identity and the EKS agent holds no secret. Keys in the samples are placeholders. `config.ps1`, probe secret files and local configs are git-ignored.
- **The scripts were assembled from commands that ran in a live tenant** and were parse-checked, but they have not all been run end to end from an empty subscription. The guides say so, and tell you where to expect friction.
- **Cost.** Event Hubs Standard runs about $1 a day plus ingress, the viewer's App Service about $13 a month, and the EKS cluster about $0.26 an hour while it exists. Defender Device tables can be the real cost driver at scale. Each guide has a tear-down or delete section.
- **No warranty and no official support.** Check the product documentation if something behaves differently from a guide.

## Licence

[MIT](LICENSE). Use, copy and adapt freely.

## No warranty

This repository is provided "as is", without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, accuracy, or non-infringement. It is not official Microsoft documentation or guidance, and it is not a substitute for a security, risk, or compliance assessment. Several features it covers are in Preview and may change or be withdrawn. Use at your own risk, only in a tenant you are authorised to test in, and verify every finding against current Microsoft documentation before relying on it.

*Last updated 22 December 2026.* See [Guide 07](Eval/Guides/07-Whats-New-Ignite-2026.md) for what changed at Microsoft Ignite 2026 and what was re-verified in the reference tenant since the 15 December update.
