---
name: writing-user-stories
description: Turn a feature request into a user story with acceptance scenarios, or refine an existing story when its scope or benefit is unclear.
---

# Writing user stories

When reviewing or adapting the story format, consult the [design rationale](references/design-rationale.md).

Find out who needs the change, what they want to do, and why it matters. For an existing story, keep the stakeholder’s terms and any agreed rules. Give the story an activity title with a verb. Write the narrative in the stakeholder’s voice, connecting their role and the capability to a benefit. Imagine the capability is live today. If the person still cannot achieve the benefit, name the missing behaviour and ask whether it belongs in this story.

## Find the boundary through examples

Start with one concrete occasion when the stakeholder would use the capability. Change one business condition and ask what they would expect to happen. A useful question distinguishes two plausible outcomes, such as “When the workshop fills up, do we close sign-up or start a waiting list?” Keep unresolved rules as open questions alongside the draft.

Decide which cases belong together by weighing what each outcome is worth to the stakeholder, how a tester could distinguish it, and what it would cost to deliver. If the work exceeds an iteration, group scenarios by outcomes the team can demonstrate and the stakeholder can accept independently. State the assumptions that bound each slice so the team knows what it is estimating.

## Write the acceptance scenarios

Name each scenario for the condition that distinguishes it. Use **Given** for the facts that determine the result, **When** for the event that exercises the capability, and **Then** for what someone could observe. If the same facts and event allow two different results, look for a missing rule. Drop any setup detail that cannot affect the outcome.

Give each criterion its own Markdown heading (`### AC01`, `### AC02`, …) followed by a blank line and a fenced `gherkin` block containing one named `Scenario:`. Start at AC01 for each story. When refining a story, keep existing identifiers and assign new ones after the highest number in use. Keep these references out of scenario names, automated test names and production code.

## Publish the story

When asked to publish, follow the target project's conventions. Prefer MCP when available and use the CLI as a fallback. Read only the reference for the tool you use.

| Destination | Activity title | Narrative | Acceptance criteria | Tool |
|---|---|---|---|---|
| Azure DevOps | `System.Title` | `System.Description` | `Microsoft.VSTS.Common.AcceptanceCriteria` | [MCP](references/azure-devops-mcp.md) or [CLI](references/azure-devops-cli.md) |
| GitHub Issues | Issue title | Issue body | Under `## Acceptance criteria` in the body | [MCP](references/github-mcp.md) or [CLI](references/github-cli.md) |

Keep open questions separate from the numbered criteria. Before updating, read the current story and preserve unrelated content. If the story changes while you edit, re-read it and reconcile the changes. After saving, read it back and check the identifiers, line breaks, fences and field format where available.

In Azure DevOps, explicitly set the acceptance criteria field to Markdown. Ask before converting existing HTML unless the user already approved conversion. [Azure DevOps makes conversion permanent](https://devblogs.microsoft.com/devops/markdown-support-arrives-for-work-items/).

On GitHub, follow the repository's issue template when present. Reuse its acceptance criteria section if it has one. Keep each `### AC01` heading and its fenced Gherkin block together in the Markdown body.

## Worked example

Rough request — “Add a sign-up button for pottery night.” The organiser explains that people want to know they have a place before making the trip. A free place can be booked immediately, and sign-up closes when the workshop is full.

**Book a place at pottery night**

As a workshop participant, I want to reserve a place at pottery night so I can decide whether to make the trip.

### AC01

```gherkin
Scenario: One place left
  Given pottery night has one place left
  When I request a place at pottery night
  Then I receive confirmation that I have a place
```

### AC02

```gherkin
Scenario: Workshop full
  Given pottery night has no places left
  When I request a place at pottery night
  Then I am told the workshop is full
  And I have no booking
```

This approach to story narratives and acceptance scenarios draws on Dan North’s [What’s in a Story?](https://dannorth.net/blog/whats-in-a-story/).
