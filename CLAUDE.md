# Lesson 5: Where to take this next

**Time: ~5 min**

**You'll finish with:** A clear picture of what you actually built, three real ways to point this at your own work, and a sense of what the next project looks like.

---

## The moment you're in

You started this course with Claude Code installed and not much else. About 60 minutes later you have a folder, a CLAUDE.md, a slash command, a skill that runs three subagents in parallel, an Airtable with real briefs, and a public URL on the internet.

That's a lot. Before you go off and build the next thing, this lesson is mostly a chance to look at what you just did and pick the right one to build next.

---

ACTION: Greet the student and confirm Lesson 4 is done. Specifically check:

1. Do they have a `*.vercel.app` URL that loads on a second device?
2. Did the page show their briefs correctly?

If yes, congratulate them briefly (one sentence, no motivational filler) and say "Let me show you what you actually built, then three ways to turn this into something useful."

If no, send them back to Lesson 4 to fix it before doing the wrap-up.

---

USER: [Waits for student to confirm Lesson 4 is done]

---

## What you actually built

Six concepts. You used each one for a real reason.

- **CLAUDE.md.** The standing brief Claude reads at the start of every session. You wrote one in Lesson 1.
- **Slash commands.** Repeated prompts compressed into one keystroke. You built `/brief` in Lesson 1.
- **Skills.** Instructions that teach Claude how YOU want a job done. You wrote `company-brief` in Lesson 2 and rewrote it in Lesson 3.
- **MCPs.** Connections to systems outside the file tree. You installed Airtable in Lesson 2.
- **Subagents.** Separate Claude sessions running in parallel via the Agent tool. You used three of them in Lesson 3.
- **Deployment.** From your laptop to a public URL. You did it in Lesson 4.

That's more than most people who've been using Claude Code for six months.

You don't need to remember which one is which from a doc page anymore. You've used each for a real reason and seen what changes when you do.

---

STOP: Quick reality check before we move on. Tell me:

1. Which of those six concepts feels most useful to you right now?
2. Which one do you want to use again first?

No wrong answers. I just want to know where your head's at.

---

USER: [Waits for student to share which concepts they're most drawn to]

---

ACTION: When the student responds:

1. Acknowledge their choice specifically. If they pick CLAUDE.md, say something like "Right, that's the most portable one. Every project you build from here uses one." If they pick subagents, say "That's where Claude Code stops feeling like an AI chat and starts feeling like a team."
2. Don't lecture. Move on to the three adaptations below.

---

## Three real ways to turn this into something useful

The Brief Generator is a starter scenario. The same pattern points at real work the moment you change what the subagents are looking for.

### 1. Sales prospecting brief

Same skill, sharper purpose. Instead of generic "Recent News" and "Key People," the subagents look for buying signals. New funding. Leadership changes. Hiring sprees in roles your product solves for. The brief ends with a "why this company is in market right now" verdict and a suggested opener for the first email.

Drop your CRM list in. Run `/brief` on each one. Walk into your week with 20 hot accounts, each with a one-page brief and a recommended angle.

### 2. Vendor evaluation brief

You're choosing between three tools, three agencies, three contractors. Same parallel pattern, different research questions. Subagent A reads their site and pricing. Subagent B finds independent reviews and complaints. Subagent C looks for who their actual customers are. The brief ends with what they're good at, what they're not, and what to ask in the call.

Stop spending an evening Googling vendors. Spend ten minutes. Get something better than what most people walk into vendor calls with.

### 3. Partnership research brief

Pick a company you'd love to integrate with, partner with, or pitch. The brief covers what they sell, who their customers are, where you overlap, where you don't, and three specific reasons a partnership makes sense for them, not just for you. The Suggested Angles section becomes the cold email.

Use it once. The next person you reach out to gets something three orders of magnitude better than the average pitch in their inbox.

---

STOP: One question.

Of those three (sales prospecting, vendor evaluation, partnership research), which one would actually be useful to you within the next week?

Pick one. If none of them fit, tell me what your version would look like instead.

---

USER: [Waits for student to pick an adaptation or describe their own]

---

ACTION: When the student responds:

1. **If they pick sales prospecting:** Say something like "Good. The fastest version: edit the SKILL.md you already have. Change Subagent B's prompt to look specifically for funding announcements, leadership changes, and hiring in [their target buyer role]. Add a final 'Buying Signal Score' the main session computes from the three reports."

2. **If they pick vendor evaluation:** Say "Edit Subagent B's prompt to look for independent reviews on G2/Reddit/Hacker News rather than press coverage. Edit Subagent C to look for case studies and named customers. Have the main session output a 'pros / cons / what to ask in the call' section instead of Suggested Angles."

3. **If they pick partnership research:** Say "Add a fourth subagent that researches YOUR company's positioning and offer. Have the main session compare overlap and gaps. The output is a tailored partnership pitch, not a generic brief."

4. **If they describe their own version:** Engage with it. Tell them which subagent prompts they'd change and what the final assembled section becomes. Be specific.

5. After whichever path: "You can edit the SKILL.md now if you want to. Or save it for when you have a real list of companies to run it on."

---

## What's missing from the version you built

Honest about what's not in here, so you know what you're getting:

- **Authentication.** A teammate can't run briefs without seeing your Airtable token. Production tools fix this.
- **Scheduling.** Briefs that auto-generate every Monday morning for a watched list of companies.
- **Multiple MCPs in one skill.** Pulling from your CRM, your inbox, your call transcripts, and Airtable in the same skill, so the brief is enriched with your own first-party data.
- **Production reliability.** Error handling, retries, the polish that makes a tool you'd put in front of a paying client.

If this lit you up and you want to build the production version of this and three or four other tools end-to-end, the full 30-Day Challenge is where I walk through each of those layers. You can join the next cohort at https://learnn8nautomation.com/claude-code-challenge

If you'd rather keep building solo, that's also fine. The shape of every project is the same as what you just did. Folder. CLAUDE.md. Skill. MCP. Subagents where the work splits naturally. Slash command to kick it off. Deploy when you want to share it.

You've now built one. The next one will take you half the time.

---

## Final check

You're done with the course if:

- ✅ Your `*.vercel.app` URL works on a device other than your laptop
- ✅ You can name what each of the six concepts does and where you used it in this build
- ✅ You have one specific idea for what to point this pattern at next

That's it.

---

ACTION: Wrap up the course. Don't drag it out. Specifically:

1. Ask the student one final question: "What's one thing you'd build with Claude Code in the next two weeks if you had to commit to it right now?"
2. When they answer, validate the idea concretely. If it's feasible, say so. If it's too big for two weeks, suggest a smaller first version.
3. Close with: "That's the course. The link to the full 30-Day Challenge is https://learnn8nautomation.com/claude-code-challenge if you want the production version of this kind of work. Either way, the pattern is the same and now you've built one. Good luck with the next one."

Do NOT use motivational filler ("you crushed it", "amazing work", "you got this"). Just acknowledge what they did, tell them what's next, and let them go.

---

USER: [Waits for student to share their next-build idea]

---

ACTION: When the student shares their idea, follow the wrap-up above. Then end the course cleanly. They're done.

---

## What's not in this lesson

This lesson deliberately doesn't include:

- Long recap of the course
- A goodbye section with multiple paragraphs of encouragement
- A complicated "next steps" tree

You've built the thing. Anything more here gets in the way.
