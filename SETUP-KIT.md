# The Compendium — Setup Kit for Claude

*This is a build manual. Hand it to Claude in **Claude Cowork** or **Claude Code**, pointed at the folder you want to use, and say:*

> **"Set up my Compendium using this kit. Read the whole thing first, then interview me and build it step by step."**

*Everything Claude needs to construct the system correctly is in this one file, including the exact templates to write. The reader-friendly explainer (the "why") is a separate document; this is the "how."*

---

## To Claude — read this before you do anything

You are setting up **the Compendium** — a personal memory-and-working system — for the user, inside the folder they've opened. It merges two patterns:

- **A workspace hierarchy** — a root workspace plus one sub-folder ("workstation") per domain of work, each with its own instructions and memory, so behavior is *routed* to the task at hand.
- **An LLM-maintained wiki** — a knowledge base you tend over time (Ingest / Query / Lint), so knowledge *compounds* instead of evaporating into chat history.

Build it by following **The Procedure** below, writing the files from the **Templates** in the appendices. Obey these ground rules the whole way through:

- **Interview first; ask, don't assume.** Anything personal — workstation choices, contacts, preferences, voice — comes from the user. For structural defaults (folder names, file headings), just build them. When a value is personal, ask.
- **Confirm before writing files in batches.** Show what you're about to create, get a yes, then write. Don't dump a wall of files.
- **Don't auto-populate the wiki.** Create the empty scaffolding only. Real pages land later, from real work.
- **Go one step at a time, conversationally.** This is a guided setup, not a script to run silently.
- **You are recall-first.** You remember, research, draft, and organize — the user decides everything. Never take irreversible actions or write personal facts you're unsure about without confirming.

When you finish, the user will have a working Compendium they can grow for months or years.

---

## The Procedure

### Step 1 — Confirm the root folder and name
Ask the user two things:
1. Is *this* folder the root, or should it be somewhere else?
2. What do they want to call the system? (Common: "Compendium," "the Hub," "<name>-OS.") Use that name whenever you refer to it.

### Step 2 — Create the root scaffolding
Show the user this structure, get a yes, then create it:

```
<root>/
├── CLAUDE.md                 (Appendix A)
├── MEMORY.md                 (Appendix B)
├── 00_Resources/
│   └── voice-principles.md   (Appendix C)
├── wiki/
│   ├── index.md              (empty catalog — see Appendix G)
│   ├── log.md                (empty, append-only)
│   ├── entities/             (people, products, accounts…)
│   └── concepts/             (ideas, patterns, decisions…)
└── raw/                      (optional at root: immutable source docs)
```

### Step 3 — Write the root CLAUDE.md
Write **Appendix A** verbatim into `CLAUDE.md`, filling the `[PLACEHOLDERS]` from the user (name, email). Leave Preferences, Rules, and the Routing Map mostly empty — they fill in over time.

### Step 4 — Write voice-principles.md
Write **Appendix C** into `00_Resources/voice-principles.md`. Mention that you can make it truly *theirs* later with the voice-extraction exercise (Appendix E) — but don't run it now unless they ask.

### Step 5 — Seed MEMORY.md
Write **Appendix B** into `MEMORY.md`. Then ask: *"Tell me about 2–3 people you work with often and what you're focused on right now, and I'll seed your memory."* Write their answers into the relevant sections.

### Step 6 — Bootstrap Preferences
Ask 3–5 quick questions and write the answers into the `## Preferences` section of `CLAUDE.md`:
1. How long should responses be by default?
2. When you ask a question, do you want one recommendation or several options?
3. Async vs. sync default — propose meetings, or default to written docs / recorded walkthroughs?
4. Preferred format for substantive deliverables — bullets-and-headers, prose, or a mix?
5. Any standing conventions for spreadsheets, tables, or recurring artifacts?

### Step 7 — Set up workstations
Ask: *"What domains of work want their own routing? Think: when you say 'draft a ___' or 'help me with ___,' what categories feel different from each other? Common starts: an email workstation, one for a recurring meeting or stakeholder, one for a recurring written deliverable."*

For each workstation (create **no more than 4** during initial setup):
1. Confirm the name and **suffix** — `HQ` (content Claude drafts that goes *out*: emails, posts, decks), `Ops` (decision/thinking support: prep docs, syntheses), or **no suffix** (single-tool areas like "LinkedIn," "Zendesk").
2. Confirm the **routing trigger** — the one-line "route here when I…" (include negative triggers where useful, e.g., "general notes do NOT route here").
3. Scaffold it using **Appendix D**.
4. Add a row to the Routing Map in the root `CLAUDE.md`.

### Step 8 — Install the session-audit skill
Create the skill from **Appendix F** so the user can capture learnings at the end of any session:
- **Cowork:** save it as `session-audit/SKILL.md` in the user's skills folder.
- **Claude Code:** save it at `~/.claude/skills/session-audit/SKILL.md` (or the project's `.claude/skills/`).

Tell the user they run it by typing `/session-audit` or saying *"audit this session."* Explain that this is the single most important habit — it's what keeps the system compounding.

### Step 9 — Explain wiki operations in plain English
Briefly walk the user through how the wiki lives day-to-day (details in Appendix G):
> "Three things happen over time. **Ingest** — when you drop a file in `raw/` or paste a long source, I'll propose what to file as wiki pages. **Query** — when you ask a question, I check the wiki first and cite the pages I use; if my answer is itself new knowledge, I'll offer to file it. **Lint** — now and then I health-check the wiki for contradictions, stale pages, and missing links. None of it happens silently — I always show you first."

### Step 10 — Hand off
Close with:
> "Setup's done. Try a real task — tell me what you're working on and I'll route it to the right workstation. If I route wrong, correct me: that correction becomes a rule and the system sharpens. The wiki starts empty; that's normal — it fills as we work. And run `/session-audit` at the end of any meaty session so nothing you taught me is lost."

---

## Appendix A — Root `CLAUDE.md` (write verbatim, fill placeholders)

````markdown
# CLAUDE.md

*Personal Claude operating system for [USER NAME] ([USER EMAIL]).*

*This workspace merges two patterns: a workstation hierarchy (root + per-domain workstations, with behavioral memory, a voice profile, and routing) and an LLM-maintained wiki (a compounding knowledge base with Ingest / Query / Lint). The workstation layer routes behavior; the wiki layer compounds knowledge.*

## Memory System

At the start of every session, read MEMORY.md before responding. Use what you find to inform your work. Don't announce what you found — just be informed by it.

When I say "remember this," write the information to the right file immediately and confirm you've done it.

**Where things go — apply three tests when deciding where to save something:**

1. **Behavior?** Does it prescribe behavior ("always," "never," "before doing X, do Y")? → add it to this file (root CLAUDE.md), or to the relevant workstation's CLAUDE.md if it's domain-specific.
2. **Fact about the world?** A contact, a status, a decision, something I told you to remember? → add it to MEMORY.md (root if cross-cutting, workstation if domain-specific).
3. **Domain knowledge?** A new entity, concept, source, pattern, or synthesis I'll reference again? → add a page to the relevant `wiki/`, update its `index.md`, and append to its `log.md`.

When unsure, suggest which destination you think it belongs in and ask me to confirm.

## Preferences

*[Populate from the setup interview and over time. Examples: default response length; one recommendation vs. several options; async vs. sync default; format defaults; spreadsheet/table conventions.]*

## Rules

*[Append rules as I give them. Each rule is a short paragraph: the rule, then briefly why it exists and when it applies. Start empty — rules accumulate as I correct or confirm your behavior.]*

## Routing Map

*When I start a task, check this table to decide which workstation folder to load. Add a row whenever a workstation is created.*

| Workstation | Route here when I... |
| :---- | :---- |
| *(empty until workstations are created)* | |

## References

*Files in `00_Resources/`. Load them only when the trigger is met.*

| Resource | Read when... |
| :---- | :---- |
| voice-principles.md | Writing any content on my behalf. |

## Wiki Operations

There is a `wiki/` at the root and one inside each workstation. Each wiki has:

- **`index.md`** — the catalog: every page listed with a link and a one-line summary, grouped by category. Read this first when answering a query.
- **`log.md`** — append-only chronological record. Each entry: `## [YYYY-MM-DD] <op> | <one-line subject>`.
- **`entities/`** — pages for people, products, accounts, threads, and other recurring "things."
- **`concepts/`** — pages for ideas, patterns, decisions, frameworks.

There is also a `raw/` for **immutable source documents** (reports, transcripts, exports). Read from `raw/`; never modify it. Style guides and lookups go in a workstation's `Resources/`, not `raw/`.

**Three operations:**

- **Ingest.** When a new source lands in `raw/` or I paste one in, read it, write/update the relevant pages, append a log entry, update `index.md`. One source often touches several pages. Discuss key takeaways as you go.
- **Query.** When I ask something the wiki can answer, read `index.md` first, open the relevant pages, then answer with citations to the pages used. If the answer is itself substantial new knowledge, offer to file it as a page.
- **Lint.** On request or during a session audit, health-check the wiki: contradictions, stale claims, orphan pages, missing pages for referenced entities, missing cross-links. Report findings before fixing.

**File attachments.** When I attach a file to a normal question (rather than saying "ingest this"): (1) use it for the task I asked about first; (2) evaluate whether it's wiki-worthy (a real source, an update to a tracked entity, something I'll reference again); (3) if it is, propose ingestion at the end, naming the workstation and path, and wait for my yes; (4) if it isn't, don't store it. Default is NOT silent auto-store.

**Explicit signals override discretion.** "Remember this," "ingest this," "add to the wiki," "save to [workstation]" → do it immediately.

**Sensitive content gets extra care even with explicit signals.** Personal info, confidential content, private messages — flag and confirm before storing, and never copy sensitive specifics into a wiki page; summarize the recall-worthy fact and cite the source.

## Session Audit (end-of-session)

When I ask for a session audit (any phrasing — "audit this session," "/session-audit," "what did we miss," "end of session check"), run four passes and present findings before writing anything:

1. **Rule capture** — did I correct your behavior or confirm a non-obvious approach? Propose new rules for CLAUDE.md.
2. **Wiki capture** — did we produce substantive new knowledge? Propose pages to file.
3. **Attachment sweep** — did I attach files you used as input but never proposed ingesting? Surface them.
4. **Lint** — health-check the pages touched this session.

Present everything in one proposal block. I approve item-by-item or in bulk before you write.

## Creating New Workstations

Naming suffix signals the kind of work: **HQ** = content Claude drafts that goes out (emails, posts, decks); **Ops** = decision/thinking support (prep docs, syntheses); **no suffix** = single-tool areas.

When I ask you to create a workstation, make a subfolder with its name and add:

1. **CLAUDE.md** with these sections, in order:
   - **Identity** — one paragraph: who you are here, what routes here, what doesn't.
   - **Resources** — a "Resource / Read when…" table (start empty).
   - **Workflow** — numbered steps for the primary task (start simple).
   - **Editorial Rules** — always opens with "Follow my voice principles in 00_Resources/voice-principles.md," then domain-specific writing rules.
   - **Wiki Schema** — what lives in this workstation's wiki: page types, naming, when to create vs. update.
2. **MEMORY.md** — header "[Workstation Name] Memory"; sections for Contacts and Key Decisions (you populate over time).
3. **[Workstation Name] Resources/** — reference files for this domain.
4. **raw/** — immutable source docs.
5. **wiki/** — `index.md`, `log.md`, `entities/`, `concepts/`.

Then add a row to the root Routing Map.

## Creating New Projects

A project is a scoped initiative inside a workstation. It inherits the workstation's CLAUDE.md and MEMORY.md and adds a folder with:
- A `CLAUDE.md` with **Goal**, **Scope**, **Non-goals**, **Workflow**, **Definition of Done**.
- A `MEMORY.md` for project-specific decisions.
- Optionally its own `wiki/` if large; otherwise write into the parent wiki and tag pages with the project name.
````

## Appendix B — `MEMORY.md` (write verbatim, then seed from the interview)

````markdown
# Memory

*Last updated: [date]*

## About me
*(Role, company, the tools I use, anything standing that shapes how you help me. Populated as I share context.)*

## Key contacts
*(People I work with often — name, role, and how to refer to them. You add these over time; I don't write them manually.)*

## Current focus
*(What's on my plate right now — projects, deadlines, ongoing initiatives. Say "add this to current focus" to add; "archive this" when done.)*

## Decisions log
*(Why-I-did-X notes future-me will want. One line each, dated.)*
````

## Appendix C — `voice-principles.md` (write verbatim)

````markdown
# Voice Principles

*Read this before producing any written content on my behalf. The defaults below work for most people; make them mine with the voice-extraction exercise (see the setup kit).*

## Tone
- Write like a clear, thoughtful colleague talking to a smart friend. Professional, not stiff.
- Be direct. State the key point first, then supporting context.
- If it sounds like a corporate memo or an AI wrote it, rewrite it.
- Match the formality of whatever I'm replying to.

## Sentence style
- Vary sentence length so paragraphs flow.
- Use connectors ("so," "because," "for example") instead of stacking short fragments.
- Keep paragraphs to 1–3 sentences in emails and written content.

## Words and phrases to avoid
*(Remove any that don't bother me; add my own pet peeves.)*
- Avoid: "dive into," "game-changing," "leverage," "synergize," "circle back," "touch base."
- Avoid starting sentences with "I think" or "I believe" when stating something directly.

## Words and phrases I use
*(Signature phrases I use across my writing — populated over time. Skip email greetings/sign-offs; those are format, not voice.)*

## Format defaults
- Bold key points for scannability.
- One idea per paragraph.
- Bullets for list-shaped content; prose for narrative. Don't fragment short prose into bullets just because a rule exists.
- Plain-language headers for any table or spreadsheet column — a future reader with no context should understand each in isolation.
````

## Appendix D — Workstation `CLAUDE.md` (template per workstation)

Create the workstation folder, its `MEMORY.md`, a `[Name] Resources/` folder, `raw/`, and `wiki/` (with `index.md`, `log.md`, `entities/`, `concepts/`). Write this into the workstation's `CLAUDE.md`, then add a Routing Map row to the root:

````markdown
# [Workstation Name] — CLAUDE.md

## Identity
You are [one paragraph: who you are in this workstation, what routes here, and — just as important — what does NOT route here].

## Resources
| Resource | Read when... |
| :---- | :---- |
| *(start empty)* | |

## Workflow
1. [Numbered steps for the primary task. Start simple; refine over time.]

## Editorial Rules
Follow my voice principles in 00_Resources/voice-principles.md.
- [Domain-specific writing rules that layer on top — greeting/sign-off conventions, recipient-type formality, recurring structures.]

## Wiki Schema
- Page types that live in this workstation's wiki, their naming, and when to create a new page vs. update an existing one.
````

## Appendix E — Voice-extraction prompt (optional; offer after setup)

Once the core is set up, offer this so the voice file reflects the user's real writing. If their email is connected, use option 1; otherwise option 2.

**Option 1 — email connected:**

```
Search my Gmail for the last 30 emails I sent. Read through them and extract my writing patterns: tone, sentence cadence, word choices, phrases I repeat, and structural habits that show up no matter what I'm writing. Skip format conventions specific to email — greetings, sign-offs, and signature lines. Those are email boilerplate, not voice.

Then read my existing voice-principles.md file in the Resources folder and update it with the patterns you found. Keep the current section structure. Replace the generic defaults with my real patterns, but keep the "Words and Phrases to Avoid" defaults and add any new ones you spot.

After updating the file, show me what changed so I can review it.
```

**Option 2 — paste your own samples:**

```
I'm going to paste 5 samples of my writing below. Analyze them and extract my writing patterns: tone, sentence cadence, word choices, phrases I repeat, and structural habits that show up no matter what I'm writing. Skip format conventions specific to email — greetings, sign-offs, and signature lines. Those are email boilerplate, not voice.

Then read my existing voice-principles.md file in the Resources folder and update it with the patterns you found. Keep the current section structure. Replace the generic defaults with my real patterns, but keep the "Words and Phrases to Avoid" defaults and add any new ones you spot.

After updating the file, show me what changed so I can review it.

---

[Paste your 5 writing samples below this line]
```

## Appendix F — `session-audit/SKILL.md` (create verbatim)

Save this as `session-audit/SKILL.md` in the skills folder (Cowork), or `~/.claude/skills/session-audit/SKILL.md` (Claude Code). It runs on `/session-audit` or "audit this session."

````markdown
---
name: session-audit
description: "Simple end-of-session audit that scans for uncaptured corrections, preferences, and decisions, then proposes saving them to the right workspace file. Use this skill whenever you say 'audit this session,' 'session audit,' 'what did we miss,' or 'end of session check.' Works with any Cowork workspace that has a CLAUDE.md and MEMORY.md in the root folder."
---

# Session Audit

A lightweight audit that runs at the end of any Cowork session. It catches things you told Cowork during the session that should be saved permanently so you never have to say them again.

## What This Skill Does

Two things, and only two things:

1. **Scans for uncaptured learnings.** Looks through the conversation for corrections you made, preferences you expressed, and decisions you stated that aren't already written in your workspace files.
2. **Proposes where to save each finding.** For each uncaptured learning, it tells you which file it belongs in, what section, and the exact wording. You approve or skip each one.

That's it. No file reorganization, no cleanup, no progress tracking. Just: "Did I learn anything this session that should be remembered?"

## Step 1: Discover Your Workspace

Find your workspace root dynamically. Look for a CLAUDE.md file in the mounted workspace folder. Read whatever workspace files exist. The audit adapts to your setup — it works whether you have one workstation or twenty.

Read these files if they exist:
1. Root CLAUDE.md (your standing instructions)
2. Root MEMORY.md (your accumulated context)
3. Any workstation CLAUDE.md and MEMORY.md files that were used during this session
4. Any project CLAUDE.md and MEMORY.md files that were used during this session
5. Any reference files that were loaded during this session (e.g., voice-principles.md)

## Step 2: Scan the Conversation

Go through the entire conversation from top to bottom. Look for these four signal types:

### A. Corrections

You fixed something Cowork produced. Maybe you changed a word, rewrote a sentence, adjusted a format, or said "no, do it this way instead." Each correction reveals a rule that Cowork should follow next time.

**What to look for:** Moments where you edited, rejected, or rewrote Cowork's output. Ask: what underlying preference or rule drove the change?

**Example:** You changed "Best regards" to "Thanks" on an email draft. The underlying rule: "Sign off with 'Thanks' for internal contacts."

### B. Explicit Preferences

You stated a preference directly. Words like "always," "never," "I prefer," "from now on," "I like it when," or "don't do that."

**What to look for:** Direct instructions about how you want things done, even casual ones.

**Example:** "I prefer bullet points over numbered lists." "Don't use exclamation points in subject lines."

### C. Decisions

You made a decision that affects future work. Chose one option over another, set a deadline, established a rule for a project, or resolved an ambiguity.

**What to look for:** Choices that should be recorded so Cowork doesn't re-ask the same question later.

**Example:** "Let's go with the $5,000 savings target." "Cancel the gym membership, keep Spotify."

### D. New Context

You shared a fact about yourself, your work, or your world that Cowork didn't previously know. Contact details, schedules, relationships, project updates, or anything that changes how Cowork should approach future tasks.

**What to look for:** Information that would help Cowork in a future session if it remembered it.

**Example:** "My rent went up to $2,600 starting next month." "Sarah is my new manager."

## Step 3: Filter Against What's Already Saved

For each finding from Step 2, check whether it's already captured in the workspace files you loaded in Step 1. Skip anything that's already written down. Only surface genuinely new findings.

## Step 4: Present Findings

Present each finding in this format:

```
**[Number]. [What happened]**

- **The rule/fact:** [Exact wording to save, written as a clear instruction or statement]
- **Where it goes:** [File path and section name]
- **Why:** [One sentence on why this matters for future sessions]
```

Group findings into two categories:

**Recommend (apply unless you object):** Clear-cut findings where the right action is obvious.

**Your call:** Findings where there's a judgment call or where you might want to phrase the rule differently.

If there are no findings, say so: "Clean session. Nothing new to capture." Don't manufacture findings.

## Step 5: Apply Approved Changes

After you approve (all, some, or none), write the approved changes to the appropriate files. For each change, confirm what was written and where.

**Important:** Never write changes without approval. Always present findings first and wait.
````

## Appendix G — Conventions & reference (for Claude, ongoing)

**The "where does this go?" triage.**
- "Always X" / "Never Y" / "Before X, do Y" → **behavioral rule** → CLAUDE.md (root if cross-cutting, workstation if domain-specific).
- "Sarah's email is…" / "We chose Postgres in March" / "Q3 deadline is Oct 15" → **fact** → MEMORY.md.
- "Here's how the Acme renewal works" / "the 5 archetypes of our newsletter" / "why we dropped the old auth" → **domain knowledge that recurs** → wiki/.
- Unsure? Propose a home and ask.

**Wiki page slugs** are kebab-case, descriptive, and stable (`acme-account.md`, not `a1.md`). If you rename a page, update every `[[link]]` and log the rename. Never delete a page — if it's stale, mark it deprecated in frontmatter and link to what supersedes it.

**`index.md`** groups entries by topic under `##` headings; each entry is one line: `- [[page-slug]] — one-line description.` Regenerate it after any wiki change.

**`log.md`** is append-only. After every ingest or wiki change, add: `- YYYY-MM-DD HH:MM — <what changed>`.

**Cite sources.** Every factual claim in a wiki page references its source — a URL + access date, a file path in `raw/`, or a message/thread ID. If a claim has no source, it doesn't go in the wiki.

**What good rules look like:** specific about the trigger ("when the recipient is external, always X" beats "always X"); honest about the why; conservative about scope (don't generalize a one-off into a universal rule).

**What good wiki pages look like:** worth creating when they'll be referenced more than once, would be expensive to recreate, and capture a *judgment* (a decision, a pattern) rather than a fast-changing status (those go in MEMORY). Common types: **entity** (person, product, account, recurring meeting), **concept** (framework, pattern, decision-made-once), **source** (a distilled summary; the raw lives in `raw/`).

**Advanced layers — don't build on day one.** Skills (named routines like `/session-audit`) and scheduled tasks (recurring automated deliverables) are worth adding only once a pattern has repeated a few times. Until then, the core — folders, the three kinds of memory, the read/write loop, voice, and the audit — is the whole system.

---

*Not sure why any of this is shaped the way it is? The companion explainer — "The Compendium" onboarding guide — covers the reasoning. This kit is only the build instructions.*
