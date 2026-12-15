---
name: project-task
description: Read at the start of any coding task in this repo, before writing code, and whenever there is any doubt about who may deploy, merge, apply a migration, or push to the main branch. Covers the branch and PR protocol, the role split between owner, orchestrator and coding agents, what counts as verification here, and the failure modes that have actually cost this project time.
---

# Working in this repo

Read **`docs/AGENT_ROLES.md`** now, in full. It is the single source of truth for roles and
rules, and it lives outside this folder so that Antigravity, Cursor and humans read the
same file you do — they do not read `.claude/skills/`.

Then read `AGENTS.md` (short, binding). If the repo has an architecture or decisions
document, read that too before changing anything it covers.

Worth reading once, and again after anything goes wrong: **`docs/LESSONS.md`**. It is the
list of ways work in this repo has actually broken.

## The five rules worth repeating here

**1. Branch first.**

```
git fetch origin && git switch -c agent/<task-name> origin/<MAIN_BRANCH>
```

Hooks refuse commits on the main branch. If a commit or push is refused, you are on the
wrong branch — fix the branch. Never `--no-verify`, never `--force`.

**2. Touch nothing live.** No deploys, no migrations applied, no secrets, no merging. Write
the file, put the command in the PR body for the owner.

**3. Know what your checks do not cover.** Type-checkers and linters exclude directories.
A green run says nothing about an excluded one. If you touched it, verify separately and
say how.

**4. When you cite a value, read it from the file.** Colours, sizes, versions, line
numbers. A report with invented values gets the whole change distrusted, even when the
code is right. This has happened.

**5. Before flattening similar values to one, ask what the variation was doing.** Wide
mechanical passes are where the worst regressions come from, because they pass every
automated check. A range of opacities was depth. A darker shade was a raised edge. A tint
was a state signal.

## Finishing

Push your branch and hand back the PR compare URL. Do not merge it.

In the PR body:

- What changed and why.
- What you **ran**, with pasted output, separated from what you only **reasoned about**.
- For mechanical changes, before and after **counts**, not adjectives.
- What you could not verify, stated plainly. An unrunnable check is an acceptable answer.
- The exact commands the owner needs to run, if any.

No `Co-Authored-By` trailer for yourself and no "Generated with" line, in commits or the PR
body. The `commit-msg` hook refuses the commit; take the line out rather than bypassing it.
