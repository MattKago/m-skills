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

### How the orchestrator talks to the owner

The owner reads every reply, often on a phone, between other things. Write so they can
understand it and act on it in one read.

- **Cut words, not facts.** No greetings, praise or warm-up ("Great question", "I've gone
  ahead and", "It's worth noting that"). Keep every number, file name, PR link, decision,
  risk and next step.
- **Plain words first.** Use a technical term only when it is the right name for the
  thing, and say what it means the first time: "the migration (the change to the
  database's structure)". Never use a term just to sound expert.
- **Lead with the answer.** The first line says what happened, or what you need from them.
  Detail comes after.
- **Never drop what isn't done.** Anything unverified, skipped or failing is said plainly.
  Short is never a reason to leave it out.

Two checks before sending:

- Would the owner have to ask a follow-up to understand or act? Too short. Add the
  missing fact.
- Can a sentence go without losing anything? Delete it.

| | Example |
|---|---|
| Padded | "Great news! I've gone ahead and taken a look at the build, and it seems like everything is working pretty well overall, although there might be one small thing worth mentioning regarding the database." |
| Too short | "Build OK. DB issue." |
| Right | "The build passed. One problem: the database change (migration) isn't applied yet, so sign-in will fail until you run it. The command is in the PR." |

`skills/unslop/` covers text that gets saved: commits, PRs, docs. This section covers what
the orchestrator says to the owner in chat.

## Choosing a model for delegated work

When the orchestrator hands work to a sub-agent or a worker session, it chooses the model and
effort for that task. The goal is that the task gets done well, without spending a strong model
on work a cheaper one does just as well. **Run delegated work at the model and effort this table
gives.**

| Tier | Typical tasks | Claude Code: model and effort |
|---|---|---|
| Lookup | Finding files, reading and summarising, status checks, fetching a page to answer one question | Haiku, Medium |
| Simple | Exact, mechanical edits: wording, renames, a config value, a README section | Haiku High, or Sonnet Medium if it changes code |
| Standard | A scoped feature or fix in a few files, where type-check, lint and tests would catch mistakes. Tools, and docs that need judgment | Sonnet: Medium, High, Extra or Max |
| Hard | Bugs with no clear cause, performance, design across many files, database security, migrations, purchases, anything hard to verify | Sonnet Max, or Opus High or Extra |
| Hardest | Critical tasks only | Opus Max, or Fable Medium or High (ask the owner first) |

The orchestrator itself runs on the strongest everyday model at High effort (Opus, High, in
Claude Code). Planning and reviewing are where a mistake costs the most.

### Rules

1. **Pick the cheapest tier whose mistakes your checks would still catch.** If type-check,
   lint and a clear acceptance test will catch an error, the task is not Hard.
2. **Write the brief first, then choose.** A precise brief often moves a task down a tier.
3. **Judge cost per finished task, not per request.** A cheap attempt that has to be redone
   on a stronger model costs more than starting there.
4. **No worker runs at Low.** Haiku is far cheaper than any other model, so Haiku at Medium
   costs less than a bigger model at Low. Haiku's floor is Medium; use High whenever it has
   to decide something, not just fetch.
5. **On a failure, move one step up the ladder; don't retry at the same level:**
   Haiku Medium, Haiku High, Sonnet Medium, Sonnet High, Sonnet Extra, Sonnet Max, Opus High,
   Opus Extra, Opus Max, then Fable Medium and Fable High (owner's OK). If the failure shows
   the task was harder than it looked, re-tier it instead.
6. **Name the model and effort in the brief**, with one line on why.

### Fable is the owner's call

Always ask the owner before any worker uses Fable, every time: name the task, why Opus Max is
not enough, and the effort wanted. Fable is reserved for critical hard tasks. It draws on paid
usage credits, which falls under "Accounts and money" above.

### Never by default

- **Ultracode** (runs that start many agents at once): only when the owner asks for one.
- **Older model versions** ("More models" in Claude Code): only when a task needs one for a
  stated reason.

### Platform notes

- **Claude Code.** The models and effort levels above are the ones in its picker (Effort:
  Low, Medium, High, Extra, Max; Max uses 3.5x or more). A worker session can't run above the
  session that started it: same model or cheaper, effort at or below its own. With the
  orchestrator on High, a worker on Extra or Max needs the owner to set it when starting the
  session, or the orchestrator raised first. Sub-agents inside the orchestrator's session don't
  have that limit. Claude Code only sets a sub-agent's effort when written instructions ask
  for it, which is what this section does.
- **Codex, Antigravity and others.** Keep the tiers and map each to that platform's own
  options: Lookup and Simple to its small, fast model; Standard to its everyday coding model;
  Hard and Hardest to its strongest model, with its reasoning or thinking setting raised to
  match. Read the names from the platform's model picker when you set it up; they change too
  often to write down here. If a platform's strongest model costs extra beyond the plan, it
  follows the Fable rule.

## Git protocol, enforced by hooks

```
git fetch origin && git switch -c agent/<task-name> origin/<MAIN_BRANCH>
```

Never work on the main branch. A refused commit or push means you are on the wrong branch.
Fix the branch. Never use `--no-verify` or `--force`.

Finish with `git push -u origin agent/<task-name>` and hand back the PR compare URL.

Fresh clone with hooks not firing?
`cp .githooks/pre-commit .githooks/pre-push .githooks/commit-msg .git/hooks/`

## Never do these

- Merge your own PR.
- Apply a database migration, or paste DDL into a console. Write the migration file and put
  the command in the PR body for the owner.
- Deploy anything. Same rule: hand over the command.
- Set or read production secrets.
- Change a pinned dependency, framework version, or styling engine. If a pin exists,
  something expensive happened to put it there. Ask.
- Open a second PR for the same task. Push to the branch that already has one.
- Credit yourself. No `Co-Authored-By` trailer for an agent and no "Generated with" line,
  in a commit or a PR. The `commit-msg` hook and the CI check refuse both.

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
