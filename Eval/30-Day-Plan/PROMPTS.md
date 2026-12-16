# Build it with an AI agent: copy-paste prompts

Prompts for turning the 30-day plan in [`README.md`](README.md) into one tailored to your organisation, setting up the environment, running the plan, and reading out the result. They work with **Microsoft Scout** or any AI agent that can read files, run commands and use a browser. Nothing here sends anything to anyone: the prompts that write emails or messages save a **draft** for you to review.

> **Rules for every prompt**
> - Dev/test tenant only. Synthetic data only.
> - Use real names only in your own copy. Do not paste customer names or confidential material into a shared repository.
> - Ask Scout to **cite where each fact came from** and to mark anything it could not find as "Open".
> - Stay in the loop for sign-ins, MFA approvals, anything that grants a permission, costs money or deletes. Tell Scout to stop and ask.
> - Replace every `<PLACEHOLDER>` before sending.

---

## 1. Context block (paste first)

```text
I am preparing a 30-day evaluation of Microsoft Agent 365 in a dev/test tenant. This repository is Customer_Eval_Build. The plan
is Eval\30-Day-Plan\README.md, the data planes are in Ingesting_Agent365_Data\data-planes-reference\README.md, the guides that
build the environment and the test agents are in Setup\README.md, and the guides that run each use case are in Eval\Guides\.

About us:
- Organisation: <ORG_DESCRIPTION> (do not put real names in anything that will be shared).
- Platforms we already run or build: <REGISTRY_APPROVAL_PLATFORM>, <ENFORCEMENT_PLATFORM>, <USER_FACING_PLATFORM>.
- Hard requirement: Agent 365 information must flow into those platforms, with no extra engineering.
- Our change calendar and freeze dates: <DATES>.
- What we already have: <AZURE_SUBSCRIPTION_YES_NO>, <AWS_ACCOUNT_YES_NO>, <GSA_LICENSING_YES_NO>, <COPILOT_LICENSES_YES_NO>.
- Track: <CORE_ONLY_OR_CORE_PLUS_OPTIONAL_TRACK>. Core evaluates Agent 365 natively in the Microsoft portals. The Optional track
  builds a landing zone and proves the data flows into our own platforms (use case 4, SC-1, SC-2, SC-3, SC-9, SC-11).

Rules: ask before sending or sharing anything; save emails as drafts; mark anything you cannot find as "Open".
Acknowledge, then wait for my next prompt.
```

---

## 2. Stage prompts

### Tailor the plan

```text
Copy Eval\30-Day-Plan\README.md to my-plan.md (do not edit the template). Replace the bracketed roles with our platforms and our
real owners where I give them, adjust the day numbers around our change calendar, and keep every success criterion. If we are
running Core only, remove the Optional rows from the day tables and mark SC-1, SC-2, SC-3, SC-9 and SC-11 "Not in scope".
List every place you changed a target or an owner in a table at the end.
```

### Prepare the working session

```text
Write a one-page agenda for the working session in Phase 0 item 0.1. If we are running the Optional track, also write a one-page
responsibility-map template, starting from
Eval\Templates\Responsibility-Map.md. The map has one row per capability (registry, approval, identity, policy, enforcement,
monitoring, reporting) and columns "Agent 365 provides", "our platform keeps", "interface needed". Pre-fill the first column from
Ingesting_Agent365_Data\data-planes-reference\README.md and leave the rest blank.
```

### Plan the setup

```text
Read Setup\README.md, Setup\Prerequisites\README.md and sections 4 (Setup map) and 5 (Phase 0) of Eval\30-Day-Plan\README.md.
Using what I told you we already have, write a setup plan as a table: guide, prerequisite we are missing, owner to ask, lead time,
and the day it must start so it is ready before the gate that needs it. Put the long-lead items first (labels, Purview audit feed,
Entra diagnostic setting, GSA client and TLS inspection). If we have no AWS account, say what replaces the LangGraph guide.
Do not run anything yet. The Ingesting_Agent365_Data guides are the Optional track: include them only if we chose it, and
say so in the table.
```

### Run one setup guide

```text
Run the setup guide <GUIDE_FOLDER> (for example Setup\purview-copilot-dlp-demo or Ingesting_Agent365_Data\reference-control-plane)
with its PROMPTS.md. Use the context block in that file, stop at every sign-in, consent, cost or delete, and show real command
output as evidence. When it is done, append to my-setup-log.md: the guide, the start and end time, what I had to change, and every
place the guide was wrong or slow. Mark anything you could not verify as "Open".
```

### Build the scorecard

```text
Copy Eval\Templates\Scorecard.md to scorecard.md. It has one row per success criterion SC-1 to SC-16 with a Track column (Core or
Optional track) and columns for target, result, evidence link, owner and status (Not started, In progress, Met, Not met, Open,
Not in scope). Leave results empty. If we are not running the Optional track, set SC-1, SC-2, SC-3, SC-9 and SC-11 to "Not in scope".
Pre-fill the evidence column from the "Evidence comes from" column of the plan. Keep the second table for product questions.
```

### Run the Gate 1 review

```text
Core: I will paste what I observed for the first created agent in each Microsoft portal (Entra, Agent Registry and Agent 365 activity,
Defender, Purview). List which planes show the agent, with which identifiers and how long it took, list the gaps and a suggested
owner for each, and draft the Gate 1 summary in five bullets. Optional track (only if we chose it): I will also paste the Reference
Control Plane viewer status for the five planes; fill in SC-1 and SC-2 from it. Use Eval\Guides\04-Gate-Reviews.md for the
checklists. Mark anything the evidence does not show as Open.
```

### Run the Gate 2 and Gate 3 reviews

```text
Gate 2 (Core): from my pasted discovery output and the manual comparison of the Agent Registry against our approved list fill in SC-4,
SC-5 and SC-6 in scorecard.md, list every agent that was found, missed or unapproved, and say whether the created agent shows an
identity, owner and sponsor. Gate 3 (Core): from my pasted drill timings for S4 and S5 and the Purview Activity explorer results fill
in SC-7, SC-8, SC-10, SC-15 and SC-16, build the per-platform stop matrix, and list the gaps. Optional track (only if we chose it):
also fill in SC-3, SC-6 automation, SC-9 and drill S3. Use Eval\Guides\04-Gate-Reviews.md. Draft each gate summary in five bullets.
Mark anything the evidence does not show as Open.
```

### Draft the readout

```text
From scorecard.md write a ten-slide outline for the Day 30 readout: one slide per use case, the scorecard, the responsibility map,
the cost view, the feature-to-license map, the setup runbook, and recommendations. If we ran the Optional track, add a slide for the
integration reference and the responsibility map. Use Eval\Guides\05-Scorecard-and-Readout.md.
Under each slide list the evidence it needs. Do not invent results.
```

---

## 3. Troubleshooting prompts

### A criterion cannot be measured

```text
Criterion <SC-ID> cannot be measured the way the plan says. Suggest the closest measurement we can do in a dev/test tenant, what it
would and would not prove, and the wording I should use in the scorecard so it is honest about the limit.
```

### Check my plan for customer names

```text
Search every file in my copy of this repository for any customer, person, tenant, domain or subscription name or ID that should not be
shared. List each hit with file and line, suggest a neutral replacement, and do not change anything until I confirm.
```

---

## Tips

- **Evidence first.** The plan is only useful if every "Met" has a record behind it.
- **State limits plainly.** Several features are in Preview and some planes had open product questions. Say so in the scorecard.
