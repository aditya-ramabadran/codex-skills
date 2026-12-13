# Codex Skills

Small, reusable Codex workflows.

## Handoff From Side To Main

[`handoff-from-side-to-main`](skills/handoff-from-side-to-main/SKILL.md)
turns a useful decision, critique, or course correction from a side task into
one concise block that can be pasted into the main task.

Use it when a side conversation changes what the main task should do:

1. Invoke `$handoff-from-side-to-main` in the side task.
2. Copy the generated handoff into the main task.
3. Press <kbd>Cmd</kbd>+<kbd>Enter</kbd> to steer the running task.

### Install

Give Codex this repository link and ask it to install
`handoff-from-side-to-main` as a user-level skill:

<https://github.com/aditya-ramabadran/codex-skills>

Or use this prompt:

```text
Use $skill-installer to install the handoff-from-side-to-main skill from https://github.com/aditya-ramabadran/codex-skills/tree/main/skills/handoff-from-side-to-main as a user-level skill.
```

The skill is deliberately explicit-invocation-only. It will not generate a
handoff merely because a task happens to mention side conversations.

## Handoff to New Thread

[`handoff-to-new-thread`](skills/handoff-to-new-thread/SKILL.md) saves and
pushes the current task's work, then produces a concise prompt for a fresh
thread with the goal, recent progress, decisions, and next steps.

Invoke `$handoff-to-new-thread` when you are ready to move ongoing work
to a new thread. It follows the task's established Git workflow and verifies
that the saved work reached the remote.

### Install

```text
Use $skill-installer to install the handoff-to-new-thread skill from https://github.com/aditya-ramabadran/codex-skills/tree/main/skills/handoff-to-new-thread as a user-level skill.
```
