# LIFE Starter — an AI-run personal workspace

<p align="center">
  <a href="https://grahamlittle.github.io/life-starter/">
    <img src="docs/assets/banner.png" alt="LIFE Starter — give your AI a place to work, and a memory" width="820">
  </a>
</p>

<p align="center">
  <strong><a href="https://grahamlittle.github.io/life-starter/">▶ View the live page</a></strong>
</p>

A minimal, ready-to-fork template for running your personal life and projects with an AI assistant. It gives the AI a **structure to work in** and a **context file** that tells it who you are and how you want it to behave.

Think of it as an operating system for your notes: a small set of numbered folders, one instruction file (`CLAUDE.md`), a memory file, and a "jobs" folder for repeatable tasks. The AI reads the instruction file at the start of every session, so it always knows the rules.

> This is a stripped-down, genericised starter. It contains **no personal data** — just the framework. Fill it in with your own life.

## What's inside

```
life-starter/
  CLAUDE.md          <- the AI's context file: who you are + your rules (FILL THIS IN)
  MEMORY.md          <- running log the AI updates each session (starts empty)
  00 - INBOX/        <- capture anything unprocessed here, sort it later
  01 - PROJECTS/     <- things with a deadline and a finish line
  02 - AREAS/        <- ongoing responsibilities with no end date
  03 - OUTPUTS/      <- documents you produce to share or act on
  04 - JOBS/         <- runbooks the AI can execute on request ("Run JOB <name>")
  05 - RESOURCES/    <- reference material, templates, guides
  06 - ARCHIVES/     <- finished projects and old content
```

## The idea in one minute

- **Everything lands in `00 - INBOX` first.** Process it to zero regularly.
- **Routing rule:** to decide where something goes, ask *"what am I going to do with this?"* not *"what topic is this?"* A task with a deadline is a **project**; an ongoing duty is an **area**; something you'll produce and send is an **output**.
- **`CLAUDE.md` is the brain.** It holds your identity, your preferences, and your rules. The AI reads it every session.
- **`04 - JOBS` are repeatable tasks.** Write the steps once; run them by saying *"Run JOB <name>"*.
- **`MEMORY.md` is continuity.** At the end of a session, ask the AI to log what you decided so the next session picks up where you left off.

## Setup

### With claude.ai (Projects)
1. Create a Project. Paste the contents of `CLAUDE.md` into the Project instructions.
2. Upload files from your folders as knowledge when you want the AI to reference them.
3. Chat inside the Project.

### With Claude Code
1. Fork or copy this folder to wherever you keep notes.
2. Open `CLAUDE.md` and fill in the `<placeholders>`.
3. Start Claude Code in this folder. It reads `CLAUDE.md` automatically.
4. Try: *"Process my inbox"* or *"Run JOB Weekly Review"*.

### With another AI (ChatGPT etc.)
Paste `CLAUDE.md` as your first message in a chat, then work from there. You will re-paste it in each new conversation unless your tool has a saved-instruction feature.

## A note on privacy

Anything you put in these folders is readable by the AI you connect. Keep genuinely sensitive material (passwords, financial account numbers, ID documents) **out** of the workspace, or in a separate place you do not connect. This starter deliberately ships empty for that reason.

---

## Landing page

A ready-made landing page lives in [`docs/`](docs/): [`docs/index.html`](docs/index.html), with matching HTML setup guides beside it (`docs/setup-claude.html`, `setup-code.html`, `setup-generic.html`) and a shared stylesheet + fonts in `docs/assets/`. The whole `docs/` folder is a static mini-site — no build step, no dependencies.

**To publish it with GitHub Pages:** push this repo, then go to **Settings → Pages**, set **Source: Deploy from a branch**, **Branch: `main`**, **Folder: `/docs`**, and Save. Your live page appears at `https://<your-username>.github.io/life-starter/` within a minute or two.

To preview locally, open `docs/index.html` in a browser; its "Get started" cards lead to the three setup guides.

---

*This template is based on a personal "second brain" system and pairs naturally with skill-based AI tutors and assistants (for example, IB Companion). Make it yours.*

Licensed under the **MIT License** — see [`LICENSE`](LICENSE).
