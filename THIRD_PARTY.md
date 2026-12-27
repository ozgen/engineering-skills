# Upstream Sources

Selected guidance was adapted from pinned upstream files. This repository does not vendor entire skill collections. Each installable skill includes the notices for the material it adapts.

| Source | Pinned commit | Adaptation |
| --- | --- | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills/tree/688f28b1fffc493a91d0d92f4a41ec1a8a853194) | `688f28b1fffc493a91d0d92f4a41ec1a8a853194` | Dependency-aware discussion rounds from `grilling`; requirements-versus-standards review from `code-review`; test-evidence questions from `tdd`. |
| [microsoft/vscode](https://github.com/microsoft/vscode/tree/8234b3c8f7582ecdf78bc817d85df5e9ff373cab) | `8234b3c8f7582ecdf78bc817d85df5e9ff373cab` | Change-scope checks and concrete finding evidence from `.github/skills/code-review/SKILL.md`. |

## Included notices

- [Matt Pocock notice in idea-to-prompt](skills/idea-to-prompt/licenses/mattpocock-skills-MIT.txt)
- [Matt Pocock notice in review-pr](skills/review-pr/licenses/mattpocock-skills-MIT.txt)
- [Microsoft notice in review-pr](skills/review-pr/licenses/vscode-MIT.txt)

## Adaptation boundaries

The custom skills retain the requested workflows: discussion followed by a prompt and plan; GitHub review with separate defect, design, and style feedback. They use relevant repository conventions and preserve the user's global rules.

They do not inherit mandatory exhaustive interviews, parallel agents, tracker setup, automatic commits, or VS Code-specific instructions from upstream.

HashiCorp's `terraform-style-guide` was inspected at commit [5e30fa5c867ba6777c37e4206babfd08049c396f](https://github.com/hashicorp/agent-skills/tree/5e30fa5c867ba6777c37e4206babfd08049c396f). No text or files from that checkout are bundled. Terraform guidance uses the linked product documentation and the custom review workflow.

The book-informed references contain original engineering questions and links to the authors or publishers. Book text and examples are not bundled.
