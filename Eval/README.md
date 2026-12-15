# Evaluation guidance

How to evaluate Microsoft Agent 365 in a dev/test tenant: a **30-day plan**, **step-by-step guides** for each use case and gate, and **templates** for the scorecard, responsibility map and effort log. It assumes the environment from [Setup](../Setup/README.md) and [Ingesting Agent 365 data](../Ingesting_Agent365_Data/README.md) is built, or is being built alongside the first two weeks.

> **Three ways to use this section**
> - **With Microsoft Scout:** the plan and every guide have copy-paste prompts that tailor the plan, run each step, build the scorecard and draft the readout.
> - **Manually:** the plan has day-by-day tables, and each guide has numbered steps, the evidence to capture and pass or fail guidance.
> - **With Microsoft documentation:** each guide lists the Microsoft Learn pages behind it.

Use a dev/test tenant and synthetic data only.

---

## What is in here

| Folder | What it is | Start here |
|---|---|---|
| **30-Day-Plan** | A template plan: four use cases (value, discovery, containment, data security), four weekly gates, 16 success criteria, a setup map, roles, licensing note and deliverables. Each day links the guide that does the work. | [`30-Day-Plan/README.md`](30-Day-Plan/README.md) and [`PROMPTS.md`](30-Day-Plan/PROMPTS.md) |
| **Guides** | One guide per use case (control plane integration, discovery and shadow AI, containment drills, data security), plus gate reviews and the scorecard and readout. | [`Guides/README.md`](Guides/README.md) |
| **Templates** | The scorecard (SC-1 to SC-16), the responsibility map and the effort log. | [`Scorecard.md`](Templates/Scorecard.md), [`Responsibility-Map.md`](Templates/Responsibility-Map.md), [`Effort-Log.md`](Templates/Effort-Log.md) |

## Logical order

1. **Before Day 1:** work through [Phase 0](30-Day-Plan/README.md#5-before-day-1-phase-0) and the [prerequisites](../Setup/Prerequisites/README.md). Hold the working session and kickoff.
2. **Week 1:** build the landing zone and the first agent ([Setup](../Setup/README.md), [Ingesting data](../Ingesting_Agent365_Data/README.md)). Run [Gate 1](Guides/05-Gate-Reviews.md).
3. **Week 2:** [discovery and shadow AI](Guides/02-Discovery-and-Shadow-AI.md). Run Gate 2.
4. **Week 3:** [containment drills](Guides/03-Containment-Drills.md) and [data security](Guides/04-Data-Security-Purview.md). Run Gate 3.
5. **Week 4:** [one transaction across five records](Guides/01-Control-Plane-Integration.md), then the [scorecard and readout](Guides/06-Scorecard-and-Readout.md).

## Principles

- **Complement, not replace.** Your runtime enforcement point stays the enforcement point.
- **Evidence first.** Every "Met" has a record behind it.
- **State limits plainly.** Several features are in Preview, and some planes had open product questions.
- **Targets are yours.** Thresholds in the plan are proposals.
