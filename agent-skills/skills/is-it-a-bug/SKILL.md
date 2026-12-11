---
name: is-it-a-bug
description: Apply before reporting a bug, flagging a code review finding, triaging review feedback, or proposing a defensive fix. Filters out theoretical false positives by requiring a feasible real-world trigger and a meaningful gap between actual and expected behaviour.
---

# Is it a bug?

A bug you can imagine in isolation is not a bug until a real caller can hit it and feel the difference.

Before reporting a bug, raising a review finding, or implementing a fix, walk it through these four steps in order. If any step fails, drop the finding—do not report it and do not add defensive code "just in case."

## 1. Name the exact conditions

State the specific inputs, state, and timing required for the failure to occur.

Vague hand-waving ("if X is null", "under concurrency", "if a race happens") does not pass. Name the exact values and sequence of events that reach the bad path.

## 2. Trace a real trigger

Show what real user actions, API calls, persisted data, or runtime events can feasibly produce those conditions from an actual entry point.

Check the real call paths, types, validation, locks, and lifecycle guarantees already in place. A local function lacking a guard is not a bug if every real caller already prevents the bad state, or if hitting it requires impossible timing or breaking an explicit internal contract. If no realistic sequence of user actions, API calls, or runtime events can produce those conditions, stop.

## 3. Compare actual vs. expected behaviour

Assuming the trigger runs, trace what happens today—including how callers, retries, or error handlers respond—and put it next to what the user or API caller would expect instead.

Verify the downstream behaviour in the code rather than guessing it.

## 4. Judge whether the gap matters

Only spend time reporting or fixing the issue if the difference between actual and expected behaviour has real impact: wrong results, data loss or corruption, broken contracts, security or auth bypasses, stuck states, or visible user-facing failure.

Low-frequency triggers still count when the path is genuinely reachable and the impact is severe (such as corruption or a security hole). Minor differences on contrived inputs, slightly different error text, or clean failures on bad input usually do not warrant a change.

## Verdict

- **Drop it** if you cannot trace a feasible trigger from a real entry point, or if the difference in behaviour does not meaningfully matter.
- **Keep it** only when all four steps hold. When reporting or fixing it, state the trigger, actual behaviour, and expected behaviour plainly. If you are unsure whether a precondition is reachable, check the code instead of reporting a guess as a bug.
