---
name: implement-it
description: Implement a requested feature, bug fix, or agreed plan in an existing codebase with a small, idiomatic change and focused tests. Use for actual code changes. Exclude planning, review, and explanation alone.
---

# Implement It

## Establish scope

- Read applicable project instructions, check existing changes, and inspect the nearest similar implementation, callers and tests. Preserve unrelated work.
- Identify the observable outcome and what must stay unchanged. Use an existing plan if supplied. Resolve details from local conventions. Ask only when an unresolved choice materially changes behavior, compatibility or data safety. Never invent business rules.
- Follow the project's naming, formatting, control flow, error handling, module boundaries and test conventions. Prefer current project rules when examples disagree.

## Make the smallest clear change

- Fix the cause at the layer that owns the behavior. Prefer extending a nearby implementation over introducing a dependency, interface or framework. Add an abstraction only when the current problem justifies it.
- Optimize for a small, readable diff. Use precise names and straightforward branches. Explain non-obvious constraints in comments. Avoid unrelated cleanup, speculative options, clever compression and broad formatting changes.
- Validate external input at the boundary. Rely on established internal invariants. Handle plausible failures explicitly using existing error types. Preserve error context, release resources and prevent partial updates where relevant. Avoid redundant guards, swallowed errors, speculative retries and silent defaults.
- Preserve existing public contracts unless the request changes them. For example, keep a failed permissions lookup distinct from a successful empty result.

## Verify each behavior

- For a bug, reproduce it and add a failing regression test first when feasible. Confirm it fails for the expected reason, then fix and rerun it.
- For a feature, add or extend focused tests for the requested outcome and meaningful edge or failure cases. Assert visible behavior through the closest stable interface. Reuse fixtures and avoid unnecessary mocks.
- Reuse adequate coverage for behavior-preserving edits. Avoid redundant tests for cosmetic changes. If automated testing is impractical, run the best available check and explain the gap. Never weaken assertions to get a pass.
- Run relevant tests and project checks, expanding coverage for shared code or risky changes. Inspect the final diff for scope, consistency and unnecessary code. Correct issues introduced by the change.
- Report what changed, what passed, and any remaining uncertainty. Clearly distinguish checks run from suggested checks. Leave commits, publication and deployment to explicit instructions or the agreed workflow.
