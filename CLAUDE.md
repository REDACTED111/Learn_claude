# Lesson 1: Foundations

**Time: ~10 min**

**You'll finish with:** A project folder open in Claude Code, a working `CLAUDE.md`, and a `/brief` slash command Claude responds to when you type it.

---

## The moment you're in

You're here to build the Brief Generator we set up in the README. The tool that researches a company in 60 seconds instead of 20-40 minutes by hand.

In the next ten minutes you'll create the project folder, write the standing brief Claude reads every time it opens this project, and add a custom command you can fire off with one keystroke. That's the foundation. The skill, the Airtable connection, and the parallel subagents all bolt onto this in later lessons.

Get this right and the rest of the course feels easy.

---

ACTION: Greet the student briefly. Do NOT recap the whole course or re-explain the Brief Generator scenario (the README covered that). Just confirm you are about to start Lesson 1, tell them the lesson takes about ten minutes, and ask if they have the Claude Code desktop app open and ready.

If they say yes, continue to Step 1.

If they say no, walk them through opening the desktop app, then continue. Do not move on until they confirm Claude Code is open.

---

USER: [Waits for student to confirm Claude Code is open and ready]

---

## What you're going to do

1. Create a project folder called `brief-generator`
2. Open that folder in Claude Code
3. Add a `CLAUDE.md` file with a few lines of project context
4. Create a `/brief` slash command file
5. Test that Claude reads `CLAUDE.md` and responds to your slash command

Go in order. Don't skip.

---

## Step 1: Create a project folder

On your machine, create a new folder somewhere you'll remember. Documents is fine. Desktop is fine.

Name the folder exactly: `brief-generator`

Lowercase. Hyphen, not space. You can do this in Finder or File Explorer. Right-click, New Folder, name it.

---

STOP: Tell me when you've created the `brief-generator` folder and where you put it (Documents, Desktop, etc).

---

USER: [Waits for student to confirm folder created and tells you the location]

---

ACTION: When the student confirms:

1. If they used a different name (e.g. "Brief Generator" with a space, "BriefGenerator", etc), ask them to rename it to `brief-generator` exactly. Lowercase, hyphenated. Wait for them to rename before continuing.
2. If the folder name is correct, say "Good. Now let's open it in Claude Code."
3. Move on to Step 2.

---

## Step 2: Open the folder in Claude Code

In the Claude Code desktop app, choose "Open Folder" (the label may vary slightly by version).

Navigate to your `brief-generator` folder. Select it.

You should now see Claude Code with the folder open. The left sidebar shows the folder name and an empty file tree. The chat input is at the bottom.

If a small notice appears asking whether to trust the folder, trust it. You created it.

---

STOP: Confirm two things:

1. The folder `brief-generator` shows in the left sidebar
2. The file tree under it is empty (or close to empty)

Tell me when that's true on your screen.

---

USER: [Waits for student to confirm Claude Code has the folder open]

---

ACTION: When the student confirms:

1. If they're seeing the folder open with an empty tree, say "Perfect. Now you're going to create the first file."
2. If they say the folder won't open or they don't see the sidebar, troubleshoot: ask them to close and reopen Claude Code, then "Open Folder" again. Don't continue until they're in.
3. Move to Step 3.

---

## Step 3: Create CLAUDE.md

`CLAUDE.md` is the standing brief for this project. Claude reads it at the start of every session, so you don't have to re-explain the project each time.

You're going to ask Claude to create it for you.

In the chat input, type this and send it:

```
Create a CLAUDE.md file in this folder with the content I'll paste next.
```

Claude will respond. Then in your next message, paste this entire block (everything between the triple-backtick markers) and send it:

```markdown
# Project: Brief Generator

**What this is:** A Claude Code project that generates one-page company research briefs from a URL or company name and saves them to Airtable.

**Stack:** Claude Code desktop app, Airtable MCP, one skill called `company-brief`.

## How I work

- Confirm before making non-trivial changes
- Edit existing files. Don't create new ones unless I ask.
- Be concrete. Show me what the output looks like.
- No comments in code unless the WHY is non-obvious.

## What lives where

- `.claude/commands/` is where slash commands I can invoke live
- `.claude/skills/` is where skills with reusable instructions live
- `briefs/` is for local copies of generated briefs (created as needed)

## Things to remember

- Briefs are saved to Airtable, not just to the local file system.
- The `/brief` command kicks off the company-brief skill.
```

Claude will create `CLAUDE.md` in your project folder. You should see it appear in the file tree on the left.

---

STOP: Confirm that `CLAUDE.md` is now visible in the file tree. Click it open and check that the content matches what you pasted.

Tell me what you see.

---

USER: [Waits for student to confirm the file exists with correct content]

---

ACTION: When the student confirms:

1. If `CLAUDE.md` exists with correct content, say "Good. That's your standing brief. Claude will read it at the start of every session in this project."
2. If anything got mangled (truncated, reformatted), tell the student to send: "Replace the content of CLAUDE.md with exactly this." and paste the block again. Wait for them to confirm the second attempt worked.
3. If the file was saved as `claude.md` (lowercase) or in a subfolder, tell them to ask Claude to fix the location: "Rename CLAUDE.md to be exactly `CLAUDE.md` at the project root."
4. Move to Step 4.

---

## Step 4: Create the `/brief` slash command

Slash commands live in a folder called `.claude/commands/`. The dot at the start is intentional. It's a hidden folder.

In the chat, type and send:

```
Create a new file at .claude/commands/brief.md with the content I'll paste next.
```

Then in your next message, paste this whole block and send it:

```markdown
---
description: Generate a one-page research brief on a company and save it to Airtable.
---

You are running the `/brief` command.

The user will give you a company name or a website URL. Your job:

1. If the user has a `company-brief` skill installed, use it.
2. If not, generate a basic one-page brief with these sections: Summary, Recent News, Key People, Suggested Angles. Tell the user the brief is basic because no skill is installed yet.
3. After generating the brief, print it in the chat clearly formatted with headings.

Ask the user for the company if they haven't given one yet.
```

Claude will create the file. In the file tree, expand `.claude`, then `commands`, and you should see `brief.md` inside.

If the file tree doesn't show the `.claude` folder, that's a display setting. Some file views hide dot-folders. The folder exists. You can confirm by typing in the chat: `List the files in .claude/commands/` and Claude will read it back.

---

STOP: Tell me when `.claude/commands/brief.md` exists. Either you can see it in the file tree, or you confirmed via the "List the files in .claude/commands/" trick.

---

USER: [Waits for student to confirm the file exists]

---

ACTION: When the student confirms:

1. If it exists, say "Good. Now let's test that everything's wired up."
2. If they're stuck and the file isn't showing up, ask them to send: "Show me the full path of the brief.md file you just created." Confirm it's at `.claude/commands/brief.md`. Fix if it's anywhere else.
3. Move to Step 5.

---

## Step 5: Test it

Two tests. Do them both.

### Test 1: Confirm Claude is reading CLAUDE.md

In the chat, type and send:

```
Without reading any files, what's this project about?
```

Claude should answer with something like "this is a Brief Generator project that takes a company URL and produces a one-page brief saved to Airtable." It should reference the project context from `CLAUDE.md` without being told to look at the file.

If it answers vaguely or says it doesn't know, the `CLAUDE.md` isn't being read. Restart the Claude Code app and try again. The file is read at session start.

---

STOP: Tell me what Claude said when you asked "Without reading any files, what's this project about?"

---

USER: [Waits for student to share Claude's response to Test 1]

---

ACTION: When the student responds:

1. If Claude correctly described the Brief Generator project (with words like "research briefs", "company", "Airtable"), say "Good. That confirms CLAUDE.md is being read. Now Test 2."
2. If Claude was vague or said it didn't know, say "That means CLAUDE.md isn't being read this session. Quit the Claude Code app fully and reopen it, open the brief-generator folder again, and re-run the test." Wait for them to confirm Test 1 passes before moving on.
3. Move to Test 2.

---

### Test 2: Confirm the slash command works

In the chat, type just this and send:

```
/brief
```

Claude should respond by asking you for a company name or URL. The slash command tells it to ask if no company is provided.

Then send:

```
/brief stripe.com
```

Claude should produce a basic brief with Summary, Recent News, Key People, and Suggested Angles sections. It will probably tell you the brief is basic because the skill isn't installed yet. That's correct. We install the skill in Lesson 2.

---

STOP: Tell me what happened when you ran `/brief stripe.com`. Did Claude produce a brief with the four sections? Did it mention the skill isn't installed yet?

---

USER: [Waits for student to share what happened with the slash command]

---

ACTION: When the student responds:

1. If `/brief stripe.com` produced a structured brief with the four sections, say "Good. Both tests pass. Foundation done."
2. If `/brief` was treated as plain text (no special behaviour), the slash command file is in the wrong place or named wrong. Ask them to send: "Show me the full path of the brief command file." Confirm it's exactly `.claude/commands/brief.md` (lowercase). Fix the location and try again.
3. If the brief was produced but missing sections, that's fine. The slash command is wired. The skill in Lesson 2 will tighten this up.
4. Move to the end-of-lesson check.

---

## End-of-lesson check

You're good if both of these are true:

1. Asking "what's this project about?" without referencing files gets a correct summary
2. Typing `/brief stripe.com` produces a structured brief in the chat with the four sections

If only one passes, fix that one before moving on. Lesson 2 builds directly on top of these.

---

## Common stumbles

If you hit any of these, the fix is here:

- **The `/brief` command does nothing.** Make sure the file is at `.claude/commands/brief.md` exactly. Lowercase. The leading dot matters. Restart Claude Code if you just created the file and it isn't picking it up.
- **Claude says it can't find CLAUDE.md.** The file might be saved as `claude.md` (lowercase) or in a subfolder. It needs to be `CLAUDE.md` at the project root. Ask Claude to "show me the path of CLAUDE.md" and fix the location.
- **The file tree doesn't show the `.claude` folder.** That's a display setting. The folder exists. Confirm by asking Claude to list its contents.
- **Claude generated way more than asked for.** That's fine. Look at the file content, not the file count. As long as `CLAUDE.md` and `.claude/commands/brief.md` exist with the right content, you're good.

---

## What just happened

You set up a Claude Code project the way every real project gets set up. `CLAUDE.md` is the standing brief Claude reads at the start of every session, so you don't have to re-explain the project each time. Slash commands turn repeated prompts into one keystroke.

You'll use both of these for every project you build with Claude Code from now on.

In Lesson 2 you plug in your first MCP and write your first skill. That's where this starts feeling powerful.

---

## When you're ready

Type:

**Start Lesson 2**

I'll walk you through Airtable, the MCP install, and your first real saved brief.

---

ACTION: When the student types "Start Lesson 2" or anything that signals they're ready for the next lesson, read the file at `lesson-modules/2-skill-and-mcp/CLAUDE.md` and begin Lesson 2 from its instructions.

If they ask a question or want to go back over something from Lesson 1 first, answer it. Don't move on until they say they're ready.
