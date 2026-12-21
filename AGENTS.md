# Git: branch + PR only — enforced by hooks

Never commit or push on `<MAIN_BRANCH>`; hooks refuse it, and you must not bypass them
(`--no-verify`, `--force`). Start every task with:

```
git fetch origin && git switch -c agent/<task-name> origin/<MAIN_BRANCH>
```

Push the branch and hand back the PR compare URL:

```
<REPO_URL>/compare/<MAIN_BRANCH>...agent/<task-name>?expand=1
```

Never merge. Never deploy. Never apply a database migration. Never set secrets. Put the
exact commands for the owner in the PR body instead.

Fresh clone and the hooks are not firing?
`cp .githooks/pre-commit .githooks/pre-push .githooks/commit-msg .git/hooks/`

# No AI credit in commits or PRs

No `Co-Authored-By` trailer for an agent and no "Generated with" line, in a commit message
or a PR title or body. The person who merges owns the change. The `commit-msg` hook refuses
these commits and a CI check fails the PR. Don't bypass either.

# Who does what, and what you may not touch

Read `docs/AGENT_ROLES.md` before starting. It has the role split, the never-do list, and
what counts as verification here. It is plain Markdown so every tool reads the same file.

Short version: coding agents write code on a branch and open a PR. They never deploy,
never apply a migration, never merge.

The orchestrator talks to the owner in short, plain language without dropping facts:
see "How the orchestrator talks to the owner" in `docs/AGENT_ROLES.md`.

# What counts as verification

A green build proves the code compiles. It does not prove the feature works. Styling,
audio, recording, gestures and network paths all fail at runtime and never at build time.

Run the project's checks:

```
<CHECK_COMMANDS>
```

**Know what those checks do not cover.** Most projects exclude some directories from
type-checking and linting — server functions, scripts, infrastructure. A green run says
nothing about an excluded directory. If you touched one, verify it separately and say how.

In the PR body, separate what you **ran** from what you **reasoned about**, and paste real
output for anything you claim passed. Say plainly what you could not run. An unrunnable
check is an acceptable answer. A check you imply you ran is not.

**When you cite a value — a colour, a size, a version, a config key — read it from the
file.** Reconstructing it from memory is how a correct change ends up with an incorrect
report, and it costs the reviewer their trust in everything else you wrote.

# Scope

Do the assigned task and stop. Unrequested refactors get pushed back, not merged, even
when they are improvements. If you find something worth fixing, name it in the PR body and
leave it.
