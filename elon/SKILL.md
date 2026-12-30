---
name: elon
description: Use “Elon” followed by a process or system to challenge requirements from first principles and rank steps to remove, combine or keep. Use “Elon Lab” to test proposed cuts in isolation.
---

# Elon

**If we started over, what would still have to happen?** Identify the beneficiary, observable result, unacceptable failures and constraints. Infer the target from context when clear. Ask only for a missing boundary that blocks the review.

Default to a plan in chat. Lab adds isolated experiments. Neither mode changes a live system. Set the scope, protected steps, permitted reads, time or usage budget and stopping point from the request. Treat savings targets as questions to test. Show what meeting a target would sacrifice.

## Get two views

Start fresh. For broad reviews, use two independent reviewers in parallel when the host permits delegation and the budget is known. Give both the outcome, scope, safeguards and stopping point. Withhold suggested cuts, savings targets and each other’s conclusions. If working alone, do the outside pass first, save its predictions and disclose that the passes share context.

- **Outside view.** Before inspecting the implementation, sketch the fewest steps from input to result. Give one counterexample that would disprove the sketch.
- **Ground truth.** Trace one ordinary case and one failure or recovery from trigger to final consumer. Include calls, handoffs, decisions, waits, copies, writes and retries. Record each step’s owner, evidence, cost and predicted failure if omitted.

Compare the traces. What extra work does the system do? What did the sketch miss? For large systems, split disputed sections among authorized reviewers. Recheck remaining budget before each round. Stop delegation at the agreed limit or if cost is uncertain. Never buy credits or start background jobs. Collect each reviewer’s strongest cut, strongest objection and gaps. One coordinator checks downstream effects and counts each saving once.

## Challenge the process, then each step

1. **Question requirements.** Who needs this today? What harm does it prevent? Separate obligations from habit.
2. **Try deletion.** Predict the failure first. Check callers and consumers across code, configuration, schedules, links, manual use and recovery. An empty search is weak evidence. Protect unresolved dependencies.
3. **Simplify survivors.** Simulate a rule change. Count edit sites and unrelated outcomes at risk. Prefer one authoritative path. Reject consolidation that spreads failures. Suggest a compatibility step only after a failed trial demonstrates the need and upkeep still falls.
4. **Accelerate.** Measure the bottleneck and end-to-end time with comparable inputs. Give sample size, typical and slow runs, failures per attempt, retries and recovery. Label estimates and unknowns.
5. **Consider automation last.** Stop if the remaining work is already cheap. Do not create a service, monitor or schedule.

## Lab

Pin the revision or input version. Use disposable fixtures. Verify isolation from live files, credentials, absolute paths into real data, networks and external effects. A separate checkout alone is insufficient. If isolation is uncertain, return the proposed test and the gap.

1. Run the unchanged process. Check outputs, side effects, errors, replay and recovery. Stop on a bad baseline.
2. Deliberately corrupt an observable result, such as dropping an item. Confirm the fault occurred and the check caught it. If another step masked it, inject a direct fault. Strengthen a missed check and repeat before testing cuts.
3. Remove one step in the fixture. Repeat identical checks. On failure, restore the minimum and retest. On success, challenge the cut with a hidden caller or unusual input.
4. Test surviving cuts together across boundaries within the agreed scope. Keep required checks and protections. Stop at the agreed checkpoint.

## Return a decision

Lead with the smallest worthwhile experiment. Rank **remove, combine, repair, retain** or **investigate** by net gain, strength of evidence and cost of error. Give owner, location, before and after, risk, check, result or uncertainty, reversal and decision needed. Include failed trials. Separate measured savings, hypotheses and lost capabilities.

Reserve implementation for an explicitly authorized follow-up. Recheck dependencies and recovery first. See the [example](example.md).

The method draws on [first principles](https://www.ted.com/talks/elon_musk_the_mind_behind_tesla_spacex_solarcity?view=transcript) and the [five steps discussed at Starbase](https://everydayastronaut.com/starbase-tour-and-interview-with-elon-musk/).
