# Evaluation guidance

How to evaluate Microsoft Agent 365 in a dev/test tenant: a **30-day plan**, **step-by-step guides** for each use case and gate, and **templates** for the scorecard, responsibility map and effort log. It assumes the test agents and controls from [Setup](../Setup/README.md) are built, or are being built alongside the first two weeks. The landing zone in [Ingesting Agent 365 data](../Ingesting_Agent365_Data/README.md) is **optional**: you only need it if Agent 365 information must flow into your own platforms.

> **Three ways to use this section**
> - **With an AI agent of your choice (such as Microsoft Scout):** the plan and every guide have copy-paste prompts that tailor the plan, run each step, build the scorecard and draft the readout.
> - **Manually:** the plan has day-by-day tables, and each guide has numbered steps, the evidence to capture and pass or fail guidance.
> - **With Microsoft documentation:** each guide lists the Microsoft Learn pages behind it.

Use a dev/test tenant and synthetic data only.

---

## What is in here

| Folder | What it is | Start here |
|---|---|---|
| **30-Day-Plan** | A template plan with a **Core** path (evaluate natively in the Microsoft portals) and an **Optional track** (integrate with your own control plane). Four use cases, four weekly gates, 16 success criteria, a setup map, roles, licensing note and deliverables. Each day links the guide that does the work. | [`30-Day-Plan/README.md`](30-Day-Plan/README.md) and [`PROMPTS.md`](30-Day-Plan/PROMPTS.md) |
| **Guides** | One guide per use case (discovery and shadow AI, containment drills, data security), gate reviews and the scorecard and readout, then an optional guide for control plane integration. | [`Guides/README.md`](Guides/README.md) |
| **Templates** | The scorecard (SC-1 to SC-16, with a Track column), the responsibility map and the effort log (both for the Optional track). | [`Scorecard.md`](Templates/Scorecard.md), [`Responsibility-Map.md`](Templates/Responsibility-Map.md), [`Effort-Log.md`](Templates/Effort-Log.md) |

## Core and Optional track

| | Core | Optional track |
|---|---|---|
| **What** | Create an agent, then evaluate Agent 365 natively in the Microsoft portals: discovery, containment drills S4 and S5, and data security | Build a landing zone, export the five data planes, correlate transactions, and write a containment command back through a broker |
| **Use cases** | 1, 2, 3 | 4 (and drill S3) |
| **Success criteria** | SC-4, SC-5, SC-6, SC-7, SC-8, SC-10, SC-12, SC-13, SC-14, SC-15, SC-16 | SC-1, SC-2, SC-3, SC-9, SC-11 |
| **Setup** | [Setup](../Setup/README.md) | [Ingesting Agent 365 data](../Ingesting_Agent365_Data/README.md) |

Skipping the Optional track is a normal choice. Mark its five criteria **Not in scope** in the scorecard.

## Logical order

1. **Before Day 1:** work through [Phase 0](30-Day-Plan/README.md#5-before-day-1-phase-0) and the [prerequisites](../Setup/Prerequisites/README.md). Hold the working session and kickoff, and decide which track(s) you are running.
2. **Week 1:** create the first agent ([Setup](../Setup/README.md)) and see it natively in each plane. Run [Gate 1](Guides/04-Gate-Reviews.md). Optional track: build the landing zone first ([Ingesting data](../Ingesting_Agent365_Data/README.md)).
3. **Week 2:** [discovery and shadow AI](Guides/01-Discovery-and-Shadow-AI.md). Run Gate 2.
4. **Week 3:** [containment drills](Guides/02-Containment-Drills.md) and [data security](Guides/03-Data-Security-Purview.md). Run Gate 3.
5. **Week 4:** repeat and measure, then the [scorecard and readout](Guides/05-Scorecard-and-Readout.md). Optional track: [one transaction across five records](Guides/06-Optional-Control-Plane-Integration.md).

## Principles

- **Complement, not replace.** Your runtime enforcement point stays the enforcement point.
- **Evidence first.** Every "Met" has a record behind it.
- **State limits plainly.** Several features are in Preview, and some planes had open product questions.
- **Targets are yours.** Thresholds in the plan are proposals.
