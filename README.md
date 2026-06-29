# study-brain — an LLM-maintained study wiki (case study)

> **Why this is a case study, not a code dump.** The vault holds copyrighted course material, so the repo is closed. This is the **architecture** of the system — how an AI assistant turns raw lecture material into a review-ready knowledge base — without the course content.

A study system where **the human curates sources and asks questions, and the AI writes and maintains the entire wiki.** The goal: turn raw slides and transcripts into **concise, review-ready notes where every practice/lab/exam question is answered and linked to the concept it tests** — written for a complete beginner, from first principles.

---

## The core idea

Most note-taking AI is one-shot: ask, get an answer, lose it. This is the opposite — a **maintained, compounding wiki** with a strict schema, where every exploration is filed back so knowledge accumulates instead of evaporating. A `CLAUDE.md` schema defines the structure and the division of labour: the human directs sourcing and emphasis; the assistant does all the summarising, cross-referencing, and bookkeeping.

## Three layers

```
<COURSE>/
├── raw/          ← immutable sources: slides, transcripts, past papers (AI reads, never edits)
├── (wiki)        ← everything the AI generates:
│   ├── notes.md      ← the beginner study read — all weeks, plain-English, from scratch
│   ├── concepts/     ← atomic concept cards, each with a "Tested by" backlink
│   ├── questions/    ← every question answered + linked to the concept it tests
│   └── weeks/        ← per-week review surfaces
└── CLAUDE.md     ← the schema / operating manual (co-evolved with use)
```

Plus a central `home.md` hub, a content `index.md`, an append-only `log.md`, and a **hot-cache** digest loaded first so the assistant grounds in the whole vault before answering.

## The ingest pipeline

A custom **`ingest-course-week` skill** processes one teaching week end to end:

1. Read the week's raw slides + transcript (render screenshot-PDF decks to images, view diagrams).
2. Reconcile transcript against slides (slide wins on conflict; flag genuine guesses, never invent).
3. Extend that week's section of the beginner `notes.md`, defining every term from scratch.
4. Answer any questions in the source, linking each to the concept it tests.
5. Update the week page, course overview, index, hot-cache, and log.

A single ingest touches 5–15 pages — that bookkeeping is the assistant's job, not the human's.

## Design details worth noting

- **Strict schema as a contract.** YAML frontmatter on every page, kebab-case naming, wikilinks as citations — so the vault stays queryable and consistent as it grows.
- **Source-of-truth discipline.** A single deadline tracker per course; "ask what's due → read only that file." Uncertain answers are flagged for the human to verify, never presented as fact.
- **Beginner-first, always.** The notes assume zero prior knowledge and explain by analogy — the assistant fills definition gaps itself and marks what it added.
- **Knowledge compounds.** Reusable answers are filed back into the wiki as pages, so explorations don't die in chat.

---

## What it demonstrates

- Designing a **maintained knowledge system** (not one-shot prompting) with a schema as the contract.
- A **custom ingest skill** that runs a multi-step pipeline and does its own bookkeeping across many files.
- **Reliability guardrails** for AI-generated knowledge: source-of-truth files, conflict rules, explicit uncertainty flags.

*Part of a set of AI-augmented knowledge bases — see also the [second-brain-system](https://github.com/byun-alex/second-brain-system) case study and [claude-session-continuity](https://github.com/byun-alex/claude-session-continuity) (open source).*
