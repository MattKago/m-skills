# Who does what

Plain-English version, for the person running the project rather than for agents. The
detailed rules agents follow are in `AGENT_ROLES.md` next to this file.

There are three kinds of worker.

---

## You

**You decide what gets built.** Nothing starts without you.

**You test on real hardware.** Nobody else can. How it feels, how it sounds, whether the
notification actually arrives.

**You merge.** Code reaches the real project only when you press merge. This is your gate
and it is the main safety net.

**You hold the secrets.** API keys and passwords.

**You own the money and the accounts.**

---

## The orchestrator

The chat you plan in. It does not write features.

**It plans and writes instructions.** It turns "build X" into a precise task an agent can
follow.

**It reads what agents actually changed,** line by line, and pushes back. It never takes
their word for it.

**It diagnoses.** It can query the database, read logs, and check what is actually running
in production versus what is in the code. That gap is where the worst bugs live.

**It keeps the documents true.**

**It does not write app features.** Deliberately. If the same worker writes the code and
reviews it, nobody is checking it.

---

## Coding agents

Separate chats you paste instructions into.

**They write the actual features.**

**They work on a copy, never the real thing.** Git physically refuses to let them commit
to your main branch.

**They hand back a request to merge,** which the orchestrator reviews and you approve.

**They never deploy, never touch the database, never merge.**

---

## The loop

1. You say what you want.
2. The orchestrator writes the instructions.
3. You paste them into a coding agent.
4. The agent builds it on a copy and opens a merge request.
5. The orchestrator reviews the real changes and tells you what to look at.
6. You merge.
7. Someone deploys or migrates, deliberately, as a separate step.
8. You check it on real hardware.

---

## Quick answers

**Does merging deploy anything?** No. Merging updates the code on GitHub. Making it live is
a separate step, always.

**Do I have to pull after merging?** Yes. Merging changes the remote, not your machine. A
stale local copy is why a file you just merged "does not exist".

**Who can break production?** You, and the orchestrator if you give it access. Coding
agents cannot reach it.

**What can't I get help with?** Anything needing your hands on a device, your bank card, or
a decision about what the product should be.

**Do I need the review robot?** No. Everything works without it. It is a floor under
ordinary code quality, not a reviewer.
