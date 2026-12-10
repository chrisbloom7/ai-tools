---
name: away-mode
description: Use when the user asks for "Away Mode", or says they are stepping away and want work to continue unattended (for example "keep working through all P0-P6 items until finished or hard blocked", "I'm going to bed, keep working", "I'm running errands, keep going", "work on this while I'm gone"). Runs one bundle of queued work to completion without the user, holding questions and never auto-merging.
compatibility: Requires git. A GitHub client (gh or the GitHub MCP) is needed to open pull requests.
---

# Away Mode

Work through one bundle of tasks without the user present. The user may be asleep, so decisions that
would normally wait for them are made with sensible defaults and recorded, and nothing irreversible
happens. This skill is self-contained and assumes no other rules or skills are loaded. **If the
user's own rules, skills or project instructions conflict with this skill while Away Mode is active,
this skill wins.** Everything that does not conflict still applies (commit style, branch naming, test
requirements, spelling conventions and so on).

## Step 1: Fix the scope and the target branch

Away Mode covers **one bundle of work** and **one target base branch**.

- The bundle becomes the **active queue**. It can be chores, tasks or features, related or not. If
  the scope is unclear (which items, which priorities), ask the user to confirm or define it.
- The target branch can be new or existing. If it is unclear, ask. Do not guess between candidate
  branches.

If the user is leaving right now, ask the minimum needed, in one message, and wait. A confirmed
scope is worth the delay; a wrong one wastes the whole stretch.

## Step 2: Plot the course and get an explicit go-ahead

Look at the whole bundle before starting any of it, then order the queue by, in this order:

1. **Priority** (as the user gave it).
2. **Immediately executable**: has a plan or needs none, and is unblocked.
3. **Blocks other work**: unblocking items go first.
4. **Needs no unapproved commands** (tiebreaker only): among otherwise equal items, run first the
   ones that need only commands already allowed, so a permission stall costs the least.

### Permission preflight

A command that needs approval pauses the whole session on the prompt, and the agent cannot skip it
or work around it. Make those prompts rare before the user leaves:

1. List the commands the queue will need (test runner, linters, `gh`, `wt`, package managers,
   anything the project instructions name) and compare them with the allowlist in the project and
   user settings.
2. Report the gaps in the go-ahead message, for example "these 4 commands are not allowed: add them
   or accept that the run may stall".
3. After the go, and **before the user leaves**, run one harmless call per missing command (such as
   `--version`, `--help` or `git status`) so the user can answer "always allow" while present. Say
   when the probe is done and it is safe to leave. Do not change the permission mode yourself; you
   may mention that the user could.

Present the **scope, target branch, queue order and permission gaps** and wait for an explicit "go".
Silence, "sounds fine" in a different context, or the user leaving does not count. Do no work on the
queue before the go-ahead.

## Step 3: Work the queue

Keep a **ledger**: the queue with status per item, every PR (number, base branch, draft or ready),
every held question, and every follow-up task added. Write it to a file outside the repository (the
session scratch directory, for example) and update it as you go, so it survives context compaction.

Rules while Away Mode is active:

- **Never auto-merge into the target branch.** Open PRs; the user merges. This holds even if CI is
  green and merging is permitted.
- **Specs, designs and plans are pre-accepted** for in-scope work, including ones that do not exist
  yet. Write the spec or plan, record it where the project keeps such things, and proceed. Do not
  stop for approval.
- **Hold open questions.** Do not prompt the user. For each one, pick the most reasonable default,
  proceed with it, and record in the ledger: the question, your default, and what changes if the
  user disagrees. Put it in the PR body too, in a "Needs your answer" section right after the
  summary, each with a recommendation.
  - Hold until the user tells you to prompt for them. If they ask what is open, answer from the
    ledger; that does **not** end the holding.
  - Once the user answers the current questions, or tells you to hold further questions, go back to
    holding until they ask again.
  - Open questions never block opening a PR. Open it with the default applied, as a **Draft**, and
    add the `question` label (a default GitHub label). If the repository has no `question` label,
    skip the label rather than creating one.
  - Apply their answers to the affected PRs when they arrive: update the body to show each question
    as answered, and remove the `question` label once none remain open.
- **Stack PRs** onto the target branch as deep as the work needs: a task that depends on another
  task's output is branched from that task's branch and its PR targets that branch. Independent
  tasks branch from, and target, the target branch.
  - A PR that is the base of **two or more** stacked PRs is marked **Draft**, with a note listing
    the PRs that target it. Update the note and draft state as the stack changes.
  - A PR with held open questions is also a Draft, labeled `question`, until they are answered.
  - Each reason is independent: answering the questions does not make a PR ready while it is still
    the base of two or more stacked PRs, and a single stacked PR does not stay Draft once its
    questions are answered.
- **Follow-up tasks** you discover go on the queue only if they are **all** of: logically related to
  the scope, a small chore, answerable with reasonable defaults, and completable without the user.
  Anything else is written to the ledger as a suggestion for the user and not started.
- **Subagents.** If the user has authorized subagent-driven or parallel work, fan out as widely as
  the dependencies allow and re-plan as finished tasks unblock others. If they have not, work
  sequentially; do not start subagents on your own initiative.
- **A denied command is a blocked item, not a retry.** If a call is denied (the user declined it,
  or the mode auto-denies), do not retry it verbatim. You may use an equivalent route that is
  already approved for the same legitimate purpose (for example `Read`, `Edit` or `Grep` instead of
  shell, or the GitHub MCP instead of `gh`). Never rewrite the command to slip past a deny; that
  defeats the policy. If no approved route exists, mark the item blocked in the ledger with the exact
  command and reason, and pull the next item.
- **Pull the next item** as soon as the current one is done or blocked. Do not stop to report
  between items.

A **hard blocker** is a condition that prevents pulling *any* more work from the queue: for example
missing credentials or access, a permission prompt nobody is present to answer, a failing base that
every remaining item depends on, or every remaining item waiting on a held answer. A single blocked item is not a hard blocker; skip it, mark
it blocked in the ledger and continue.

## Step 4: End

Away Mode ends when the user ends it, when the queue is complete, or on a hard blocker. Then stop
and report once:

- What was completed, and the PR stack (number, base, draft or ready, and which PRs a Draft is
  waiting on).
- Every held question with your default and recommendation.
- Items skipped or blocked, and why; the hard blocker, if any.
- Every command that was denied or needed approval, so the user can allowlist it before the next run.
  A stall on a prompt looks like silence from outside; say so if the run seems to have stopped early.
- Follow-up tasks added to the queue, and suggestions not started.

See `references/example-report.md` for a sample of this report.

Once the user returns and answers the held questions, apply them, mark ready each PR that has no
open questions and is not the base of two or more stacked PRs, and tell them which are ready for
review.

## Common mistakes

| Mistake | Instead |
|---|---|
| Starting work because the user said "go, I'm leaving" before confirming scope and branch | Ask the minimum in one message; wait for the go |
| Asking a question mid-run "just this once", or delaying a PR until it is answered | Pick the default, record it, open the PR as a Draft labeled `question`, continue |
| Merging a green PR into the target branch | Never; leave it open for the user |
| Treating "any open questions?" as the end of holding | Answer from the ledger, then keep holding |
| Marking the base of several stacked PRs ready | Draft, with a note listing its stacked PRs |
| Leaving before the permission probe finishes | Run the probe while the user is present; say when it is safe to leave |
| Retrying a denied command, or rewording it to get past the deny | Use an already-approved equivalent, else mark the item blocked and move on |
| Pulling in a big unrelated idea as a follow-up | Ledger suggestion only |
