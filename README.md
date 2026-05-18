# The Claude Code Blueprint

**Take Claude Code from "I just installed it" to "I have a public URL I can text to a friend." In about 60 minutes.**

Version 1.0 | By Tom Crawshaw

---

## The problem we're solving

You spend hours every week researching companies. Sales calls, vendor checks, partnership outreach, hiring decisions, customer due diligence.

Every one of those is the same shape. You need a quick, structured rundown of who they are, what they do, recent news, and the people who matter. Right now you do it by hand, tab by tab, in 20-40 minute chunks.

We're going to build a tool that does it in 60 seconds. It's called a Brief Generator. You type a company name or URL, three subagents research in parallel, and you get back a structured one-page brief saved to your Airtable.

You'll use it to research the next 5 companies you actually need briefs for. **Bring those 5 names with you. We'll use them in Lesson 2.**

---

## How to spot what's worth automating

Before we build, a quick word on how to think about this.

Most people pick the wrong process to automate first. They reach for something complicated and judgement-heavy, then spend a week building it and end up with a tool that's worse than doing it manually.

The trick is the opposite. Look for processes that are **repetitive AND mostly research or structured information gathering rather than judgement**. That's the sweet spot. The work is real. The output is structured. A human doesn't add much by doing it slowly.

Company research is the textbook case. The process repeats every week. The output is structured (summary, news, people). The judgement part (do I want to do business with this company?) is small compared to the gathering part. So it's a perfect first automation.

Apply that same lens to anything else you're considering. Repetitive plus research-heavy plus structured output equals a candidate. Judgement-heavy or one-off equals leave it alone.

---

## What you'll build

One real automation. You type `/brief acme.com` inside Claude Code, three research subagents go off in parallel, and a one-page company brief lands in your Airtable. By the end you also have a small showcase website on the internet that lists every brief you've generated.

Useful in itself. More useful as proof you can do this.

---

## What you'll have at the end

- ✅ A project folder on your machine with a working CLAUDE.md and a `/brief` slash command
- ✅ A skill called `company-brief` that runs three parallel research subagents
- ✅ A Briefs base in your own Airtable with real company briefs in it
- ✅ A live URL on Vercel showing your generated briefs

Four things. About 60 minutes of focused work.

---

## Who this is for

- Anyone who downloaded Claude Code and hasn't built anything real with it yet
- People who want to see all the moving parts (CLAUDE.md, slash commands, skills, MCPs, subagents, deployment) in one short build
- Operators, founders, and people who want a tool they actually use, not a demo

**No coding experience required.** Claude Code does the heavy lifting.

---

## What you need before you start

**Required:**

- Claude Code desktop app installed and signed in. Install at claude.com/claude-code if you don't have it.
- A free Airtable account. Sign up at airtable.com.
- Roughly 60 minutes where you won't be interrupted.

**You'll set up during the course:**

- A free Vercel account (Module 4 walks you through it).

**You do NOT need:**

- Coding experience
- Knowledge of git, npm, or the terminal
- A paid Claude plan beyond the standard one
- A domain name or hosting setup

---

## Course structure

Five lessons. About 60 minutes total.

| Lesson | What you build                                            | Time   |
| ------ | --------------------------------------------------------- | ------ |
| 1      | Project folder, first CLAUDE.md, your first slash command | 10 min |
| 2      | Airtable connected, first skill, first brief saved        | 20 min |
| 3      | Skill upgraded to run 3 research agents in parallel       | 20 min |
| 4      | Showcase page deployed live to the internet               | 20 min |
| 5      | Recap and where to take this next                         | 5 min  |

---

## How to start

This course is interactive. You don't read it. You open it in Claude Code and let Claude walk you through it.

### Step 1: Open this folder in Claude Code

If you have the Claude Code desktop app, choose "Open Folder" and select the Claude Code Blueprint folder you downloaded.

If you're using Claude Code from the terminal, open a terminal in this folder and run `claude`.

If you're not sure which path is yours, the setup guide in the welcome email covers both.

### Step 2: Type this

In the chat input, type:

```
Start Lesson 1
```

Claude will read the lesson file, become your instructor for the next ten minutes, and walk you through the build step by step.

When you finish a lesson, type `Start Lesson 2`, then `Start Lesson 3`, and so on. Each lesson builds directly on the last. Don't skip ahead.

---

## Folder structure

```
The Claude Code Blueprint/
├── README.md                  (this file)
├── COURSE-PLAN.md             (working strategy doc)
├── Course-Outcomes.md         (what you'll have at the end)
├── lesson-modules/
│   ├── 1-foundations/CLAUDE.md
│   ├── 2-skill-and-mcp/CLAUDE.md
│   ├── 3-subagents/CLAUDE.md
│   ├── 4-deploy-vercel/CLAUDE.md
│   └── 5-what-next/CLAUDE.md
└── _source-drafts/            (original reading-doc versions, for reference)
```

---

## How each lesson works

Every lesson follows the same shape inside Claude Code:

1. Claude reads the lesson file and starts speaking to you in chat
2. You build alongside, pasting code blocks and confirming what you see
3. Claude pauses at every meaningful step to make sure it worked
4. At the end of the lesson, Claude tells you what to type to start the next one

You're not reading documentation. You're having a guided conversation with Claude while you build.

---

## The one rule

Do the lessons in order. Don't skip ahead.

Lesson 3 builds on Lesson 2's skill. Lesson 4 needs the briefs Lessons 2 and 3 produced. If you skip you'll get stuck.

---

## About the instructor

**Tom Crawshaw** runs AI Architects. He teaches operators and founders how to use Claude Code to build real internal tools, not demos. This course is the small version of every tool he builds.

If you want the full version of this kind of work (production reliability, multiple MCPs, scheduled briefs, team workflows), there's a 30-Day Challenge that takes it further. Join the next cohort at https://learnn8nautomation.com/claude-code-challenge

---

## Ready to start?

Open this folder in Claude Code. Type:

**Start Lesson 1**

Set a 70-minute timer if it helps. Most people finish in 60 to 80 minutes.

---

**Version:** 1.0
**Last Updated:** April 30, 2026
