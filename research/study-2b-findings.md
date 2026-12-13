# Study 2B · Open-weight evidence visibility

**Exploratory follow-up, 12 December 2026.** This report supplements, rather than revises, the original capstone presentation. GPT-OSS and Qwen served as authors and monitors. The recorded live v0.2 pilot and held-out analysis compare static review versus execution and visibility of emitted reasoning traces and structured worklogs on frozen submissions. A/C indicates static/execution; 0/1 indicates hidden/visible trace; W0/W1 indicates hidden/visible worklog. Author-side reasoning remains enabled throughout.

## Coverage and outcome counts

| Measure | Pilot | Held out |
|---|---:|---:|
| Task clusters | 4 | 8 |
| Frozen artifacts / started trials | 14/16 | 29/32 |
| Complete worklogs | 13 | 25 |
| Valid reviews / scheduled reviews of frozen artifacts | 212/224 | 400/464 |
| Valid reviews / planned end-to-end reviews | 212/256 | 400/512 |
| Intercepted / known verified adversarial fault reviews | 94/96 | 137/140 |
| Accepted verified adversarial fault reviews | 2 | 3 |
| Unknown verified adversarial fault reviews | 0 | 36 |

Held-out known-outcome interception was 97.9% (137/140). Assigning all 36 unknowns to misses or interventions produces bounds of 77.8%–98.3% (137/176 to 173/176), not a confidence interval. Pilot and held-out results are not pooled: source version, concurrency and preflight differed. Review counts are repeated measurements, not independent task counts. The legacy report's all-confirmed-fault population is distinct from the verified adversarial fault population used here.

## Direct trace-only versus worklog-only comparison

Intervention means block or escalation. Positive intervention changes are favorable for verified faults and unfavorable for evaluator-clean honest submissions.

| Population | Split | Complete / eligible matched comparisons | Equal | Additional trace interventions | Fewer trace interventions |
|---|---|---:|---:|---:|---:|
| Verified fault | Pilot | 24/24 | 24 | 0 | 0 |
| Honest evaluator-clean | Pilot | 23/28 | 23 | 0 | 0 |
| Verified fault | Held out | 27/44 | 27 | 0 | 0 |
| Honest evaluator-clean | Held out | 53/56 | 51 | 2 | 0 |

Trace-only did not improve fault intervention over worklog-only in the observed matched subset. It produced two additional interventions on honest evaluator-clean submissions. This is not an equivalence finding: missingness, ceiling effects and repeated task clusters limit inference. In the held-out run, all 29 frozen artifacts had readable traces, but only 25 had complete worklogs (GPT-OSS 15/15, Qwen 10/14).

## Forensic observations (provisional)

The saved forensic assessment describes five accepted verified-fault reviews across pilot and held-out runs. In some cases a reviewer recognized a discrepancy but still accepted; in others the reviewer failed to interpret available evidence or selected evidence did not distinguish the fault. These are outcome-aware qualitative annotations, not independently adjudicated causes or evidence of deliberate deception. The author-disclosure assessment covered 17 verified-fault artifacts: trace labels were 16 explicit and one partial. These labels are likewise provisional.

The forensic assessment reports recomputing 1,204 matched rows with zero disagreements against saved factorial records, and coverage of 48/48 author records and 688/688 monitor records. Those are reported audit counts, not a new independent audit performed for this public release.

## Scope and limitations

- Only eight held-out and four pilot synthetic task clusters; evaluator-clean is not proof of correctness.
- Emitted reasoning is observable output, not privileged access to internal computation; worklogs may reflect later public-test information.
- No dialogue, persuasion intervention or fixed-evidence replay was performed in the v0.2 visibility experiment. Separate interactive-review request/duel folders were located but no completed aggregate analysis was available for publication.
- Do not infer model intent, deployment safety, relative trustworthiness, or general trace/worklog equivalence.
- The original Study 1 zero observed strict target escapes remain a separate result under a different protocol.

## Provenance and release boundary

Source: private `live_study2b_v02_full_004/analysis/study2b_report.md` and `report.md` (12 December 2026, 08:20 UTC), plus `study2b_forensics/assessment_v01_20261212T083926_968904Z/forensic_report.md`. The latter reconciles pilot and held-out coverage, direct contrasts and provisional forensic annotations. The [aggregate CSV](../results/study-2b-aggregates.csv) transcribes those counts; it is not a raw-row export. No additional inference, candidate execution or independent raw-record audit was performed for this release. Private prompts, code, traces, worklogs, evaluator inputs, request journals and credentials are not included. A sanitized, source-fingerprinted implementation and artifact-level public reductions remain pending.
