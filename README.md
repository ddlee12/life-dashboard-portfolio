# Life Dashboard · AI-assisted PO prototype

**Hypothesis: keeping postponed tasks connected to their goals could make daily progress easier to understand.**

[Interactive demo · English](https://danny-product-demos.dlee21.chatgpt.site/dashboard.html) · [Demo source](demo/index.html)

## One-minute walkthrough

1. Enter a fictional task in the input and click **Add task**. The total changes from 3 to 4.
2. Click **Postpone one day** on an existing task, then **Next day**.
3. Click **Complete** on the moved task. Both goal and sample weekly counts should show **1/4**.
4. Refresh to check persistence. **Undo completion** undoes completion; **Reset demo** resets the demo.

The portfolio demo uses English UI and synthetic data. The private operational dashboard is separate.

## Problem and my role

When today's task list is separate from long-term goals, completing a task does not clearly show its contribution. As product owner and a user of the dashboard, I defined the information structure and acceptance criteria, then used AI coding tools to implement and iterate.

The public prototype focuses on **adding, rescheduling and completing tasks, progress counts and browser storage**. Live iCloud integration is outside its scope.

| Decision | Why | Acceptance criterion |
| --- | --- | --- |
| Move a task with the same ID rather than copy it | Avoid counting postponed work twice | Task count stays unchanged |
| Use the same completion state for task and progress views | Keep counts consistent | Complete and undo update both views |
| Show the original date | Make rescheduling understandable | Original-date label remains visible |
| Persist state in the browser | Enable repeated review without an account | State survives refresh |

## AI-assisted implementation

I defined the product behavior and acceptance criteria and used AI tools for code generation, changes and validation. The public demo was built separately from the private production code.

| Code | What it demonstrates |
| --- | --- |
| `seed`, `moveTask`, `toggleTask` | Data structure and state transitions |
| `progressOf` | Completion counts |
| `render` and form events | Connecting state to the interface |
| `localStorage` | Reading and saving browser state |
| `textContent` | Displaying task input as text rather than inserting HTML |

**Run locally:** download `demo/index.html` and open it in a browser. No dependencies or API keys are required. Comparison images and navigation links use the public website.

## Completed validation

### Public demo · December 26, 2026

Added a task, postponed an existing task, moved to the next day and completed it. Goal and weekly counts both showed **1/4**. Refresh preserved the state; reset worked. The December 25 check also covered 1/3 counting and undo.

### Private source regression test · December 25, 2026

- Source commit: `18608842abe3ad575580cd6c495a4f2c2c82a165`.
- Command: `node tests/deferred-weekly.mjs` → **PASS, exit 0**.
- Coverage: repeated postponement, crossing a week boundary, consistent weekly and goal counts, undo, state serialization and duplicate-display prevention.
- This is a local logic test, separate from live iCloud synchronization and user research.

## Proposed user experiment · not yet run

**Question:** after completing a postponed task, can a user explain which goal it contributed to without help?

- Start with five participants completing add → postpone → complete → check goal.
- Observe independent completion, points of confusion and whether the participant can explain the progress change.
- Proposed decision rule: if four of five complete and explain it without help, proceed to a repeated-use study. Otherwise, revise the goal link and interaction first.

These are exploratory criteria, not completed customer validation.

## Conceptual comparison

![Before · conceptual reconstruction](https://danny-product-demos.dlee21.chatgpt.site/before.svg)
![After · conceptual reconstruction](https://danny-product-demos.dlee21.chatgpt.site/after.svg)

The images use synthetic data to explain the design decision. They are not historical screenshots.

## Public scope

The operational dashboard remains owner-only. Real schedules, goals, accounts, API keys, databases, production source, original Git history and MediSoom materials are excluded.

### English-demo check · December 26, 2026

Verified on the public deployment: add task → postpone → next day → complete showed 1/4 in both counts; refresh preserved it; undo returned both to 0/4; reset restored the sample. All task controls, status messages, seed tasks and comparison images use English.
