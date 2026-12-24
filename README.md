# Task workflow skills

A lite, 3-step AI workflow that takes an idea from rough to reviewed, staged code, with the artifacts on
disk as the only state — so any session can be interrupted and picked up later.

## Workflow

| Step | Command                          | Output                                                |
| ---- | -------------------------------- | ----------------------------------------------------- |
| 1    | `/ideate-lite <idea>`            | a `task.md` per PR-sized task                         |
| 2    | `/plan-lite <task id>`           | a `plan.md` of commit-sized sub-tasks                 |
| 3    | `/build-lite <task id>`          | reviewed code changes in the working tree             |

`/clear` between steps. Each one starts from the artifacts on disk, and the skills say so when they hand off.

Steps 1 and 2 are conversations — you approve the breakdown before anything is written, and re-running either with
the same id amends what it produced. Step 3 runs sub-task by sub-task unattended, then a sub-agent
reviews the whole task and you review it at the end.

`/build-lite -all` builds every task that is not `Done`, one by one. All of them must be planned first. Each task still
gets its sub-agent review, but you review once, after the last task.

The agent leaves its work in the working tree. Staging, committing and raising the PR are yours.

## All in one

`/workflow-lite <idea>` runs all three steps for a whole project. It interviews you once and agrees a brief, then
sub-agents ideate, plan, build and review each task unattended. It only comes back early if it is blocked.

Unlike the separate steps, it commits: one local commit per task, on its own branch. It never pushes. You review the
branch at the end, and run any migrations or deployments it lists. `/workflow-lite <session code>` resumes an
interrupted run.

## Status

`/status-lite [repo name]` reports where every task stands, across repos. It is read-only — a table in the chat,
nothing written to disk. Add the repos it watches to
[.claude/skills/status-lite/tracked-repos.md](.claude/skills/status-lite/tracked-repos.md); with no repo name it
reports all of them.

## Artifacts

```
artifacts/lite-workflow/{task id}-{title}/
  task.md
  plan.md
artifacts/lite-workflow/{session code}-brief.md   <- /workflow-lite only
```

A task id is a two-letter code plus a number — `aa-00`, `aa-05`. The code is allocated once per ideate session and
shared by every task that session produces, so related tasks stay recognisable while each stands on its own. Ids are
unique among the task directories that exist; once a task's directory is deleted, its id can be reused.

Commit the artifacts alongside the code. They are the workflow's only state, so they need to survive an interrupted
session and travel with the branch. Delete a task's directory once it is done, and the
brief once all of its tasks are.
