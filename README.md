# Preventive Service Policy Lab

Field service maintenance policy comparison. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8839/ in Chrome.

    python -m preventive_service_policy_lab serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline service policy optimizer from a finite-horizon probability model and exact expected cost through limited crews, linked machines and replayable policy comparisons. Write the dynamic program and independent policy reference.

**Score.** Count wrong actions and expected costs against exhaustive small policy trees. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Compare repair and replacement policies with exact expected costs. Match exact cost and chosen action on 240 small cases evaluated by an independent tree. The age-one fixture costs three by replacing. | 82 | [#1](https://github.com/jortega0033/preventive-service-policy-lab/issues/1) |
| 2 | Multiple part types. Sixty joint age-table cases match an exhaustive reference. | 85 | [#9](https://github.com/jortega0033/preventive-service-policy-lab/issues/9) |
| 3 | Limited service slots. Eighty small shared-crew policies match exhaustive costs. | 87 | [#10](https://github.com/jortega0033/preventive-service-policy-lab/issues/10) |
| 4 | Correlated outcomes. Fifty coupled fixture trees reproduce exact expected totals. | 88 | [#11](https://github.com/jortega0033/preventive-service-policy-lab/issues/11) |
| 5 | Policy checkpoint replay. One hundred checkpoints reproduce every suffix value. | 89 | [#12](https://github.com/jortega0033/preventive-service-policy-lab/issues/12) |
| 6 | Comparable fleet experiments. Thirty scenario batches export reproducible decisions and cost changes. | 90 | [#13](https://github.com/jortega0033/preventive-service-policy-lab/issues/13) |

Phase 1 is estimated at 82 engineer hours. The full program is estimated at 521 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/preventive-service-policy-lab/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
