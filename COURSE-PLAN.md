# The Claude Code Blueprint - Course Plan

**Version:** 1.0
**Created:** April 30, 2026
**Target Audience:** People who installed Claude Code, never built anything real with it, and want one focused 70-minute build that uses every core concept once.

---

## Course Overview

**Mission:** In about 60 minutes, take a student from "Claude Code is installed" to "I have a real automation that runs on my machine, writes to my own Airtable, and ends in a public URL on the internet."

**Core Philosophy:**

- One real build, end to end. No toys.
- Every core Claude Code concept used once and in context: CLAUDE.md, slash commands, skills, MCPs, subagents, deployment.
- The student finishes with proof, not knowledge. A working tool, an Airtable they can open, a URL they can share.
- No coding experience required. Claude Code does the heavy lifting.
- Free tools only. Free Claude plan, free Airtable, free Vercel.

**Deliverables:**

- Working `brief-generator` project folder
- `CLAUDE.md` and `/brief` slash command
- `company-brief` skill (parallel-subagent version)
- Briefs Airtable base with real generated briefs
- Public Vercel URL showcasing the briefs

---

## The Scenario

Unlike the longer Claude Code for AI Operators course, this lead magnet does NOT use a fictional company scenario. There is no Precision Manufacturing equivalent.

**The scenario is the student themselves.**

Each lesson opens by putting the student in the moment of building their first real Claude Code tool. The framing is "you're about to build X" and "in a minute you'll see Y appear in the file tree." Grounded in the student's actual experience at their machine, not a story.

This works for two reasons:

1. The course is short (60 min). A fictional scenario eats too much of that runway.
2. The student is already motivated by curiosity about Claude Code. Building their own tool is the payoff. Inventing a company gets in the way.

The Brief Generator itself is the scenario. It's useful. It maps to real work (sales prospecting, vendor evaluation, partnership research). The closing lesson connects it back to the student's actual business.

---

## Lesson Structure

### Lesson 1: Foundations (~10 min)

**What they build:**

- `brief-generator` project folder
- `CLAUDE.md` at the project root
- `.claude/commands/brief.md` slash command file

**What they learn:**

- How a Claude Code project is structured
- Why CLAUDE.md is the standing brief Claude reads every session
- How slash commands turn repeated prompts into one keystroke

**End-of-lesson check:**

1. Asking "what's this project about?" gets a correct summary (CLAUDE.md is being read)
2. `/brief stripe.com` produces a structured brief with four sections (slash command works)

---

### Lesson 2: Your first skill and your first MCP (~20 min)

**What they build:**

- Airtable MCP installed in Claude Code
- Brief Generator base in Airtable with five fields (Company, Summary, Recent News, Key People, Date)
- `.claude/skills/company-brief/SKILL.md`
- One real brief saved to Airtable

**What they learn:**

- What an MCP is and how it gives Claude access to systems outside the file tree
- What a skill is and how it teaches Claude how YOU want a job done
- How a slash command, a skill, and an MCP work together

**End-of-lesson check:**

- One row visible in the Briefs table for Stripe with all five fields filled in.

---

### Lesson 3: Subagents in parallel (~20 min)

**What they build:**

- Updated `SKILL.md` that dispatches three subagents in parallel via the Agent tool
- Three focused research agents (website, news, key people)
- A second brief in Airtable, noticeably richer than the first

**What they learn:**

- Why one Claude session can't carry the whole context for big tasks
- How to split a task into focused parallel jobs
- The pattern they'll use for any work that splits naturally (research, codebase searches, multi-source data pulls)

**End-of-lesson check:**

1. They saw three Agent calls happen in parallel during the run
2. The new brief is meaningfully richer than the Lesson 2 brief
3. The new row is in Airtable

---

### Lesson 4: Deploy to Vercel (~20 min)

**What they build:**

- A free Vercel account
- A `showcase/index.html` static page that reads from Airtable and displays the briefs
- A live `*.vercel.app` URL anyone can open

**What they learn:**

- The basic deploy loop (build static, drag to Vercel or use the CLI, get URL)
- That Claude Code can build the page from their data without any HTML knowledge on their part
- That live URL on the internet feeling

**End-of-lesson check:**

- They open the URL on a device that isn't their laptop and the page loads with their briefs.

---

### Lesson 5: Where to take this next (~5 min)

**What it covers:**

- Recap of the six concepts they used (CLAUDE.md, slash commands, skills, MCPs, subagents, deployment)
- Three real adaptations: sales prospecting brief, vendor evaluation brief, partnership research brief
- Soft mention of the 30-Day Challenge for students who want the production version

**Deliverable:**

- Confidence that they can build the next one solo, plus three concrete ideas for what to build.

---

## Teaching Methodology

**Interactive, conversational.** Same format as the Claude Code for AI Operators course.

- No videos. No passive watching.
- Student opens the project folder in Claude Code and types "Start Lesson 1"
- Claude reads the lesson CLAUDE.md and becomes the live instructor
- STOP / USER / ACTION blocks pace the conversation
- Student does the work themselves at every step

**Each lesson includes:**

- A grounded scenario opener (no fictional company, just "you're about to build X")
- Numbered build steps with exact code/content blocks to paste
- STOP blocks at every meaningful checkpoint
- USER blocks showing the expected response shape
- ACTION blocks with conditional branches based on student input
- Common-stumble guidance pulled from the source reading-docs
- Clean handoff to the next lesson

---

## Technical Requirements

**Required:**

- Claude Code desktop app installed and signed in
- Free Airtable account
- ~60 minutes uninterrupted

**Set up during the course:**

- Free Vercel account (Lesson 4)

**Optional:**

- Vercel CLI (Lesson 4 fallback path if drag-and-drop UI has changed)

**Not required:**

- Coding experience
- Git, npm, or terminal knowledge beyond what Claude Code does for them
- A paid Claude plan
- A domain or hosting setup

---

## Course Materials Structure

```
The Claude Code Blueprint/
├── README.md
├── COURSE-PLAN.md (this file)
├── Course-Outcomes.md
│
├── lesson-modules/
│   ├── 1-foundations/CLAUDE.md
│   ├── 2-skill-and-mcp/CLAUDE.md
│   ├── 3-subagents/CLAUDE.md
│   ├── 4-deploy-vercel/CLAUDE.md
│   └── 5-what-next/CLAUDE.md
│
└── _source-drafts/
    ├── 00_Course_Overview.md
    ├── 01_Module_1_Foundations.md
    ├── 02_Module_2_Skill_and_MCP.md
    ├── 03_Module_3_Subagents.md
    ├── 04_Module_4_Deploy_Vercel.md
    └── 05_What_Next.md
```

---

## Student Deliverables

### By the end of Lesson 1:

- [ ] `brief-generator` folder open in Claude Code
- [ ] `CLAUDE.md` at project root
- [ ] `.claude/commands/brief.md` slash command
- [ ] Confirmation that Claude reads CLAUDE.md and `/brief` works

### By the end of Lesson 2:

- [ ] Airtable MCP installed and connected
- [ ] Brief Generator base with the Briefs table and five fields
- [ ] `.claude/skills/company-brief/SKILL.md`
- [ ] One real brief saved to Airtable

### By the end of Lesson 3:

- [ ] Updated SKILL.md using three parallel subagents
- [ ] Second brief in Airtable, richer than the first
- [ ] Direct experience of three Agent calls running at once

### By the end of Lesson 4:

- [ ] Free Vercel account
- [ ] `showcase/index.html` rendering the briefs
- [ ] Live `*.vercel.app` URL working on any device

### By the end of Lesson 5:

- [ ] Three concrete ideas for what to adapt this into
- [ ] Confidence to build the next one solo

---

## Key Skills Taught

**Claude Code core concepts (one of each):**

- ✅ CLAUDE.md as standing project context
- ✅ Slash commands for repeated prompts
- ✅ Skills for "how I want this job done"
- ✅ MCPs for accessing systems outside the file tree
- ✅ Subagents for parallel focused work via the Agent tool
- ✅ Deployment to a public URL

**Operator skills:**

- ✅ Splitting a task so each Claude session has a clean focused context
- ✅ Verifying every step before moving on
- ✅ Reading what's in the chat and what's in Airtable as ground truth, not assumptions

---

## Differentiation

**vs. the full Claude Code for AI Operators course:**

- 60 minutes vs. 8-11 hours
- One build vs. four
- No company scenario, just the student's machine
- Lead magnet, free, no commitment
- Designed to convert into the longer course or 30-Day Challenge

**vs. generic Claude Code intros:**

- Real automation built end to end, not toy examples
- Real Airtable, real public URL, not a sandbox
- All six core concepts used in one short build, in context

---

## Notes for Maintenance

- The Claude Code desktop UI changes. Source-draft Common Stumbles sections account for this. Lesson CLAUDE.md files use the same fallback patterns.
- If Vercel's drag-and-drop UI moves, the CLI path in Lesson 4 still works.
- Airtable's token UI changes occasionally. The skill always reads the schema in-session before saving, which makes the system robust to field-name drift.

---

**Last Updated:** April 30, 2026
**Status:** Ready for student use
