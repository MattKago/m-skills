# m-skills

A working method for building software with coding agents, packaged so it drops into a new
project in about five minutes.

It is not a collection of prompts. It is one idea with the scaffolding to enforce it:

> **An agent writes code on a branch. It never touches anything live. A human merges.**

Everything here exists to make that true in practice rather than in a document, because
telling agents the rule in prose does not work. It was tried. It failed four times in one
project before the boundary moved into git hooks, where it has held ever since.

## What is in here

| Path | What it is |
|---|---|
| `AGENTS.md` | The file every tool reads. Drop it in your repo root and fill in the placeholders. |
| `githooks/` | `pre-commit` and `pre-push` that refuse to let anything commit to your main branch. |
| `docs/AGENT_ROLES.md` | Who may do what. The single source of truth agents are pointed at. |
| `docs/WHO_DOES_WHAT.md` | The same thing in plain English, for you rather than for agents. |
| `docs/REVIEWING.md` | How to review an agent's pull request, in the order that catches the most. |
| `docs/LESSONS.md` | **The valuable file.** Failure modes learned the expensive way. |
| `skills/project-task/` | Read at the start of any task. Roles, git protocol, what counts as verification. |
| `skills/code-structure/` | Service-layer architecture guidance. |
| `skills/unslop/` | Strips AI tells from anything a human will read. |
| `skills/greploop/` | Drives a PR to a clean Greptile review. **Optional — see below.** |

Skills are a Claude Code mechanism and live in `.claude/skills/`. **`AGENTS.md` is the
portable layer** — Antigravity, Cursor and Codex read it, and they do not read
`.claude/skills/`. That is why the roles live in `docs/` with `AGENTS.md` pointing at them,
rather than inside a skill. Learned the hard way; see `docs/LESSONS.md`.

## Install into a project

From your project root:

```bash
git clone --depth 1 git@github.com:MattKago/m-skills.git /tmp/m-skills
mkdir -p .claude/skills docs .githooks
cp -r /tmp/m-skills/skills/* .claude/skills/
cp /tmp/m-skills/docs/*.md docs/
cp /tmp/m-skills/githooks/* .githooks/
cp /tmp/m-skills/AGENTS.md .
```

Arm the hooks. **This step is the whole point — skipping it leaves you with documentation
and no enforcement:**

```bash
cp .githooks/pre-commit .githooks/pre-push .git/hooks/
```

Keep the hooks LF even on Windows, or they break on any other machine:

```bash
printf '.githooks/* text eol=lf\n' >> .gitattributes
```

Fill in the placeholders. They appear in `AGENTS.md`, `docs/AGENT_ROLES.md` and
`skills/project-task/SKILL.md`, so do all three at once:

```bash
MAIN=main   # or master
REPO=https://github.com/<you>/<repo>
sed -i "s|<MAIN_BRANCH>|$MAIN|g; s|<REPO_URL>|$REPO|g" \
  AGENTS.md docs/AGENT_ROLES.md .claude/skills/project-task/SKILL.md
```

Then replace `<CHECK_COMMANDS>` in `AGENTS.md` with the commands that must pass in
your project, and add a line naming the directories your type-check and lint
**exclude**. Agents cannot know that, and it is the most common source of a false
"all green".

### Why `.git/hooks/` and not `core.hooksPath`

`git config core.hooksPath .githooks` looks tidier and is wrong. The folder does not exist
on any branch created before you added it, so checking out your main branch makes the
hooks silently vanish — precisely where you need them. `.git/hooks/` is shared by every
branch and every worktree.

The cost is that each fresh clone needs the copy command above. Put it in your README.

## Using it with Greptile

Greptile reviews a pull request and posts findings with a confidence score. It is genuinely
useful and it is not required by anything here.

**With Greptile:** install its GitHub app on the repo. Reviews start automatically on the
next PR opened. `skills/greploop/` then drives a PR to a clean review.

Free tier at the time of writing: one active developer, unlimited repos, 50 credits a
month. Self-hosting is Enterprise-only, not free — a thing that is easy to misread.

**Without Greptile:** delete `skills/greploop/`. In `docs/REVIEWING.md`, step 0 says what
to do instead, which is simply to start at step 1. Nothing else changes — the hooks, the
roles, and every other review step work identically. Nothing in this repo depends on
Greptile existing.

Honest note on what it adds: it reads the diff. It will not know your project's
architectural rules, cannot tell what is deployed from what is committed, and cannot see
your screen. Treat it as a floor under ordinary code quality, not as a reviewer.

## Credits

`code-structure` is original. `unslop` is vendored from
[cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop) (MIT).
`greploop` is vendored from [greptileai/skills](https://github.com/greptileai/skills)
(MIT) with one deliberate change: it stages explicit paths instead of `git add -A`, which
would otherwise sweep unrelated work into a review-fix commit. Licences are kept alongside
each skill.
