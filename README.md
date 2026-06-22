# Your Self-Improving Second Brain
### with Obsidian + Claude – following the Andrej Karpathy principle

Three folders, one file. You throw everything in – the AI reads, links, and summarizes it. Day 1 it's simple. Day 100 it's an asset that becomes more valuable every day – local on your hard drive and independent of the AI provider.

---

## The idea in 30 seconds

Most second-brain setups end the same way: you open Obsidian, install plugins, link notes – and after a few weeks it's a graveyard. The problem isn't the tool. The problem is that **you** have to be the librarian.

That's exactly what the AI now takes over. You just collect – Claude reads, links, and maintains your knowledge. You go from librarian to collector. Your Second Brain becomes the **long-term memory for all your projects**.

The difference to classic RAG matters here. With RAG – like NotebookLM or ChatGPT uploads – the AI searches the raw documents anew for every question and reassembles the answer from scratch each time. Nothing accumulates. Here it's different: the AI compiles the knowledge once into a permanent, linked wiki and then keeps it current. The cross-references are already there, contradictions already flagged, and the synthesis already reflects everything you've read. The wiki is a compounding artifact that gets richer with every source and every question.

### The principle
Three folders, one file. You drop information into an inbox – articles, files, notes, anything. You sort nothing. The AI reads it, links it with what's already there, and writes a growing wiki from it.

### What you need
- **Obsidian** – free, your note storage (a "vault" = a folder of markdown files).
- **Claude** with access to a folder (e.g. Claude Cowork / a connected project folder).
- **10 minutes** for setup. After that, maintenance costs you almost nothing.

---

## Step 1 – Install Obsidian & create a vault
- Download Obsidian (**obsidian.md**) and install it.
- Create a new vault, e.g. named **SecondBrain**. Remember the folder location – you'll connect it to Claude next.
- Done. The vault is simply a normal folder on your hard drive.

## Step 2 – The structure: three folders + one file
Set up exactly this structure in your vault. You don't need more:

| Folder/File | Function |
|---|---|
| `00_Inbox/` | Your drop zone. Throw EVERYTHING in here – unsorted. |
| `01_Sources/` | The AI files clean, linked source notes here. |
| `02_Wiki/` | The growing knowledge wiki the AI writes for you. |
| `brain.md` | The ONE file: your instructions to the AI on what to do. |

The names are freely choosable – what matters is the logic: one goes in, the AI does the rest.

At its core, this structure maps onto the three layers such a system consists of. The first are the **raw sources** – your immutable "source of truth." For you, this is split between the inbox `00_Inbox/` and the filed folder `01_Sources/`. Important: the AI reads from the sources but never modifies them. The second layer is the **wiki** (`02_Wiki/`) – it belongs entirely to the AI. You read it; the AI writes it. The third layer is the **schema** (`brain.md`) – the central configuration file that turns the AI into a disciplined wiki maintainer instead of a generic chatbot.

## Step 3 – Fill the one file (brain.md)
This file is the brain of your system: it tells the AI what to do on every run. Copy this text into it and adjust it:

```
# Instructions for my Second Brain

You are my knowledge librarian. You manage this wiki with discipline
according to fixed rules – not as a generic chatbot.

## INGEST – when I put new files in 00_Inbox
1. Read the content and summarize the core idea in 3–5 sentences.
2. Create a clean note in 01_Sources (title, source, date,
   summary). Sources are immutable – once filed,
   they are never overwritten.
3. Link it to related notes via [[wiki links]].
4. Update or create the matching wiki page(s) in 02_Wiki.
   A single source may well touch several wiki pages.
5. Add the source to vault-Maps.md (one-line description + [[link]]).
6. Append an entry to log.md, format:
   ## [YYYY-MM-DD] ingest | <Title>
7. Move the original entry from 00_Inbox to 01_Sources.

## QUERY – when I ask a question
- First read vault-Maps.md, find the relevant pages, read them, and
  answer with source references (link to the [[page]]).
- If the answer is permanently valuable (comparison, analysis, insight),
  suggest adding it as a new page to 02_Wiki so it doesn't
  disappear in the chat history.

## LINT – when I say "Run a lint pass"
- Check the entire 02_Wiki for: contradictions between pages, outdated
  claims, orphan pages with no inbound links, mentioned but not
  elaborated concepts, missing cross-references, knowledge gaps.
- List the findings before you change anything.

Ask if anything is unclear.
```

You don't create the `vault-Maps.md` and `log.md` mentioned in this instruction by hand – the AI creates and maintains them itself on the first run. What exactly they do is explained further below in the "Pro setup" section. For the start, it's enough that the rules are written in brain.md.

## Step 4 – Connect Claude to the vault
- Open Claude (Cowork) and give it access to your vault folder **SecondBrain**.
- This lets Claude read the files in the inbox and write notes directly into Sources and Wiki.
- **Tip:** Keep the folder as pure markdown – then everything Claude writes shows up cleanly in Obsidian right away.

In practice, you have the AI agent open on one side and Obsidian on the other: the AI makes its changes based on your conversation, and you browse the results live – following links, checking the graph view, reading the updated pages. Obsidian is the interface, the AI is the author, the wiki is your shared result.

## Step 5 – Your workflow (1 minute a day)
- **Collect** – Throw everything into 00_Inbox throughout the day: articles, PDFs, screenshots, quick thoughts.
- **Trigger** – Tell Claude: "Process my inbox according to brain.md."
- **Let it grow** – Claude reads, links, summarizes, and maintains your wiki. You just read the result.

> **Example prompt for processing**
> "Read all new files in 00_Inbox, follow the rules in brain.md, create the source notes and link them. At the end, briefly show me what you added and what you linked it to."

Behind the daily routine are three recurring actions you can use deliberately. **Ingest** is your daily run above: reading in a new source and working it into the wiki. With **Query** you ask questions of the wiki – and crucially: good answers go back into the wiki, so your explorations compound just like ingested sources instead of getting lost in the chat history. **Lint**, finally, regularly checks the wiki's health; there's a ready-made monthly routine for that further below.

### Common mistakes – and how to avoid them
- **Sorting too much yourself.** Don't. The whole trick is that you are NOT the librarian.
- **Too complex a structure.** Three folders are enough to start. More folders = more maintenance = graveyard.
- **Processing irregularly.** Make it a small routine (e.g. once a day). The value comes from the compounding effect.
- **Forgetting to maintain brain.md.** As your system gets smarter, refine the instructions – that's your only lever.

---

## Level 2 – For growing vaults: Pro setup
Once your vault grows over weeks, a few files come in that make the system **faster, cheaper, and smarter**. You don't need them on day one – but they're the difference between a nice notes folder and a real second brain.

### vault-Maps.md — the map of your vault
The more files there are, the more expensive (in "tokens") and slower it gets if the AI has to search through everything every time. The solution is a single overview file – a **Map of Content**. It's a content-oriented catalog: every page listed with a link, a one-line summary, and optionally some metadata like date or source count, organized by category. The AI reads this map first and then jumps directly to the relevant files – instead of reading the whole vault. This saves **tokens, time, and money**, and the answers become more precise. Surprisingly, this approach holds up well even at a fairly large scale – into the range of around a hundred sources and several hundred pages – without needing any embedding or RAG infrastructure. You maintain it simply by adding this to brain.md:

```
- Keep vault-Maps.md up to date: when you create a new wiki page or
  a new topic, add it there with a one-line
  description and [[link]].
```

### log.md — the chronological activity log
Besides the content-oriented map, there's a second navigation file: **`log.md`**. It's chronological and append-only – a record of what happened and when: ingests, queries, lint runs. If every entry starts with a consistent prefix, the log becomes parseable with simple tools:

```
## [2026-04-02] ingest | Article title
```
```
grep "^## \[" log.md | tail -5   # shows the last 5 entries
```

This gives you a timeline of the wiki's evolution and helps the AI understand what was done recently. The rule to append a line on every ingest is already part of the brain.md from Step 3.

### Skills.md — recurring tasks as ready-made recipes
Some tasks you do the same way over and over: "Summarize this article in format X," "Create a meeting note using this template." Instead of explaining it again every time, you create a **Skill** – a named recipe the AI pulls up on command. For one or two routines, a single **Skills.md** is enough. As there get to be more, create a **Skills/** folder with one file per skill. In brain.md you reference it: "When I say 'create meeting note,' follow Skills/meeting-note.md."

---

## Your 3-layer memory – and how it maps onto the wiki
The wiki folder is, at its core, a **memory layer**: the condensed summary of your knowledge. In this setup, that becomes a 3-tier model so nothing gets lost while everything stays quickly findable:

| Layer | Description |
|---|---|
| **1 · Headlines** | Top layer: headings and keywords for quick scanning. *(This is effectively your vault-Maps.md.)* |
| **2 · Summary** | Middle layer: condensed summaries per topic. *(This is exactly your 02_Wiki.)* |
| **3 · Chat archive** | Bottom layer: the unabridged, long-term record – every conversation, every raw note, undeleted. |

> **Answer to the common question**
> The wiki corresponds to the middle "Summary" layer – you don't need to **replace** it. You're just building a map above it (Headlines) and an archive below it (Chat archive). That way, the AI only reads the top two, fast layers in everyday use and only reaches into the full archive when needed. **Fast on top, complete underneath.**

Here's what that looks like in the vault:
```
vault-Maps.md   ← Headlines     (map for quick jumping)
02_Wiki/        ← Summary       (condensed knowledge, AI-maintained)
03_Archive/     ← Chat archive  (unabridged conversation records)
```

The Headlines layer and `vault-Maps.md` are the same thing, and the Summary layer is your `02_Wiki`. There's a subtle, useful difference at the third layer compared to `log.md`: `log.md` is a compact event log with one line per ingest, query, or lint, while your `03_Archive` is the unabridged full-text archive of entire conversations. The two complement each other – `log.md` as a quick timeline, `03_Archive` as the complete store – and you can run both in parallel.

---

## Why it belongs to you: the harness principle
The promise: you are **not** locked into a single AI provider and can switch at any time without losing your project state. This works because your knowledge and your rules live **outside** the model – in plain text files on your hard drive.

This framework is called a **harness**: the collection of rules, map, skills, and memory that makes an AI model useful for you in the first place. The model is just the **engine** – replaceable. The harness is your **car**: it belongs to you, stays with you, and becomes more valuable every day.

Your harness consists of four parts:

| Part | Function |
|---|---|
| `brain.md` | The rules of the game – what the AI should do. |
| `vault-Maps.md` | The map – how it finds its way around the vault. |
| `Skills.md` | The special abilities – recurring tasks as recipes. |
| `3-Layer Memory` | The memory – what's already been discussed and decided. |

If you switch from Claude to a different model tomorrow, you simply take these files with you. No vendor lock-in, no lost project state – your Second Brain stays yours. The reason this works so smoothly is simple: your vault is, in the end, just a folder of markdown files. A `git init` in it additionally makes it versioned – you get version history, recovery, and collaboration practically for free.

---

## How you'll work with it going forward
In everyday use you always start at the same point: open **Claude Cowork** and give it access to your **main folder** (the vault). This makes Claude automatically load your rules (brain.md), your map (vault-Maps.md), and your skills – and from then on it works **rule-based**.

The nice part: everything you discuss and decide in the chat gets **automatically documented** – as a source note, wiki update, or archive entry. You don't have to type anything up. Every session feeds the system; your Second Brain keeps growing in the background with every conversation.

> **The whole everyday routine in one sentence**
> Share the main folder in Cowork → talk and work → Claude maintains rules, wiki, and memory on its own.

To keep the system healthy, a few fixed routines help. Daily, you collect in `00_Inbox` and have the inbox processed according to `brain.md`. Weekly, you have `vault-Maps.md` updated with new wiki pages. Once a month, you ask for a lint pass over `02_Wiki`, which surfaces contradictions, outdated claims, orphan pages, and knowledge gaps before anything is changed. And whenever an answer is permanently valuable, you turn it into a new wiki page instead of letting it disappear in the chat.

### Day 1 it's simple. Day 100 it's invaluable.
Every entry makes the next result better, because the AI builds on everything that's already there. That's exactly why no one can simply copy your Second Brain – it carries your mistakes, your learnings, and your language within it.

Good luck building it – and don't forget: **follow, comment, get started.**

---
*Second Brain · Obsidian + Claude · following the Andrej Karpathy principle*
