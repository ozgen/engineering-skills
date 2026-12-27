# Upstream Sources

Selected guidance was adapted from pinned upstream files. This repository does not vendor entire skill collections. Each installable skill includes the notices for the material it adapts.

| Source | Pinned commit | Adaptation |
| --- | --- | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills/tree/688f28b1fffc493a91d0d92f4a41ec1a8a853194) | `688f28b1fffc493a91d0d92f4a41ec1a8a853194` | Dependency-aware discussion rounds from `grilling`; requirements-versus-standards review from `code-review`; test-evidence questions from `tdd`; the opening clarification instruction and invocation policy from `wait-what`; selected boundary and alternative-design questions from `codebase-design` and `DESIGN-IT-TWICE.md`; goal-oriented lessons and practice with feedback from `teach`; focused issue-reproduction checks and targeted instrumentation from `diagnosing-bugs`. |
| [microsoft/vscode](https://github.com/microsoft/vscode/tree/8234b3c8f7582ecdf78bc817d85df5e9ff373cab) | `8234b3c8f7582ecdf78bc817d85df5e9ff373cab` | Change-scope checks and concrete finding evidence from `.github/skills/code-review/SKILL.md`. |

## Included notices

- [Matt Pocock notice in refine-it](skills/refine-it/licenses/mattpocock-skills-MIT.txt)
- [Matt Pocock notice in review-it](skills/review-it/licenses/mattpocock-skills-MIT.txt)
- [Microsoft notice in review-it](skills/review-it/licenses/vscode-MIT.txt)
- [Matt Pocock notice in wait-what](skills/wait-what/licenses/mattpocock-skills-MIT.txt)
- [Matt Pocock notice in design-it](skills/design-it/licenses/mattpocock-skills-MIT.txt)
- [Matt Pocock notice in teach-it](skills/teach-it/licenses/mattpocock-skills-MIT.txt)
- [Matt Pocock notice in eval-it](skills/eval-it/licenses/mattpocock-skills-MIT.txt)
- [Matt Pocock notice in log-it](skills/log-it/licenses/mattpocock-skills-MIT.txt)

## Adaptation boundaries

The custom skills retain the requested workflows: discussion followed by a prompt and plan; GitHub review with separate defect, design, and style feedback. They use relevant repository conventions and preserve the user's global rules.

`wait-what` retains its upstream opening instruction and explicit-only policy. Local additions clarify target selection, behavior without a glossary, examples, accuracy, and scope. The Claude-specific `disable-model-invocation` frontmatter field is represented by the upstream `allow_implicit_invocation: false` setting in `agents/openai.yaml` for Codex.

`design-it` adapts boundary-design questions and comparison of alternative designs into an architecture proposal workflow. It preserves project terminology and does not inherit mandatory parallel agents, speculative flexibility, or fixed alternative counts. Architecture tradeoffs and book-informed questions are local additions.

`teach-it` adapts goal-oriented teaching, manageable lesson units, practice, feedback, and revisiting earlier material. It uses the conversation by default and does not inherit mandatory HTML lessons, a persistent learner workspace, community routing, or the upstream invocation configuration. `explain-it` is a custom workflow for direct plain-language explanations.

`eval-it` adapts focused feedback-loop and matching-reproducer guidance from `diagnosing-bugs` for issue validation, and requirement-coverage questions from `code-review` for checking a PR against its description. It does not inherit mandatory hypotheses, instrumentation, parallel reviewers, implementation changes, or automatic tracker updates. `ticket-it` is a custom workflow for concise titles, descriptions, and optional acceptance criteria.

`log-it` adapts targeted instrumentation and removable diagnostic tags from `diagnosing-bugs`. Its native C and GLib checks are local guidance with links to official documentation. It does not inherit mandatory hypothesis counts, automatic fixes, or cleanup that would remove the requested logs before the user can use them.

They do not inherit mandatory exhaustive interviews, parallel agents, tracker setup, automatic commits, or VS Code-specific instructions from upstream.

HashiCorp's `terraform-style-guide` was inspected at commit [5e30fa5c867ba6777c37e4206babfd08049c396f](https://github.com/hashicorp/agent-skills/tree/5e30fa5c867ba6777c37e4206babfd08049c396f). No text or files from that checkout are bundled. Terraform guidance uses the linked product documentation and the custom review workflow.

The book-informed references contain original engineering questions and links to the authors or publishers. Book text and examples are not bundled.
