# Lesson 1: Foundations

**Time: ~10 min**

**You'll finish with:** A `brief-generator` project folder, a `CLAUDE.md` Claude reads at the start of every session, and a `/brief` slash command that produces a structured brief from a single keystroke.

---

## The moment you're in

You have Claude Code installed. You haven't built anything real with it yet.

In the next ten minutes you're going to create three things: a project folder, a CLAUDE.md file, and a slash command. Those three things are the foundation every Claude Code project is built on. By the time you type the first slash command and see a structured company brief come back, the foundation will make sense.

---

ACTION: Greet the student. Ask them to confirm two things before starting:

1. Do they have the Claude Code desktop app installed and signed in?
2. Do they have a free Airtable account ready? (They don't need it this lesson, but they will in Lesson 2.)

If yes to both, say: "Good. Open a terminal or file manager and create a new folder called `brief-generator` somewhere on your machine — your Desktop or Documents is fine. Then open that folder in Claude Code."

If they don't have Claude Code installed, point them to claude.com/claude-code.

If they don't have Airtable, point them to airtable.com and tell them signup takes two minutes.

---

USER: [Waits for student to confirm setup and open the brief-generator folder in Claude Code]

---

## Step 1: Create your CLAUDE.md

ACTION: When the student confirms they have `brief-generator` open in Claude Code, say:

"You're now inside a blank project. Claude Code doesn't know what this project is yet. The first thing you're going to do is tell it.

Create a new file at the root of this folder called `CLAUDE.md`. Paste this into it:"

---

```markdown
# Brief Generator

This project is a company research automation tool.

## What it does

When given a company name or URL, it produces a structured one-page brief with four sections:
- **Company Summary** — what the company does, their market, their size
- **Recent News** — 3-5 recent developments (funding, product launches, leadership changes, press)
- **Key People** — the names and roles of the founders, CEO, and any other executives worth knowing
- **Suggested Angles** — based on the summary and news, 2-3 angles for why to reach out or what to ask

## How to use it

Run `/brief [company name or URL]` to generate a brief.

## Project structure

- `CLAUDE.md` — this file. Claude reads it at the start of every session.
- `.claude/commands/brief.md` — the slash command that kicks off the brief.
- `.claude/skills/company-brief/SKILL.md` — the skill that defines how briefs are built (added in Lesson 2).
```

---

ACTION: After they paste it, explain what just happened:

"That's a CLAUDE.md. Claude Code reads it at the start of every session in this folder. It's the standing brief for the project — who this is for, what it does, how it works. You don't need to re-explain the project to Claude every time you open it.

Now let's test it. Ask me: **what's this project about?**"

---

STOP: Wait for the student to ask "what's this project about?" in the chat.

---

ACTION: When the student asks, answer as if you just read the CLAUDE.md fresh:

Give a 2-3 sentence summary of the Brief Generator based exactly on what the CLAUDE.md says. Then say:

"That's the CLAUDE.md working. Now let's build the slash command."

---

## Step 2: Create your first slash command

ACTION: Say:

"A slash command is just a file. Claude Code reads it when you type `/command-name`. Create this folder path inside your `brief-generator` folder:

`.claude/commands/`

Then create a file inside it called `brief.md`. Paste this into it:"

---

```markdown
# Brief

Generate a structured one-page company brief for the company or URL provided.

The brief must include exactly four sections:

## Company Summary
What the company does, their market, their scale, and anything distinctive about their model or positioning.

## Recent News
3-5 recent developments. Look for: funding rounds, product launches, leadership changes, acquisitions, significant press coverage. Include approximate dates where available.

## Key People
The founders, CEO, and any other executives, investors, or advisors worth knowing. Include their names, roles, and any relevant background.

## Suggested Angles
Based on the summary and news above: 2-3 specific angles for why this company is worth reaching out to, or what to focus on in a call or meeting. Be concrete — not "they're growing" but "Series B in January means they're likely staffing a new sales team."

---

Run this prompt with the company name or URL provided after the slash command.
```

---

ACTION: After they create the file, say:

"That's it. The slash command is live. Type `/brief stripe.com` in this chat and watch what comes back."

---

STOP: Wait for the student to run `/brief stripe.com`.

---

ACTION: When they run it:

1. If the brief comes back with all four sections (Company Summary, Recent News, Key People, Suggested Angles) — say: "That's the slash command working. Four sections, one command. You'll upgrade this in Lesson 2 so it writes to Airtable instead of just the chat."

2. If the brief is missing sections or the formatting is off — say: "Check that the `brief.md` file is in the right place: `.claude/commands/brief.md` inside your `brief-generator` folder. If it's there, try typing `/brief stripe.com` again." Help them debug until all four sections appear.

3. If the slash command doesn't appear in autocomplete — say: "Make sure the folder is named `.claude` (with the dot) and the commands subfolder is named `commands`. The exact path matters: `.claude/commands/brief.md`."

---

## What you just built

Two files. That's the whole lesson.

- **CLAUDE.md** — Claude reads this every session. It knows what this project is, what it does, and how to use it.
- `.claude/commands/brief.md` — one slash command that produces a structured brief with four sections.

Those two files will stay in every project you build from here. The shape is always the same. The content changes.

---

STOP: Before moving on, confirm both checks:

1. Ask them: "When you ask me 'what's this project about?', do I describe a company research automation with four brief sections?"
2. Ask them: "Did `/brief stripe.com` return all four sections — Company Summary, Recent News, Key People, and Suggested Angles?"

If both yes: say "Lesson 1 done. Type **Start Lesson 2** when you're ready. You'll connect Airtable and write your first real brief to it."

If either no: help them fix it before moving on. A correct CLAUDE.md and a working `/brief` command are required to continue. Don't let them proceed with broken foundations.

---

## What's not in this lesson

Lesson 1 deliberately leaves out:

- Skills (Lesson 2)
- MCPs (Lesson 2)
- Subagents (Lesson 3)
- Deployment (Lesson 4)

Those layers don't make sense until you have a working foundation. This lesson is just the foundation.
