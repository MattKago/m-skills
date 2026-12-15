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
| `githooks/` | `pre-commit` and `pre-push` refuse commits and pushes to your main branch. `commit-msg` refuses a commit message that credits an AI agent. |
| `github/workflows/` | `no-ai-attribution.yml`: fails a PR whose title, body or commits credit an AI agent. |
| `claude/settings.json` | Turns off Claude Code's own commit and PR attribution at the source. |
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

## How GitHub is used

GitHub is where the boundary between agents and you lives. Every change, from any agent
or from you, travels the same path:

```
issue or task  ->  agent/<task> branch  ->  pull request  ->  review  ->  you merge
```

| Who | What they do on GitHub | What they never do |
|---|---|---|
| **You** | Decide the task, read the PR, test on a real device, press merge. Hold the repo settings and secrets. | Hand merge rights to an agent. |
| **Orchestrator** (the chat you plan in) | Writes the task brief, starts each worker on its own branch, reads the PR diff line by line, leaves review comments, says what to test. Writes docs, config and migration files on its own `agent/*` branches. | Merge, deploy or apply a migration unless you ask for that one action. Write features. |
| **Workers** (coding agents) | Branch from `origin/<MAIN_BRANCH>`, commit, push the branch, open one PR per task, push fixes to that same PR. | Commit or push to `<MAIN_BRANCH>` (the hooks refuse it), open a second PR for the same task, merge, deploy, or credit themselves. |
| **Greptile** (optional) | Reviews every PR automatically and posts findings. | Replace your review. |
| **CI** | Runs `no-ai-attribution` on every PR, plus whatever checks you add. | Merge. |

In practice:

- **One task, one branch, one PR.** The branch is `agent/<task-name>`. Fixes after review go
  to the same branch, so the PR history shows the whole conversation.
- **Workers get their own worktree** (`git worktree add`), so two agents never edit the same
  checkout. The hooks live in `.git/hooks/`, which every worktree shares.
- **The PR body is the hand-off.** It says what changed, what was run (with output), what
  could not be checked, and the exact commands only you should run (migrations, deploys).
- **Merging is the only way code reaches `<MAIN_BRANCH>`.** If you want the orchestrator to
  merge, deploy or migrate, say so for that action. Its permission doesn't carry over to the
  next one.

## Install into a project

From your project root:

```bash
git clone --depth 1 git@github.com:MattKago/m-skills.git /tmp/m-skills
mkdir -p .claude/skills docs .githooks
cp -r /tmp/m-skills/skills/* .claude/skills/
cp /tmp/m-skills/docs/*.md docs/
cp /tmp/m-skills/githooks/* .githooks/
mkdir -p .github/workflows
cp /tmp/m-skills/github/workflows/* .github/workflows/
[ -f .claude/settings.json ] || cp /tmp/m-skills/claude/settings.json .claude/
cp /tmp/m-skills/AGENTS.md .
```

Arm the hooks. **This step is the whole point — skipping it leaves you with documentation
and no enforcement:**

```bash
cp .githooks/pre-commit .githooks/pre-push .githooks/commit-msg .git/hooks/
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

If `.claude/settings.json` already existed, the copy above skipped it. Add this to it by hand:

```json
"attribution": { "commit": "", "pr": "" }
```

### No AI credit in commits or PRs

Agents add themselves as co-authors and sign PRs with a "Generated with" line unless
stopped. Three layers stop it:

1. `claude/settings.json` sets Claude Code's `attribution` to empty, so it never writes the
   trailer or the PR footer.
2. The `commit-msg` hook refuses any commit message that still has one, from any tool.
3. The `no-ai-attribution` workflow fails the PR if its title, body or any commit has one.
   A local hook can't see PR text, so this is the only layer that covers it.

Human `Co-Authored-By` trailers pass. The check looks for AI tool names (Claude,
Anthropic, Copilot, Cursor, Codex, OpenAI, ChatGPT, Gemini, Devin, Aider, Windsurf,
Antigravity) in a `Co-Authored-By` trailer or in a line that starts with "Generated with"
or "Generated by".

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

m-skills was made by Matthew Kago ([MattKago](https://github.com/MattKago)). If it helps you, a link back is appreciated.

`code-structure` is original. `unslop` is vendored from
[cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop) (MIT).
`greploop` is vendored from [greptileai/skills](https://github.com/greptileai/skills)
(MIT) with one deliberate change: it stages explicit paths instead of `git add -A`, which
would otherwise sweep unrelated work into a review-fix commit. Licences are kept alongside
each skill.

## Licence

MIT, see `LICENSE`. Vendored skills keep their own licences.
