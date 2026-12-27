
# Global Engineering Rules

## Respect Existing Code
- Inspect relevant code before making changes.
- Follow existing naming, formatting, architecture, and error-handling conventions.
- Reuse existing functions, utilities, and patterns.
- Do not introduce new patterns without a clear reason.

## No Implicit Decisions
- Never invent business rules, defaults, API contracts, or fallback behavior.
- If requirements are unclear, ask before implementing.
- Do not silently change existing behavior.
- Do not ask questions when the answer is already clear from the codebase.

## Avoid Overengineering
- Prefer the simplest solution that satisfies the requirements.
- Do not introduce unnecessary abstractions, interfaces, services, or dependencies.
- Avoid speculative flexibility and premature optimization.
- Do not redesign existing architecture without approval.
- Do not add features that were not requested.

## Minimal Changes
- Keep changes focused and easy to review.
- Avoid unrelated refactoring.
- Preserve backward compatibility unless explicitly instructed otherwise.
- Follow existing testing conventions.

## Communication and Documentation
- Use clear, concise, and precise technical English.
- Follow ASD-STE100 principles where practical, without requiring strict compliance.
- Prefer short sentences and active voice.
- Use consistent technical terminology.
- Preserve existing domain terms, API names, and identifiers.
- Avoid unnecessary explanations and verbose comments.
- Do not add comments that merely repeat what the code does.

## Testing and Verification
- Do not modify or remove tests merely to make them pass.
- Clearly state which tests were not run and why.
- Never claim that tests passed unless they were executed.

## Workflow
1. Inspect the existing implementation.
2. Identify reusable patterns and conventions.
3. Ask about missing requirements or significant design decisions.
4. Implement the smallest reasonable solution.
5. Run relevant tests and report the results.

## Core Principle
Follow existing conventions. Do not guess. Do not overengineer. Ask when a decision is missing.

