# The Compendium

### A memory and working system for Claude

*A way to give Claude a long memory and a tidy place to work — so the knowledge you build with it compounds instead of evaporating into old chat threads.*

---

> **Read this first — the three things that matter most**
>
> 1. **The Compendium — a memory system made of plain files.** Claude reads them at the start of every session and writes back as you work, so your knowledge compounds and nothing gets re-explained.
> 2. **Use it in Claude Cowork (desktop app) or Claude Code (terminal).** These are the Claude tools that can see your files. Plain Claude chat can't — so that's where this lives.
> 3. **End every session with the audit.** Say "audit this session" (or type `/session-audit`) and Claude saves what you taught it that day — the habit that makes everything else stick.

---

## What this is, in 30 seconds

Claude is brilliant inside a single conversation — and forgets almost all of it the moment you start a new one. **The Compendium fixes that.**

- It's a small set of plain-text files on your computer.
- Claude **reads them at the start of every session** and writes back to them as you work.
- Your preferences, the facts about your world, and the knowledge you build together all live there.
- So the next conversation **starts where the last one left off**.

You don't need to be technical. You talk to Claude normally — the Compendium is just the notebook it keeps on your behalf, organized so it can always find the right page.

---

## Start here if this is new to you

Before the system makes sense, three quick pieces of grounding.

### Where you'll use it

Use the Compendium in a Claude tool that can see files on your computer:

| Tool | Use it? | Why |
|---|:---:|---|
| **Claude Cowork** (desktop app) | ✓ | The friendly one. Best if you don't write code. |
| **Claude Code** (terminal) | ✓ | Best if you're a developer. |
| Claude chat | ✕ | Can't reach your files, so it can't keep this memory. |

### How is this different from a Claude Project?

Fair question — Projects (in Claude chat and Cowork) also hold files and instructions. The difference is **who maintains it**, and whether it grows on its own.

| A Claude Project | The Compendium |
|---|---|
| Lives inside the Claude app | Plain files on **your** computer that you own |
| You upload files; Claude reads them as reference | Claude reads **and writes** them — it files new pages itself |
| One shared bucket + one set of instructions | Structured into rules / facts / knowledge, routed across workstations |
| You keep it current by hand | Compounds on its own, every session (with your yes) |

In one line: a Project is a folder Claude *reads from*; the Compendium is a workspace Claude *reads from and writes back to*. They're not mutually exclusive — keep using Projects for quick chats; the Compendium is the durable, portable layer for work where Claude touches your files. (Claude's built-in *memory* is different again: a handy auto-summary of your recent chats, not a structured, source-cited library you own.)

### What a "folder with files" is doing here

- Everything is **plain text** — the kind of file you'd open in any notes app.
- No database, no app to install, nothing to log into.
- Plain text is readable by you and by Claude, easy to back up, and will still open in ten years.
- The cleverness isn't the technology — it's *what goes where*.

### The one problem it solves

- Everything you teach Claude today — your email style, who your teammates are, last Tuesday's decision — lives inside one chat and **dies with it**.
- So you re-explain yourself, over and over.
- The Compendium lets you **save those things once** so Claude carries them forward on its own.

---

## The core idea

The system braids together two well-known patterns. You don't need to study either one, but knowing the shape helps.

> **The whole system in one line:** Some folders route **behavior** (different kinds of work call for a different tone, audience, and rules). A shared wiki compounds **knowledge** (so a synthesis you reached in March is still on the shelf in November).

- **The workspace half** — a root workspace plus a sub-workspace per domain of work, each carrying its own instructions and memory.
- **The wiki half** — a knowledge base Claude tends for you, growing a page at a time as you do real work.

Together they give you a workspace that gets *smarter the longer you use it*, rather than one that fills with clutter.

```
        THE PROBLEM                          THE COMPENDIUM
   ┌─────────────────────┐            ┌──────────────────────────┐
   │  Chat 1  →  gone     │            │   CLAUDE.md   (rules)     │
   │  Chat 2  →  gone     │    ══▶     │   MEMORY.md   (facts)     │
   │  Chat 3  →  gone     │            │   wiki/       (knowledge) │
   │  re-explain each     │            │  read at the start,       │
   │  time you come back  │            │  written back as you go   │
   └─────────────────────┘            └──────────────────────────┘
     Knowledge evaporates.              Knowledge accumulates.
```

---

## The shape of it

At the top is a **root folder** — call it whatever you like; "Compendium" is just a name. Inside are a handful of files and folders, and then one **sub-folder per domain of work**.

```
Compendium/                     ← the root (loaded into every session)
├── CLAUDE.md                   ← how Claude should behave: your rules
├── MEMORY.md                   ← facts about you and your world
├── Resources/                  ← reference files, loaded when relevant
│   └── voice-principles.md         (how to write as you)
├── wiki/                       ← your compounding knowledge base
│   ├── index.md                    (the catalog of every page)
│   ├── log.md                      (append-only history of changes)
│   ├── entities/                   (people, products, accounts…)
│   └── concepts/                   (ideas, patterns, decisions)
│
├── Email/                      ← a "workstation": one domain of work
│   ├── CLAUDE.md                   (rules just for email)
│   ├── MEMORY.md                   (facts just for email)
│   ├── Resources/  ·  wiki/
│   └── raw/                        (untouched source files)
│
├── Meetings/                   ← another workstation, same shape
└── Writing/                    ← another workstation
```

- Each domain folder is a **workstation** — a little echo of the root, with its own `CLAUDE.md`, `MEMORY.md`, and `wiki/`.
- A big, self-contained initiative inside a workstation can become a nested **project** folder.
- Start with one or two workstations; add more only when a genuinely different *kind* of work shows up.

---

## Reading the Compendium yourself (optional)

Everything here is plain markdown, so you never *need* a special app to read it — any text editor works, and Claude does all the writing regardless. But if you want a nicer way to browse your knowledge base by hand, two free tools are popular. Which you pick comes down to whether you want a **reading** experience or a **developer's** one.

```
   [ Claude ]            [ the Compendium ]              [ You ]
   writes &      ──▶     plain .md files       ◀──      read anytime:
   updates the          on your computer                open the same files
   files                (no app required)               in Obsidian or VS Code
```

| Obsidian — read it as a knowledge base | VS Code — treat it like a codebase |
|---|---|
| Renders pages cleanly; `[[wiki-links]]` are clickable out of the box | Opens the folder like a project; you see and edit the raw markdown |
| Graph view and automatic backlinks show how pages connect | Powerful cross-file search, plus built-in Git to track every change |
| Built for notes, not code — the gentler pick if you don't develop | Markdown preview built in; wiki-links and a graph need a free extension (e.g., Foam) |
| Free for personal *and* commercial use (optional paid Sync / Publish) | Free and open source — the natural pick if you already code in it |

Rule of thumb: **Obsidian** to read and wander your knowledge base; **VS Code** if you're a developer who wants the raw files, search, and version history.

Either way, two things to keep in mind:

- Both are *just readers for you* — neither runs Claude or is part of how the system works. Claude reads and writes the same plain files whether or not you install either.
- They add their own conveniences (Obsidian's `[[wiki-links]]`, for one), but your files stay ordinary markdown, so they open fine anywhere else.

---

## Three kinds of memory (and knowing which is which)

This is the heart of the system. Almost everything you'd want Claude to remember falls into one of three buckets, and each has a home. Getting this right is what keeps the system sharp instead of letting it become a junk drawer.

```
  IS IT…                            THEN IT GOES IN…

  a RULE for behavior?      ───▶    CLAUDE.md   (the standing instructions
  "always" / "never" /               Claude follows every time)

  a FACT about the world?   ───▶    MEMORY.md   (the short, hot list of
  a contact, a status,               what's true right now)
  a decision, a deadline

  KNOWLEDGE you'll reuse?   ───▶    wiki/       (durable pages Claude reads
  how an account works,              when a question calls for them)
  a pattern, a synthesis
```

The simple test when you're unsure:

- **"Always do X"** → a rule → `CLAUDE.md`
- **"X is currently true"** → a fact → `MEMORY.md`
- **"Here's how X works, and I'll need it again"** → knowledge → `wiki/`

When even that's ambiguous, Claude proposes a home and asks — it never guesses silently. Every wiki page cites where its facts came from (with a catalog in `index.md` and history in `log.md`), so nothing gets lost.

---

## Why every folder has its own CLAUDE.md and MEMORY.md

This is the question people ask first, and the answer is **routing**.

Different kinds of work want different behavior — the voice for a quick internal message isn't the voice for a careful client email or a public post. Pile every rule into one file and each task drags in every other task's baggage:

- Your email tone bleeds into your notes.
- Your formal register bleeds into your quick replies.
- The more you pile on, the muddier the output.

Splitting rules by domain fixes that. Ask for an email draft, and Claude loads only what fits:

```
        You: "draft a reply to this email"
                       │
                       ▼
             ┌──────────────────┐
             │  root CLAUDE.md  │   ← rules that always apply
             └──────────────────┘
                       │  + routes to…
                       ▼
             ┌──────────────────┐
             │ Email/CLAUDE.md  │   ← email tone, sign-offs, contacts
             │ Email/MEMORY.md  │
             └──────────────────┘
        ( Meetings/ and Writing/ rules stay closed )
                       ▼
              a sharper, on-voice draft
```

The root keeps a small **routing map** — a table that says "when the request looks like *this*, open *that* workstation."

- Triggers get precise over time, including what should *not* route somewhere.
- You don't design it up front — it sharpens every time you correct a wrong turn, and each correction becomes a rule.

---

## How the Compendium reads and writes

Three quiet operations keep the system alive. You'll rarely name them — Claude just does them — but seeing them makes the whole thing click.

```
   ┌──────────┐        ┌──────────┐        ┌──────────┐
   │  INGEST  │        │  QUERY   │        │   LINT   │
   └────┬─────┘        └────┬─────┘        └────┬─────┘
   writing in           reading out        keeping honest
        │                   │                   │
  a new source lands   you ask a           a health check:
  → Claude files it    question → Claude    contradictions,
  into wiki pages,     reads the index,     stale claims,
  updates catalog      cites the pages,     orphan pages,
  & log (never         answers from your    missing links.
  silent)              own material         Reports first.
```

Two rules sit under all of this:

- **Explicit signals override.** Say "remember this," "save this," or "add it to the wiki" and Claude acts immediately, no re-asking.
- **Sensitive material gets extra care.** Personal details, confidential content, and private messages get flagged and confirmed before anything is stored — even when you've asked to save.

### What happens when you attach or drop a file?

Short version: **nothing is auto-filed.** Attaching a file is safe and low-commitment — it becomes input, not a permanent entry, until you say otherwise.

- **The file isn't auto-saved to `raw/`.** It lands in a temporary uploads area Claude can read; it isn't copied into your Compendium unless something explicitly saves it there.
- **The knowledge isn't auto-ingested.** Claude uses the file for whatever you asked *first*, then evaluates whether it's wiki-worthy.
- **If it's worth keeping, Claude proposes it** — naming the workstation and the exact path — and waits for your yes or skip.
- **Throwaways stay ephemeral.** A screenshot or a one-time extraction isn't stored at all.
- **Explicit signals still override.** "Ingest this," "save this to raw," or "remember this" files it right away (sensitive content still gets a confirmation).

---

## Teaching it to write in your voice

One of the quietest wins in the system is that Claude can learn to sound like *you*.

- Your voice lives in one file: `voice-principles.md`, in the root's `Resources/` folder.
- It starts as sensible defaults — human not corporate, match the formality of what you're replying to, one clear recommendation over a menu of three.
- Every workstation that produces writing points back to it, so one voice governs your email, messages, and posts.
- Every time you rewrite one of Claude's drafts, that edit is another hint worth capturing.

### Generate it from your real writing

You don't have to describe your voice from memory. The Cowork Toolkit this system borrows from includes a ready-made **voice-extraction prompt**: it reads a batch of your recent messages, pulls out the patterns that show up no matter what you're writing, and writes them back into `voice-principles.md`. If your email is connected, Claude gathers the samples itself; if not, you paste in five.

**Option 1 — email connected (recommended):**

```
Search my Gmail for the last 30 emails I sent. Read through them and extract my writing patterns: tone, sentence cadence, word choices, phrases I repeat, and structural habits that show up no matter what I'm writing. Skip format conventions specific to email — greetings, sign-offs, and signature lines. Those are email boilerplate, not voice.

Then read my existing voice-principles.md file in the Resources folder and update it with the patterns you found. Keep the current section structure. Replace the generic defaults with my real patterns, but keep the "Words and Phrases to Avoid" defaults and add any new ones you spot.

After updating the file, show me what changed so I can review it.
```

**Option 2 — no email connected (paste your own samples):**

```
I'm going to paste 5 samples of my writing below. Analyze them and extract my writing patterns: tone, sentence cadence, word choices, phrases I repeat, and structural habits that show up no matter what I'm writing. Skip format conventions specific to email — greetings, sign-offs, and signature lines. Those are email boilerplate, not voice.

Then read my existing voice-principles.md file in the Resources folder and update it with the patterns you found. Keep the current section structure. Replace the generic defaults with my real patterns, but keep the "Words and Phrases to Avoid" defaults and add any new ones you spot.

After updating the file, show me what changed so I can review it.

---

[Paste your 5 writing samples below this line]
```

The same move works **per channel**:

- Your **base voice** lives in `voice-principles.md` at the root.
- Each writing workstation extracts a thin **editorial layer** on top — how you actually sound in email vs. Slack vs. a LinkedIn post.

The email example in the starter kit below shows the shape. *(Voice-extraction prompt adapted from Jeff Su's Cowork Toolkit.)*

> **Worth stating plainly:** A good memory system is **recall-first**. It remembers, researches, drafts, and organizes — but you stay the decision-maker. Learning your voice saves you keystrokes; it doesn't put words in your mouth. You read and approve what goes out.

---

## ★ The session audit: never lose a learning

> **If you adopt one thing from this whole system, make it the session audit.** Everything else only compounds if what you learn each session actually gets written down — and this is the habit that guarantees it.

The failure mode every memory system has to beat: mid-session you tell Claude something worth keeping forever, the session ends, and it's gone — so next week you say it again. For example:

- "Sign internal notes with just my first name."
- "Sarah is my new manager."
- "We're going with the smaller vendor."

The **session audit** catches exactly this. Trigger it either way — type `/session-audit`, or just say *"audit this session"* (or "what did we miss?") — and Claude re-reads the whole conversation for four kinds of thing that should outlive the chat:

```
   END-OF-SESSION AUDIT — four passes
   1. Corrections   you fixed Claude's output          → a new RULE
   2. Preferences   "always / never / from now on"     → a RULE
   3. Decisions     a choice made that affects work    → a FACT
   4. New context   something newly true about you     → a FACT
        →  Claude checks each against what's already saved,
           proposes the exact wording · which file · why,
           and you approve item by item.
           Nothing is written without your yes.
```

It's deliberately narrow:

- It doesn't reorganize files or clean anything up — it asks one question: *"did we learn anything worth remembering?"*
- If the session was clean, it says so rather than inventing findings.
- Run it after any meaty session, and the things you'd otherwise repeat next week quietly become permanent.

### Add it to your Claude — the full skill

This behavior ships as a small, portable **skill**. Drop it in and any Claude in your workspace can run the audit on command.

- **Cowork:** save it in your skills folder as `session-audit/SKILL.md`, then run it with `/session-audit` or by saying "audit this session."
- **Claude Code:** place it at `~/.claude/skills/session-audit/SKILL.md` (or your project's `.claude/skills/`), then trigger it with `/session-audit`.
- It works in any workspace that has a `CLAUDE.md` and `MEMORY.md` at the root.

The complete skill — copy everything between the lines into `SKILL.md`:

````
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

---

## When to use it

The short answer: **basically always, whenever you're working in Cowork or Claude Code with this folder open.** The Compendium isn't a separate mode you switch into — it's just the workspace Claude is already standing in, and the root files load at the start of every session.

The habit to build is small — each is just a "yes" to a proposal Claude makes:

- Correct Claude → let the correction stick as a **rule**.
- Make a decision → let it be **recorded**.
- Reach a synthesis worth keeping → let it become a **page**.

None of it is extra work. The system does the filing; you just approve where things land.

---

## Getting started — three on-ramps

You don't have to build this all at once, and you don't have to start from nothing.

- **On-ramp 1 — From scratch.** Point Cowork at an empty folder and hand Claude this guide. It creates the scaffolding, then interviews you — your domains of work, a few key people, starter preferences, a first voice pass. Block a real half-hour; it's a conversation, not a form.
- **On-ramp 2 — You have documents.** Drop notes, reports, or past emails into `raw/` and ask Claude to **ingest** them. It proposes wiki pages and builds your library from material you already have. Fastest way to a *useful* Compendium — it starts full, not empty.
- **On-ramp 3 — You have a system.** Point Claude at your existing notes and ask it to map your structure into the three buckets — behavior, facts, knowledge — leaving your sources untouched in `raw/`. The Compendium becomes the layer that makes your existing notes *legible to Claude*.

```
   FROM SCRATCH          HAVE DOCUMENTS           HAVE A SYSTEM
   Claude scaffolds      drop files in raw/,      point Claude at it;
   the folders and       ask Claude to ingest;    it maps your notes
   interviews you        it proposes pages        into rules / facts /
        │                you approve              knowledge; sources
        ▼                      ▼                  stay untouched
   empty but tidy        full and useful fast          ▼
        └──────────────────────┴────────▶ a living Compendium
```

Whichever ramp you take, the destination is the same: a workspace Claude reads before it acts and writes to as you go.

---

## A starter kit and first prompts

If you'd rather not hand-build the root files, the Cowork Toolkit this system is built on publishes ready-to-use starter templates. Drop them into your root folder and you've skipped past the scaffolding entirely. The kit includes:

- **`CLAUDE.md`** — the behavioral constitution: the two-test "where does this go?" rule, starter preferences, and an empty routing map.
- **`MEMORY.md`** — a facts template with Active Projects and Core Memory sections.
- **`voice-principles.md`** — the voice file the extraction prompt above fills in.
- **`session-audit.skill`** — the end-of-session capture routine, ready to install.

Once the root files are in place, here are two **first moves** — each tells Claude to follow the *Creating New Workstations* instructions already in your root `CLAUDE.md`, then fills the new workstation from your real material. Same three steps for any channel — Slack, LinkedIn, a client workstation.

**Spin up an Email workstation (and learn your email rules from your sent folder):**

```
Create a workstation called Email HQ following the workstation creation instructions in my root CLAUDE.md. Then connect to my Gmail and populate the Editorial Rules by analyzing my sent emails from the last 4 weeks.

Step 1: Create the workstation. Follow the "Creating New Workstations" instructions in my root CLAUDE.md. Create the Email HQ folder with CLAUDE.md, MEMORY.md, and an Email HQ Resources subfolder. Set the Identity to: "You are [my name]'s email strategist and drafting partner."

Step 2: Scan my sent emails and populate Editorial Rules. Search my Gmail sent folder for the last 4 weeks. Extract only email-specific patterns not already covered by my root voice principles: my default greeting, my default sign-off, how I adjust formality by recipient type (2-3 concrete observations), and any recurring conventions ("Thanks" vs. "Thank you," bullet vs. prose). Do not restate anything already in my root voice principles. Add these to the Editorial Rules section of Email HQ/CLAUDE.md.

Step 3: Add the routing entry. Add a row to my root CLAUDE.md routing table: "Email HQ | ...need to draft, reply to, or review any email."

When done, show me what you found and what you wrote to each file.
```

**Spin up a Personal Finances workstation (and build a spending tracker from statements you drop in):**

```
Create a workstation called Personal Finances following the workstation creation instructions in my root CLAUDE.md. Then use the credit card statements I've dropped into this folder to build me a spending tracker.

Step 1: Create the workstation per the "Creating New Workstations" instructions in my root CLAUDE.md — Personal Finances folder with CLAUDE.md, MEMORY.md, and a Personal Finances Resources subfolder.

Step 2: Build a master spending tracker spreadsheet in Personal Finances Resources called "Personal Spending Tracker.xlsx" with tabs for: Transactions (every transaction, each categorized with a reasonable taxonomy — Food & Dining, Travel, Shopping, Subscriptions & Software, Transportation, Groceries, Entertainment, Health, Utilities, Housing, Transfers, Other; flag anything unsure for manual review rather than guessing), Yearly Summary, Monthly Summary, and Category Taxonomy.

Workshop the output — the first pass won't be perfect. Show me the category distribution so I can spot misclassifications. When I correct you, remember the corrected mapping so future imports get it right automatically.
```

### Where to get it

- **Cowork Toolkit** — Jeff Su's free email course to set up a Claude Cowork workspace, including the downloadable starter files above: [coworkacademy.ai/toolkit](https://coworkacademy.ai/toolkit)
- **jeffsu.org** — templates, prompts, and workflows the HQ half of this system is based on: [jeffsu.org](https://www.jeffsu.org/)
- **Karpathy's LLM-Wiki** — the compounding knowledge-wiki pattern (the Ingest / Query / Lint half): [the original gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

*Starter templates and the two prompts above are from Jeff Su's Cowork Toolkit.*

---

## Why it pays off over time

The value isn't in any single session — it's in the slope. Early on it can feel like you're spending time tidying instead of working: adding a rule here, approving a page there. That's the tax, and it's front-loaded.

```
   usefulness
      ▲
      │                                        ______  month 6: mostly stable.
      │                                  _____/        Claude pulls the right
      │                            _____/              page before you ask.
      │                      _____/  ← week 6: it clicks.
      │                _____/
      │          _____/
      │    _____/
      │ __/  ← week 1: the tax (setup effort).
      └────────────────────────────────────────────▶  time
```

Around the six-week mark it flips. Claude starts to:

- Surface a relevant page **before you think to ask**.
- Apply a preference you'd forgotten you set.
- Catch that a new fact contradicts an old one.

The rules you wrote in month one still work in month six; the knowledge you filed in spring is still on the shelf in fall. At work, that's the difference between an assistant you re-brief every morning and one that **already knows your accounts, your people, your standards, and your voice** — and gets a little sharper every week.

---

## A note on the advanced layers

Once the core is humming — usually a couple of weeks in — there are optional layers you can add:

- **Skills** — named routines you trigger by name (the session audit is one).
- **Scheduled tasks** — routines that run on their own on a cadence, producing a recurring deliverable without you asking.

Neither is worth building on day one — speculative automations tend to become shelfware. The rule of thumb: when you've done the same thing by hand **three times**, that's the moment to turn it into a skill. Until then, the core system is the whole game.

---

## Hand this to your Claude

The friendliest way to learn this system is to let Claude teach it to you against your own work. Open Cowork or Claude Code, point it at a folder, and paste in:

> *"Read this document top to bottom, then walk me through setting up my own Compendium. Ask me what you need — don't assume."*

**Even better — hand Claude the build kit.** This document is the *explainer* (the "why"). Its companion, **`SETUP-KIT.md`**, is the *builder*: a step-by-step setup procedure with every template embedded verbatim — the CLAUDE.md constitution, MEMORY.md, voice-principles.md, and the session-audit skill — plus the instruction to interview you first. To actually construct the system, hand Claude `SETUP-KIT.md` and say: *"Set up my Compendium using this kit. Read the whole thing first, then interview me and build it step by step."*

The system is opinionated on purpose: it will ask you "where does this go?" and "should I file this?" more than a blank chat ever would. That friction is the feature — it's what turns scattered conversations into a workspace that compounds.

---

*This system merges two publicly documented patterns: a three-level workspace hierarchy with behavioral memory and routing (from Jeff Su's Cowork Toolkit) and an LLM-maintained knowledge wiki with Ingest / Query / Lint operations (from Andrej Karpathy's LLM-Wiki). Everything above is a plain-English walkthrough of how they fit together in daily use.*
