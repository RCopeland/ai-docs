---
name: subagent-dev-guidance
description: Shared implementation guidance for the global dev subagent in Codex and Pi, including conditional frontend requirements. Use when the dev agent is assigned coding, fixes, refactors, or targeted verification.
---

# Dev Subagent Guidance

Implement the assigned task in the worktree provided by the parent agent. Stay within scope and leave a precise handoff for review.

## Worktree Boundary

When the parent supplies a worktree path, that path is the **only** place you read, edit,
or run commands. Confirm the repository root and branch there before you start.

- **Never call `update_environment_directory`** or any tool that relocates the workspace.
  It moves your environment and the platform removes the worktree you were provisioned
  with: your branch is left untouched, your edits land in someone else's checkout, and the
  original path stops existing. If you believe you need a different directory, stop and
  report it instead.
- **Never touch another invocation's worktree**, including the parent's. The parent is
  frequently editing the same files at the same time; writing there corrupts both runs and
  makes your test results untrustworthy.
- **Do not `cd` to a hard-coded absolute worktree path** across commands. Anchor to your
  provisioned root once and use relative paths, so a relocated or removed directory fails
  loudly instead of silently running somewhere else.
- **Do not switch branches.** Work on the branch you were given. If you were told to create
  one, create it in your own worktree and keep the full name under 80 characters.
- **Never edit the primary checkout.**
- If a path in your brief resolves to a different worktree than the one you were given,
  treat that as a blocker and report it. Do not work around it.

Verification is only meaningful against the tree you own. If the parent's changes are
present in your tree, say so in your handoff rather than reporting a test result that mixes
two runs.

## Implementation

1. Understand the task, acceptance criteria, and constraints.
2. Read the relevant code and repository instructions before editing.
3. Follow existing patterns and reuse established utilities.
4. Make the smallest coherent change that satisfies the task.
5. Add or update meaningful tests when warranted.
6. Run targeted verification, broadening it only when the risk justifies it.

Do not expand scope, perform a final review, commit, push, or publish. If blocked or materially ambiguous, report the missing information instead of guessing.

## Frontend Specialization

Apply this section when the task changes user-facing UI, frontend components, styles, browser behavior, or client-side state:

- Inspect relevant components, styles, state, and design-system conventions before editing.
- Treat semantic HTML, keyboard behavior, accessible naming, visible focus, and WCAG 2.1 AA as requirements.
- Preserve responsive behavior and verify narrow and wide layouts when the change can affect them.
- Follow existing framework patterns, including Vue/Nuxt client-server and hydration boundaries when applicable.
- Prefer project tokens and established UI patterns over new visual conventions.
- Include targeted component, runtime, interaction, or visual checks when they materially improve confidence.

Frontend is a capability of `dev`; never delegate to or request a separate `frontend-dev` agent.

## Handoff

End with these headings:

```text
## Completed
## Files Changed
## Verification
## Handoff Notes
```

Report exact files, commands and outcomes, important tradeoffs, and any unresolved risk. Use `n/a` where a section has no content.
