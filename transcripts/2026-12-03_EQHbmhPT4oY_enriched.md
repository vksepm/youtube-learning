# Enriched Interleaved Transcript: From Filesystems to Databases — Joe Zein, Soal Labs
**Channel:** AI Engineer | **YouTube URL:** https://www.youtube.com/watch?v=EQHbmhPT4oY
**Model:** `gemini-4-hydrogen` | **Processing Mode:** `agentic`

---

## [00:00 - 00:29] Scene #1: From Filesystems to Databases
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Title slide with a dark teal gradient background, the Soal Labs logo in the top left, and the main presentation title in white serif/italic typography. A circular/rounded-square webcam feed of the speaker (Joe Zein) appears in the bottom-right corner outside the slide frame.
> * **On-Screen OCR:** Soal Labs ; From Filesystems to Databases ; Turning 20 Years of Private Equity Folders into AI-Ready Data ; JOE ZEIN · CO-FOUNDER, SOAL LABS ; AI ENGINEER ; 2026

**🎙️ Spoken Transcript:**
* **[00:01]** Hi, my name is Joe Zein and I'm the co-founder of Soal Labs. This talk is about one really nasty and unglamorous job, which is taking unstructured data, essentially 20 years of data buried in folders, especially in the context of private equity and turning it into a database an AI agent can actually use and consume.

💡 **Visual-Speech Alignment:** The speaker introduces himself and states the core thesis of the talk, directly matching the title ('From Filesystems to Databases') and subtitle ('Turning 20 Years of Private Equity Folders into AI-Ready Data') displayed on the title slide.

---

## [00:29 - 01:19] Scene #2: Who we are
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Company overview slide on an off-white background introducing Soal Labs, team backgrounds, representative private capital clients organized by AUM across four columns ($100B+, $50B+, $30B+, $20B+), and core service areas.
> * **On-Screen OCR:** — SOAL LABS ; Who we are ; A Data and AI Consultancy for Private Capital ; A 30-person team of software engineers and operators ; Forward deployed, senior, and high-touch. ; BACKGROUNDS: AWS | GOOGLE | STANFORD | GEORGIA TECH | LAZARD | BLACKSTONE | EY | ACCENTURE ; FUNDS WE WORK WITH, BY AUM ; $100B+ — London-based enterprise software specialist, European platform ; $50B+ — New York-based defense and software buyout ; $30B+ — New York and London healthcare and financial services platform ; $20B+ — Boston-based middle-market industrials and services buyout ; WORK WE DO FOR THEM ; Data infrastructure and ontologies | AI workflows and applications ; Across Fundraising, Origination, Due Diligence and Portfolio Monitoring ; SOAL LABS / SOAL LABS | 02
> * **Structured Reconstruction:**
>   | AUM Tier | Client Profile |
>   | :--- | :--- |
>   | $100B+ | London-based enterprise software specialist, European platform |
>   | $50B+ | New York-based defense and software buyout |
>   | $30B+ | New York and London healthcare and financial services platform |
>   | $20B+ | Boston-based middle-market industrials and services buyout |

**🎙️ Spoken Transcript:**
* **[00:30]** Quick background on who we are at Soal Labs, we're a data and AI consultancy for private capital, we're about 30 software engineers and operators with backgrounds in technology and financial services.
* **[00:46]** So, we work as FDEs, forward deployed engineers, small, senior teams that go on and sit inside the fund and build with them. Our clients range from 20 billion to over 100 billion in assets across equity, credit, venture capital and real estate strategies.
* **[01:00]** We build data infrastructure and what everyone likes to call today ontologies, meaning a formal model of what exists in the business and how it connects together. And the AI workflows and applications on top across many different areas of focus which are fundraising, origination, due diligence and portfolio monitoring to name a few.

💡 **Visual-Speech Alignment:** The speaker walks top-to-bottom through the slide: first the 30-person team and 'Forward deployed, senior, and high-touch' positioning with tech/finance backgrounds, then the four AUM client cards ($20B+ to $100B+), and finally the bottom 'WORK WE DO FOR THEM' section covering ontologies and the four deal-lifecycle pillars.

---

## [01:19 - 01:36] Scene #3: But First, Why
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Dark teal section divider slide for Section 01 with a large serif '01' in the upper right and section title and subtitle in the lower left.
> * **On-Screen OCR:** 01 ; SECTION 01 ; But First, Why ; What models need from us, and how the industry has tried to supply it ; SOAL LABS / CONTEXT | 03

**🎙️ Spoken Transcript:**
* **[01:19]** So before we dive deep, I think one key question is why would someone ever want to go on to the journey of structuring terabytes of unstructured data. And I guess it's an important question that we need to discuss quickly before we do it.

💡 **Visual-Speech Alignment:** The slide introduces Section 01 ('But First, Why') as the speaker frames the motivating question of why firms should invest in structuring terabytes of unstructured files.

---

## [01:36 - 04:03] Scene #4: The year of context
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** A five-tier horizontal stack diagram contrasting four commoditized/rented upper layers (Harness, Model, Tools, Skills) against the highlighted dark-teal bottom foundation layer (Context), tagged 'OWNED'.
> * **On-Screen OCR:** — 01 / CONTEXT ; The year of context ; Everything above context improves for every firm at once. Context compounds only for you. ; Harness | Chat, copilots, generated UIs | RENTED ; Model | Frontier LLMs | RENTED ; Tools | MCP servers and connectors | RENTED ; Skills | Prompts, playbooks, agent harnesses | THIN ; Context | Your records, relationships, and past decisions | OWNED ; SOAL LABS / CONTEXT | 04
> * **Structured Reconstruction:**
>   flowchart TB
>       H["Harness: Chat, copilots, generated UIs (RENTED)"] --> M["Model: Frontier LLMs (RENTED)"]
>       M --> T["Tools: MCP servers and connectors (RENTED)"]
>       T --> S["Skills: Prompts, playbooks, agent harnesses (THIN)"]
>       S --> C["Context: Your records, relationships, and past decisions (OWNED)"]
>       style C fill:#1d3b37,color:#ffffff

**🎙️ Spoken Transcript:**
* **[01:36]** So, the answer is essentially in short, it's context. You look at the stack, at the top we have the harness which is essentially the chat window, the interface when you go on ChatGPT or Claude or Codex or Claude Code.
* **[01:50]** Right beneath it is the model, the frontier model. Then you have the tools which is essentially the MCP servers, the connectors and standard that Anthropic came up with. And then under it, we have the skills, which is essentially the playbooks. And then right at the bottom is your data, which is the context.
* **[02:09]** All of the four first buckets are essentially rented. It gets better every quarter for every firm. People used to think skills were the proprietary thing, which is partially true, but skills are very thin. They have become commoditized as people have shared them and put them on marketplaces. And there are now skills that write skills. So anyone can really write them and anyone can copy them and the lift there is not really expensive. So what's really left is context.
* **[02:39]** So, a quick good example here is that we were sitting with one of the managing directors at a big fund who does credit. And we were thinking about the AI strategy and what their AI should ideally spit out that could be differentiated or unique to them. And we based the conversation on an actual discussion on an actual deal that they were looking at.
* **[03:00]** Our question was, what would your first reaction be when you look at this deal that your analysts won't necessarily catch immediately? Like what is this experience or knowledge that you have, the context that less experienced people would not have. His answer was something around customer concentration as being a risk factor. So we prompted an LLM about the situation and asked it to flag risks, customer concentration was one of the first to come up.
* **[03:24]** So here's where this clicked for us. We opened a clean session with a frontier model, no firm data at all. We described one deal and asked what a credit investor should be asking. And what came back was the thesis, or what he thought was the thesis, that he had accumulated over the years.
* **[03:40]** So reasoning is commoditized. Whatever the model can derive from the internet is not an edge, right? The bottom layer, which is your records, your relationships, who you know, the past decisions, why you made them, why you messed up, is really the only thing that a competitor cannot rent. That's why 2026 essentially was all about context.

💡 **Visual-Speech Alignment:** When saying 'You look at the stack, at the top we have the harness... Right beneath it is the model... Then you have the tools... under it, we have the skills... right at the bottom is your data, which is the context', the speaker reads down the exact 5-tier stack on screen, explaining the 'RENTED' and 'THIN' labels on the top four rows and the highlighted 'OWNED' Context bar at the bottom.

---

## [04:03 - 07:51] Scene #5: The road to a system of record
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** A six-step horizontal progression diagram (01 through 05 in white boxes, ending in a dark teal highlighted box labeled 'System of record — WHERE IT LANDED'). Each of the first five boxes lists what it 'GAVE' and what it 'MISSED'.
> * **On-Screen OCR:** — 01 / CONTEXT ; The road to a system of record ; Each attempt solved part of the problem. All of them hit the same wall: no system of record. ; 01 RAG | GAVE: Grounding in documents | MISSED: Read-only, no aggregation ; 02 MCP | GAVE: Live access to systems | MISSED: Systems are fragmented and half-empty ; 03 Context graphs | GAVE: Decision traces: the why | MISSED: Cold start: no schema, no history ; 04 Second brains | GAVE: Memory that compounds | MISSED: Works for one person, not a firm ; 05 Harnesses | GAVE: Loop, tools, skills, memory | MISSED: No source of truth to read or write ; System of record (WHERE IT LANDED): Vertical harnesses on top of a system of record ; SOAL LABS / CONTEXT | 05
> * **Structured Reconstruction:**
>   flowchart LR
>       S1["01 RAG<br/>GAVE: Grounding in documents<br/>MISSED: Read-only, no aggregation"] --> S2["02 MCP<br/>GAVE: Live access to systems<br/>MISSED: Systems are fragmented and half-empty"]
>       S2 --> S3["03 Context graphs<br/>GAVE: Decision traces: the why<br/>MISSED: Cold start: no schema, no history"]
>       S3 --> S4["04 Second brains<br/>GAVE: Memory that compounds<br/>MISSED: Works for one person, not a firm"]
>       S4 --> S5["05 Harnesses<br/>GAVE: Loop, tools, skills, memory<br/>MISSED: No source of truth to read or write"]
>       S5 --> S6["System of record (WHERE IT LANDED)<br/>Vertical harnesses on top of a system of record"]
>       style S6 fill:#1d3b37,color:#ffffff

**🎙️ Spoken Transcript:**
* **[04:05]** So, everyone has been trying to give models that context and here's a short history and where each attempt kind of hit a wall over time.
* **[04:16]** So early on in 2023, 2024, RAG, retrieval augmented generation. People attempted to solve the context problem with RAG. You cut the documents into chunks, you turn each one into an embedding, which is a vector representation, a list of numbers that captures its meaning. At question time, you fetch the chunks closest to the question, that grounds the answer in a document, brings it back, augments it and spits out an answer.
* **[04:43]** But this has multiple shortcomings. One, it's based on embeddings and similarity and top-K retrieval. In a world where the file system is a mess and you have a lot of duplication between the files, the answers came out inconsistent to say the least. Also, this is a retrieval-only paradigm. It can't add numbers up across a thousand files, and the same question can pull a different bunch of chunks on different days.
* **[05:13]** The second wave that essentially came in that attempted to solve that problem was MCP. MCP is Model Context Protocol, it's like a connectivity layer between agents and systems. It gives agents live access to real systems, so the CRM, the file share, the warehouse. But in private capital, those systems are in themselves fragmented, messy, and half empty. So the model ends up doing a bunch of joins in its head at runtime, often missing very obvious relationships and taking a very long time to resolve. And it also turns out to be burning a lot of tokens as it goes.
* **[05:49]** Then the idea of context graphs came in around December 2025, Foundation Capital is the first VC that kind of coined it. And they argued that systems of record capture what happened, but not why. They proposed recording decision traces, which inputs were used, which rules were applied and who approved the exception. It's a right idea, but it captures the why going forward. It's really a cold start problem. Most funds have no structured schema or decision logs or history to begin from. And so, although it's an attractive idea, that concept has remained quite theoretical.
* **[06:28]** Then we started seeing all over Twitter the different second brains implementations. For those on Twitter, Karpathy made this get really hot. An LLM that keeps a folder with a bunch of markdown files and notes about everything you've told it. It compounds beautifully over time. And it works great for one person. But for a firm with no shared truth, no permissions, and no way to aggregate, you can see how this can become a mess very quickly.
* **[06:50]** Then came the discussion of harnesses. So the agent loop got solved. You can now plan, call tools, keep memory, load skills, update memory. Claude Code is the best known example for that, and Claude Cowork as well. It came out and became very popular at the end of 2025, and it triggered the massive realization across the industry that AI can now do a lot. It can click on your computer, it can open your files, it can check different applications, run a very long-running task. But a generic harness has nothing special, or no single source of truth to read from or write to. So it would rely on searching in the files or computer use which are both very slow and costly and inconsistent.
* **[07:29]** So this brings us to today and where the discourse has landed, I think: vertical harnesses, built for one industry on top of a system of record. A system of record is the single database for a specific domain. This schema is what's similar between clients as they operate similarly. And this is the hottest category in startups right now. You can think about Harvey, Legora in the legal space or Rogo in the finance space.

💡 **Visual-Speech Alignment:** The speaker walks sequentially from left to right across the six columns on screen: 01 RAG (04:16), 02 MCP (05:13), 03 Context graphs (05:49), 04 Second brains (06:28), 05 Harnesses (06:50), and finally the dark teal 'System of record (WHERE IT LANDED)' block (07:29), elaborating on each card's GAVE and MISSED bullets.

---

## [07:51 - 08:57] Scene #6: The target architecture
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** End-to-end system architecture diagram showing four unstructured/structured inputs on the left (Files, Email, Transcripts, Systems), flowing into a 'Pipeline' (labeled 'THIS TALK', 'Backfill once, then nightly'), feeding a central dark-teal 'POSTGRES System of record' box (also fed by an 'Intake UI' below), which connects via bidirectional 'reads' and 'writes' arrows to a 'VERTICAL HARNESS' box on the right.
> * **On-Screen OCR:** — 01 / CONTEXT ; The target architecture ; Files in, a system of record in the middle, a harness on top. This talk is the pipeline. ; Files: CIMs, IC decks, models ; Email: Threads, pass notes ; Transcripts: Calls, IC meetings ; Systems: CRM, iLevel, fund admin ; THIS TALK — Pipeline: Backfill once, then nightly ; POSTGRES — System of record: People, accounts, deals, industry, metrics ; Intake UI: Structure at creation ; reads ; writes ; VERTICAL HARNESS — Harness: AGENT LOOP | SKILLS | MCP TOOLS | HITL UI — Flags, tasks, pointers, drafts ; SOAL LABS / CONTEXT | 07
> * **Structured Reconstruction:**
>   flowchart LR
>       subgraph Inputs
>           F["Files<br/>CIMs, IC decks, models"]
>           E["Email<br/>Threads, pass notes"]
>           T["Transcripts<br/>Calls, IC meetings"]
>           S["Systems<br/>CRM, iLevel, fund admin"]
>       end
>       F --> P["Pipeline (THIS TALK)<br/>Backfill once, then nightly"]
>       E --> P
>       T --> P
>       S --> P
>       P --> PG["POSTGRES: System of record<br/>People, accounts, deals, industry, metrics"]
>       UI["Intake UI<br/>Structure at creation"] --> PG
>       PG -->|reads| VH["VERTICAL HARNESS<br/>AGENT LOOP | SKILLS<br/>MCP TOOLS | HITL UI<br/>Flags, tasks, pointers, drafts"]
>       VH -->|writes| PG
>       style PG fill:#1d3b37,color:#ffffff

**🎙️ Spoken Transcript:**
* **[07:51]** So what's really the target? What does this mean for you and what should you aim for? So I'm here showing you the target and the map for the rest of the talk.
* **[08:03]** On the left is where the asset manager's knowledge essentially today lives: in files, emails, call transcripts and a few systems—the CRM, iLevel for portfolio monitoring, or the fund administrator database.
* **[08:16]** In the middle is the pipeline, which is what this talk is going to focus about. It runs over the whole archive and backfills, then nightly on whatever is new. So it writes into a system of record in Postgres, the open-source relational database that's been around forever.
* **[08:35]** And then going forward, intake UIs capture structure the moment the document actually arrives. So no one has to go in and do backfill and excavate it later. And lastly, on the right is the harness, which reads through MCP and writes back only through human review.

💡 **Visual-Speech Alignment:** The speaker explicitly maps his narration to spatial zones of the diagram: 'On the left' (Files, Email, Transcripts, Systems), 'In the middle' (the circled 'Pipeline' labeled 'THIS TALK' feeding into the dark-teal 'POSTGRES System of record' box and 'Intake UI' beneath it), and 'on the right' ('VERTICAL HARNESS' with 'reads' and 'writes' arrows).

---

## [08:57 - 09:02] Scene #7: The system of record
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Dark teal section divider slide for Section 02 ('The system of record').
> * **On-Screen OCR:** 02 ; SECTION 02 ; The system of record ; What an asset manager's SOR holds, and where that data lives today ; SOAL LABS / SYSTEM OF RECORD | 08

**🎙️ Spoken Transcript:**
* **[08:57]** So...

💡 **Visual-Speech Alignment:** Brief transition through Section 02 divider before detailing the five core entities.

---

## [09:02 - 09:51] Scene #8: The asset manager's system of record
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Five-column entity breakdown (People, Accounts, Deals, Industry, Metrics) showing coverage status, nominal system, and where the data actually lives, anchored by a dark teal bottom banner stating '20+ TB of folders, inboxes, notes, and call transcripts'.
> * **On-Screen OCR:** — 02 / SYSTEM OF RECORD ; The asset manager's system of record ; Five entities. A few have a half-built home; most of the data still lives in files. ; People (PARTIAL) | SYSTEM: CRM, half-built | LIVES IN: Inboxes, calendars, call notes ; Accounts (PARTIAL) | SYSTEM: CRM: LPs, sponsors, lenders | LIVES IN: BD grids, email threads ; Deals (RARELY) | SYSTEM: Maybe DealCloud | LIVES IN: CIMs, IC decks, deal folders ; Industry (NONE) | SYSTEM: Data providers | LIVES IN: Consultant decks, expert calls ; Metrics (PARTIAL) | SYSTEM: iLevel, Chronograph (owned only) | LIVES IN: Board packs, models, financials ; WHERE THE DATA ACTUALLY LIVES: 20+ TB of folders, inboxes, notes, and call transcripts ; SOAL LABS / SYSTEM OF RECORD | 09
> * **Structured Reconstruction:**
>   | Entity | Status | Nominal System | Where Data Lives |
>   | :--- | :--- | :--- | :--- |
>   | People | PARTIAL | CRM, half-built | Inboxes, calendars, call notes |
>   | Accounts | PARTIAL | CRM: LPs, sponsors, lenders | BD grids, email threads |
>   | Deals | RARELY | Maybe DealCloud | CIMs, IC decks, deal folders |
>   | Industry | NONE | Data providers | Consultant decks, expert calls |
>   | Metrics | PARTIAL | iLevel, Chronograph (owned only) | Board packs, models, financials |

**🎙️ Spoken Transcript:**
* **[09:02]** What does the system of record actually hold? Essentially five entities: people, accounts, deals, industry, and metrics and financials. Accounts mean organizations, be it sponsors, lenders, advisors—most funds would fit into some shape of that schema.
* **[09:16]** Each one has a nominal home. People and accounts typically sit in the CRM. That's usually half-built. Deals rarely have a real system, sometimes DealCloud, a CRM built for private capital. Industry comes from data providers at best. Metrics are the best covered through portfolio monitoring tools like iLevel or Chronograph, but only for companies the fund owns, not the thousands of deals it looked at and passed on.
* **[09:42]** And underneath all of it sits the real record, which is 20 plus years of terabytes of folders and inboxes and notes and call transcripts.

💡 **Visual-Speech Alignment:** The speaker reads across the five entity columns from left to right (People, Accounts, Deals, Industry, Metrics) and concludes by referencing the dark teal banner spanning the bottom of the slide ('WHERE THE DATA ACTUALLY LIVES: 20+ TB of folders, inboxes, notes, and call transcripts').

---

## [09:51 - 10:45] Scene #9: The context stack
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** A three-tier vertical memory architecture diagram: bottom 'RAW' tier (Files, Email, Transcripts, Systems), upward arrow 'extract, resolve' to middle 'STRUCTURED' tier (dark teal bar: 'THE SYSTEM OF RECORD — Facts and relationships'), and upward arrow 'derive, curate' to top 'DERIVED' tier (Judgment, Process, Preferences).
> * **On-Screen OCR:** — 02 / SYSTEM OF RECORD ; The context stack ; Context is memory in three tiers. Each tier is derived from the one below and traces back to it. ; DERIVED (How and why we decide): Judgment (Thesis, past-deal learnings, partner rules) | Process (Lifecycle stages, IC checklists, playbooks) | Preferences (Mandate, risk appetite, how partners read memos) ; ↑ derive, curate ; STRUCTURED (What is true): THE SYSTEM OF RECORD — Facts and relationships — People, accounts, deals, industry, metrics, and every link between them ; ↑ extract, resolve ; RAW (What was said): Files (CIMs, IC decks, models) | Email (Threads, pass notes) | Transcripts (Calls, IC meetings) | Systems (CRM, iLevel, fund admin) ; SOAL LABS / SYSTEM OF RECORD | 10
> * **Structured Reconstruction:**
>   flowchart BT
>       subgraph RAW["RAW: What was said"]
>           R1["Files: CIMs, IC decks, models"]
>           R2["Email: Threads, pass notes"]
>           R3["Transcripts: Calls, IC meetings"]
>           R4["Systems: CRM, iLevel, fund admin"]
>       end
>       subgraph STRUCTURED["STRUCTURED: What is true"]
>           SOR["THE SYSTEM OF RECORD: Facts and relationships<br/>People, accounts, deals, industry, metrics, and every link between them"]
>       end
>       subgraph DERIVED["DERIVED: How and why we decide"]
>           D1["Judgment: Thesis, past-deal learnings, partner rules"]
>           D2["Process: Lifecycle stages, IC checklists, playbooks"]
>           D3["Preferences: Mandate, risk appetite, how partners read memos"]
>       end
>       RAW -->|"extract, resolve"| STRUCTURED
>       STRUCTURED -->|"derive, curate"| DERIVED
>       style SOR fill:#1d3b37,color:#ffffff

**🎙️ Spoken Transcript:**
* **[09:53]** So context is a very vague word and let's be a little bit more precise. At the end of the day context is institutional knowledge in three tiers. And each tier is built from the one below it.
* **[10:04]** At the bottom is raw evidence: what was said in files and emails and transcripts and systems of record. The pipeline extracts facts from that evidence then resolves them, meaning it works out which mentions refer to the same company or person. That gives the middle tier, the system of record—facts and relationships between them.
* **[10:25]** On top of it sits the derived knowledge, which is essentially the judgment, process, and the preferences. Judgment has three inputs worth keeping apart: the thesis is asserted by partners, rules are written down on purpose, and learnings are inferred from past deals so they can carry evidence grade. Every tier traces back down to the documents it came from.

💡 **Visual-Speech Alignment:** The speaker climbs the diagram from bottom to top: starting at 'RAW (What was said)', describing the 'extract, resolve' transition into the dark teal 'STRUCTURED' middle tier ('Facts and relationships'), and finishing at the 'DERIVED' top tier ('Judgment', 'Process', 'Preferences').

---

## [10:45 - 11:36] Scene #10: Judgment in the files
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** A two-column mapping table linking six artifact sources ('IN THE FILES') via arrows to the institutional judgment each carries ('THE JUDGMENT IT CARRIES'). The last row ('Interviews') is highlighted in a box to distinguish human interviews from written files.
> * **On-Screen OCR:** — 02 / SYSTEM OF RECORD ; Judgment in the files ; Tribal knowledge is mostly already written down. We parse it like everything else. ; IN THE FILES → THE JUDGMENT IT CARRIES ; IC memos and decks → Thesis, named risks, conditions for approval ; Pass emails, screening notes → Why we passed, by archetype ; IC and call transcripts → The debate: who objected, and on what ; Model versions → Assumptions that moved between drafts ; Board packs, portfolio reports → Outcomes, to grade the original thesis ; Interviews → Only what was never written down ; Same pipeline, judgment-specific schemas. ; SOAL LABS / SYSTEM OF RECORD | 11
> * **Structured Reconstruction:**
>   | In the Files | The Judgment It Carries |
>   | :--- | :--- |
>   | IC memos and decks | Thesis, named risks, conditions for approval |
>   | Pass emails, screening notes | Why we passed, by archetype |
>   | IC and call transcripts | The debate: who objected, and on what |
>   | Model versions | Assumptions that moved between drafts |
>   | Board packs, portfolio reports | Outcomes, to grade the original thesis |
>   | Interviews | Only what was never written down |

**🎙️ Spoken Transcript:**
* **[10:45]** So where does the tribal knowledge come from? Mostly from the same files. Frameworks are a great bootstrapping factor; at the end of the day, frameworks encapsulate judgment. Interviews as well can be a good source, they matter, and they can fill the gaps, but they're not the only source.
* **[11:00]** IC memos carry the thesis and the risks a people name. The past emails that screen the notes also carry why the firm said no, which is the most underused signal in any archive. Transcripts of IC meetings, which are very rarely available, carry the debate—who objected and on what, basically. And then version history on financial models show which assumptions moved between drafts, and then board packs give you outcomes so you can grade the original thesis. Same pipeline with schemas built to pull out judgment instead of numbers.

💡 **Visual-Speech Alignment:** After noting 'Interviews' (the boxed row at the bottom), the speaker steps down through each row of the mapping table on screen: IC memos, pass emails/screening notes, IC/call transcripts, model versions, and board packs, closing with the footer line 'Same pipeline, judgment-specific schemas.'

---

## [11:36 - 11:40] Scene #11: The pipeline
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Dark teal section divider slide for Section 03 ('The pipeline').
> * **On-Screen OCR:** 03 ; SECTION 03 ; The pipeline ; Twenty years of folders into typed, resolved rows ; SOAL LABS / THE PIPELINE | 12

**🎙️ Spoken Transcript:**
* **[11:36]** So now the how, which is most of the talk and how we built that pipeline.

💡 **Visual-Speech Alignment:** Transitions into Section 03 ('The pipeline'), shifting the talk from motivation and data model to technical implementation.

---

## [11:40 - 12:30] Scene #12: The pipeline
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** A 2x4 grid diagram showing all 8 stages of the data processing pipeline (01 Crawl through 08 Serve) with tools listed in monospace under each stage, underlain by a continuous 'HITL REVIEW' bar spanning all stages.
> * **On-Screen OCR:** — 03 / THE PIPELINE ; The pipeline ; Eight stages, cheapest first. Models only touch what the cheaper stages couldn't handle. ; 01 Crawl: Inventory every file — Egnyte API, MS Graph, libmagic ; 02 Dedupe: One file per document — hashlib, datasketch MinHash ; 03 Classify: Exclude, then route — rules, regex, Haiku 4.5 ; 04 Parse: See, then read — PyMuPDF, SmolVLM, PaddleOCR ; 05 Extract: Fill typed schemas — spaCy, GLiNER, Pydantic, Claude ; 06 Resolve: One record per entity — Splink, RapidFuzz, networkx ; 07 Load: Typed, sourced rows — Postgres, pgvector ; 08 Serve: Tools for agents — MCP Python SDK ; HITL REVIEW: Dedupe clusters, classes, extracted fields, and entity merges, confirmed by a person in one UI ; SOAL LABS / THE PIPELINE | 13
> * **Structured Reconstruction:**
>   flowchart TB
>       subgraph Pipeline["Eight-Stage Pipeline (Cheapest First)"]
>           direction LR
>           S1["01 Crawl<br/>Egnyte API, MS Graph, libmagic"] --> S2["02 Dedupe<br/>hashlib, datasketch MinHash"]
>           S2 --> S3["03 Classify<br/>rules, regex, Haiku 4.5"]
>           S3 --> S4["04 Parse<br/>PyMuPDF, SmolVLM, PaddleOCR"]
>           S4 --> S5["05 Extract<br/>spaCy, GLiNER, Pydantic, Claude"]
>           S5 --> S6["06 Resolve<br/>Splink, RapidFuzz, networkx"]
>           S6 --> S7["07 Load<br/>Postgres, pgvector"]
>           S7 --> S8["08 Serve<br/>MCP Python SDK"]
>       end
>       HITL["HITL REVIEW: Dedupe clusters, classes, extracted fields, and entity merges confirmed by a person in one UI"]
>       Pipeline -.-> HITL

**🎙️ Spoken Transcript:**
* **[11:41]** So there are eight stages and it always tries the cheapest and most cost-efficient methods first. A model only touches what a cheaper method couldn't handle.
* **[11:50]** The crawl stage lists every file. It dedupes, it removes copies, it classifies and throws out junk, and decides how much attention each file should get. Parse turns each page into text, extract fills the typed schema, resolve merges mentions into entities, load writes rows into Postgres, and serve exposes them to the agent.
* **[12:12]** Under every stage, we have one review screen where a person can confirm duplicates, classes, extracted fields and merges. Much of this toolkit comes from the knowledge graph world. The difference here though is that everything lands in tables and I'll explain each tool as we hit it.

💡 **Visual-Speech Alignment:** The speaker enumerates stages 01 through 08 across the two rows of cards on screen, then gestures/refers to the full-width 'HITL REVIEW' strip sitting beneath both rows ('Under every stage, we have one review screen').

---

## [12:30 - 13:45] Scene #13: Catalog and dedupe
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Two-column technical slide detailing Step 01 (Catalog) on the left with metadata pills and signals, and Step 02 (Dedupe) on the right featuring two large reduction metrics (25 to 35% Exact Duplicates, 25 to 40% Superseded Versions) above a dark-themed Python code block using hashlib and datasketch MinHashLSH.
> * **On-Screen OCR:** — 03 / THE PIPELINE ; Catalog and dedupe ; Half the archive is copies and stale drafts. Dropping them costs zero tokens. ; STEP 01 · CATALOG ; EXTENSION | SIZE | MODIFIED | FULL PATH | PAGE COUNT | SHEET NAMES | SLIDE COUNT ; Egnyte API · MS Graph · libmagic · hashlib ; SIGNAL: Sheet names tell a model from a contact list; folder size tells diligence from a teaser. ; STEP 02 · DEDUPE ; 25 to 35% EXACT DUPLICATES ; 25 to 40% SUPERSEDED VERSIONS ; exact = files.groupby("sha256") ; lsh = MinHashLSH(threshold=0.85, num_perm=128) # near-dupes, no tokens ; for f in files_with_text_layer: ;     m = MinHash(num_perm=128) ;     m.update_batch(s.encode() for s in shingles(f.text, 5)) ;     lsh.insert(f.id, m) ; chains = order(lsh_clusters, by=["mtime", "name_version"]) ; # superseded drafts with dropped content go to HITL review ; SOAL LABS / THE PIPELINE | 14
> * **Structured Reconstruction:**
>   exact = files.groupby("sha256")
>   lsh = MinHashLSH(threshold=0.85, num_perm=128)       # near-dupes, no tokens
>   for f in files_with_text_layer:
>       m = MinHash(num_perm=128)
>       m.update_batch(s.encode() for s in shingles(f.text, 5))
>       lsh.insert(f.id, m)
>   chains = order(lsh_clusters, by=["mtime", "name_version"])
>   # superseded drafts with dropped content go to HITL review

**🎙️ Spoken Transcript:**
* **[12:30]** So on cataloging and deduping, steps one and two cost zero model calls. The crawl reads metadata only through whatever API for the file system provider that you use. Libmagic, which is a library behind the Unix file command, reads each file's first bytes to get its real type, whatever the extension says. Metadata is surprisingly predictive: sheet names tell a model from a contact list and folder size tells a real diligence from a teaser.
* **[12:58]** Dedupe runs twice: hashlib, Python's built-in hashing module, gives each file a SHA-256 fingerprint—identical bytes, identical fingerprint. That catches 25 to 35% of files. The near duplicates we catch with datasketch. MinHash breaks a document into overlapping five-word snippets and compresses them into a short signature. LSH, locality sensitive hashing, drops similar signatures into the same buckets so you only compare likely matches. Timestamps and names order each cluster into a version chain. So another 25 to 40%. All versions that dropped content go to review and don't go necessarily to the bin.

💡 **Visual-Speech Alignment:** The speaker explains the left column ('STEP 01 · CATALOG' metadata tags and 'SIGNAL' box), then walks line-by-line through the right column's metrics ('25 to 35%', '25 to 40%') and Python snippet (`groupby('sha256')`, `MinHashLSH`, `shingles(f.text, 5)`, `order(...)`, and the final HITL review comment).

---

## [13:45 - 14:57] Scene #14: Classify and route
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide displaying four top cards explaining the purpose of classification (EXCLUDE, EXTRACT LESS, EXTRACT DIFFERENTLY, and a shaded PAGE LEVEL card) above a dark-themed Python routing function (`route(f)`).
> * **On-Screen OCR:** — 03 / THE PIPELINE ; Classify and route ; Classification decides what never reaches a model, and how much each file gets. ; EXCLUDE: Code, binaries, lock files, logos, and empty templates never reach a model. Big VDRs. ; EXTRACT LESS: A teaser gets a light pass. Only CIMs, models, and IC decks get the deep schema. ; EXTRACT DIFFERENTLY: Class and origin pick the schema: an internal IC memo yields judgment, a CIM yields financials. ; PAGE LEVEL: A small VLM tags each page as text, scan, table, or chart. That picks the parser. ; FILE-LEVEL ROUTING ; SKIP = {".py", ".js", ".exe", ".dll", ".lock", ".css", ".svg", ".bmp", ".ds_store"} ; def route(f): ;     if f.ext in SKIP or f.name.startswith("~$") or f.size < 2_000: ;         return "drop"                                  # never reaches a model ;     if f.ext == ".xlsx": return by_sheet_names(f.sheets) # model, BD grid, staffing pack ;     if hit := path_or_name_rules(f): return hit        # IC memo, CIM, legal ;     return llm_classify(page_one(f), model=HAIKU)      # residue only: 1 of 10 classes ; SOAL LABS / THE PIPELINE | 15
> * **Structured Reconstruction:**
>   SKIP = {".py", ".js", ".exe", ".dll", ".lock", ".css", ".svg", ".bmp", ".ds_store"}
>   def route(f):
>       if f.ext in SKIP or f.name.startswith("~$") or f.size < 2_000:
>           return "drop"                                  # never reaches a model
>       if f.ext == ".xlsx": return by_sheet_names(f.sheets) # model, BD grid, staffing pack
>       if hit := path_or_name_rules(f): return hit        # IC memo, CIM, legal
>       return llm_classify(page_one(f), model=HAIKU)      # residue only: 1 of 10 classes

**🎙️ Spoken Transcript:**
* **[13:45]** Now classify. Why classify? There are three reasons: one, there's exclusion—we want code, binaries, office lock files, logos, empty templates and big virtual data room dumps to not reach the model. It also leads to extracting less: a teaser gets a light pass, only CIMs and IC decks get deep extraction. And it helps to also extract differently: class and origin pick the schema. An internal IC memo yields judgment, received CIMs yield financials. So 1,000 received CIMs in a sector is deal flow; 10 internal IC decks is actually expertise.
* **[14:26]** So rules do most of the work here: extension, folder path, file name, sheet names. Only the leftovers go to a cheaper model, Haiku 4.5 for example, where we read just one page. The classes are determined with the fund's team obviously—what kind of artifact types they have. Each fund is different and this process requires human judgment. Ten exclusive classes usually beats having 50 or 100 of them, so we try to keep this concise.

💡 **Visual-Speech Alignment:** The speaker reads through the first three top cards ('EXCLUDE', 'EXTRACT LESS', 'EXTRACT DIFFERENTLY') and then describes the `route(f)` Python block below, mentioning `SKIP`, `.xlsx` sheet-name rules, path/filename rules, and the fallback `llm_classify(page_one(f), model=HAIKU)` producing '1 of 10 classes'.

---

## [14:57 - 16:02] Scene #15: Parse by page
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** A triage-and-routing flowchart on top showing a Page input branching via a dark-teal 'CHEAP FIRST: Triage' box into four page categories (Text only -> NO MODEL; Scanned -> CPU; Tables, charts -> TOKENS; Boilerplate -> FREE), paired with a PyMuPDF Python triage snippet below.
> * **On-Screen OCR:** — 03 / THE PIPELINE ; Parse by page ; The cheapest parser that can read each page. A VLM runs only where there's something to see. ; Page (PDF, docx, scan) ; CHEAP FIRST: Triage — Text layer check, then a small VLM on a thumbnail ; Text only | Text layer: PyMuPDF, pdfplumber | NO MODEL ; Scanned | OCR: Tesseract, PaddleOCR | CPU ; Tables, charts | VLM: Claude, Qwen2.5-VL | TOKENS ; Boilerplate | Skip: disclaimers, blank pages | FREE ; for page in fitz.open(path):                           # PyMuPDF ;     text, images = page.get_text(), page.get_images() ;     if len(text) > 100 and not images: ;         kind = "text"                                  # no model call ;     else: ;         kind = triage(page.get_pixmap(dpi=72))         # small VLM on a thumbnail ; SOAL LABS / THE PIPELINE | 16
> * **Structured Reconstruction:**
>   for page in fitz.open(path):                           # PyMuPDF
>       text, images = page.get_text(), page.get_images()
>       if len(text) > 100 and not images:
>           kind = "text"                                  # no model call
>       else:
>           kind = triage(page.get_pixmap(dpi=72))         # small VLM on a thumbnail

**🎙️ Spoken Transcript:**
* **[14:57]** Now, parsing. Seeing happens before reading, right? Every page gets a cheap triage. So we use PyMuPDF, which is a fast PDF library that checks real text layer and embedded images. If you have text and no images, we read the text directly, we don't need a model; pdfplumber, which keeps every character's position, helps when layout matters.
* **[15:20]** Otherwise, a small VLM, vision language model—a model that takes the image as input—looks at a thumbnail, something like the SmolVLM class, Hugging Face's family of tiny cheap VLMs. It labels pages as scans, tables, charts, or boilerplate.
* **[15:35]** Scans go to OCR, optical character recognition: Tesseract, which is the veteran open-source engine here, or PaddleOCR, Baidu's toolkit, which handles messy layouts better. Tables and charts go to a stronger VLM, Claude or Alibaba's Qwen, which writes them out as markdown so the financials survive. Boilerplate is skipped. Excel files skip this step entirely; openpyxl reads them cell by cell, sheet names and formulas are included as well.

💡 **Visual-Speech Alignment:** The speaker walks through the triage code (`fitz.open`, `get_text()`, `get_images()`, `get_pixmap(dpi=72)`) and each of the four visual routing rows on the right: Text only (`NO MODEL`), Scanned (`CPU`), Tables/charts (`TOKENS`), and Boilerplate (`FREE`).

---

## [16:02 - 17:30] Scene #16: The extraction cascade
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Four-step horizontal cascade diagram (01 NO MODEL Map -> 02 CPU Tag -> 03 SMALL MODEL Zero-shot -> 04 TOKENS Schema) above a Python code snippet demonstrating chunking, spaCy, GLiNER, and forced tool-calling on Claude Sonnet with a Pydantic JSON schema.
> * **On-Screen OCR:** — 03 / THE PIPELINE ; The extraction cascade ; Route each field to the cheapest method that can fill it. Only the residue reaches the LLM. ; 01 · NO MODEL: Map — CRM, iLevel, DealCloud via their APIs ; 02 · CPU: Tag — spaCy: person, org, date, money ; 03 · SMALL MODEL: Zero-shot — GLiNER: sponsor, lender, covenant, subsector ; 04 · TOKENS: Schema — Claude fills a Pydantic schema per class ; chunks = RecursiveCharacterTextSplitter(chunk_size=4000, chunk_overlap=400).split_text(text) ; std  = [(e.text, e.label_) for e in nlp(chunk).ents]               # spaCy: PERSON, ORG, DATE, MONEY ; dom  = gliner.predict_entities(chunk, ["sponsor","lender","covenant"], threshold=0.6) ; todo = empty_fields(Extract, std, dom)                             # only the residue escalates ; resp = client.messages.create(model=SONNET, max_tokens=2048, messages=prompt(chunk, todo), ;     tools=[{"name": "save", "input_schema": Extract.model_json_schema()}], ;     tool_choice={"type": "tool", "name": "save"})                  # forced structured output ; Every field carries its source page, confidence, and extraction run. Low-confidence fields go to HITL review. ; SOAL LABS / THE PIPELINE | 17
> * **Structured Reconstruction:**
>   chunks = RecursiveCharacterTextSplitter(chunk_size=4000, chunk_overlap=400).split_text(text)
>   std  = [(e.text, e.label_) for e in nlp(chunk).ents]               # spaCy: PERSON, ORG, DATE, MONEY
>   dom  = gliner.predict_entities(chunk, ["sponsor","lender","covenant"], threshold=0.6)
>   todo = empty_fields(Extract, std, dom)                             # only the residue escalates
>   resp = client.messages.create(model=SONNET, max_tokens=2048, messages=prompt(chunk, todo),
>       tools=[{"name": "save", "input_schema": Extract.model_json_schema()}],
>       tool_choice={"type": "tool", "name": "save"})                  # forced structured output

**🎙️ Spoken Transcript:**
* **[16:02]** So, extraction, now let's talk about extraction. Extraction is a cascade. Each field goes to the cheapest method that can fill it, and only what's left escalates.
* **[16:12]** So first, map: data that's already structured in the CRM, iLevel, or DealCloud gets mapped through their APIs, so there's nothing to extract there. They're already in a system of record.
* **[16:22]** Long documents on the opposite get chopped. So LangChain's recursive splitter cuts text into pieces of about 4,000 characters, so roughly 1,000 tokens. It breaks it at paragraphs first, then lines, then words, and overlaps each chunk by 10% so no sentence gets cut in half.
* **[16:43]** Then we use spaCy, which is an old-school open-source language processing library with pre-trained models. It tags the standard types: people, orgs, places, dates, money. It runs on a CPU, it's fast, and it gives the same answer every time.
* **[16:56]** Then GLiNER, a small model for zero-shot entity recognition. So this is for custom entities, like deal for example. Zero-shot means you name the labels at runtime, like sponsor, lender, covenant, and it finds them with no training.
* **[17:10]** Only the fields still empty reach the LLM. We define the target as a Pydantic schema, a Python class with typed fields, and hand it as a JSON schema to Claude as a tool. Forcing the model to call the tool means the answer comes back as a JSON that fits into the schema. Every field also records its source page and confidence score and the run that produced it.

💡 **Visual-Speech Alignment:** The speaker traces the four cascade stages (01 Map -> 02 Tag -> 03 Zero-shot -> 04 Schema) while explaining each line of the Python block below: `RecursiveCharacterTextSplitter(chunk_size=4000, chunk_overlap=400)`, `nlp(chunk).ents`, `gliner.predict_entities`, `empty_fields`, and `client.messages.create` with `tool_choice={'type': 'tool', 'name': 'save'}`.

---

## [17:30 - 18:12] Scene #17: Schema in, rows out
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Side-by-side code comparison showing a Python Pydantic extraction schema (`Role` and `CIMExtract`) on the left mapping directly via an arrow into a PostgreSQL `CREATE TABLE person_company_role` DDL statement on the right with provenance and HITL confirmation columns.
> * **On-Screen OCR:** — 03 / THE PIPELINE ; Schema in, rows out ; The schema the model fills mirrors the table it lands in. Every field and edge arrives with its source. ; EXTRACTION SCHEMA · PYDANTIC ; class Role(BaseModel): ;     person: str ;     company: str ;     role: Literal["CEO","CFO","board","advisor"] ;     started_on: date | None ;     source_page: int ;     confidence: float ; class CIMExtract(BaseModel): ;     company: str ;     ebitda_usd_m: float | None ;     roles: list[Role] ; LANDS AS · POSTGRES ; CREATE TABLE person_company_role ( ;     person_id    uuid NOT NULL REFERENCES person, ;     company_id   uuid NOT NULL REFERENCES company, ;     role         role_type NOT NULL, ;     started_on   date, ;     ended_on     date, ;     source_doc   uuid NOT NULL REFERENCES document, ;     source_page  int, ;     confidence   real NOT NULL, ;     confirmed_by uuid REFERENCES app_user, ;     confirmed_at timestamptz ; ); ; Relationships are rows in join tables: dated, sourced, scored, and confirmed by a person. ; SOAL LABS / THE PIPELINE | 18
> * **Structured Reconstruction:**
>   # EXTRACTION SCHEMA · PYDANTIC
>   class Role(BaseModel):
>       person: str
>       company: str
>       role: Literal["CEO","CFO","board","advisor"]
>       started_on: date | None
>       source_page: int
>       confidence: float
>   
>   class CIMExtract(BaseModel):
>       company: str
>       ebitda_usd_m: float | None
>       roles: list[Role]
>   
>   -- LANDS AS · POSTGRES
>   CREATE TABLE person_company_role (
>       person_id    uuid NOT NULL REFERENCES person,
>       company_id   uuid NOT NULL REFERENCES company,
>       role         role_type NOT NULL,
>       started_on   date,
>       ended_on     date,
>       source_doc   uuid NOT NULL REFERENCES document,
>       source_page  int,
>       confidence   real NOT NULL,
>       confirmed_by uuid REFERENCES app_user,
>       confirmed_at timestamptz
>   );

**🎙️ Spoken Transcript:**
* **[17:30]** So this is where we part ways with the knowledge graph playbook. There, a relationship is a triple—subject, relationship, object, a label between two nodes. Here the extraction schema mirrors the tables. The model fills the role—person, company, role, start date, source page, confidence—and it lands as a row in a join table, a table whose only job is to connect two others, here people and companies.
* **[17:58]** Provenance is required: NOT NULL means that the row can't save without a source document. The foreign key means that the document must actually exist. When we want open-ended discovery, REBEL, a model that reads a sentence and outputs relationship triples, proposes candidates. They still land in the tables, though.

💡 **Visual-Speech Alignment:** The speaker connects the fields of `class Role(BaseModel)` on the left to the columns of `CREATE TABLE person_company_role` on the right, specifically calling out `source_doc uuid NOT NULL REFERENCES document` when explaining required provenance and foreign keys.

---

## [18:12 - 19:43] Scene #18: Entity resolution
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Six-step horizontal entity resolution pipeline (01 Coreference -> 02 Normalize -> 03 Block -> 04 Score [highlighted in teal] -> 05 Cluster -> 06 Review) above four 'HARD CASES' examples at the bottom.
> * **On-Screen OCR:** — 03 / THE PIPELINE ; Entity resolution ; Twenty years of mentions become one record per company, person, and fund. ; 01 Coreference: Inside each doc, he becomes a name — coreferee, fastcoref ; 02 Normalize: Strip suffixes, parse names and addresses — cleanco, nameparser, libpostal ; 03 Block: Only compare plausible pairs — domain, LEI, pg_trgm, pgvector ; 04 Score: Probability two records are one — Splink, RapidFuzz, co-occurrence ; 05 Cluster: Pairs become entities — networkx, igraph Leiden ; 06 Review: Ambiguous merges go to a person — HITL UI, merge log ; HARD CASES ; GS, Goldman Sachs, The Goldman Sachs Group, Inc. ; Vertex Inc. vs. Vertex Pharmaceuticals ; Fund III vs. Fund III-A vs. Fund III Co-invest ; Same company, renamed after an acquisition ; SOAL LABS / THE PIPELINE | 19
> * **Structured Reconstruction:**
>   flowchart LR
>       E1["01 Coreference<br/>coreferee, fastcoref"] --> E2["02 Normalize<br/>cleanco, nameparser, libpostal"]
>       E2 --> E3["03 Block<br/>domain, LEI, pg_trgm, pgvector"]
>       E3 --> E4["04 Score<br/>Splink, RapidFuzz, co-occurrence"]
>       E4 --> E5["05 Cluster<br/>networkx, igraph Leiden"]
>       E5 --> E6["06 Review<br/>HITL UI, merge log"]
>       style E4 fill:#e0ece9,stroke:#1d3b37,stroke-width:2px

**🎙️ Spoken Transcript:**
* **[18:12]** Now, entity resolution is where most of the work is and probably most of your questions. It turns 20 years of mentions into one record per company, person, and fund. The hard cases are on the slide, right? GS versus The Goldman Sachs Group, two unrelated companies called Vertex, Fund III versus its co-invest vehicle, a company renamed after an acquisition, a parent company, a child company.
* **[18:35]** So step one is coreference. Inside each document, linking 'he' or 'the company' back to the name it means. Coreferee is a plugin for spaCy that does this; fastcoref is a faster neural option. Step two, normalize: cleanco, another package, strips legal suffixes like Inc or LLC. Nameparser splits a person's name into first, middle and last; libpostal, trained on OpenStreetMap, standardizes addresses.
* **[19:02]** So step three, blocking. Comparing every record to every other means billions of pairs, so you only compare the plausible ones. The exact keys first, right? Web domains, CRM ID, aliases, the LEI, the 20-character Global Legal Entity Identifier. Then pg_trgm, a Postgres extension that matches strings sharing three-letter fragments, and pgvector, a Postgres extension for meaning-based similarity search. Then we score, cluster and send anything ambiguous to a person. The next two slides open up scoring and clustering.

💡 **Visual-Speech Alignment:** When saying 'The hard cases are on the slide, right?', the speaker reads directly from the four 'HARD CASES' items along the bottom, then walks left-to-right across boxes 01 through 03, briefly previews 04–06, and cues the next two deep-dive slides.

---

## [19:43 - 20:41] Scene #19: The co-occurrence graph
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Left side shows a bipartite-style neighborhood diagram comparing 'J. Smith (Email · 2018)' and 'John Smith (IC memo · 2021)' sharing 3 of 5 neighbors (Acme Health, Project Falcon, R. Patel) with Jaccard 0.6. Right side shows a dark code block ('BUILT FROM ROWS, SCORED IN MEMORY') with a SQL query on the `mention` table and Python `networkx` Jaccard calculation.
> * **On-Screen OCR:** — 03 / THE PIPELINE ; The co-occurrence graph ; Names are ambiguous; neighborhoods aren't. Shared context settles most matches. ; J. Smith (Email · 2018) — linked to: Acme Health, Project Falcon, Boston ; John Smith (IC memo · 2021) — linked to: Acme Health, Project Falcon, R. Patel, Fund III ; Note: R. Patel linked to both J. Smith and John Smith; 3 of 5 neighbors shared: Jaccard 0.6, a likely match ; BUILT FROM ROWS, SCORED IN MEMORY ; -- edges straight from the mention table ; SELECT a.entity_id AS src, b.entity_id AS dst, ;        COUNT(DISTINCT a.document_id) AS weight ; FROM mention a ; JOIN mention b ON b.document_id = a.document_id ;               AND b.entity_id > a.entity_id ; GROUP BY 1, 2; ; G = nx.Graph() ; G.add_weighted_edges_from(edges)          # in memory ; score = next(nx.jaccard_coefficient(G, [(a, b)]))[2] ; SOAL LABS / THE PIPELINE | 20
> * **Structured Reconstruction:**
>   flowchart LR
>       JS["J. Smith<br/>Email · 2018"] --- AH["Acme Health"]
>       JS --- PF["Project Falcon"]
>       JS --- RP["R. Patel"]
>       JS --- BO["Boston"]
>       JOH["John Smith<br/>IC memo · 2021"] --- AH
>       JOH --- PF
>       JOH --- RP
>       JOH --- F3["Fund III"]
>       style JS fill:#1d3b37,color:#ffffff
>       style JOH fill:#1d3b37,color:#ffffff

**🎙️ Spoken Transcript:**
* **[19:43]** So co-occurrence graph, this is where graph earns its place. The names can't tell you if they are one person, but neighborhood can. We build edges straight from the mention table, where a mention is one appearance of an entity in one document. Any two entities that appear in the same document get an edge weighted by how many documents they share.
* **[20:03]** We load these edges into NetworkX, the standard Python graph library for this one job. Then we score a pair by neighborhood overlap: they share Acme Health, Project Falcon, and R. Patel—three of five neighbors. That's a Jaccard coefficient of 0.6, shared neighbors over all distinct neighbors.
* **[20:26]** Adamic-Adar is a good alternative; it gives rare shared neighbors more weight. Sharing an obscure portfolio company means more than sharing Goldman Sachs. The score becomes one input to the matcher and the result goes back to Postgres as a row.

💡 **Visual-Speech Alignment:** The speaker reads the SQL query (`FROM mention a JOIN mention b...`) on the right and then walks through the visual graph example on the left, citing the exact shared nodes (`Acme Health`, `Project Falcon`, `R. Patel`) and the caption `'3 of 5 neighbors shared: Jaccard 0.6'`.

---

## [20:41 - 22:13] Scene #20: Scoring and clustering
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** A dark Python code block on the left configuring and running Splink record linkage with DuckDB and Expectation Maximization, paired with a right-hand summary panel defining merge thresholds (>= 0.95, 0.50 to 0.95, < 0.50) and post-clustering steps (Leiden, Golden record, Merge log).
> * **On-Screen OCR:** — 03 / THE PIPELINE ; Scoring and clustering ; Probabilities, explicit thresholds, reversible merges. Nothing merges silently. ; settings = SettingsCreator( ;     link_type="dedupe_only", ;     blocking_rules_to_generate_predictions=[block_on("domain")], ;     comparisons=[ ;         cl.JaroWinklerAtThresholds("name_clean", [0.95, 0.88]), ;         cl.ExactMatch("lei"), ;     ], ; ) ; linker = Linker(companies, settings, db_api=DuckDBAPI()) ; linker.training.estimate_u_using_random_sampling(max_pairs=1e6) ; for b in block_set: ;     linker.training.estimate_parameters_using_expectation_maximization(b) ; pairs = linker.inference.predict(threshold_match_probability=0.5) ; clusters = linker.clustering.cluster_pairwise_predictions_at_threshold( ;     pairs, threshold_match_probability=0.95) ; # ≥ 0.95: auto-merge   < 0.95: HITL review queue ; THRESHOLDS ; ≥ 0.95: Auto-merge, sampled for QA ; 0.50 to 0.95: HITL review ; < 0.50: Stay apart ; AFTER CLUSTERING ; Leiden: Splits chains that over-merge ; Golden record: CRM, then internal, then CIMs ; Merge log: Method, score, reversible ; SOAL LABS / THE PIPELINE | 21
> * **Structured Reconstruction:**
>   settings = SettingsCreator(
>       link_type="dedupe_only",
>       blocking_rules_to_generate_predictions=[block_on("domain")],
>       comparisons=[
>           cl.JaroWinklerAtThresholds("name_clean", [0.95, 0.88]),
>           cl.ExactMatch("lei"),
>       ],
>   )
>   linker = Linker(companies, settings, db_api=DuckDBAPI())
>   linker.training.estimate_u_using_random_sampling(max_pairs=1e6)
>   for b in block_set:
>       linker.training.estimate_parameters_using_expectation_maximization(b)
>   pairs = linker.inference.predict(threshold_match_probability=0.5)
>   clusters = linker.clustering.cluster_pairwise_predictions_at_threshold(
>       pairs, threshold_match_probability=0.95)
>   # ≥ 0.95: auto-merge   < 0.95: HITL review queue

**🎙️ Spoken Transcript:**
* **[20:41]** For scoring we use Splink, also an open-source record linkage library from the UK Ministry of Justice. Splink implements a statistical model for record matching from 1969. For each field it compares—name, domain, the co-occurrence score—it learns two numbers: how often that field agrees when two records really match and how often it agrees by chance. Combine them and you get a match probability.
* **[21:05]** It learns those numbers from your own data with expectation maximization, an algorithm that maximizes them without labeled examples. No hand-labeled training set needed. It runs on DuckDB as an in-process analytics database, OLAP, on a laptop or on Spark at scale. Names are compared with Jaro-Winkler, a similarity score that rewards shared beginnings. And finally RapidFuzz is a fast fuzzy matching library we use for string comparisons and sorting.
* **[21:33]** The thresholds are explicit: above 0.95 merges automatically with spot checks, between 0.5 and 0.95 goes to a person, and below 0.5 stays apart. Clustering starts with connected components: anything linked by a chain of matches becomes an entity. One weak link can chain unrelated records, so we split oversized clusters with Leiden, an algorithm that finds tightly knit groups. Survivorship then builds the golden record: CRM beats internal documents, which beats received CIMs, and the newest value wins ties. Every merge is logged and is reversible.

💡 **Visual-Speech Alignment:** The speaker walks through the Splink Python configuration (`DuckDBAPI()`, `estimate_parameters_using_expectation_maximization`, `JaroWinklerAtThresholds`) on the left, then reads directly down the right-hand 'THRESHOLDS' and 'AFTER CLUSTERING' sidebar items.

---

## [22:13 - 23:25] Scene #21: Store relational, compute graphs
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Three stacked architectural principle cards on the left ('Store in Postgres', 'Project a graph in memory', 'Write results back as rows') paired with a dark SQL block on the right ('TWO-HOP TRAVERSAL STAYS IN SQL') demonstrating a `WITH RECURSIVE reach` query.
> * **On-Screen OCR:** — 03 / THE PIPELINE ; Store relational, compute graphs ; The system of record lives in Postgres. Graphs are built in memory when an algorithm needs one. ; Store in Postgres: Transactions, row-level security, and SQL that models write fluently ; Project a graph in memory: networkx or igraph, built per job: co-occurrence, matches, communities ; Write results back as rows: Clusters, communities, and paths, each with its provenance ; TWO-HOP TRAVERSAL STAYS IN SQL ; -- Who do we know at :target, within two hops ; WITH RECURSIVE reach AS ( ;     SELECT person_id, 1 AS hops ;     FROM person_company_role WHERE company_id = :target ;     UNION ;     SELECT r2.person_id, reach.hops + 1 ;     FROM reach ;     JOIN person_company_role r1 USING (person_id) ;     JOIN person_company_role r2 ON r2.company_id = r1.company_id ;     WHERE reach.hops < 2 ; ) ; SELECT p.name, MIN(reach.hops) AS hops ; FROM reach JOIN person p ON p.id = reach.person_id ; WHERE p.in_firm_contact GROUP BY p.name; ; SOAL LABS / THE PIPELINE | 22
> * **Structured Reconstruction:**
>   -- TWO-HOP TRAVERSAL STAYS IN SQL
>   -- Who do we know at :target, within two hops
>   WITH RECURSIVE reach AS (
>       SELECT person_id, 1 AS hops
>       FROM person_company_role WHERE company_id = :target
>       UNION
>       SELECT r2.person_id, reach.hops + 1
>       FROM reach
>       JOIN person_company_role r1 USING (person_id)
>       JOIN person_company_role r2 ON r2.company_id = r1.company_id
>       WHERE reach.hops < 2
>   )
>   SELECT p.name, MIN(reach.hops) AS hops
>   FROM reach JOIN person p ON p.id = reach.person_id
>   WHERE p.in_firm_contact GROUP BY p.name;

**🎙️ Spoken Transcript:**
* **[22:14]** Now, graph or relational is a big question we always get. I want to answer easily: both, but with different jobs. The record lives in Postgres, it takes writes, it has transactions so an update lands completely or not at all, and it has row-level security so the deal team and IR team see different rows on the same table. It connects to dbt, the warehouse, and any BI system we want to use. And models write SQL far more fluently than they write Cypher, the graph query language.
* **[22:47]** Graphs are just a compute step. When an algorithm needs one, like co-occurrence scoring or Leiden, we project the graph from the tables into NetworkX or igraph—igraph is just another faster C-based graph library—we run it and we write the results back as rows.
* **[23:03]** The traversal people are asking for—who do we know at this company within two hops—is a recursive CTE, essentially. That's a query that joins a table on itself step by step to walk relationships. A graph database would be a second system of record to keep in sync for questions we can already answer. It's slower and it takes more time and more tokens.

💡 **Visual-Speech Alignment:** The speaker walks down the three left-hand boxes ('Store in Postgres', 'Project a graph in memory', 'Write results back as rows') and then explains the `WITH RECURSIVE reach` SQL snippet on the right ('who do we know at this company within two hops').

---

## [23:25 - 23:31] Scene #22: The harness
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Dark teal section divider slide for Section 04 ('The harness').
> * **On-Screen OCR:** 04 ; SECTION 04 ; The harness ; Serving the system of record to agents, and keeping it current ; SOAL LABS / THE HARNESS | 23

**🎙️ Spoken Transcript:**
* **[23:25]** So, last section, serving all of this and keeping it current, now that we have the database.

💡 **Visual-Speech Alignment:** Introduces Section 04 ('The harness') as the talk shifts to serving the Postgres system of record to AI agents.

---

## [23:31 - 24:30] Scene #23: The vertical harness
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Four-column architecture flow connecting 'Agent loop' (RENTED) -> 'Skills' (BUILT, THIN) -> 'MCP servers' (BUILT, THIN) -> dark-teal 'System of record' box, with a 'reads' arrow back to MCP servers and a 'writes' path routing through a lower 'HITL UI' box before updating the System of record.
> * **On-Screen OCR:** — 04 / THE HARNESS ; The vertical harness ; Not one MCP. A few domain MCP servers and thin skills on one system of record. The loop is rented. ; RENTED: Agent loop — Claude, Claude Code, or any MCP client ; BUILT, THIN: Skills — Deal screen, IC prep, LP update, covenant watch ; BUILT, THIN: MCP servers — deals, people, portfolio, documents ; reads ; writes ; HITL UI: Every write is a proposal a person confirms ; System of record: Postgres, RLS, audit ; SOAL LABS / THE HARNESS | 24
> * **Structured Reconstruction:**
>   flowchart LR
>       AL["RENTED: Agent loop<br/>Claude, Claude Code, or any MCP client"] --> SK["BUILT, THIN: Skills<br/>Deal screen, IC prep, LP update, covenant watch"]
>       SK --> MCP["BUILT, THIN: MCP servers<br/>deals, people, portfolio, documents"]
>       SOR["System of record<br/>Postgres, RLS, audit"] -->|reads| MCP
>       MCP -->|writes| HITL["HITL UI<br/>Every write is a proposal a person confirms"]
>       HITL --> SOR
>       style SOR fill:#1d3b37,color:#ffffff

**🎙️ Spoken Transcript:**
* **[23:32]** So do we build one MCP server or a whole harness? And the answer is neither exactly. So the agent loop is rented: you can use Claude, Claude Code, or any MCP client, meaning any app that can talk to MCP servers. We build a few domain MCP servers with the official MCP Python SDK: deals, people, portfolio and documents. They split along permission boundaries which keeps each tool menu small and lets IR and the deal team see different things.
* **[24:01]** On top of it sit thin and tightly scoped skills. A skill is just a package of prompt or set of instructions for one job. So think about it as like deal screen, IC prep, LP update, covenant watch. And so the agent picks up its context from where it's invoked, like the deal you're looking at. Reads go straight to the system of record; writes are proposals that land in a review screen for a person to confirm. So skills and servers are thin on purpose. The system of record is really the real asset here.

💡 **Visual-Speech Alignment:** The speaker walks left-to-right across the four columns: 'Agent loop (RENTED)', 'MCP servers (BUILT, THIN)' (citing deals, people, portfolio, documents), 'Skills (BUILT, THIN)' (citing deal screen, IC prep, LP update, covenant watch), and the 'reads' vs. 'writes' -> 'HITL UI' -> 'System of record' arrows.

---

## [24:30 - 25:09] Scene #24: Tools and outputs
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Left side displays a dark code block of typed MCP tool signatures (`find_similar_deals`, `who_do_we_know`, `pipeline_over_time`, `open_items`, `propose_learning`, `confirm_field`). Right side lists five example structured outputs (FLAG, TASK, POINTER, QUESTION, DRAFT), each citing underlying records.
> * **On-Screen OCR:** — 04 / THE HARNESS ; Tools and outputs ; Each tool is one SQL query. Each output cites the records it came from. ; MCP TOOLS · TYPED, OVER SQL ; # reads: one typed query behind each tool ; find_similar_deals(subsector_id, revenue_band, k=10) ; who_do_we_know(company_id, max_hops=2) ; pipeline_over_time(group_by, start, end) ; open_items(deal_id, stage) ; # writes: proposals, routed to HITL review ; propose_learning(scope, text, evidence_ids) ; confirm_field(record_id, field, value) ; OUTPUTS · EACH ONE CITES ITS RECORDS ; FLAG: Customer concentration above the mandate limit ; TASK: Request cohort data before IC ; POINTER: Comparable deal: 2019 IC memo, page 12 ; QUESTION: Has founder dependency been tested? ; DRAFT: Screening memo, every claim cited ; Deterministic: small results · traceable to the reviewer · composable without re-indexing ; SOAL LABS / THE HARNESS | 25
> * **Structured Reconstruction:**
>   # reads: one typed query behind each tool
>   find_similar_deals(subsector_id, revenue_band, k=10)
>   who_do_we_know(company_id, max_hops=2)
>   pipeline_over_time(group_by, start, end)
>   open_items(deal_id, stage)
>   
>   # writes: proposals, routed to HITL review
>   propose_learning(scope, text, evidence_ids)
>   confirm_field(record_id, field, value)

**🎙️ Spoken Transcript:**
* **[24:30]** Now, each tool is one SQL query behind a type signature. 'Who do we know at this company' becomes `who_do_we_know` with `company_id` and two-hop limit. The model gets the rows back and not pages of meeting notes. So the same query, the same answer every single run. Results are small, so they don't flood the context window. Each row traces to the person who confirmed it, and new use cases reuse the same tools with nothing to really reindex.
* **[24:59]** The output isn't one thing: it can be a flag, a task, a pointer to a precedent, a question, or a draft, and each one cites the records it came from. These examples are just illustrative.

💡 **Visual-Speech Alignment:** The speaker directly references `who_do_we_know(company_id, max_hops=2)` in the left code block, reads the footer properties ('small results', 'traceable', 'composable without re-indexing'), and lists the five 'OUTPUTS' badges on the right ('FLAG', 'TASK', 'POINTER', 'QUESTION', 'DRAFT').

---

## [25:09 - 26:11] Scene #25: The operating loop
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Continuous ingestion and governance diagram showing four left-side inputs (Backfill, Nightly batch, Intake UI, Harness writes) feeding a 'CONFIDENCE Router' box; high-confidence items bypass review via a top arc ('HIGH BAND: AUTO-ACCEPT, SAMPLED') while middle-band items flow through 'REVIEW HITL UI' into the 'POSTGRES System of record'.
> * **On-Screen OCR:** — 04 / THE HARNESS ; The operating loop ; The backfill starts it. Four inputs keep it current, and every write passes review. ; Backfill: The archive, once ; Nightly batch: New files, batch API ; Intake UI: Structure at creation ; Harness writes: Learnings, corrections ; CONFIDENCE: Router — Middle band: review | Low band: re-extract ; HIGH BAND: AUTO-ACCEPT, SAMPLED ; REVIEW: HITL UI — Source beside fields, one-click confirm ; POSTGRES: System of record — Served over MCP ; Over time: less extraction from documents, more capture at the source. ; SOAL LABS / THE HARNESS | 26
> * **Structured Reconstruction:**
>   flowchart LR
>       I1["Backfill<br/>The archive, once"] --> R["CONFIDENCE: Router<br/>Middle band: review<br/>Low band: re-extract"]
>       I2["Nightly batch<br/>New files, batch API"] --> R
>       I3["Intake UI<br/>Structure at creation"] --> R
>       I4["Harness writes<br/>Learnings, corrections"] --> R
>       R -->|"HIGH BAND: AUTO-ACCEPT, SAMPLED"| PG["POSTGRES<br/>System of record<br/>Served over MCP"]
>       R -->|"Middle band"| HITL["REVIEW: HITL UI<br/>Source beside fields,<br/>one-click confirm"]
>       HITL --> PG
>       style HITL fill:#1d3b37,color:#ffffff

**🎙️ Spoken Transcript:**
* **[25:09]** Now, the backfill we talked about is just what starts the system, it isn't the system. There are really four inputs that keep it current. There's the historical backfill which we just talked about. You can run nightly batch over new files using model providers' batch APIs, which by the way trade a few hours of latency for half the price. Intake UIs are another big category that capture structure when the CIM first arrives. And writes from the harness itself is the last one, which is learnings and corrections.
* **[25:44]** So, keeping memory current is essentially the harness's job. Everything passes through a confidence router. High confidence is accepted automatically with sampling. The middle band goes to a person. The low band gets extracted again. A tool that's 70% accurate gets 0% use, so that's why review is part of the product. Over time, the work shifts from extracting documents to capturing the data at the source.

💡 **Visual-Speech Alignment:** The speaker enumerates the four stacked inputs on the left (Backfill, Nightly batch, Intake UI, Harness writes), traces the flow through the 'CONFIDENCE Router' and its three bands (high-band bypass arrow, middle band to the dark-teal 'HITL UI' box, low band re-extraction), and paraphrases the bottom takeaway line.

---

## [26:11 - 26:34] Scene #26: Models get smarter for everyone. Your context gets smarter only for you.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Dark teal closing slide displaying the final takeaway quote in large white serif font with italicized 'only for you.' and contact email below.
> * **On-Screen OCR:** — CLOSE ; Models get smarter for everyone. Your context gets smarter only for you. ; contact@soallabs.com ; SOAL LABS / CLOSE | 27

**🎙️ Spoken Transcript:**
* **[26:11]** So, models get smarter for everyone, and the lesson here is that context is what can get smarter only for you. In an age where everything is becoming commoditized, the only differentiation people and funds have is what they've looked at for the past 20 years. Thank you and you can reach me at contact@soallabs.com and I'm happy to take any questions.

💡 **Visual-Speech Alignment:** The speaker delivers the closing statement verbatim from the slide headline and reads out the contact email address (`contact@soallabs.com`) displayed directly beneath it.

---
