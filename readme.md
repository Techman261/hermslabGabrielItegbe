# Hermes Lab – Automate It With Your Own Agent

**Course:** INF601 – Advanced Programming in Python
**Author:** Gabriel Itegbe

---

## Table of Contents

1. [Overview](#overview)
2. [Project Status](#project-status)
3. [Repository Structure](#repository-structure)
4. [Task 1 – Bringing the Agent Online](#task-1--bringing-the-agent-online)
5. [Task 2 – Three Automation Tasks](#task-2--three-automation-tasks)
6. [Task 3 – Reusable Skill: study-note-writer](#task-3--reusable-skill-study-note-writer)
7. [Task 4 – Write-up](#task-4--write-up)
8. [Security Notes](#security-notes)
9. [AI Usage](#ai-usage)

---

## Overview

This lab uses an AI **agent harness** to do real work, then compares it with the harness I used earlier in the course.

- **Claude Code** (agentic unit): the model proposes tool calls, the harness runs them, and the results come back.
- **Hermes** (this lab): my own persistent agent, running in a container on the course server.

### How I access Hermes

| Channel | Purpose |
|---------|---------|
| **Telegram** | Day-to-day chat from my phone or laptop, through a bot I created |
| **SSH** | Terminal inside the agent's container, for configuration and files |

Everything the agent does is saved in its container, so it remembers between sessions.

---

## Project Status

| Task | Description | Status |
|------|-------------|--------|
| 1 | Bring the agent online through my own Telegram bot | ✅ Done (Week 14) |
| 2 | Automate three real multi-step tasks | ⏳ Week 15 |
| 3 | Teach the agent one reusable skill and use it | ✅ Done (Week 14) |
| 4 | Write-up: directing the agent, Hermes vs. Claude Code, final-project link | 📝 Draft – finished in Week 15 |

---

## Repository Structure

```
hermeslabGabrielItegbe/
├── runs/                      # Evidence: transcripts, logs, and outputs
│   ├── task1_online.txt       # Task 1 – first exchange with my bot
│   ├── skill_use.txt          # Task 3 – creating, using, and refining the skill
│   └── *.md                   # Notes produced by the skill
├── skill/
│   └── study-note-writer/     # Copied from /opt/data/skills on the server
│       ├── SKILL.md
│       └── templates/
│           └── study-note-writer-template.md
└── README.md
```

> **Note:** The contents of `runs/` and `skill/` match what the agent actually did on the server. The instructor checks both this repo and the agent's live state.

---

## Task 1 – Bringing the Agent Online

### Steps

1. **Connect:** SSH into my container from PowerShell, using the login details from the instructor.
2. **Create the bot:** In Telegram, create a bot with **@BotFather** and get my numeric user ID from **@userinfobot**.
3. **Configure:** Edit `/opt/data/.env` in the container and set:

   | Variable | Purpose |
   |----------|---------|
   | `TELEGRAM_BOT_TOKEN` | Connects the gateway to my bot |
   | `TELEGRAM_ALLOWED_USERS` | Restricts the bot to my Telegram account |

4. **Verify:** The gateway started by itself within about 15 seconds. I messaged the bot and it replied.

### Evidence

- [`runs/task1_online.txt`](runs/task1_online.txt)

---

## Task 2 – Three Automation Tasks

> **TODO (Week 15):** Complete the table and add one short paragraph per task (goal, what the agent did, what I had to correct).

| # | Task | Tools the agent used | Evidence |
|---|------|----------------------|----------|
| 1 | TBD | TBD | `runs/` |
| 2 | TBD | TBD | `runs/` |
| 3 | TBD | TBD | `runs/` |

---

## Task 3 – Reusable Skill: `study-note-writer`

### Purpose

Given a topic and raw notes, the skill:

1. Sorts the notes into 3–5 themed sections.
2. Writes a short Markdown summary with a **Key Takeaways** list.
3. Saves it to `/opt/data/notes/<topic>.md`.
4. Returns the file path.

### How I Built It

1. Asked Hermes in Telegram to create the skill.
2. **Problem:** The first request produced no skill. The agent saved a note instead.
3. Checked the server with `ls /opt/data/skills` and asked again, this time for a real skill folder with a `SKILL.md`.
4. Hermes created `/opt/data/skills/study-note-writer/`, which I copied into `skill/` with `scp`.

### Reviewing the First Version

The generated `SKILL.md` had the requested steps, but:

- it did not use the front-matter header format of Hermes's built-in skills, and
- its example usage was a Python call that looked invented.

I treated this as something to fix, not as finished work.

### Iteration

I asked Hermes to:

- match the built-in skill format
- remove the invented example
- end every note with a one-line **TL;DR**
- use lowercase-hyphenated filenames

Then I ran it on a new topic and checked the result.

> **TODO:** Describe what actually changed between versions in your run.

### Using the Skill

- **Topic:** "MCP servers", with my own notes
- **Output note:** `runs/`
- **Conversation:** [`runs/skill_use.txt`](runs/skill_use.txt)

---

## Task 4 – Write-up

### 4.1 How I Directed the Agent

I worked in a loop of **goal → tool calls → review → correction**:

1. **Goal:** Give the agent a clear goal.
2. **Review:** Read what it did and what it produced.
3. **Check:** Confirm the real result on the server. The agent's description of what it did is not proof.
4. **Correct:** Fix the problem and run it again.

**Example (Task 3):** Hermes said the skill was done, but the server had no skill folder, only a saved note. I asked for the exact path and confirmed it with `find`, which fixed the problem.

> **TODO (Week 15):** Add two or three more examples from the automation tasks.

### 4.2 Hermes vs. Claude Code

Both are **harnesses** around a model: the model proposes actions, and the harness decides what runs.

| Aspect | Hermes | Claude Code |
|--------|--------|-------------|
| **Where it runs** | Container on the course server (not under my control) | My own Windows machine |
| **Interface** | Telegram and SSH | Terminal, and Python through the Agent SDK |
| **Memory** | Persistent across sessions in its container | Per session, plus project files and skills |
| **Skills** | Folder under `/opt/data/skills/`, which the agent can write itself | Folder under `.claude/skills/` that I write |
| **Permissions** | TBD – what Hermes allowed or asked about | Rules in `settings.json`; tools not on the list are blocked in headless runs |
| **Access** | Limited to my Telegram user ID | Local files and any MCP servers I configure |

#### Similarities

- The agent loop (propose → run → observe)
- Tool use
- A skill as a packaged, repeatable workflow

#### Differences

- **Control and checking:** Hermes remembers on its own and I can reach it from my phone, but it runs on a server I don't control, so I can only check its work through its files and logs.
- **Permissions:** In Claude Code, the harness refused a tool call until I added the tool to the allow list (Mini Project 7). That showed me permissions belong to the harness, not the model. With Hermes, I had to check the agent's results myself instead.

> **TODO (Week 15):** Finish the Permissions row and add observations from the automation tasks.

### 4.3 Connection to My Final Project

> **TODO (Week 15):** My Week 13 outline proposed an agentic requirement (an MCP server or an Agent Skill). State whether this lab confirms or changes that choice, and why, covering:
> - persistent memory
> - which tools the agent had
> - how permissions worked
> - who controls the environment

---

## Security Notes

- The Telegram bot token and SSH password are **never** stored in this repository.
- `TELEGRAM_ALLOWED_USERS` restricts the bot to my own Telegram account.
- The repo was checked for leaked tokens before pushing.

---
## Final Project Decision (MCP vs. Skill)
- **Chosen Approach:** Combine an **Agent Skill (`SKILL.md`)** for repeatable development, summarization, and documentation workflows with an **MCP server** (exposing typed tools and authenticated API endpoints) for live runtime data access in the Python web application.
- **Why:** Skills keep reusable prompting and formatting workflows lightweight and portable, while MCP cleanly isolates external API credentials and tool schemas from the core web framework.

## AI Usage

This whole assignment is AI use, because the point is to direct an AI agent. Below is what each AI did and what I did myself.

### Hermes (the agent I directed)

| | |
|---|---|
| **What it did** | Carried out the tasks I gave it through Telegram. For Task 3 it wrote the `study-note-writer` skill (`SKILL.md` and a template) and produced the summary notes when I ran the skill. |
| **What I did** | Wrote the prompts, chose which skill to build, and checked its output on the server. I noticed the first request saved a note instead of creating a skill, pointed out the problems in the first `SKILL.md`, asked for changes, and re-ran it. I also copied the skill and outputs into this repo. |

> **TODO (Week 15):** Add what Hermes did in the three automation tasks.

### Claude (Anthropic), in a chat conversation

| | |
|---|---|
| **What it did** | Gave step-by-step guidance and commands for connecting over SSH, creating the Telegram bot, editing `.env`, finding and copying the skill with `scp`, checking for leaked tokens, and setting up and pushing the GitHub repo. It helped me troubleshoot when the skill wasn't where I expected. |
| **What I did** | Ran every command myself, created my own bot and credentials, kept my token and password out of the repo, read the server output to find out what had really happened, and decided what to write. |

### This README

AI helped draft, structure, and format this README. I reviewed and edited it so that it matches what I actually did, and I can explain my work and the agent's behavior in the Week 16 review.

---

## Submission Checklist

- [x] Task 1 – Agent online through my Telegram bot
- [ ] Task 2 – Three automation tasks with evidence in `runs/`
- [x] Task 3 – Skill in `skill/`, usage in `runs/skill_use.txt`
- [ ] Task 4 – Write-up finished (examples, permissions row, final-project link)
- [ ] All TODOs removed
- [ ] No tokens or passwords in the repo