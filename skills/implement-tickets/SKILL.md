---
name: implement-tickets
description: Work through open tickets, one subagent per ticket running Matt Pocock's /implement, committing each. --ask (default) stops for calls that belong to the user; --autonomous parks them and goes as far as it can.
disable-model-invocation: true
---

Requires Matt Pocock's skills (`mattpocock/skills`): `implement`, `tdd` and `code-review`, and the issue-tracker docs that `setup-matt-pocock-skills` writes to `docs/agents/`.

Drain the ticket **frontier** one ticket at a time: each ticket goes to its own fresh subagent, you verify its work, then recompute the frontier, since finishing a ticket can unblock the next. Run until the frontier is empty, then leave one review-notes file.

## Arguments

`/implement-tickets [scope] [--ask | --autonomous]`

- **Scope**: a feature slug or a list of tickets; default every open ticket.
- `--ask` (default): the user is present. A wrong unattended call costs more to undo than a pause costs to wait.
- `--autonomous` (alias `--yolo`): the user is away. Go as far as possible.
- Without a flag, read `IMPLEMENT_TICKETS_MODE` (`ask` or `autonomous`) the way step 3 reads `USAGE_GATE_CMD`.

## The three-way sort

Applies to you and every subagent. Mode: [ask | autonomous].

- **Yours**: an implementation detail inside the ticket's stated approach, reversible, with nobody named on it. Take your recommendation and log it under **Decisions taken without you**.
- **Not yours**: anything the ticket asks a named person to confirm or answer; architecture, library choice, cost, security, privacy; a product, metric or copy definition the spec leaves open; a scope change (adding, cutting, or reshaping acceptance criteria). Never pick one. Handle it per the mode:
  - `ask`: stop that part and hand back the question with options, trade-offs and a recommendation.
  - `autonomous`: park it: record the question, options and recommendation on the ticket, leave it `ready-for-human`, and do only work that does not need the answer.
- **Hard stop** (both modes): anything that risks user data, is irreversible, or acts outside the repo: writes to an external service (the issue tracker included when it is not local files), deploys, pushes, remote shells, deletes outside git. Read-only lookups are fine. The user can approve a specific write in this session; that approval covers that write only, not similar ones later. Without it, write the exact proposed change (and a numbered click-list where a human must act) where the user will see it, and leave that part.

## Tickets

Use what `docs/agents/issue-tracker.md` says about where status, comments, acceptance boxes and blocking live:

- **Local files**: edit them and commit them with the code.
- **Hosted tracker** (Linear, GitHub Issues): every write is a hard stop unless approved this session. Without approval, put the hand-back, ticked boxes and status change in the review notes as **proposed tracker updates**.
- **Review notes** go in the feature's ticket folder for local files; otherwise in a gitignored scratch path, or the equivalent the repo's docs name. In a shared repo, commit them only if its docs say to.

## Steps

1. **Sync before work.** Run `git fetch origin`, then `git pull --ff-only` on the current branch. Then check `origin/main` for work finished elsewhere: `git log HEAD..origin/main`, plus each local ticket file as it stands there (`git show origin/main:<path>`); for a hosted tracker, the tracker's state. If main holds commits the branch lacks, merge `origin/main` into the branch. If the pull is not a fast-forward or the merge conflicts, run `git merge --abort` if a merge is in progress, keep the branch as it was, log it under **Needs your call**, and leave tickets resolved on main (and their dependents) out of the run. Done when the branch matches its remote and you can name every ticket already resolved.

2. **Map the tickets.** Read the repo's `AGENTS.md` and `docs/agents/issue-tracker.md`. List every ticket with its status, blockers, and any unanswered question to a named person. Done when you can name the frontier: tickets that are `ready-for-agent`, with every blocker resolved and no question waiting on a named person's answer, ordered by ticket number.

3. **Check usage.** Skip this step if the environment variable `USAGE_GATE_CMD` is unset or empty. Otherwise run it in a shell before every dispatch, the first included. Exit 0 means continue. Any other exit, or a command that cannot run, means stop: do not dispatch, go to step 8, record "stopped by usage gate" with the command's output, and end the run. Never interrupt a ticket already in flight; the check happens only between tickets. Done when the command exited 0 or the run has gone to step 8.

4. **Dispatch the next frontier ticket.** Spawn one subagent with `model: "sonnet"` (the default; use another model if the user asked for one), in the foreground, with the brief below filled in. Wait for its hand-back before anything else.

5. **Settle not-yours calls.**
   - `ask`: ask the user every call and hard stop from one hand-back in one round: options, trade-offs, a recommendation each. Their reply may use `silent-consent` or `yes-to-the-rest`. Resume the same subagent with `SendMessage`. Park any call the user defers.
   - `autonomous`: list each parked call under **Needs your call**.

   Done when the subagent has sent its final report.

6. **Verify the hand-back.** The report is a claim. Check it yourself: the working tree is clean, the commit exists, the full test suite passes when you run it, and any checkable acceptance box (a search that must come back empty, a file that must be gone) holds. Fix small gaps yourself or send them back to the same subagent with `SendMessage`. Done when every claim you can check is confirmed.

7. **Recompute the frontier** and return to step 3. A ticket left `ready-for-human` (a parked call or a hard stop) blocks every ticket that needs the parked part; skip those too. Done when the frontier is empty.

8. **Write the review notes** to `review-notes.md` where Tickets says. Sections, each kept to what applies:
   - **Stopped early**: only when the usage gate closed. "Stopped by usage gate", the command's output, and the frontier tickets left undone.
   - **Needs your call**: parked not-yours calls (`autonomous`), unanswered ones (`ask`), hard stops awaiting approval, proposed tracker updates, and sync failures from step 1.
   - **Decisions taken without you**: "Yours" calls only, one line each, gathered from every hand-back.
   - **Unverified**: what only a real system run can prove.
   - **To deploy**: numbered steps for the user.
   - **Commits** and final test counts.

9. **Report in chat**: one table of ticket, commit, state; then the user's calls, the unverified items, and the deploy steps, each pointing at the review notes. If the usage gate stopped the run, say so first.

## Subagent brief

Fill in the bracketed parts. The subagent starts cold, so the brief carries everything.

```
Implement one ticket in the repo at [repo path], on branch [branch]; stay on it.
Mode: [ask | autonomous].

Ticket: [ticket id or path]. Spec: [spec path]. Tracker: [local files | hosted, read-only].
Read both fully, plus AGENTS.md, the glossary or domain docs, docs/agents/*.md,
and the code the ticket touches.
[Context from earlier tickets: commits, new helpers, anything removed, the
user's answers, calls parked on tickets this one depends on.]

Follow ~/.claude/skills/implement/SKILL.md, and the tdd and code-review skills it
names (read their SKILL.md files under ~/.claude/skills if the Skill tool cannot
reach them). Review the diff since [last commit].

[Paste "The three-way sort" verbatim, mode filled in.]
[Writes the user approved this session, each named exactly. Ticket-specific hard
stops, e.g. "the shared doc needs the user's yes: read it, propose the change,
write nothing".]

In ask mode, gather every not-yours call and hard stop you can see, report
them back (options, trade-offs, recommendation each), and wait for the answers.

When done:
- Tick the acceptance boxes you completed. Set the status to resolved only if
  every box is done, otherwise ready-for-human. Append a dated hand-back to the
  ticket's comments. On a hosted tracker without an approved write, report
  these as proposed tracker updates instead.
- Commit: "Resolve <ticket>: <what>", or "<ticket>: <what>" if anything is left.
- Rebuild any uploadable artifact the repo's conventions call for.

Report back, concise:
1. Commit hash and files changed
2. Acceptance boxes done vs left, and why
3. Every "Yours" call, one line each
4. Every parked call and hard stop, with the proposed change
5. Proposed tracker updates, if any
6. Test results, pass and fail counts per suite
7. Anything the user must do to deploy or verify
```
