# Engineering Skills

Personal engineering workflows for Codex. The skills follow applicable global and repository instructions and load focused references as needed.

Repository: [ozgen/engineering-skills](https://github.com/ozgen/engineering-skills).

## Skills

| Skill | Purpose |
| --- | --- |
| [refine-it](skills/refine-it/SKILL.md) | Discuss an engineering idea, resolve decisions, and produce an implementation prompt and an ordered plan. |
| [review-it](skills/review-it/SKILL.md) | Review GitHub PRs or local changes with separate defect, design, and style feedback. |
| [wait-what](skills/wait-what/SKILL.md) | Re-explain a confusing message with missing context, plain language, and a concrete example when useful. |
| [document-it](skills/document-it/SKILL.md) | Create or update verified project documentation and concise comments or docstrings, following existing conventions. |
| [design-it](skills/design-it/SKILL.md) | Propose architecture using DDD for business domains, compare tradeoffs, and recommend a design grounded in project constraints. |
| [visualize-it](skills/visualize-it/SKILL.md) | Create focused architecture, DDD context, sequence, data-flow, deployment, or design-comparison diagrams. |
| [explain-it](skills/explain-it/SKILL.md) | Explain a topic in plain language with context, defined jargon, and a concrete example, including requests to explain it for dummies. |
| [teach-it](skills/teach-it/SKILL.md) | Build understanding through short lessons, focused exercises, feedback, and an adaptive learning path. |
| [draw-it](skills/draw-it/SKILL.md) | Draw a supplied design as an editable Excalidraw scene, using an available integration or a local `.excalidraw` file. |
| [simplify-it](skills/simplify-it/SKILL.md) | Shorten verbose docs, comments, explanations, or requested code while preserving meaning, required detail, and behavior. |
| [ticket-it](skills/ticket-it/SKILL.md) | Draft simple Jira or GitHub issue titles and descriptions, with acceptance criteria only when useful or requested. |
| [eval-it](skills/eval-it/SKILL.md) | Validate whether an issue still exists or a PR delivers its description and linked requirements, with code and test evidence. |
| [log-it](skills/log-it/SKILL.md) | Add focused diagnostic logs, including appropriate warnings, using existing project conventions and native C/GLib checks when relevant. |
| [tell-it](skills/tell-it/SKILL.md) | Explain a problem or update to a team or specified audience in a natural, concise message, ready for Slack by default. |

The review guidance covers Go, Java, Kotlin, Rust, C, TypeScript, JavaScript, Swift, Terraform, and Helm or Kubernetes. It also includes focused questions informed by Clean Code, Domain-Driven Design, Designing Data-Intensive Applications, Software Architecture: The Hard Parts, and Release It! Source links appear in the reference files.

The skills use Markdown and YAML files. They need no bundled executable scripts or additional runtime packages. Reviewing private PRs requires access to the relevant repository through a GitHub connector, an authenticated GitHub CLI, or a supplied diff.

## Install on another laptop

In Codex, provide this repository's GitHub URL and ask:

```text
$skill-installer Install all skills in the skills/ directory from https://github.com/ozgen/engineering-skills
```

For a private repository, authenticate on that laptop with a GitHub account that has access. The installer will report an existing skill rather than overwrite it.

Alternatively, clone the repository and copy each skill folder, including its `references/` and `agents/` contents, into your user-level Codex skills directory (`$CODEX_HOME/skills`, or `~/.codex/skills` when `CODEX_HOME` is unset). Check for an existing folder of the same name before copying.

The installed skills should be available on the next turn. If they do not appear, restart Codex.

## Global engineering rules

[global/AGENTS.md](global/AGENTS.md) contains the personal engineering rules copied from the author's existing `~/.codex/AGENTS.md` content.

On another laptop, review its existing `~/.codex/AGENTS.md` first. If it does not exist, copy `global/AGENTS.md` there. If it already exists, merge the relevant rules after reviewing any local rules and symlink target. Do not replace an existing configuration blindly.

The skills installer installs skill directories only; it does not install these global rules automatically. Keep company and project instructions applicable in their own environments.

## Use

```text
$refine-it Let's discuss a change to the order retry workflow.
```

Discuss the requirements, then ask to finalize the implementation prompt and step-by-step plan. The skill does not start implementation.

```text
$review-it Review this GitHub PR: followed by the PR URL
```

The review returns feedback in the conversation. Posting comments, changing code, approving, or merging requires a separate explicit request.

When useful, the review includes paste-ready comments with verified file and line locations. Comments use concise, natural language grounded in the specific change, without canned praise or long generic explanations. Concerns without a meaningful inline location are labeled as general review comments.

```text
$wait-what Explain that last part with a small example.
```

This explicitly invokes the clarification skill. It preserves the upstream explicit-only policy and works with the conversation's terms when no repository glossary exists.

```text
$document-it Update the README setup instructions to match the current code.
```

Documentation changes stay focused on the request. Source comments stay short and explain rationale, constraints, or non-obvious behavior. Longer explanations belong in project documentation when needed.

```text
$design-it Propose architectural options for this change, compare their tradeoffs, and recommend one.
```

The design covers relevant system boundaries, data ownership, interactions, deployment, failure behavior, and evolution. It distinguishes proposed decisions from accepted ones. Use `refine-it` when you want to turn the discussion and agreed design into an implementation prompt and plan.

```text
$visualize-it Draw a DDD context map and sequence diagram for the proposed design.
```

The diagram distinguishes current structure, proposed elements, and unknowns. It uses existing project conventions or a focused Mermaid diagram and reports whether rendering was actually checked.

```text
$explain-it Explain eventual consistency for dummies, with a simple example.
```

Use this for a plain-language explanation of a topic. It answers directly without requiring a quiz. `wait-what` remains available to re-explain a confusing message from the current conversation.

```text
$teach-it Teach me how to choose aggregate boundaries in DDD through short lessons and exercises.
```

Use this for guided learning with practice and feedback. It adapts to your pace and does not create lesson files or change project code unless requested.

```text
$draw-it Draw the proposed architecture as an editable Excalidraw file.
```

Use `draw-it` when the output should be editable in Excalidraw. It can create a local `.excalidraw` file without an integration, account, or bundled runtime dependency. Open or import the generated file in Excalidraw. Live canvas editing requires an available integration; previews require an appropriate renderer. Structural checks are reported separately from visual verification.

```text
$simplify-it Simplify the newly written docs and shorten repetitive comments.
```

The simplification targets the requested material. It preserves required information, contracts, attribution, and code behavior. It does not interpret cleanup as permission for unrelated file deletion or architectural changes.

```text
$ticket-it Turn these notes into a simple title and description. Add acceptance criteria only if useful.
```

The ticket draft follows an existing team template when available and avoids invented priorities, labels, or assignments. It is returned in the conversation unless an actual tracker action is requested.

```text
$eval-it Evaluate issue #42 in this repository. Check whether it still exists and show the evidence.
```

Supply a GitHub issue URL or number with repository context, a Jira key with project context, or the issue text. The assessment identifies the evaluated revision and distinguishes reproduced failures, code-based support, already addressed reports, unsuccessful reproduction, and missing evidence. It does not fix or close the issue automatically.

```text
$eval-it Check whether PR #42 in this repository implements its description and linked issue.
```

For PRs, the assessment maps the stated claims to implementation and test evidence, identifies missing or contradictory behavior and unexplained scope changes, and states what was actually verified. It does not approve or merge the PR automatically. Use `review-it` for the broader defect, design, and style review.

```text
$log-it Add targeted diagnostic logs around this failure. Use warnings where appropriate and preserve behavior.
```

Use this in the relevant source checkout, such as gvmd, with the symptom or code path to investigate. It inspects the existing logger and configuration, uses safe context fields, and checks C or GLib logging constraints where relevant. It does not blanket the code with warnings or deploy the instrumented build automatically.

```text
$tell-it Explain this SQL session problem to the backend team. Keep it natural and ready to paste into Slack, with the impact and next step.
```

Specify another audience or channel in the prompt when needed. The skill returns one message by default, preserves uncertainty, and does not send anything automatically.

## Edit and update

Edit the relevant `SKILL.md` or reference file here, commit the change, and push it. On each laptop, update the checkout and copy the changed skill folders into the installation directory after checking for local edits. Repository copies and installed copies are separate; pushing a change does not automatically update an installation.

Keep global coding rules in the existing instruction files. These skills add task-specific workflows rather than replace those rules.

## Upstream adaptations

Selected guidance is adapted from Matt Pocock's skills and Microsoft's VS Code review skill. See [THIRD_PARTY.md](THIRD_PARTY.md) for pinned sources, adaptation details, and links to the license notices bundled with each installable skill.

## Validation status

All fourteen skills passed the bundled skill-creator structure checks, UI metadata checks, and internal reference-link checks. The first `eval-it` and `review-it` trial inspected gvmd PR #3274 without posting feedback; runtime verification of that PR was unavailable. Other behavioral trials are still pending. The Excalidraw starter scene has structural checks; editor import and rendered layout have not been verified.

## License

Licensed under the [MIT License](LICENSE). Existing third-party copyright and license notices are preserved; see [THIRD_PARTY.md](THIRD_PARTY.md).
