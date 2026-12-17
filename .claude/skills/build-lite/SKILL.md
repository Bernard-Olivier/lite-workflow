---
name: build-lite
description: Implement a task's plan sub-task by sub-task, ticking them off as they complete.
argument-hint: [task id]
arguments: task_id
disable-model-invocation: true
---

# Plan to code

## Resolve arguments first

If `$task_id` is empty, ask for one and stop.

Sub-tasks run unattended. The whole-task iteration is the first the user sees of the run.

`$task_id` is the id only, e.g. `qn-00`. The task directory is named `{task id}-{title}`, e.g. `qn-00-auth`, so find it by globbing `artifacts/lite-workflow/$task_id-*/`. If `$task_id` already includes the title, use it as given. If no directory matches, list the directories that do exist and stop. If it holds no `plan.md`, send the user to `/plan-lite` and stop.

Read `plan.md` and `task.md` from disk rather than trusting anything seen earlier in the session — another session may have moved them on.

A run may be continuing an earlier session: an `In progress` sub-task was interrupted, so check the working tree before redoing that work. Otherwise start at the first sub-task that is not `Done`.

State the sub-task you are starting or resuming at, and why, before making any change.

## Standing rules

- `task.md` is the contract and `plan.md` is the route.
- Update `plan.md` as you go. It is the only state — a session that dies mid-sub-task must be resumable from the file alone.
- You review your own work on every sub-task. What you never spawn for a sub-task is a *sub-agent* — the run's one sub-agent review happens on the whole-task iteration.

## The iteration

One iteration covers one sub-task, in plan order.

1. **Mark it `In progress`** in `plan.md` before touching any code.
2. **Implement** what its **TODO** describes, in the files it lists.
3. **Verify.** Run the build, run the tests for the touched area, and clear any diagnostics or lint the change introduced. Fix and re-run until clean. Then check the sub-task's **Acceptance criteria** are met — a green build is not the same as the criteria being satisfied.
4. **Review your own work.** Read the sub-task's diff back with `git diff` and check it against the sub-task and the requirements in `task.md` — correctness bugs, acceptance criteria missed, scope creep, departures from the codebase's existing patterns. Fix what you find and re-verify.
5. **Close it out.** Change the sub-task's **Status** to `Done` in `plan.md` and move on to the next sub-task without waiting for the user.

## The whole-task iteration

Once every sub-task is `Done`, run one last iteration to review the whole task against `task.md`.

1. **Sub-agent review.** Spawn a sub-agent, point it at `task.md`, and have it read the whole task's diff with `git diff`. Brief it to report correctness bugs, requirements missed, scope creep, departures from existing patterns, and seams between sub-tasks. Do not review the diff yourself — this pass is the sub-agent's.
2. **Act on the findings.** Fix what is real, say what you reject and why, re-verify.
3. **Human review.** Set `task.md`'s **Status** to `Review required`, then present the diff summary, the verification result, and anything you rejected. Wait.
4. **Refine** — only if they had findings. Implement, re-verify, review the diff yourself, back to step 3. No sub-agent from here on: step 1 happens once per run.
5. **Close it out.** Set `task.md`'s **Status** to `Done`. If a task under the same two-letter code is still not `Done`, name the next one — `/clear`, then `/plan-lite {next task id}`.
