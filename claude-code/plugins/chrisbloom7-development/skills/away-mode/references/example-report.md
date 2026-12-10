# Example end-of-run reports

Two samples of the single report Step 4 produces: a completed run, then a run stopped by a hard
blocker.

## Completed run

Every name, number and detail is invented; the shape is what matters: PR stack first, then held
questions with recommendations, then defaults applied, then what was left for the user.

```
Away Mode is finished: the whole queue is done, nothing is merged, and all three PRs are waiting
for you.

Pull requests

| PR                                        | Base    | State                 | Waiting on        |
|-------------------------------------------|---------|-----------------------|-------------------|
| web-app #101, rename "teams" to "groups"  | develop | Draft, question label | your four answers |
| docs #52, spec update and changelog       | main    | Draft, question label | its one question  |
| shared-config #7, wording in the agent brief | main | Ready                 | nothing           |

Design #98 is merged. Plan #99 is still open and unmerged, and I treated it as pre-approved while
working.

What #101 does
- Word changes only, in user-facing copy.
- A naming test now bans the old word, with an allowlist for admin screens.
- Checks: the full test suite passes (1200 runs, 0 failures); linter and security scanner are clean.
- Browser tests: 0 failures on the last two full runs. One earlier run had a single failure that I
  did not identify and that did not reproduce.

Held questions on #101 (each has a recommendation in the PR body)
1. Legal pages: words changed, effective date not bumped. Recommendation: no bump.
2. Admin screens keep the old word. Recommendation: keep.
3. Admin add/remove labels still use the old word. Recommendation: change in one follow-up.
4. Emails, receipts and export headers (about 20 strings) still use the old word. Recommendation:
   change in a follow-up.

Held question on #52: rewrite the spec body now? Recommendation: wait for the next step, which
changes the rules those sections describe.

Defaults I applied
- Strings keep today's meaning, with only the noun changed.
- One proposed copy line was not added.
- Account menu and page title unchanged.

Left for you
- The pricing page still uses the old word, because that text describes a limit, not the object.
- A skill uses a term the app's wording rules ban. Not fixed; suggested as a follow-up.

Once you've answered the questions, I'll apply the answers, mark #101 and #52 ready and remove
their question labels.
```

What to notice:

- Every Draft says what it is waiting on, and every held question carries a recommendation.
- Defaults the run applied on its own are listed, so the user can overrule them.
- A test failure that could not be explained is reported, not hidden.

## Run stopped by a hard blocker

Same shape, but the report leads with the blocker, lists the denied command with the exact allowlist
entry to add, and accounts for every item: done, skipped, blocked and not started.

```
Away Mode stopped early on a hard blocker: 2 of 5 items are done, nothing is merged.

Hard blocker
- `git push` was denied and nobody was present to approve it. Items 3, 4 and 5 all need a pushed
  branch, so none of them was started. The run may have looked silent from outside; it was waiting
  on that prompt.

Commands denied or needing approval
- `git push origin <branch>`: add `Bash(git push:*)` to the project's allowed commands before the
  next run.

Done, but not pushed (so no PRs yet)

| Item | Local branch      | Base | Waiting on |
|------|-------------------|------|------------|
| 1    | fix-pagination    | main | the push   |
| 2    | add-export-option | main | the push   |

Skipped or blocked
- Item 2's header names are held on one question, answered by default (keep current names).

Not started
- Items 3, 4 and 5, which depend on a pushed branch.

To resume: allow the command above, then say "continue Away Mode"; I will push both branches, open
the PRs (Drafts where a question is held) and carry on with items 3 to 5.
```

### Other hard blockers

A denied command is only one kind. The first line of the report reads like this for the others;
the rest of the report keeps the same shape.

- **Access:** "Hard blocker: the deploy token expired (401 on every API call). All 3 remaining
  items need it."
- **Failing base:** "Hard blocker: `main` fails CI on a change I did not make. Every remaining
  item rebases onto it."
- **All items held:** "Hard blocker: the 3 remaining items each wait on a held answer. Nothing is
  left that I can do without you."
