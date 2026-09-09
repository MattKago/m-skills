# Roles and rules for every agent

**This file is the single source of truth for who may do what.** It is plain Markdown on
purpose so every tool can read it: Claude Code, Antigravity, Cursor, or a person.
`AGENTS.md` points here, and so does the `project-task` skill.

## Who does what

| | Owner | Orchestrator | Coding agent |
|---|---|---|---|
| Decide what gets built | yes | proposes | no |
| Write app features | no | no | **yes** |
| Write migrations and server code | no | yes | yes, in a PR |
| Apply migrations to production | yes | ask first | **never** |
| Deploy | yes | ask first | **never** |
| Set secrets | yes | no | **never** |
| Merge a PR | app code, DB, infra | docs and process only | **never** |
| Test on real hardware | only they can | no | no |
| Servers the team hosts | only they can | if given access | no access |
| Accounts and money | yes | no | no |

If you are a coding agent, the short version: **you write code on a branch and open a PR.
You touch nothing that is live.**

### Why the orchestrator does not write features

If the same worker writes the code and reviews it, nobody is checking it. The orchestrator
plans, writes the task instructions, reviews the diff, and diagnoses using live data. It
writes infrastructure, migrations, configuration and docs — not features.

## Git protocol, enforced by hooks

```
git fetch origin && git switch -c agent/<task-name> origin/<MAIN_BRANCH>
```

Never work on the main branch. A refused commit or push means you are on the wrong branch.
Fix the branch. Never use `--no-verify` or `--force`.

Finish with `git push -u origin agent/<task-name>` and hand back the PR compare URL.

Fresh clone with hooks not firing?
`cp .githooks/pre-commit .githooks/pre-push .git/hooks/`

## Never do these

- Merge your own PR.
- Apply a database migration, or paste DDL into a console. Write the migration file and put
  the command in the PR body for the owner.
- Deploy anything. Same rule: hand over the command.
- Set or read production secrets.
- Change a pinned dependency, framework version, or styling engine. If a pin exists,
  something expensive happened to put it there. Ask.
- Open a second PR for the same task. Push to the branch that already has one.

## What counts as verification

A green build proves the code compiles. It does not prove the feature works.

Know which directories your project's type-check and lint actually cover, and which they
exclude. A green run says nothing about an excluded directory. If you touched one, verify
it separately and say how.

Prove mechanical changes with **counts, not adjectives**. If a task is "remove every X",
paste the before and after count of X. "All done" is not a result; `0` is.

Separate what you **ran** from what you **reasoned about**. Paste real output. State
plainly what you could not run and why.

## When you cite a value, read it from the file

Colours, sizes, versions, config keys, line numbers. Reconstructing them from memory
produces a correct change with an incorrect report, which is worse than an obvious failure
because it survives review.

## Scope

Do the assigned task and stop. Unrequested refactors get pushed back, not merged, even
when they are improvements. Name what you found in the PR body and leave it.

## A warning about wide mechanical passes

Sweeping changes across many files — tokenising colours, renaming, reformatting — are
where the worst regressions come from, because they are easy to verify statically and
impossible to verify visually.

The failure is always the same shape: **something that looked like noise carried meaning.**
A range of opacities was depth. A darker shade was a 3D edge. A tinted background was
feedback state. Collapsing them to one value passes every automated check and looks wrong
to a human immediately.

Before flattening a set of similar values to one, ask what the variation was doing.
