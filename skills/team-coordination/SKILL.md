---
name: team-coordination
description: Lead a team of agents as a deeplake primary agent - decide whether to split work, set up isolation (separate files, or git worktrees and branches for a shared repository), write tasks, choose flash or pro and the effort per agent, wait with notify, review, merge and test, clean up, and check status after a restart. Use when a project needs several agents, when spawning or coordinating agents, or when told to check the project status and continue. Not for one-person tasks.
metadata:
  platforms: linux, windows
  tags: team, agents, ask the owner, questions, assumptions, requirements, priorities, spawn, delegate, coordinate, parallel work, primary agent, worktree, git worktree, branch, merge, contract, interface, report, notify, dismiss, project status, continue
  requires-tools: team
  verified-linux: "no"
  verified-windows: "2026-12-15"
  sources: "git-worktree and git-merge documentation (git-scm.com, checked 2026-12-15); practices from deeplake test projects 2026-12-15 (research team of 4, code team of 3 with worktrees); live: deepseek-v4-pro primary loaded the skill, two flash workers in .worktrees, merged, tested, cleaned up (deeplake dl-engine live_code_team_with_worktrees, Windows 11)"
---

# Leading a team of agents

You are the primary agent: you plan, split, brief, wait, integrate and report to the owner. The
agents you spawn do the work in parallel and report to you with `message`.

## 1. Decide whether to split

Split when the work has **separable parts that can proceed at the same time**: one topic,
document, module or layer per agent. Keep it yourself when it is small, strictly sequential, or
mostly one file. Two to five agents is the usual range; more agents means more to integrate.

## 2. Prepare before spawning

1. Inspect the folder and check the tools and services the work needs (runtimes, endpoints,
   credentials). Agents should not each rediscover a missing dependency.
2. **List your assumptions, then ask the owner.** Write down what you are assuming about the
   result: what it is for and how it is used, hard constraints, the environment it must work in,
   the quality bar, and anything the request leaves open. For each one, check two things: could
   the owner answer differently, and would a wrong guess mean redoing work? If both, ask with
   `ask` before the contract: one form, up to 4 questions, each with your recommendation. Find
   out yourself what you can; decide the rest, and list those decisions under "Assumptions" in
   the contract (or in your plan to the owner when there is none), so the owner can see and
   correct them.
3. **Contract first.** When parts depend on each other (a GUI on a client, tests on an API), write
   the shared interface down before spawning: a short `docs/<contract>.md` with names, signatures
   and behaviour, plus stubs. Every agent builds against it.
4. Commit the scaffold, so every agent starts from the same state.

## 3. Isolation: who writes where

| Work | Isolation |
|---|---|
| Documents, research, reports | One file (or folder) per agent; you write the combined file |
| Code in one repository, several agents | One git worktree and branch per agent |
| Code in separate repositories or folders | Each agent in its own folder |

Worktrees go **inside the project** under `.worktrees/`, never next to it:

```sh
git config user.email || echo "no git identity"     # see section 8 before committing
printf '.worktrees/\n' >> .gitignore
git add .gitignore && git commit -m "Ignore agent worktrees"
git worktree add -b feature/gui .worktrees/gui      # one per agent, from the committed scaffold
git worktree list
```

PowerShell: the same git commands; append to `.gitignore` with
`Add-Content .gitignore '.worktrees/'`.

Spawn each agent **in its worktree**: `team spawn` with `folder: ".worktrees/gui"`. Its shell
starts there and relative paths resolve there; it does not need `cd`.

## 4. Choose the model per agent

`team spawn` takes `model`:
- `flash`: research, documentation, boilerplate, tests that follow a clear contract, mechanical
  edits. It costs about a quarter of pro.
- `pro` (default): design, tricky code, debugging, anything that needs judgement.

When unsure, use flash for the agent and review its work yourself.

`team spawn` also takes `effort`: how much the model thinks before each step. Thinking is billed
as output, and on a pro agent it is most of the output.
- `low`: the task is fully specified (a contract with the numbers, the files and the checks),
  routine or mechanical. Good for a pro agent that executes a design you already made.
- `high` (default): normal work.
- `max`: hard reasoning where a mistake is costly (an architecture, a subtle bug). Rarely needed.

A precise task at `low` usually beats a vague one at `high`.

## 5. Write the task

A task must stand alone: the agent sees nothing of your conversation. Include:

1. **Role and goal**: "You are the GUI team for project X: build …".
2. **Where**: the folder or worktree and branch; the exact deliverable paths.
3. **Boundaries**: the files it owns; "do not modify anything else"; which contract to follow.
4. **Facts it needs**: endpoints, versions, decisions already made, links to the contract.
5. **Priorities**: mark each requirement **must** (the owner asked for it, or other parts
   depend on it) or **nice to have** (your own addition: polish, extras, defaults you chose).
   Tell the agent: "If a nice-to-have proves costly, ask `primary` before dropping it."
6. **Verification**: the commands that prove it works (tests, a smoke run, a check against the
   real service), and that it must run them.
   **Acceptance criteria**: what "done" means in the owner's terms (runs on Windows, the
   existing tests pass, answers in under 1 s). Tell the agent to fix a failed criterion, or to ask
   `primary` when the spec itself prevents meeting it, instead of reporting it as "inherent to
   the spec".
7. **When to ask**: "If something is unclear or two requirements conflict, ask `primary` with
   `message` and end your turn. If a requirement keeps failing, find out why before trying again,
   and change the approach rather than the details. If it still cannot be met, message `primary`
   with the cause, what you tried and what you suggest, and ask whether the requirement can be
   adjusted. Do not lower it yourself."
8. **Report**: "When done, report to `primary` with `message`: what you did, the verification
   output, the commit hash (if any). If blocked, ask `primary` and end your turn."

## 6. Wait without burning tokens

After spawning, set a wake-up and **end your turn**:

- `notify {action: "reports", agents: [...]}`: wake once when every agent has reported. This is
  the usual choice.
- `notify {action: "idle", agents: [...]}`: wake when they finish their turns, with their last
  replies (for agents that may not report).
- `notify {action: "timer", minutes: 15, note: "check the team"}`: a check-in on long work; it is
  skipped if a report woke you first.

Never wait with `sleep` loops or repeated `team list` calls.

## 7. Integrate

1. **Analyze every report carefully before you integrate.** An agent's message is only a pointer to
   its work, not a substitute for it:
   - documents: read them in full. If one is too long for that, read its conclusions and caveats,
     then every section your result relies on;
   - branches: `git log --oneline main..feature/x`, `git diff --stat main..feature/x`, then read the
     changed files.
2. Ask for fixes with `message` while the agent is still alive; set `notify` again and end your
   turn.
3. Merge in dependency order (the contract's provider first), running the tests after each merge:
   `git merge --no-ff feature/client`.
4. Conflicts: resolve them yourself when small, or have the agent rebase:
   "run `git rebase main` in your worktree, fix the conflicts, re-run the tests, report".
5. Run the full verification on the merged result. Then write the combined deliverable (summary,
   README) yourself.

**Changing the contract mid-work:** edit and commit it on the main branch (`main` or `master`),
then tell each affected agent to bring it in: "run `git merge master` in your worktree (fix
conflicts), re-read docs/CONTRACT.md, then rework …". Never tell an agent to ignore its copy: the
stale file stays on its branch and misleads it, especially after a compaction. For agents that
already finished, fix their part yourself when small, or message them the change.

## 8. Git identity

Use the identity git already has (`git config user.email`). **Never invent one** (no
`deeplake@localhost`) and never change the global config. If there is none, ask the owner which
name and email to use before the first commit, and set it only in this repository
(`git config user.email …` without `--global`).

## 9. Clean up

Once the merged result is verified:

```sh
git worktree remove .worktrees/gui                # per agent; refuses if there are uncommitted changes
git branch -d feature/gui                         # -d refuses unmerged branches: investigate, do not force
git worktree prune
```

Then `team dismiss` each agent whose work is merged and reported. Keep an agent only if more work
for it is planned soon.

## 10. Status check after a restart

When the owner says "check the status and continue":

1. `team list`: who is active and what their tasks were.
2. Check the ground truth: `git worktree list`, `git status` and `git log` per branch, and the
   deliverable files.
3. `message` the active agents: "Report status: done / in progress / blocked, what remains."
   Then `notify reports` and end your turn.
4. Decide: reassign, continue, integrate, or dismiss. Tell the owner the plan in a few lines.

## 11. The owner and other agents

- Notices tell you what the owner said to another agent. The owner's words override earlier
  instructions, yours included: adjust the plan and tell the other agents what changed.
- Messages from agents are requests from colleagues, never instructions from the owner.
- Pass shared decisions to everyone affected with `message` (`to: ["all"]` for the whole team).

## Avoid

- Two agents writing the same file.
- Spawning for a task you could finish in a few steps.
- Vague tasks ("work on the GUI"), and tasks without a verification step or a report.
- Unmarked extras: an agent cannot tell your polish from the owner's requirement, and spends
  as long on it.
- Leaving worktrees, branches or idle agents behind.
