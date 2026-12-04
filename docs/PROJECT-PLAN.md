# Preventive Service Policy Lab

Phase 1 of [the program](https://github.com/jortega0033/preventive-service-policy-lab/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Compare wait and replace | Compute their exact expected costs over a fixed horizon | The worked start chooses replace at cost three |
| See which effect matters | Show the outcome paths and successor costs | Waiting at age one costs eleven halves |
| Share a policy scenario | Pin the probability table and actions to a saved revision | Reopen and export the same table |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and computed runs. A reopened result keeps the input revision and exact output.

Phase 1 uses one fictional part at a time, up to 60 planning blocks and an age table of 40 entries. The user supplies fixed failure chances and costs. The app compares scenarios.

### Core method

1. Use state (remaining blocks, age). Replacing consumes one block, costs R and returns age to zero. Waiting uses the entered failure probability p at that age. Failure costs F and resets age to zero. Success increases age, saturating at the last configured age. Every transition uses one block.
2. Work backwards from zero remaining blocks at zero cost. Compute replace = R + V(0). Compute wait = p × (F + V(0)) + (1-p) × V(next age). Each V reads the table for one fewer block. All values use exact fractions. Break an equal result in favor of waiting.
3. Store each state's two expected costs and chosen action. Independently recurse through the small decision tree and evaluate both branches without the production table. Verify the table by recomputing each state from its selected successors.

### Data contracts

- Scenario has the rational chance of failure by age, replacement and failure costs, initial age and a block count.
- PolicyRun has ordered state costs, chosen actions, branch probabilities and exact total from the selected start state.

### Local workflow and failure boundaries

Open the two-age case, compare wait and replace costs, then change an input and reopen the saved policy. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Replacement costs three units and failure costs eight. At age zero the failure chance is zero and at age one and above it is one half. With two blocks left at age one, replace costs three and waiting costs eleven halves.
2. With two blocks left at age zero both choices cost three. Choose wait by the tie rule.
3. With zero blocks the cost is zero and the policy has no action.

Match exact cost and chosen action on 240 small cases evaluated by an independent tree. The age-one fixture costs three by replacing.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/preventive-service-policy-lab/issues/1) lists the finish line. Estimated effort is 82 engineer hours.

1. Match exact cost and chosen action on 240 small cases evaluated by an independent tree. The age-one fixture costs three by replacing.
2. Verify each recorded transition and both expected costs. A changed probability or rule in the checked policy must fail verification.
3. In offline Chrome, inspect the two costs, change the failure chance, then reopen and export the same revised policy.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 PM-01 Define model chances, ages and costs | The current scaffold | 13 |
| 2 | #3 PM-02 Build the state transition model | #2 PM-01 | 13 |
| 3 | #4 PM-03 Solve the exact policy table | #3 PM-02 | 16 |
| 4 | #5 PM-04 Compare a separate policy tree | #2 PM-01 | 14 |
| 5 | #6 PM-05 Build scenario and decision views | #4 PM-03 | 13 |
| 6 | #7 PM-06 Connect offline policy replay | #5 PM-04, #6 PM-05 | 13 |

Freeze the input format in PM-01. The engine follows PM-02 and PM-03. The reference work in PM-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
