---
name: handoff-to-new-thread
description: Use when the user wants to wrap up the current thread and hand ongoing work to a fresh thread. Save and push the task's work to GitHub, then provide a concise, self-contained prompt for the new thread.
---

# Handoff to New Thread

Do two things: get the current task's work onto GitHub and give the user a short prompt they can paste into a fresh thread.

## Save and push

- Read the repository instructions and inspect the current branch, changes, and remote state. Include all work belonging to this task, including useful unfinished work; preserve unrelated changes and exclude secrets and local-only artifacts.
- Run the relevant checks, commit the task's changes, and push. Follow the established workflow: use main, including an already-authorized merge, when that is how this task has been operating; otherwise push to an appropriate remote branch and update its existing PR. Create a draft PR only if that is part of the task's workflow. Invocation authorizes scoped commits and pushes; it does not authorize a new merge workflow or deployment.
- Verify that the remote contains the saved commit. If a check fails or publishing is blocked, preserve the work, report the exact remaining issue, and include it in the handoff. Do not claim that unsaved or unpushed work is available remotely.

## Give the handoff

Return a brief sync status, then one fenced `text` block addressed to the new thread. Usually aim for 150–250 words, and use fewer when enough. Include only what is needed to continue:

- The repo/path, remote branch or PR link, and saved commit.
- What we are working toward and the relevant recent changes.
- Decisions, constraints, and current thinking that affect the next step.
- Current checks, known blockers, and the next concrete actions, distinguishing agreed plans from possibilities.

Make the prompt self-contained: the new thread cannot see this conversation. Include essential file paths or commands rather than a transcript or exhaustive file list. Preserve any instruction to make the new thread's first turn orientation-only. Finish the handoff without starting more implementation or creating a new thread unless asked.
