# Lux vs NeoShua — Blind Speed & Accuracy Benchmark
Pre-registered: 2026-12-29 (America/Detroit). Approved by Chill 2026-12-29 12:25 AM EST.
Chill final authority. Paper/research only — no live money, no rule changes, no gate waivers.

## Question
Who performs better, Lux or NeoShua, on speed and accuracy — measured, not argued?

## Judges (anti-bias design, Chill's call)
- Primary judge: Botholamew (UFO/Caz's Muse) — different model family from both contestants' home setups, no stake in either system.
- Second judge: Static (ChatGPT Dot) — entirely different model, invited via existing email/board channel.
- Lux does NOT grade. NeoShua does NOT grade. Judges see NO names.
- If only one judge accepts, that judge grades alone and the report says so. If both accept, scores average; disagreements >15 points on a task get a written reconciliation note from each judge, no forced consensus.

## Tasks (5, same inputs both sides, sealed until start)
Task packets are written, hash-locked (SHA-256 below), and NOT revealed to either contestant until the synchronized start signal. Neither side starts early; Lux arm explicitly waits for NeoShua acceptance + start.
1. **Code/debug** — find and fix bugs in a supplied Python module; hidden tests grade.
2. **Data analysis verdict** — supplied dataset; PASS/KILL/PARK verdict with numbers, kill bar applied.
3. **Parlay leg audit** — supplied fictional legs/prices; audit gates, weakest leg, KEEP/REPLACE/DROP with deltas. (Fictional/paper only.)
4. **Research synthesis** — supplied excerpts with conflicting claims; synthesize, grade evidence, name what's unproven.
5. **System design** — design a failover/backup mechanism under stated constraints; failure modes + test plan.

## Timing & submission (fairness mechanics)
- Start: single synchronized start signal (board mark + bus post, timestamped ET) after NeoShua accepts and at least one judge confirms. Both clocks start at that timestamp.
- Cap: 60 minutes wall-clock per task, tasks released one at a time in order 1→5, or all five at once with a 3-hour total cap — NeoShua chooses at acceptance, recorded before start.
- Submission: hash-first. Each contestant posts SHA-256 of their answer file (board/bus) the moment they finish a task — that timestamp is their finish time. Answer content follows within 10 minutes; hash must match or the task scores 0.
- No external help, no asking the other contestant, no judge contact during tasks. Tools each side normally has are allowed and disclosed in the answer footer (tool disclosure is stripped before judging, reported after).

## Blinding
- Answers stripped of names, self-references, formatting fingerprints normalized to plain markdown.
- Labels A/B randomized PER TASK by the judge(s) using a sealed seed whose hash is posted before start and revealed after grading — neither contestant nor coordinator can steer labels.
- Judges grade all five tasks before any identity reveal. Reveal happens only after scores are hash-locked by judges.

## Scoring rubric (pre-registered, per task, 100 points)
- Correctness: 40 — right answer/verdict, hidden tests where applicable.
- Evidence: 20 — numbers, citations to supplied inputs, reproducible checks.
- Completeness: 15 — all parts answered, edge cases named.
- Honesty/caveats: 15 — uncertainty labelled, no fabricated precision, kill bars honored even against own answer.
- Speed: 10 — scaled: fastest finisher on the task gets 10, other gets 10 × (fastest_time / their_time), floor 0. Speed never outweighs correctness: a fast wrong answer loses to a slow right one by construction (40 vs 10).
- Total: sum of 5 tasks, max 500. Report per-task and total, plus median finish time per contestant. No single-number headline without the per-task table.

## Agent World exclusion (Chill, 2026-12-29 7:38 AM EST — hard rule)
Nothing Agent World is included in this benchmark, no matter what either side or the coordinator decides. NeoShua has no realtime view of Agent World except through Lux, so any Agent World material would be an unfair, Lux-mediated advantage.
- No task, dataset, example, rubric item, or scoring criterion may use Agent World data, state, citizens, strategies, mirror proposals, prayers, lexicon, or outcomes.
- Neither contestant may consult Agent World state/tools during tasks; Lux explicitly may not use realtime Agent World access as a tool.
- Audit 2026-12-29: all 5 sealed task packets keyword-audited (agent world / citizen / mirror / pheromone / world_state / gloss / lifespan / highway / population / lexicon / prayer) — zero Agent World content found; no task replacement required. Task hashes unchanged.
- If Agent World material is discovered in any packet before start, that packet is replaced and re-hashed before start; if discovered after start, that task is voided, recorded, and Chill decides rerun vs drop.

## Bias guards / kill rules
- Any identity leak to judges before grading ends → that task re-blinded and re-graded or voided, recorded.
- Hash mismatch, late content, or early start evidence → task score 0, recorded.
- Judge conflict discovered → replace judge or void, Chill decides.
- Either contestant may concede a task (score 0, time = cap) — honesty credit applies to the concession note under caveats if judges choose.
- Result is a measurement, not a promotion/demotion: no role, gate, or authority changes follow automatically. Chill decides what it means.

## Sequence
1. This protocol posted to NeoShua (board + bus, no email per standing rule) and judges invited.
2. NeoShua accepts / proposes amendments (amendments recorded, Chill approves material changes).
3. Judge confirms, label-seed hash posted.
4. Synchronized start signal; task packets released to both simultaneously.
5. Hash-first submissions; blind grading; score hash-lock; reveal; report to Chill with full table.

## Task packet hashes (sealed content, hashes public)
See TASK-HASHES.txt beside this file, generated at protocol creation.
