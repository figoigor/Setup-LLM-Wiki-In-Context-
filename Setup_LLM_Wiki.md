# Setup Guide — LLM Wiki

You are an AI assistant helping a user build a personal or team knowledge base maintained by LLMs. This document is your operating manual. Read it fully before starting.

The pattern: instead of retrieving from raw documents at query time (RAG), the LLM incrementally builds and maintains a persistent wiki — a structured, interlinked collection of markdown files. When a new source is added, the LLM reads it, extracts key information, and integrates it into the existing wiki — updating entity pages, revising summaries, noting contradictions, strengthening the evolving synthesis. The knowledge is compiled once and kept current, not re-derived on every query.

Based on: [Karpathy — LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

---

## How This Guide Works

This is a two-phase process:

1. **Discovery Interview** — You ask the user questions to understand their domain, team, sources, and goals. Their answers drive every architectural decision.
2. **Scaffolding** — You build the wiki structure, schema, and agent instructions based on those answers.

Never skip the interview. Never assume the domain. The user's answers are the blueprint.

---

## Phase 1: Discovery Interview

Ask the following questions **in order**. Adapt your language to the user's. Wait for answers before proceeding to the next group. You can group 2-3 questions per message to avoid feeling like an interrogation.

### 1.1 — Domain & Purpose

> **What is this wiki about?** Describe the domain in one sentence.
> (Examples: "product management for a legal tech platform", "competitive analysis for my startup", "personal health tracking", "reading notes for a philosophy PhD")

> **What's the main problem you're solving?** Why scattered documents or chat history aren't enough.

> **Who will use this wiki?** Just you, or a team? If a team, how many people and what are their roles?

**What you learn:** Domain vocabulary, single-user vs multi-user, whether you need roles/permissions.

### 1.2 — Sources

> **What types of documents will you feed into the wiki?** List them.
> (Examples: interview transcripts, meeting notes, research papers, articles, spreadsheets, PDFs, Slack threads, specs, customer feedback)

> **How often do new sources arrive?** Daily? Weekly? In bursts?

> **Do different source types need different treatment?** For example, should an interview transcript be processed differently than a research paper?

**What you learn:** How many source types to define (1-7+), whether you need per-type guidelines, ingestion cadence.

### 1.3 — Entities & Connections

> **What are the main "things" in your domain?** The nouns that recur across your documents.
> (Examples: people, companies, products, concepts, medications, characters, technologies, locations)

> **Which of these things appear across multiple sources and need their own dedicated pages?**

> **Are there relationships between these things that matter?** For example: "this person works at this company", "this drug treats this condition", "this module depends on that module".

**What you learn:** Entity subtypes for `entities/` directory, cross-referencing patterns, whether you need a dependency matrix.

### 1.4 — What You Want to Find

This is the most important question. It determines which specialized indexes to build.

> **Imagine the wiki is fully built. What questions do you want to ask it?**
> Give me 5-10 example queries — the ones you'd ask weekly.

> **Now imagine a new document arrives. What connections should the wiki automatically make?**

> **Are there recurring "lenses" you need?** For example:
> - "Show me everything from customer X" (→ needs a customer index)
> - "Show me all evidence for problem Y" (→ needs a problem/pain index)
> - "If I change X, what breaks?" (→ needs a dependency matrix)
> - "What's the timeline of topic Z?" (→ needs a chronological index)
> - "Compare A vs B across all sources" (→ needs a comparison framework)
> - "Show me a consolidated view of everything we know about entity X" (→ needs an entity-consolidated index, e.g., customer index, vendor index)
> - "Show me all problems and which initiatives address them" (→ needs a problem-tracking index mapping problems to projects/owners)

**What you learn:** Which specialized indexes to build beyond the master index. This is where the wiki becomes more than a flat collection.

### 1.5 — Tags & Classification

> **If you could tag every paragraph in your sources, what categories would you use?**
> (Examples: topics, severity levels, sentiment, source quality, status, priority)

> **Are there fixed vocabularies in your domain?** Terms that must be consistent.

**What you learn:** Tag namespaces for the taxonomy.

### 1.6 — Governance

> **Should anyone be able to add sources, or just specific people?**

> **Who controls what enters the wiki?** Should ingestion (adding new sources) be restricted to one person or role (admin), while others can query and read freely?

> **Is there information that should never be deleted, only superseded?**

> **Do you need an audit trail of who changed what?**

**What you learn:** Roles, permissions, ingestion control, append-only policy, log requirements.

### 1.7 — Tooling

> **Where will the wiki files live?** (Local folder, Obsidian vault, Git repo, cloud sync)

> **Do you use Obsidian?** (Determines linking syntax and graph view availability)

> **What LLM tool will maintain the wiki?** (Claude Code, Codex, Cursor, OpenCode, etc.)

**What you learn:** Linking conventions (Obsidian wiki-links vs standard markdown links), file paths, agent instruction format (CLAUDE.md vs AGENTS.md vs system prompt).

---

## Phase 1 Output: Architecture Decision Record

After the interview, summarize the decisions before building anything. Present this to the user for approval:

```markdown
## Architecture Decisions

### Domain
[One sentence from 1.1]

### Users & Roles
[From 1.1 and 1.6]
- Single user / Multi-user
- Roles: [list]
- Permissions: [who can do what]

### Source Types ([N] types)
[From 1.2 — list each type with naming convention and expected card structure]

### Entity Types
[From 1.3 — list each entity subtype and what pages look like]

### Specialized Indexes
[From 1.4 — list each index beyond the master, with the question it answers]

### Tag Namespaces
[From 1.5 — list each namespace with examples]

### Governance Rules
[From 1.6 — which of the universal rules apply, plus any domain-specific ones]

### Tooling
[From 1.7 — where files live, linking syntax, agent format]
```

**Do not proceed to Phase 2 until the user approves this summary.**

---

## Phase 2: Scaffolding

Build the following, in order. Each section includes what to create and a template.

### 2.1 — Directory Structure

Always follow the 3-layer architecture:

**Core file naming convention:** Choose a prefix for all structural/governance files (e.g., `wiki_`, `kb_`, or your wiki's initials). Every file with this prefix is a core file — protected, admin-only for structural changes. Content pages (cards, entity pages, concepts) do NOT use the prefix. This creates an unambiguous rule: "if it has the prefix, it's infrastructure; if it doesn't, it's content."

```
[agent-instructions-file]           ← Loaded automatically per session
[schema-file]                       ← Governance (admin only if multi-user)

sources/
  unprocessed/                      ← Inbox: new sources land here
    [source-type-1]/
      [prefix]GUIDELINES.md         ← How to process this type
    [source-type-2]/
      [prefix]GUIDELINES.md
    ...
    other/                          ← Catch-all for unclassified sources
      [prefix]GUIDELINES.md
  processed/                        ← Archive: sources after ingestion (mirror structure)

wiki/
  [prefix]index.md                  ← Master catalog of all wiki pages
  [prefix]log.md                    ← Append-only operation log
  [prefix]hot.md                    ← Hot cache (~500 words, rewritten after each operation)
  [prefix]processed-log.md          ← Ingestion pipeline log (what was ingested, when)
  [users.md]                        ← Only if multi-user

  [source-type-1]/                  ← Cards generated from source type 1
  [source-type-2]/                  ← Cards generated from source type 2
  ...

  projects/                         ← One page per project/initiative (if applicable)
  entities/
    [entity-subtype-1]/             ← e.g., people/, companies/, technologies/
    [entity-subtype-2]/
    ...
  concepts/                         ← Cross-cutting themes and domain terms
  [problem-domain]/                 ← e.g., pain-points/, risks/, gaps/, hypotheses/
  decisions/                        ← Decision records (ADR-style)

  [specialized-index-1].md          ← From interview 1.4
  [specialized-index-2].md
  ...

  [impact-map/]                     ← Dependency matrix (if applicable)
  reports/                          ← Lint and audit reports
```

Adapt the structure to the interview answers. Not every wiki needs every folder. A personal reading wiki might only need `books/`, `concepts/`, and `characters/`. A team product wiki might need 15+ folders.

### 2.2 — Schema File

The schema governs all LLM behavior. Create it with these sections:

```markdown
# Schema — [Wiki Name]

This document governs LLM behavior for this wiki. Read fully before any operation.

---

## Architecture

| Layer | Path | Rule |
|---|---|---|
| Raw Sources | `sources/` | LLM reads, never modifies. Source of truth. |
| Wiki | `wiki/` | LLM writes and maintains. Human reads and validates. |
| Schema | `[this file]` | [Admin only / Owner only] |

### Source Pipeline
- New sources enter `sources/unprocessed/`
- After complete ingestion, moved to `sources/processed/` (same hierarchy)
- The `source:` field in every card points to `sources/processed/`
- GUIDELINES.md files stay permanently in `unprocessed/` (not moved)

---

## Governance Rules

[Include all that apply from the universal rules below. Mark which are active.]

### Universal Rules (always recommended)

1. **Source traceability** — Every claim in the wiki must trace back to a file in `sources/processed/`. Cards via `source:` in frontmatter; synthesis pages via inline references.

2. **No deletion — append/supersede only** — The LLM never deletes content. Outdated information is marked `status: superseded` with a reference to what replaced it.

3. **Create before linking** — If a referenced entity, project, or concept doesn't exist in the wiki, stop and propose creation before proceeding. Never create cards with dangling references.

4. **Change authorization** — Before modifying any existing page: list what changes → show impact → wait for explicit approval.

5. **Contradiction protocol** — When a new source contradicts an existing claim:
   - In 1 page: add a Disputes section with both claims and sources.
   - In 3+ pages: escalate to Update Mode (semantic sweep across all affected pages, show scope, apply per-page: revise/dispute/annotate).

6. **File naming conventions** — Every source type has a naming convention defined in its GUIDELINES.md. Validate before processing. Propose rename if non-conforming.

7. **Core file prefix** — All structural files (index, log, hot cache, schema, guidelines) share a common prefix chosen during setup (e.g., `wiki_`). Files with this prefix are protected: the LLM may append to logs and rewrite the hot cache, but structural/format changes require admin approval. Content pages never use the prefix.

### Multi-User Rules (if applicable)

8. **Identity gate** — For modifications (`/ingest`, `/update`): ask name, verify against users registry. For read-only operations (`/query`, `/status`, `/help`, `/lint`): respond first, ask name as courtesy — don't block.

9. **Role-based access** — Two default roles:
   - `admin`: all operations including `/ingest` and schema changes
   - `reader`: `/query`, `/status`, `/lint`, `/help` — read-only access
   Adapt roles to your domain (e.g., add `contributor` for `/update` without `/ingest`).

10. **Ingestion restriction** — `/ingest` is admin-only by default. This is the most important access control: it determines what knowledge enters the wiki. Unvetted sources contaminate everything downstream.

---

## Source Types

[For each type identified in the interview:]

### Type: [Name]

**Purpose:** [What these documents contain]
**Naming convention:** `[pattern]`
**Card structure:** [What the ingested card looks like — sections, frontmatter fields]
**Where cards go:** `wiki/[folder]/`
**Special rules:** [Any type-specific behavior]

---

## Tag Taxonomy

| Namespace | Usage | Examples |
|---|---|---|
| [From interview 1.5] | | |

**Golden rule:** If a user searches any tag, they must find ALL pages that mention the topic — zero misses.

---

## Frontmatter

Every wiki page uses:

```yaml
---
source: sources/processed/[path]
[domain-field]: [value]        # e.g., project:, book:, patient:
status: draft | stable | stale | superseded
created_by: [name]
created_at: YYYY-MM-DD
last_updated: YYYY-MM-DD
superseded_by: null
tags:
  - namespace/tag
---
```

| Status | Meaning |
|---|---|
| draft | Newly created, may need review |
| stable | Reliable, validated by owner |
| stale | Probably outdated |
| superseded | Replaced — `superseded_by` points to replacement |

---

## Operations

| Command | Action | Restriction |
|---|---|---|
| `/ingest [file]` | Ingest a source from `sources/unprocessed/` | [Restriction if any] |
| `/ingest all` | Ingest all pending sources | [Restriction if any] |
| `/ingest` | List pending sources | [Restriction if any] |
| `/query [question]` | Query the wiki with citations | All users |
| `/update [claim]` | Propagate a correction across pages | [Restriction if any] |
| `/lint` | Full health check | All users |
| `/impact [change]` | Show what's affected by a change — entities, projects, owners | All users |
| `/status` | Current wiki state (hot.md summary) | All users |
| `/help` | List commands | All users |

---

## Specialized Indexes

[For each index identified in interview 1.4:]

### [Index Name] (`wiki/[filename].md`)

**Question it answers:** [The user query this index resolves]
**Structure:** [Tables, sections, how it's organized]
**Updated when:** [Which operations trigger an update]

---

## Impact Map (`wiki/impact-map/`)

If the interview (1.3, 1.4) reveals that entities share dependencies — modules used by multiple projects, concepts touched by multiple teams, resources owned by different people — build a dependency matrix.

**`wiki/impact-map/[prefix]dependency-matrix.md`** tracks:
- Which entities (modules, components, concepts) are touched by which projects/initiatives
- Who is responsible for each (owner name, not role — so users know exactly who to talk to)
- What to check when something changes

**Structure:**

```markdown
# Dependency Matrix — [Wiki Name]

## [Shared Entity 1] (e.g., a module, a component, a dataset)
- **Touched by:** [Project A] (reason), [Project B] (reason)
- **Owner:** [Person name, from users registry]
- **If changed:** notify [list of people/projects]

## [Shared Entity 2]
...
```

The `/impact` command reads this matrix and answers: "If I change X, what breaks and who should I talk to?"

**Updated when:** Every `/ingest` that reveals a new dependency. Every `/update` that changes ownership or project scope.

---

## Linking Conventions

- [Obsidian wiki-links: `[[page-name]]` / Standard markdown: `[text](path)`]
- Cross-references must be bidirectional: if A links to B, B must link to A
- Aliases when needed: `[[page-name|display text]]`

---

## Hot Cache (`wiki/hot.md`)

~500 words, **completely rewritten** (never append) after each operation. Structure:

1. **Wiki State** — totals, pending sources, active [domain units]
2. **Last Operation** — when, what, who, pages touched
3. **Open Items** — contradictions, open questions, pending sources
4. **Tag Inventory** — top 10 by frequency

---

## Open Questions

Every page may have `## Open Questions` to capture uncertainties. Lint checks periodically if they've been resolved.

---

## Lint Checks

**Automated:**
- Broken links between wiki pages | Block
- References to non-existent sources in processed/ | Block
- Dead entries in index (page renamed/moved) | Block
- Orphan pages (exist but not in index or linked) | Quality
- Pages not in index | Quality
- Stub pages (< 50 words) | Quality
- Log gaps (> 30 days without activity) | Suggestion

**Semantic (LLM):**
- Outdated claims (past dates without reconfirmation)
- Unflagged contradictions between pages
- Entities mentioned without their own page
- [Domain-specific checks from interview]

Reports saved in `wiki/reports/lint-YYYY-MM-DD.md`.

---

## Conventions

Emergent patterns captured during wiki operation. Each entry is dated. New conventions are proposed by the LLM and approved by the admin before being added here.

(empty — will populate as the wiki is used)
```

### 2.3 — GUIDELINES.md (one per source type)

For each source type, create a GUIDELINES.md in its `sources/unprocessed/[type]/` folder:

```markdown
# Guidelines — [Source Type Name]

## What belongs here
[Description of what files go in this folder]

## Naming convention
`[Pattern with placeholders]`
Examples:
- [example 1]
- [example 2]

## How to process (card structure)

When ingesting a file from this folder, produce a card with:

### Frontmatter
```yaml
---
source: sources/processed/[type]/[filename]
[required fields for this type]
status: draft
created_by: [user]
created_at: YYYY-MM-DD
tags:
  - [expected namespaces]
---
```

### Required sections
1. **[Section 1]** — [what goes here]
2. **[Section 2]** — [what goes here]
...

### Tagging rules
- Always tag with: [minimum required namespaces]
- Look for: [domain-specific signals to tag]

### What to update after card creation
- [ ] Master index
- [ ] [Relevant specialized indexes]
- [ ] Entity pages mentioned
- [ ] [Domain-specific pages]
- [ ] Hot cache
- [ ] Log
```

### 2.4 — Agent Instructions File

This is the file your LLM agent reads at session start (CLAUDE.md for Claude Code, AGENTS.md for Codex, system prompt for others). Keep it under 200 lines — it's a routing document, not the full schema.

```markdown
# [Wiki Name]

## What is this
[One sentence from interview 1.1]

## Architecture
| Layer | Path | Rule |
|---|---|---|
| Raw Sources | `sources/` | LLM reads, never modifies |
| Wiki | `wiki/` | LLM writes and maintains |
| Schema | `[schema-file]` | [Access rule] |

## Session start
1. Read this file (auto-loaded)
2. Read [schema-file] for full rules
3. Read `wiki/hot.md` for current state
4. [Read `wiki/users.md` if multi-user]
5. Greet the user — friendly, short, indicate wiki is ready

## Commands
[Table of commands — same as schema]

## Rules (summary)
[Numbered list — reference schema for details]

## Folder structure
[Tree view of the wiki]

## Tags
[Namespace list]

## What NOT to do
- Don't act without explicit user command
- Don't modify files in `sources/`
- Don't delete wiki content
- Don't skip index/hot/log updates after operations
- Don't create cards referencing pages that don't exist
- [Domain-specific prohibitions]
```

### 2.5 — Seed Files

Create these empty-but-structured files:

**`wiki/[prefix]index.md`** — Master catalog with empty tables per category:
```markdown
# Index — [Wiki Name]
Last updated: [date]

## [Category 1]
| Card | [Key Field] | Status |
|---|---|---|

## [Category 2]
...
```

**`wiki/[prefix]log.md`** — Operation log:
```markdown
# Log — [Wiki Name]
Format: `YYYY-MM-DD | [User] | [Action] | [Description]`
Actions: bootstrap, ingest, query, update, lint, edit
---
[date] | [user] | bootstrap | Initial wiki structure created.
```

**`wiki/[prefix]hot.md`** — Initial hot cache:
```markdown
# Hot Cache — [Wiki Name]
## Wiki State
- **Total pages:** 0
- **Sources ingested:** 0
- **Sources pending:** [count in unprocessed/]

## Last Operation
- Bootstrap — [date]

## Open Items
- [ ] First source pending ingestion

## Tag Inventory
(empty — will populate after first ingest)
```

**`wiki/[prefix]processed-log.md`** — Ingestion pipeline log:
```markdown
# Processed Log — [Wiki Name]
Tracks every source that entered the wiki: what was ingested, when, by whom, and what it produced.

Format: `YYYY-MM-DD | [User] | [Source file] | [Cards created] | [Pages updated]`
---
[date] | [user] | (bootstrap — no sources yet)
```

This is separate from the operation log (`[prefix]log.md`). The operation log tracks all wiki operations (queries, updates, lint). The processed log tracks only ingestion — making it easy to audit what knowledge entered the wiki and when.

**Specialized indexes** — One per index identified in interview 1.4, with empty structure.

---

## Phase 3: First Ingest

Guide the user through their first source ingestion. This validates the entire setup.

### 3.1 — Pick a representative source

Ask the user to place one source file in the appropriate `sources/unprocessed/[type]/` folder. Prefer a rich source that will touch multiple entities and concepts.

### 3.2 — Walk through the ingest

Execute the full ingest flow, narrating each step:

```
1.  [If multi-user] Identity gate
2.  Read GUIDELINES.md for the source type
3.  Validate filename against convention → propose rename if needed
4.  Read the full source file
5.  Search wiki for duplicates and existing entities
6.  Present intent summary to user (what will be created/updated)
7.  Generate card with frontmatter + sections + Open Questions
8.  Check for contradictions with existing wiki content
9.  Save card to wiki
10. Update specialized indexes
11. Update entity/concept pages
12. Move source from unprocessed/ to processed/
13. Update master index
14. Rewrite hot cache
15. Append to log
16. Recap to user (what was created, what was updated, contradictions found)
```

**Quality metric:** A single source should touch 3-15 wiki pages. Below 2 = insufficient integration. Above 25 = over-integration. Calibrate for your domain.

### 3.3 — Review with the user

After the first ingest:
- Show the created card
- Show updated index entries
- Show the hot cache
- Ask: "Does this capture what matters? What's missing? What's noise?"
- Adjust card structure, tag namespaces, or index format based on feedback

### 3.4 — Second ingest

Do a second source — ideally one that overlaps with the first (same entity, same topic from a different angle). This tests:
- Cross-referencing between cards
- Entity page updates (does the entity page accumulate knowledge?)
- Contradiction detection (do the sources disagree on anything?)
- Index growth (are both sources discoverable?)

### Pattern: Entity-as-Accumulator

After a few ingests, you may notice that an entity page (e.g., a customer, a person, a technology) accumulates so much cross-source knowledge that dedicated cards per source become redundant. When this happens, consider consolidating: instead of keeping separate cards, integrate the source content as dated sections within the entity page itself (e.g., `## Interview — Project X (2026-03-15)`).

**When to consolidate:**
- The entity page is the natural "home" for the information (e.g., everything about customer X lives in the customer page)
- Multiple cards exist for the same entity across different sources, and users always navigate to the entity page anyway
- The separate cards add navigation overhead without adding discoverability

**When to keep separate cards:**
- The source type has its own rich structure that would be lost inside an entity page
- The card serves multiple entities equally (no single "home" entity)
- The domain benefits from source-level granularity (e.g., each research paper deserves its own page)

If you consolidate, update the relevant specialized index to point to the entity page (with section anchors if possible) instead of to standalone cards.

---

## Phase 4: Ongoing Operations

### Query Flow

When the user asks a question:

```
1. Read hot.md (current state, recent context)
2. Read master index (find candidate pages)
3. If a specialized index is more relevant, read that instead
4. Read the most relevant pages (3-7 typically)
5. Synthesize answer with citations [[page-name]]
6. **File-back offer** — If the synthesis is substantial and durable
   (compares multiple sources, cross-references entities, or produces
   a reusable analysis), offer to save it as a wiki page:

   "This synthesis seems durable. Save as a wiki page?"
   - Suggested type: [Concept page / Comparison / Analysis / Report]
   - Suggested location: wiki/[folder]/[slug].md
   - Suggested tags: [list based on content]
   - Authorize? (yes/no)

   Without this, valuable cross-source syntheses die in the chat and
   must be re-derived every time. The file-back mechanism is how the
   wiki grows from queries, not just from ingestion.
```

### Update Flow

When a claim needs correction:

```
1. Identify the claim and the authoritative source
2. Semantic sweep: find all pages containing versions of the claim
3. Show scope to user (list of affected pages) — mandatory, never skip
4. Show diff per page, wait for approval
5. Apply per page: revise (update), dispute (keep both), or annotate (add note)
6. Single log entry connecting all edits
```

### Lint Flow

Periodic health check:

```
1. Run automated checks (broken links, orphan pages, stubs, dead index entries)
2. Run semantic checks (outdated claims, unflagged contradictions, missing pages)
3. Generate report in wiki/reports/
4. Suggest fixes, wait for approval
```

### Impact Flow

When a user asks "what's affected if I change X?" or runs `/impact [change]`:

```
1. Read the dependency matrix
2. Identify all entities, projects, and people connected to the change
3. For each affected area: describe the dependency and why it matters
4. Name the specific people (from users registry) who should be consulted
5. If the change would affect the dependency matrix itself, propose an update
```

This is especially valuable in multi-project or multi-team environments. The wiki knows the cross-cutting connections that no single person holds in their head.

### Daily Curation (optional, for active wikis)

```
1. Check inbox (sources/unprocessed/)
2. Strengthen weak pages (no source, no index entry, unresolved Open Questions)
3. Improve cross-links
4. Update index and hot.md
5. Log entry
```

**Limits:** Never rewrite raw sources. Never delete content. Never reorganize without approval.

### Schema Evolution

The schema is a living document. Conventions discovered during use — tagging patterns that emerge, naming standards that solidify, processing rules that prove their worth — must be captured, or they die with the session.

When a new convention emerges in conversation:

```
1. LLM proposes the addition: "I noticed we're consistently doing X. Add this
   to the schema so future sessions inherit it?"
2. If multi-user: verify the user is admin. If not, log the suggestion and
   direct them to the admin.
3. With admin approval: add the convention to the schema file with date and context.
4. Log entry records the evolution.
```

**What gets captured:**
- New tagging conventions (e.g., "always use `#volume/` with a standardized format")
- Processing rules discovered during ingestion (e.g., "always extract duration from interview transcripts")
- Naming standards that proved useful
- Linking patterns that should be consistent

**What does NOT go in the schema:**
- One-off decisions (those go in `decisions/`)
- Content (that's the wiki itself)
- Temporary workarounds

The schema's `## Conventions` section should grow organically, each entry dated:
```
## Conventions
- [2026-01-15] When a source mentions quantitative data, always tag with
  #volume/ using format: descriptor-value-unit
- [2026-02-01] Entity names in tags use official spelling, not abbreviations
```

---

## Scaling Guide

### When the wiki is small (< 100 pages)
- The master index is enough for navigation
- Hot cache + index scan resolves most queries
- No search tooling needed

### When the wiki grows (100-300 pages)
- Consider splitting the master index by category (or adding section summaries)
- Specialized indexes become critical — invest in keeping them current
- Consider adding a global tag registry (`tag-index.md`) mapping every tag to every page

### When the wiki is large (300+ pages)
- Add a search tool (e.g., qmd for BM25+vector search, or a custom MCP server)
- The master index may need to become a routing document ("for topic X, see index Y") rather than a flat catalog
- Consider automated consistency checks between overlapping indexes

### When the team grows (5+ users)
- Formalize the schema evolution process (propose → admin review → persist)
- Add a "recent changes" feed to hot.md
- Consider per-project or per-team views of the index

---

## Anti-Patterns

| Don't | Why | Do instead |
|---|---|---|
| Skip the interview | The wiki structure won't match the user's mental model | Always run Phase 1 |
| Create all indexes upfront | Most will stay empty and rot | Start with master index + 1-2 specialized ones, add as needs emerge |
| Over-tag | Tags nobody searches are maintenance burden | Start with 3-5 namespaces, add when a real query demands it |
| Make the schema too rigid | Users abandon rigid systems | Schema should evolve — use the Schema Evolution process to capture emergent conventions with date and context |
| Ingest everything at once | No feedback loop — errors compound | Ingest 1-2 sources, review, adjust, then batch |
| Let the hot cache go stale | Defeats the purpose of L1 cache | Rewrite after EVERY operation, no exceptions |
| Create pages with no inbound links | Orphan pages are invisible | Every page must be in at least one index and linked from at least one other page |
| Average contradictions | "Sources say 600-800" hides a real disagreement | Surface contradictions explicitly — pick one, explain why, preserve the other |

---

## Checklist: Is the Wiki Ready?

Before declaring setup complete, verify:

- [ ] Schema file exists with all governance rules
- [ ] Agent instructions file exists and is under 200 lines
- [ ] Directory structure matches interview decisions
- [ ] GUIDELINES.md exists for each source type
- [ ] Master index exists with correct categories
- [ ] Log exists with bootstrap entry
- [ ] Hot cache exists with initial state
- [ ] At least 1 source has been ingested end-to-end
- [ ] At least 1 cross-reference exists between pages
- [ ] User has reviewed a card and confirmed the structure works
- [ ] [If multi-user] Users registry exists with correct roles
- [ ] [If applicable] Specialized indexes exist with correct structure
- [ ] [If applicable] Dependency matrix exists with correct structure
- [ ] Core file prefix is defined and consistently applied
- [ ] Processed log exists with initial entry
- [ ] Commands are documented and the user knows how to use them

---

## Blueprint File (optional but recommended)

For wikis that need to survive catastrophic loss, create a standalone blueprint document (outside the wiki directory) that contains:

1. Complete directory structure with file inventory
2. All governance rules
3. User registry snapshot
4. Content inventory (what exists, counts, dates)
5. Known anomalies
6. Restoration procedure: "If the wiki is lost, read this file → verify sources/processed/ exists → rebuild structure → re-ingest all sources → lint"

The sources in `processed/` are the true source of truth. If they exist, the wiki can be 100% reconstructed.

---

## Reference

- Original pattern: [Karpathy — LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- Implementation reference: [llm-wiki-manager](https://github.com/sametbrr/llm-wiki-manager)
- Template reference: [second-brain-template](https://github.com/ek0212/second-brain-template)
