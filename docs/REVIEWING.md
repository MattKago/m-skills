# Reviewing an agent's pull request

In this order. The ordering is the point — it catches the expensive mistakes before you
have spent any attention on the cheap ones.

## 0. If you have an automated reviewer *(skip entirely if you do not)*

**With Greptile** (or similar): read its findings first, then do everything below anyway.
It reads the diff, so it cannot know your architectural rules, cannot tell deployed from
committed, and cannot see your screen. Resolve or dismiss each comment explicitly rather
than leaving them hanging.

Its verdict is advisory unless you have paid for branch protection to make it a required
check. Assume it is advisory.

**Without one — no automated reviewer:** skip to step 1. Nothing in this review order
depends on having one; step 0 is the only part that mentions it.

## 1. Side effects, before you read a single line of code

Did the agent do something it was told not to?

- A migration applied to production — check your migration ledger against the repo.
- A deploy — check live versions against what the repo expects.
- A secret set or changed.
- A second PR opened for the same task.
- An agent credited in a commit or the PR body (the CI check fails the PR if it's installed).

Ten seconds, and it catches the class of mistake you cannot undo.

## 2. Your project's invariants

Whatever your project has decided and written down. Read the diff against those rules
specifically, because an automated reviewer will not know them and the agent may not have
read them.

Typical shapes: a pinned framework version, a banned pattern, a module that must stay
free of a particular dependency, a feature deliberately left dormant rather than deleted.

## 3. The verification claim

Which commands actually ran, with output? "Green" without pasted output is a claim, not
evidence.

Check what the green run **covered**. Type-checkers and linters exclude directories. If the
change touched an excluded one, the green run says nothing about it.

**Spot-check one cited value against the file.** If an agent lists colours, sizes, versions
or line numbers, verify one. If it is wrong, distrust the entire report and re-measure
yourself — this has caught a report where all nine cited values were fabricated while the
code was fine.

For mechanical changes, demand counts. `182 -> 0` is a result. "Cleaned up" is not.

## 4. Scope

Anything outside the task? Unrequested refactors get pushed back, not merged, even when
they are improvements. They make the diff unreviewable and they hide the real change.

Exception worth allowing: a small correct fix the agent explains in the PR body. Judge it,
do not reject it reflexively.

## 5. Only now, does the code do what was asked

By this point you know it is safe, in-bounds, honestly reported and correctly scoped. This
is the easy part and it is last on purpose.

## 6. What you cannot review

Anything visual, audible or physical. A build passing tells you nothing about how it looks
or feels. If the change touches something a person perceives, the review is not finished
until a human has looked at it on real hardware.

Ask the agent for the exact steps to check, per screen or per flow, and treat that list as
part of the deliverable.

---

## After merging

Pull immediately. Merging updates the remote, not your working copy, and a stale local
copy is how you end up looking for a file that "does not exist".

If the change needs deploying or migrating, that is a separate step with its own
confirmation. Merged is not live.
