# Ruste Labs

An inbox for experimental skills. These skills may need additional real-world testing and review before promotion to a stable plugin.

## Installation

Register the Ruste marketplace using the [marketplace setup guide](../../README.md#getting-started), then install `ruste-labs@ruste`:

```bash
# GitHub Copilot CLI
copilot plugin install ruste-labs@ruste

# OpenAI Codex CLI
codex plugin add ruste-labs@ruste

# Claude Code CLI
claude plugin install ruste-labs@ruste
```

## Skills

| Skill | Purpose | Client configuration |
|---|---|---|
| [`fact-check`](./skills/fact-check/SKILL.md) | Assess externally verifiable claims against available evidence. | [OpenAI policy](./skills/fact-check/agents/openai.yaml) |
| [`maintain-okf-wiki`](./skills/maintain-okf-wiki/SKILL.md) | Retrieve, onboard, and maintain repository-local OKF knowledge. | [OpenAI interface](./skills/maintain-okf-wiki/agents/openai.yaml) |
| [`my-local-backlog`](./skills/my-local-backlog/SKILL.md) | Capture, find, resume, and close personal backlog items in a Git checkout. | Uses the shared skill instructions. |

See the [plugin manifest](./.claude-plugin/plugin.json) for plugin metadata.

## Usage

Invoke a skill explicitly with `/skill-name` in GitHub Copilot CLI, `$skill-name` in OpenAI Codex CLI, or `/ruste-labs:skill-name` in Claude Code:

```text
$fact-check Check these claims: ...
$maintain-okf-wiki onboard analyze
/ruste-labs:fact-check Check these claims: ...
/ruste-labs:maintain-okf-wiki onboard analyze
```

`fact-check` does not guarantee that a claim is true or complete. Its conclusions depend on available evidence and live research access. `maintain-okf-wiki` requires approval before changing repository knowledge.

`maintain-okf-wiki` prefers indexes for retrieval and creates indexed bundles when initialization is approved. Existing OKF bundles may omit root or area indexes: the skill uses concept frontmatter and targeted body inspection to build navigation in memory, preserving the bundle. Discovery stays within task-relevant documentation areas; ambiguous bundle roots are surfaced before deriving concept IDs or resolving bundle-root links.

### Personal local backlog

From a Git checkout, capture an item in Copilot and open the same checkout in Codex or Claude Code to continue.

```text
/my-local-backlog Capture a story to document the offline setup steps.
$my-local-backlog Find the offline setup story and summarize what would make it ready.
/ruste-labs:my-local-backlog Check whether the offline setup story meets its acceptance criteria.
```

The skill reads and writes Markdown in `inbox/backlog/` and requires Git. First capture may need write access to Git's local exclude file. A lookup can run with read access. Existing backlogs keep their item IDs, local protocol, index notes, and linked plans. The files stay on disk in that checkout, so another client needs access to the same working tree.

## Requirements and compatibility

The plugin supports GitHub Copilot CLI, OpenAI Codex CLI, and Claude Code CLI. It has no plugin-level environment variables, authentication requirements, or external services. Individual skills may require file access or live research to complete a request.

Treat every skill as experimental until it is promoted to a stable plugin.

## Migration

If you installed `experimental@ruste`, follow the [rename migration guide](../../README.md#migrating-renamed-plugins) to switch to `ruste-labs@ruste`.
