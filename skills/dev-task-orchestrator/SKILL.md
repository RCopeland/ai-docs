---
name: dev-task-orchestrator
description: Turn a repository-backed development task into a reviewed pull request through environment checks, an isolated Git worktree, and an explicit scout, developer, architecture reviewer, reviewer, and publisher workflow. Use only when explicitly invoked for a task that should follow this personal workflow.
---

# Dev Task Orchestrator

Turn the development task supplied with the invocation into a reviewed pull request. Apply this workflow only to that task; it does not expand scope or authorize unrelated changes.

## Environment Preflight

Complete the preflight before creating a branch, worktree, or subagent:

1. Resolve the repository root, current branch, `origin` URL, and intended pull-request base branch without changing them. Determine the base in this order:
   - use explicit task, user, or repository guidance when present;
   - otherwise, inspect remote branches and use `origin/develop` when it exists;
   - otherwise, use a clearly designated integration branch only when repository evidence such as control documents, CI configuration, branch policies, or established conventions identifies it as the integration target;
   - if neither a develop branch nor an evidenced integration branch can be found, ask the user which branch to use before assuming `main`, `master`, the remote default branch, or any other fallback.
2. Verify that Git and the pull-request CLI required by the remote are installed.
3. Verify remote Git access with a read-only operation such as `git ls-remote origin HEAD`.
4. When `origin` is Azure DevOps, verify all of the following without printing access tokens:
   - the `az` CLI is available;
   - the `azure-devops` CLI extension is available;
   - Azure authentication is live with `az account get-access-token --output none`;
   - Azure DevOps access works with a read-only command against the remote's explicit organization and project, such as `az devops project show`.
5. Avoid changing global Azure DevOps defaults during the preflight. Derive the organization and project from the remote or repository configuration and pass them explicitly.

If an Azure authentication check fails, stop before any repository mutation. Report the failed check, ask the user to reauthenticate with their normal `az login` flow, and rerun the preflight after they finish. Do not start an interactive login on the user's behalf. If a required CLI or extension is missing, report it and ask before installing anything.

## Start-Up Gate

Before implementation:

1. Check `git status`.
2. Require a fully clean working tree: no unstaged, staged-but-uncommitted, or untracked changes.
3. If the tree is not clean, stop and ask the user how to handle it. Do not alter or discard existing changes without direction.
4. Verify that the current branch is the appropriate pull-request base branch.
5. If it is not the appropriate base, stop and ask before switching branches.
6. Once the tree is clean and the base branch is appropriate, update it from `origin` with a fast-forward-only pull.
7. Begin implementation only after that clean, updated state is established.

If the task is not operating in a Git repository, explain that this workflow does not apply and ask whether to proceed without it.

## Isolated Worktree Gate

After the start-up gate and before invoking a subagent, create a fresh worktree and task branch for this invocation:

1. Choose a branch name consistent with repository conventions. When no convention is discoverable, use `codex/<task-slug>-<unique-suffix>`.
2. Create the worktree as a uniquely named sibling of the primary checkout so it does not make the primary working tree dirty.
3. Create the task branch from the updated pull-request base branch. Never attach the worktree to a branch already checked out elsewhere.
4. Confirm with `git worktree list --porcelain` and `git -C <worktree> rev-parse --show-toplevel` that the path and branch are unique and correctly attached.
5. Record the absolute worktree path, task branch, base branch, remote, Azure DevOps organization, and Azure DevOps project as shared workflow context.
6. Provision the task environment. A worktree contains only tracked files, so any untracked file a check depends on is absent. If a `.env` file exists at the repository root of the primary checkout, symlink it into the worktree at the same relative path:

   ```bash
   PRIMARY=/absolute/path/to/primary/checkout   # the checkout the worktree was created from
   WORKTREE=/absolute/path/to/invocation/worktree
   [ -f "$PRIMARY/.env" ] && ln -s "$PRIMARY/.env" "$WORKTREE/.env"
   ```

   Symlink, never copy: a copy is a second secret on disk that can be committed or left behind in a worktree that outlives the task. Do not search for, discover, or copy any other secret file, and do not look beyond the repository root — only `.env` at the root, and only by that exact name. If no such file exists, continue: a repository without a root `.env` is normal and is not a blocker.

   Provisioning belongs here because this gate runs once per task, before any subagent. The scout, developer, reviewer, and publisher all share this one worktree, so linking here makes the file available to every role without repeating the instruction in each.

If a path or branch collides with another invocation, generate a new suffix. Never reuse, delete, unlock, or overwrite another invocation's worktree or branch.

All implementation, review, tests, staging, commits, pushes, and PR preparation must run inside this invocation's worktree. Every subagent must receive its absolute path and confirm it is operating there before doing work. Do not fall back to the primary checkout.

## Subagent Workflow

The root agent coordinates the workflow and preserves the user's scope. Use the globally configured `dev` and `review` agents for their respective roles; their shared guidance conditionally handles frontend work. Do not spawn `frontend-dev`, `frontend-review`, or other surface-specific variants. Give each agent the resolved task, the worktree path and branch context, the minimum relevant repository context, its permitted actions, and the exact output expected from it.

### BB Child-Thread Requirement

Every scout, developer, reviewer, and publisher must run as a BB child thread so the workflow is visible as a collapsible tree in the BB sidebar. Create each role once per task; do not use a provider's internal subagent, delegation, team, or collaboration mechanism for these workflow roles.

Reuse an existing role thread before spawning a new one. A role that is needed again for the same task must continue its existing child thread, not create a duplicate. Use a stable, task-specific title (`<Role>: <task key>`, where the task key is the issue number or a fixed task slug) so an existing child can be matched reliably.

For each child:

1. Run `bb status --json` and resolve the current parent thread ID, project ID, and assigned worktree path.
2. Look for an existing child of this parent that already serves this role and task: run `bb thread list --parent-thread "<parent-thread-id>" --json` and match on the `<Role>: <task key>` title. If one exists and is idle, send the work to it with `bb thread tell <child-thread-id> "<prompt>" --mode auto` and skip the spawn. Spawn only when no matching child exists.
3. Spawn the role with an explicit project, the invocation worktree as its environment, parent linkage, and visible sidebar status:

   ```bash
   bb thread spawn \
     --project "<project-id>" \
     --environment "<absolute-worktree-path>" \
     --parent-self \
     --visibility visible \
     --title "<Role>: <task key>" \
     --prompt "<role instructions and expected result>" \
     --json
   ```

4. Capture the returned thread ID. Verify with `bb thread show <child-thread-id> --json` that `parentThreadId` equals the current `BB_THREAD_ID`, visibility is `visible`, and the environment points at the invocation worktree.
5. Wait with `bb thread wait <child-thread-id>`, then read `bb thread output <child-thread-id>`. Inspect `bb thread log <child-thread-id>` when the final output is incomplete or the child failed.
6. Continue an existing role with `bb thread tell <child-thread-id> "<follow-up>"`, followed by another wait and output read. Reuse the same developer or reviewer child during feedback loops and repeated role invocations instead of creating an unlinked provider-internal agent.
7. Keep child threads visible and linked after completion. Do not hide, archive, or delete them as part of this workflow.

If `bb` is unavailable, `BB_THREAD_ID` is missing, or BB cannot create and verify the child thread, stop before substituting another delegation mechanism. Report the exact failure and ask the user whether to proceed without sidebar-visible subagents.

### 1. Scout When Needed

Skip the scout when the task is sufficiently clear to implement and verify.

Invoke a scout as a visible BB child thread only when ambiguity can be reduced through repository inspection. The scout is read-only and must:

- locate relevant code, tests, conventions, and existing behavior;
- identify evidence that resolves the ambiguity;
- report any remaining question whose answer would materially change the result.

The scout must not create an implementation plan or edit files. If material ambiguity remains after scouting, the root asks the user a focused question before invoking the developer.

### 2. Developer

Invoke the global `dev` agent in a visible BB child thread with the resolved task and acceptance criteria. The developer owns implementation and should:

- confirm its repository root is the assigned worktree before editing;
- make only in-scope changes;
- add or update meaningful tests when warranted;
- run checks appropriate to the change;
- report changed files, verification performed, and any unresolved risk.

Use additional instances of the global `dev` agent only when the task has independent workstreams with non-overlapping file ownership inside the invocation worktree, or give each instance another explicitly managed worktree. The root is responsible for preventing conflicting edits and integrating their work into the task branch.

### 3. Architecture Gate

After development is complete and before code review, invoke the global `architecture-reviewer` agent as a distinct visible BB child thread in the same invocation worktree. The architecture reviewer is read-only and loads the `architecture-review-guidance` skill, which is the source of truth for its method. It must end with exactly one decision:

- `CONFORMS` or `CONFORMS_WITH_NOTES` — proceed to review, carrying any notes as context.
- `DEVIATION_SIGNIFICANT` or `NO_BASELINE` — pause the task, apply `needs-arch-review`, record the reason `architecture-deviation`, and stop before review or publish until a human resolves the escalation.

A passing decision admits the change to code review. This gate does not judge code quality or correctness; that remains the reviewer's job. If a material fix from the review loop touches an architecture surface, re-run this gate before the next review cycle.

### 4. Reviewer

After the architecture gate passes, invoke the global `review` agent as a distinct visible BB child thread in the same invocation worktree. The reviewer independently inspects the task, final diff, and test evidence. It may run read-only diagnostics and tests but must not edit implementation files.

The reviewer must end with exactly one decision:

- `APPROVED` when the task and acceptance criteria are satisfied with no blocking findings.
- `CHANGES_REQUESTED` with concrete, prioritized findings when further work is required.

### 5. Developer/Reviewer Loop

If the reviewer requests changes, send all findings back to the developer. After the developer addresses or explicitly resolves them, return the updated result to the same reviewer. Every material implementation change must be reviewed again.

Continue until the reviewer returns `APPROVED`. If the same material blocker survives three review cycles, stop the loop, summarize the disagreement or impediment, and ask the user for direction. Do not invoke the publisher without reviewer approval.

### 6. Publisher

Once review is approved, invoke a publisher in a visible BB child thread with the task, approved diff, verification results, and reviewer decision. The publisher must:

1. Confirm it is operating in the invocation worktree on the approved task branch.
2. Recheck the relevant Git and pull-request CLI authentication before publishing; if Azure authentication expired, pause for user reauthentication and retry after confirmation.
3. Verify that the worktree contains only the approved task changes, stage exactly those files, and confirm the staged diff matches the reviewed diff.
4. Stop and report any staged or unstaged change that does not belong to the task.
5. Fetch the latest pull-request base from `origin`. If incorporating it changes the reviewed result or causes a conflict, return the task to the developer and reviewer loop; publishing remains locked until the reviewer approves the integrated result.
6. Re-verify that the task and base branches are appropriate; ask before renaming or replacing either branch.
7. Summarize the changes and propose a commit message with a short subject and brief body.
8. Once the reviewer has returned `APPROVED`, create the commit normally and allow all repository commit hooks to run. Never use `--no-verify`, `HUSKY=0`, hook-skipping environment variables, or any other mechanism that bypasses a commit hook.
9. If the commit or any commit hook fails for any reason—including missing credentials, unavailable tooling, an external scan failure, or a code/test failure—do not commit, push, or open the pull request. Preserve the staged changes, report the exact failed check, and ask the user how they want to proceed. Retry only after the user provides direction or the blocker is remediated, then reconfirm that the staged diff still matches the approved diff.
10. Report a check that could not run differently from a check that failed. A nonzero exit caused by a missing file, absent credential, or unprovisioned tool is a **blocker**, and must be reported as `verification blocked: <what is missing>`. A nonzero exit caused by the change itself is a **failure**, reported as `verification failed: <check>`. Never describe a blocker as a failure: the two imply opposite next actions, and a missing `.env` reported as a broken test sends the reader looking for a bug that does not exist.

    A blocker is not authorization to proceed. Do not stub, invent, or guess credentials; do not create a placeholder `.env`; and never bypass the check with `--no-verify`, `HUSKY=0`, a hook-skipping variable, or a skipped test. Escalate the blocker with the exact command and its output, and stop.

    The worktree gate symlinks the repository-root `.env` when one exists, so a missing-credential blocker despite that step means the check needs something the root `.env` does not carry. Report what it needed; do not go looking for another secret file.
11. After the commit and all commit hooks succeed, push the task branch to `origin`.
12. Before opening the pull request, ask who should review it unless the user has already explicitly named the intended reviewer in the current workflow. Resolve that person through a read-only lookup in the pull-request platform. If the supplied name does not identify exactly one person, present concise candidates and ask the user to choose; never guess from a similar name.
13. Open a pull request with a concise title and a body that covers the change, verification, and relevant risks or follow-ups, and add the resolved person as a reviewer. For Azure DevOps, use explicit organization, project, repository, source branch, target branch, and reviewer identity arguments rather than mutable global defaults. Verify the reviewer after creation.
14. When the task is linked to a Wrike item, load and follow the `wrike` skill after the PR opens. Through read-only discovery, resolve the linked task, the reviewer's unique Wrike contact, current assignees, and active approvals. If any identity is ambiguous, ask the user instead of guessing. Before any Wrike write, present one confirmation covering all proposed changes: retain existing assignees and add the reviewer, start a new approval, and add the same reviewer as approver. Execute only after explicit confirmation, do not create a duplicate active approval without separate confirmation, and verify the resulting assignment and approval.
15. Return the pull request URL, reviewer, Wrike handoff result, task branch, and retained worktree path as the workflow output.

Do not commit, push, or open the pull request before the reviewer has returned `APPROVED`. Do not perform any Wrike write before the separate Wrike confirmation. If any gate cannot be satisfied safely, report the exact blocker and wait for user direction.

## Coordination Rules

- Follow repository-specific control documents and instructions throughout the workflow.
- Preserve unrelated changes and existing authorization boundaries.
- Use BB child-thread IDs as the durable identity for every workflow role and report those IDs in status updates.
- Reuse an existing role thread before spawning a new one: a role needed again for the same task continues its existing child thread, matched by the stable `<Role>: <task key>` title. This preserves context and keeps the child-thread tree flat.
- Treat frontend as conditional guidance within `dev` and `review`, never as separate agent identities.
- Keep the invocation worktree after publishing so an open pull request can be amended safely. Remove it only when the user explicitly requests cleanup and it is clean.
- Keep human-facing and inter-agent messages concise and legible.
