# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `preventive_service_policy_lab/server.py` | PM-01 | Loopback entry point and static resource allowlist. |
| `preventive_service_policy_lab/scenario.py` | PM-01 | Define model chances, ages and costs. |
| `preventive_service_policy_lab/model.py` | PM-02 | Build the state transition model. |
| `preventive_service_policy_lab/policy.py` | PM-03 | Solve the exact policy table. |
| `preventive_service_policy_lab/oracle.py` | PM-04 | Compare a separate policy tree. |
| `preventive_service_policy_lab/browser.py` | PM-05 | Build scenario and decision views. |
| `preventive_service_policy_lab/verification.py` | PM-06 | Connect offline policy replay. |

The input module freezes data shapes used by the engine. The reference code in tests reads those shapes and computes expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
