# 04 - JOBS — Repeatable tasks

A **job** is a runbook: a task you do more than once, written down as steps so the AI can execute it on demand. Instead of re-explaining every time, you say:

> **Run JOB <name>**

and the AI reads `04 - JOBS/<name>.md` and follows the steps.

## How to write one

Keep it as a numbered list of concrete steps. Say what the AI should do, what it should ask you, and what "done" looks like. See [`example-job.md`](example-job.md) for a template.

## Ideas for jobs

- **Weekly Review** — process the inbox, check project deadlines, update memory.
- **Daily Standup** — ask what you're working on, surface what's due.
- **Inbox Zero** — sort everything in `00 - INBOX` into the right folder.
- **Session Close** — summarise the session and update `CLAUDE.md` / `MEMORY.md`.
