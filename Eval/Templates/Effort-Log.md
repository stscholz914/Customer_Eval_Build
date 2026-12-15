# Effort log

Track the effort to integrate Agent 365 information into your platforms. It is the evidence for SC-11, No additional engineering, which belongs to the Optional track (control plane integration, [Guide 06 (optional)](../Guides/06-Optional-Control-Plane-Integration.md)). If the Optional track is not run, skip this log and mark SC-11 Not in scope in the [Scorecard](Scorecard.md). Add a row for every activity, from the first day, and have the person who did the work enter the hours. Plan: [30-day plan](../30-Day-Plan/README.md). Guide: [Guide 05](../Guides/05-Scorecard-and-Readout.md).

## Log

| Date | Activity | Hours | Configuration or code | Custom adapters created | Notes |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

Configuration or code: enter Configuration for portal settings, scripts supplied with the guides run unchanged, and role or permission assignments. Enter Code for anything written or modified for your environment. A custom adapter is a component you wrote to read an Agent 365 source and write into one of your platforms.

## Totals

| Measure | Value |
|---|---|
| Total hours | |
| Hours on configuration | |
| Hours on code | |
| Custom adapters created | |
| Your requirement (set by you before Day 1) | |
| Met, Not met or Open | |

## Guidance for SC-11

SC-11 asks whether Agent 365 information can flow into your platforms with no additional engineering. The evaluation does not judge this for you: report hours, the split between configuration and code, and the number of custom adapters, and compare them with the threshold you set. State the requirement before work starts so the comparison is fair. Separate effort that belongs to the evaluation (building the Reference Control Plane, which is a stand-in) from effort that would recur against your real platforms (mapping feeds, authentication to your interfaces, schema mapping). Note where effort was caused by a Preview feature, a wait for a feed to start delivering, or a missing interface, because those explain the hours without implying they would repeat. Where an interface is missing, record the gap and the interface needed in the Scorecard instead of inflating the hours.
