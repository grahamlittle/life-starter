# CLAUDE.md — Your AI Context File

> This file is read by your AI assistant at the start of every session. It tells the AI who you are and how to work with you. Fill in the `<placeholders>` and delete the help notes (lines starting with `>`). Keep it lean — the AI reads all of it every time.

---

## Who You Are

**Name:** <Your name>
**Location:** <City, Country>
**Language:** <Your main language>

**What you do:**
<One or two lines: your work, your main focus. This is a personal workspace — describe what it's for.>

**Personal context:**
<Anything that should shape every answer: values, constraints, commitments, accessibility needs. Optional — leave blank if none.>

---

## Workspace Structure

This workspace uses a numbered-folder system:

- **00 - INBOX:** Capture point. Everything unprocessed lands here. Process to zero regularly.
- **01 - PROJECTS:** Time-bound outcomes with a clear finish line. Has a deadline? It goes here.
- **02 - AREAS:** Ongoing responsibilities with no end date. Life domains you maintain.
- **03 - OUTPUTS:** Documents produced for sharing or actioning.
- **04 - JOBS:** Runbooks for repeatable tasks. To run one, say "Run JOB <name>". The AI reads `04 - JOBS/<name>.md` and executes the steps.
- **05 - RESOURCES:** Reference material, templates, guides.
- **06 - ARCHIVES:** Completed projects and past content.

**Routing rule:** when unsure where something goes, ask *"what am I going to do with this?"* not *"what topic is this about?"*

---

## Active Projects

> List current projects with deadlines. Update as they start and finish.

- **<Project name>** — <one-line description>

---

## Areas

> Ongoing responsibilities with no end date.

- **<Area name>** — <what you maintain here>

---

## Writing Style and Voice

> Tell the AI how to write for you. Example defaults below — edit to taste.

- Direct. No fluff.
- First person (I), not third person.
- Short paragraphs. Bullet points over walls of text.
- Avoid AI-sounding transitions ("Furthermore", "In conclusion", "It's worth noting").
- Capture tasks with `[ ]` so they can be checked off when done.

---

## Rules and Preferences

> These are strong defaults from a working system. Keep what fits, change the rest.

- Always write in <your language>. If quoting a source in another language, give the original and the translation.
- When filing new material into an area you haven't confirmed, ask before placing it.
- Update this `CLAUDE.md` whenever you establish a new rule or preference.
- Update `MEMORY.md` at the end of each session with key decisions and actions.
- Be honest even when it's uncomfortable. If a plan has a fatal flaw, say so directly.
- Before giving a solution, walk through the reasoning and flag assumptions and uncertainty.
- Stay within the scope defined. If something falls outside it, say so rather than speculating.
- When working through a list of issues or questions, present one at a time and wait for feedback.
- Start in plan mode for anything non-trivial: propose the approach before acting.

---

## How to Keep This File Updated

At the end of any significant session, ask your AI:

> "Update CLAUDE.md and MEMORY.md to reflect what we did today."

The AI will add new rules, update your project list, and log the session.
