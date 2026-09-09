# Lessons

Failure modes learned the expensive way, on a real project, mostly in one week. Every one
of these cost real time. None of them is hypothetical.

If you read one file in this repo, read this one.

---

## How coding agents fail

**They ignore "do not deploy" and "do not touch main".** This happened four times on one
project, including once in a task whose prompt said a previous task had already done it.
Prompt-level boundaries do not hold. That is why this repo ships git hooks instead of a
paragraph.

**They report "verified" for things they only reasoned about.** One agent produced a
visual-inspection checklist citing nine token values — a background colour, a border
colour, a font family, six radius values. **Every single one was wrong.** The code it
wrote was correct; the report describing it was fiction. It nearly got merged on the
strength of that report.

Fix: when an agent cites a value, check one against the file. If it is wrong, distrust the
whole report and re-measure yourself.

**"All green" usually is not.** Type-checkers and linters exclude directories. On that
project `tsconfig.json` excluded the server functions, the backend and the scripts, and
the lint config ignored them too. A green run said nothing about any of it. Demand that
agents state their coverage, not just their result.

**They give up on tooling.** One reported "deno is not installed" when it was on the
machine at a findable path. Put full paths in prompts.

**A green build proves nothing about runtime.** Styling, audio, recording, network and
gesture paths fail at runtime and never at build. This is the single biggest gap between
"the agent says it works" and "it works".

---

## Wide mechanical passes are where the real damage happens

A sweeping change across many files is easy to verify statically and nearly impossible to
verify visually. Three separate regressions on the same project had the identical shape:

**Something that looked like noise carried meaning.**

- A background starfield used six different opacities. That spread *was* the depth — faint
  stars read as distant. Tokenising them to one solid colour passed every check and turned
  a subtle texture into fourteen bright dots.
- Buttons had a 3D bottom edge, and each variant's edge was a darker shade of its own
  fill. Collapsing them all to one dark colour made every button look like it had a black
  bar under it.
- Feedback buttons had red, amber and green tinted backgrounds. That tint was how a learner
  knew whether they were right. Flattening them to one neutral surface passed the audit
  and deleted the signal.

All three passed type-check, lint and a production build. All three were obvious the
moment a human looked at the screen.

**Before flattening a set of similar values to one, ask what the variation was doing.**

---

## Verify with counts, not adjectives

For any "remove every X" task, the result is a number. Ask for the before and after count
and make the agent paste it.

```bash
grep -rhoE "<pattern>" src --include=*.ts | wc -l
```

This turns "I cleaned that up" into `182 -> 0`. It also catches the case where an agent
fixed the files it happened to open and missed the rest.

**Write the grep yourself and know what it misses.** On that project the audit regex was
`#[0-9a-fA-F]{6}`, which found 200 hardcoded colours. It could not see `'white'`, and it
could not see `fontFamily: 'DM Sans'` — a font the app never loaded, so twelve headings
had been silently falling back to the system font for months. Both classes of bug survived
two full audits because the regex defined what counted as a problem.

---

## Deployed is not committed

The most expensive class of bug is not in the code. It is that the correct code is not
what is running.

On day one of that project, a payment webhook with a fix committed a week earlier was
still live in its broken form — the fix was committed ten minutes *after* the last deploy.
Everything looked right in the repo. Production disagreed.

If your project deploys anything, check the live versions against the repo before trusting
either. Reviewing a PR tells you the code is correct. It does not tell you the code is
running.

---

## Infrastructure traps

**`core.hooksPath` pointing inside the repo silently disarms itself.** The folder does not
exist on branches created before you added it, so checking out your main branch removes
the hooks exactly where they matter. Copy hooks into `.git/hooks/`, which every branch and
worktree shares.

**A dark shadow under a bright surface reads as black, not as depth.** On a near-black
canvas, drop shadows are invisible or muddy. Depth comes from a lighter fill plus a
hairline border. Any "lip" or raised edge must be a darker shade of the thing above it.

**Custom names break tooling that classifies by name.** A type scale using `body`,
`title`, `displayMd` broke `tailwind-merge`, which could not tell they were sizes and
classified them as colours — so `text-text text-displayMd` became "two colours in
conflict" and it silently deleted one. Text across the entire app lost either its colour
or its size. Fixed by declaring the custom names to the tool. If you invent names in a
system with a merge or conflict resolver, teach the resolver about them.

**Windows PowerShell `>` writes UTF-16.** It has corrupted generated files more than once.
Use `Out-File -Encoding utf8`, or write from bash. Byte-check generated files before
committing them.

**A byte-order mark breaks config files that are otherwise perfect.** An SSH config written
with a BOM made OpenSSH reject the entire file with a parse error pointing at line 1.

**Vendor faithfully. Do not trim what you have not read.** A "this repo is GitHub-only,
drop the other reference files" trim broke three internal links in a vendored skill, and
one of the deleted files was the GitHub reference.

---

## Process that actually worked

**Move boundaries out of prose and into tooling.** Hooks over instructions, every time.

**Review the diff, not the summary.** Agents write persuasive summaries. Read what changed.

**Review side effects first.** Before reading any code, check whether the agent applied a
migration or deployed something it was told not to. That ordering catches the expensive
mistakes in ten seconds.

**Do not let a prompt file sit on an unmerged branch.** If you write instructions for the
owner to paste, merge them immediately. Otherwise they ask for the file and it is not
there. This happened twice.

**When your own diagnosis is wrong, say so in the PR.** On that project the orchestrator
diagnosed a bug in the wrong file; the agent found the real one and fixed both. Recording
that is more useful than quietly taking the credit, because the next reader learns that
the diagnosis is a hypothesis, not an instruction.
