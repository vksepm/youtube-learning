# Enriched Interleaved Transcript: The Rise of the Agent Workforce: Rethinking Agent Infrastructure — Ankit Mathur, Databricks
**Channel:** AI Engineer | **YouTube URL:** https://www.youtube.com/watch?v=1KedACPCONk
**Model:** `gemini-4-hydrogen` | **Processing Mode:** `agentic`

---

## [00:00 - 00:11] Scene #1: AI Engineer Code Summit
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Opening event title cards on a black background showing the AI Engineer Code Summit logo, presenter credit for Google DeepMind, and Platinum Sponsors.
> * **On-Screen OCR:** AI Engineer Code Summit ; PRESENTED BY Google DeepMind ; PLATINUM SPONSORS ; aws ; Devin ; databricks ; exa ; FACTORY ; Sonar

**🎙️ Spoken Transcript:**
* **[00:00]** All right, super excited to

💡 **Visual-Speech Alignment:** The speaker begins his opening greeting over the final sponsor title card before the camera cuts to the stage.

---

## [00:12 - 00:13] Scene #2: Stage View - AI Engineer Code Summit Podium
> **[SCREEN INTERPRETATION | Type: `SPEAKER_ONLY`]**
> * **Visual Summary:** Full-frame shot of speaker Ankit Mathur standing behind the 'AI Engineer Code Summit' podium in front of the large projection screen.
> * **On-Screen OCR:** AI Engineer Code Summit ; agent work...

**🎙️ Spoken Transcript:**
* **[00:12]** be here. My name is Ankit.

💡 **Visual-Speech Alignment:** Ankit introduces himself as the broadcast transitions from the sponsor bumper to the stage camera and then to the slide-plus-speaker layout.

---

## [00:14 - 00:27] Scene #3: The rise of the agent workforce
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Title slide with Databricks branding, dark slate background, and speaker Ankit Mathur visible in a picture-in-picture box on the left alongside the event lower-third banner.
> * **On-Screen OCR:** databricks ; The rise of the agent workforce ; Ankit Mathur ; The Rise of the Agent Workforce: Rethinking Agent Infrastructure ; Ankit Mathur / Member of Technical Staff | databricks ; AI Engineer Code Summit | PRESENTED BY Google DeepMind

**🎙️ Spoken Transcript:**
* **[00:14]** I'm from Databricks. Uh, I work on AI infrastructure there. And today I'm going
* **[00:20]** to talk about, uh, the rise of the agent workforce and how we're building our agent infrastructure to support what we think is the next generation of agents.

💡 **Visual-Speech Alignment:** The title slide remains displayed while Ankit states his role on AI infrastructure at Databricks and introduces the talk's topic.

---

## [00:28 - 00:38] Scene #4: Blank Transition Slide
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Blank dark slate slide canvas while Ankit speaks in the left panel, setting up a broader perspective before revealing the chess analogy.
> * **On-Screen OCR:** The Rise of the Agent Workforce: Rethinking Agent Infrastructure ; Ankit Mathur / Member of Technical Staff | databricks

**🎙️ Spoken Transcript:**
* **[00:28]** I wanted to start by taking a step back and thinking about how we help computers become good at other things, uh, better even than humans. And one of the games I grew up playing

💡 **Visual-Speech Alignment:** The slide clears to a blank dark canvas as Ankit asks the audience to take a step back and introduces his childhood game analogy.

---

## [00:39 - 00:55] Scene #5: Chess Endgame Position
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** A single 8x8 dark-themed chessboard appears in the center of the slide showing an endgame position with white rook on a1, white king/pawn pieces on the e-file, black king on d8, and black rook on h8.
> * **On-Screen OCR:** The Rise of the Agent Workforce: Rethinking Agent Infrastructure

**🎙️ Spoken Transcript:**
* **[00:39]** a lot was chess. Uh, it's one of the great examples of something where computers became way better than humans a long time ago. But I think it's important to think about why that happened
* **[00:50]** and how we can apply those lessons today. One of the biggest, you know, to summarize at a high level, a lot of work went into it. The biggest thing that agents were able to do, that computers were able to do,

💡 **Visual-Speech Alignment:** The chessboard appears right as Ankit names chess as an example where computers surpassed humans.

---

## [00:56 - 01:59] Scene #6: Chess Decision Space Exploration (5% / 5% / 95%)
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** The single chessboard branches horizontally into three candidate moves (at 00:56), then expands downward into a multi-level search tree (at 00:59-01:02) with evaluated win probabilities labeled '5%', '5%', and '95%' beneath the top-level boards and sub-boards below.
> * **On-Screen OCR:** 5% ; 5% ; 95%
> * **Structured Reconstruction:**
>   flowchart TD
>     Root["Initial Chess Position"] --> M1["Candidate Move 1 (5%)"]
>     Root --> M2["Candidate Move 2 (5%)"]
>     Root --> M3["Candidate Move 3 (95%)"]
>     M1 --> M1a["Sub-branch 1A"]
>     M1 --> M1b["Sub-branch 1B"]
>     M2 --> M2a["Sub-branch 2A"]
>     M2 --> M2b["Sub-branch 2B"]
>     M3 --> M3a["Sub-branch 3A"]
>     M3 --> M3b["Sub-branch 3B"]
>     M1a --> L1["Leaf States"]
>     M1b --> L2["Leaf States"]
>     M2a --> L3["Leaf States"]
>     M2b --> L4["Leaf States"]
>     M3a --> L5["Leaf States"]
>     M3b --> L6["Leaf States"]

**🎙️ Spoken Transcript:**
* **[00:58]** was explore the space of decisions much more effectively than humans. For most complex problems, there's actually a bunch of different ways you can solve the problem.
* **[01:10]** And at each turn, you can kind of think of three more decisions that you can make. And really, it's the exploration of that space that all of us are engaged in. All of us who solve hard problems are engaged
* **[01:20]** in the search space for what's an amazing product, what's the right solution to this math problem, and etc., right? Uh, and I think we've seen some really exciting progress from the labs
* **[01:30]** like Anthropic, OpenAI, and Google, on solving problems that are well-formed. So, you know, if you think about chess, it can be modeled effectively. You can evaluate your position.
* **[01:41]** Uh, you can actually play, simulate it, you can try different moves and safely think about all the different alternatives. Similarly, with math problems, often the ones that agents
* **[01:50]** are really good at solving, you can actually verify if you got the result right. Uh, and how do we then take that mindset and apply it to the problems that we actually

💡 **Visual-Speech Alignment:** The three-way split at 00:56 and expanding tree at 01:00 directly illustrate 'at each turn, you can kind of think of three more decisions' and evaluating/simulating positions (5%, 5%, 95%).

---

## [02:00 - 03:03] Scene #7: Most people solving a problem think single threaded
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Progressive node-graph slide showing three evolutionary stages: 'Single threaded' (a single white dot at 02:00), 'Basic agents' (one branch splitting into 3 green nodes at 02:24), and 'Teams of agents' (multi-stage parallel fan-out into a dense column of green nodes at 02:52).
> * **On-Screen OCR:** databricks ; Most people solving a problem think single threaded ; Single threaded ; Basic agents ; Teams of agents
> * **Structured Reconstruction:**
>   flowchart LR
>     S["Single threaded"] --> B1["Basic agent 1"]
>     S --> B2["Basic agent 2"]
>     S --> B3["Basic agent 3"]
>     B1 --> T1["Team of agents 1..N"]
>     B2 --> T2["Team of agents 1..N"]
>     B3 --> T3["Team of agents 1..N"]

**🎙️ Spoken Transcript:**
* **[02:00]** we face day-to-day. I think let's—everyone here is an engineer, so let's take it to engineering for a bit. Uh I think, you know, if you take it to the pre-AI
* **[02:10]** days, uh most people think about solving a single problem, and they're kind of single-threaded on that problem for the time that they're writing code on it. Uh and, you know, as a company or a product,
* **[02:20]** if you wanted to solve more problems, you brought in more people. And the very basic version of agents just helps create leverage for that engineer. Now you can be single threaded
* **[02:30]** on three things at the same time and ultimately that helps you explore new product ideas, ship faster, iterate faster, and that's obviously very exciting. But it's not actually
* **[02:40]** close to what we needed to do to win at chess or any of these other problems. What we're seeing at the absolute frontier are these teams of agents that are able to make significant progress by
* **[02:50]** exploring the decision space more effectively. So how do we move towards that world where we actually have these teams of agents that are coherently attempting to solve problems?
* **[03:00]** It's actually quite complex, and we think it requires a little bit different type of infrastructure.

💡 **Visual-Speech Alignment:** The visual shifts from 1 node ('Single threaded') to 3 green nodes ('Basic agents') at 02:24 when Ankit mentions being 'single threaded on three things at the same time', and expands to the dense fan-out ('Teams of agents') at 02:52 as he discusses 'teams of agents'.

---

## [03:04 - 03:18] Scene #8: How do we give agents a realistic world to explore?
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Full-slide centered thesis question with 'a realistic world' highlighted in teal.
> * **On-Screen OCR:** How do we give agents a realistic world to explore?

**🎙️ Spoken Transcript:**
* **[03:04]** Specifically, I think an important question to ask is how do we give agents a realistic
* **[03:10]** world to explore? Because in other problems, we're able to help define that world very effectively. But even in software engineering, we actually really struggle to do that.

💡 **Visual-Speech Alignment:** Ankit reads the exact question displayed on the slide to frame the core infrastructure challenge.

---

## [03:19 - 04:13] Scene #9: Software factories demand a new model of validation
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** A Git-style branching diagram appears progressively: first 'Main' and 'My PR' branching off cleanly in green (03:32), then at 03:52 multiple rapid PRs merge into 'Main' while 'My PR' turns red to indicate it is immediately stale.
> * **On-Screen OCR:** databricks ; Software factories demand a new model of validation ; Main ; My PR
> * **Structured Reconstruction:**
>   flowchart LR
>     M0((Main)) --> M1(( ))
>     M0 --> PR0((My PR))
>     M1 --> M2(( )) --> M3(( )) --> M4(( )) --> M5(( )) --> M6((Main latest))
>     C1((PR 1)) --> M2
>     C2((PR 2)) --> M3
>     C3((PR 3)) --> M4
>     C4((PR 4)) --> M5
>     C5((PR 5)) --> M6
>     PR0 --> PR1((Stale PR))

**🎙️ Spoken Transcript:**
* **[03:19]** Like, just consider this movement towards software factories, right, where you're away from the agents and you're actually operating a bunch of agents that are working on a problem. How do
* **[03:30]** you validate that those agents are effective? Like, before, you had a branch, you had main, you branched your PR off of that. Maybe you have an agent working on that PR and
* **[03:40]** you have some reasonable assertion that you have some tests or something like that that help you guide your development. But
* **[03:50]** if you're actually merging tens of PRs a minute or even more, right? Like if you play out the future of factories of agents building code and software,
* **[04:00]** your PR is just out of date the moment you branched. The moment you started you're already out of date. And so it demands a different mindset of thinking of how do we verify these things? You actually
* **[04:10]** might want to move most of your verification to post merge.

💡 **Visual-Speech Alignment:** The transition of 'My PR' from green to red with five incoming merges onto 'Main' visually reinforces 'Your PR is just out of date the moment you branched'.

---

## [04:14 - 04:43] Scene #10: Don't test. Simulate.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Headline 'Don't test. Simulate.' with 'Simulate.' in red. Below, a green 'Production' timeline containing icons for code (</>), database, and filesystem branches upward at 04:36 into an orange/red 'Simulation' timeline with mirrored icons.
> * **On-Screen OCR:** databricks ; Don't test. Simulate. ; Production ; Simulation
> * **Structured Reconstruction:**
>   flowchart LR
>     P0["Production: Code / DB / Files"] --> P1(( )) --> P2(( ))
>     P1 --> S1["Simulation: Code / DB / Files"] --> S2(( ))

**🎙️ Spoken Transcript:**
* **[04:14]** And so that kind of brings me to this a little bit radical idea. I don't think we should try to write hundreds or thousands
* **[04:21]** of unit tests. Instead I want to explore this idea of simulating reality. Can I give my agent a faithful reproduction of what's actually there in the
* **[04:30]** real world in my production code, in my production agent? And let it work on that. And when you can do that, you can actually do that at scale. If you find
* **[04:40]** a way to simulate reality, then you can actually do that across lots of different explorations.

💡 **Visual-Speech Alignment:** As Ankit asks 'Can I give my agent a faithful reproduction of what's actually there in the real world', the 'Simulation' branch forks off from 'Production' with identical state icons.

---

## [04:44 - 05:36] Scene #11: Production data pipeline.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** A box labeled 'Production data pipeline' ('Tables · Compute · ...') sits on a green timeline with an 'Agent' node above it. At 04:57 the agent moves forward and displays '"The pipeline failed."', and at 05:15 a red 'Branch here' marker appears on the production timeline.
> * **On-Screen OCR:** databricks ; Production data pipeline. ; Agent ; Production data pipeline ; Tables · Compute · ... ; "The pipeline failed." ; Branch here
> * **Structured Reconstruction:**
>   flowchart LR
>     Pipeline["Production data pipeline (Tables, Compute, ...)"] --> T1(( )) --> B["Branch here"] --> T2(( )) --> T3(( ))
>     Agent["Agent"] --> Fail["The pipeline failed."]

**🎙️ Spoken Transcript:**
* **[04:44]** At Databricks one of the big things that people do on our platform is build data pipelines. We've
* **[04:50]** got tens of thousands of data pipelines on Databricks. Uh, and the biggest problem that happens with pipelines is that they break. Um, and in this era of agents,
* **[05:00]** what people want is they want to fix those broken pipelines with agents. Because these are serious business problems that are, you know, caused by a broken pipeline.
* **[05:10]** If a pipeline breaks, that business cannot operate that day. And so this becomes a major emergency. But like, how do you actually validate this with an agent? Do you trust it on
* **[05:20]** your production data pipeline? It's pretty risky because writes might not be idempotent, even reads might be extremely expensive and affect other use cases in production, right? Sometimes
* **[05:30]** it's not fully broken, it's just partially broken. One of the things we started doing was building on top of branchable infrastructure.

💡 **Visual-Speech Alignment:** The red 'Branch here' indicator appears at 05:15 while Ankit highlights the risk of running an unverified agent directly on a production data pipeline.

---

## [05:37 - 06:53] Scene #12: Branch the data platform.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** The red 'Branch here' point forks into two orange branches inside a 'BRANCHED DATA PLATFORM' container, each with 'Tables · Compute · ...'. At 05:52 the branches display 'Investigate upstream pipeline health' and 'Inspect recent pipeline code edits'. At 06:20 the top branch turns green with 'Propose upstream fix' while the bottom production line is labeled 'Live world continues'.
> * **On-Screen OCR:** databricks ; Branch the data platform. ; BRANCHED DATA PLATFORM ; Tables · Compute · ... ; Investigate upstream pipeline health ; Inspect recent pipeline code edits ; Propose upstream fix ; Production data pipeline ; Live world continues
> * **Structured Reconstruction:**
>   flowchart LR
>     Prod["Production data pipeline"] --> BranchPt((Branch here)) --> Live["Live world continues"]
>     BranchPt --> B1["Branch 1: Tables, Compute - Investigate upstream pipeline health"]
>     B1 --> Fix["Propose upstream fix"]
>     BranchPt --> B2["Branch 2: Tables, Compute - Inspect recent pipeline code edits"]

**🎙️ Spoken Transcript:**
* **[05:37]** And so what we did was we branched the entire
* **[05:40]** data platform. We branched the tables, the compute, the governance. And we gave the agents a place where they can actually play with the data platform
* **[05:50]** and explore different hypotheses. And these hypotheses can be ambitious, like, can I investigate if the upstream pipeline is healthy? Maybe I can do that by changing the pipeline code and
* **[06:00]** running it again. In any reasonable data platform, you wouldn't do that with an upstream pipeline unless you had a bunch of engineers take a look at it and make sure it was super safe. With our branched data
* **[06:10]** platform, you can actually do that now so it can investigate a bunch of different things. So we can investigate 10 ideas in parallel with our agents, actually get to a faithful conclusion about
* **[06:20]** whether it fixed the real data pipeline, and then make that assertion back either to a main agent or to a human. And what we saw before was happening was that people would
* **[06:30]** just like, LLMs would give us text back, some human would take a look at it and be like, okay, this might be an interesting theory. Then they would go apply that theory in some way and ultimately that became more
* **[06:40]** of this like AI assisted version of fixing the data pipeline. But really where we want to go is hands off, full auto for this kind of problem.
* **[06:51]** And we were struggling to do it without this branchable infrastructure.

💡 **Visual-Speech Alignment:** At 05:52 the two hypothesis labels ('Investigate upstream pipeline health' and 'Inspect recent pipeline code edits') appear right as Ankit gives the example of checking whether the upstream pipeline is healthy, and at 06:20 'Propose upstream fix' turns green as he describes returning a verified conclusion.

---

## [06:54 - 07:35] Scene #13: Built on Postgres-native agent platform
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Architecture overview starting with a 'NEON Lakebase' box (06:54), adding '+ databricks' with four core primitives ('Memory', 'Sandboxes', 'Filesystem', 'Agent Hosting') at 07:10, and concluding with a green banner underneath reading 'Everything branchable' at 07:28.
> * **On-Screen OCR:** Built on Postgres-native agent platform ; NEON ; Lakebase ; databricks ; Memory ; Sandboxes ; Filesystem ; Agent Hosting ; Everything branchable
> * **Structured Reconstruction:**
>   flowchart LR
>     subgraph Platform["Postgres-native agent platform (Everything branchable)"]
>       Neon["NEON Lakebase"]
>       subgraph DB["databricks"]
>         Mem["Memory"]
>         Sand["Sandboxes"]
>         FS["Filesystem"]
>         Host["Agent Hosting"]
>       end
>       Neon --- DB
>     end

**🎙️ Spoken Transcript:**
* **[06:54]** So how do we do it? I'm going to talk a little bit about that in this talk. Uh, we built this on top
* **[07:00]** of our Postgres-native agent platform which started with the Neon database, which is a branchable database that gives us a single place that we can actually use for our services and for our agents.
* **[07:11]** And then we added in a bunch of really core agent primitives that allow us to build sophisticated different types of agents. Uh and those are the ones that are probably familiar to all of you,
* **[07:20]** things like memory, things like sandboxes, file systems and ways to host those agents. And these low-level primitives we can build with them, but the key is that we made just all of them branchable.
* **[07:30]** So you can branch the entire reality of stuff that's built on this platform for ourselves.

💡 **Visual-Speech Alignment:** Each component on the slide reveals in sync with Ankit's explanation: Neon Lakebase first, then the four Databricks primitives (Memory, Sandboxes, Filesystem, Agent Hosting), followed by 'Everything branchable'.

---

## [07:36 - 08:23] Scene #14: Branch the conversation.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** A 'Conversation' box containing 'NEON History' branches at 07:48 into two isolated conversations: 'Conversation A' and 'Conversation B'. At 08:04 a green 'New reply' bar is appended exclusively inside 'Conversation A'.
> * **On-Screen OCR:** databricks ; Branch the conversation. ; Conversation ; NEON ; History ; A ; B ; New reply
> * **Structured Reconstruction:**
>   flowchart LR
>     Conv["Conversation (NEON History)"] --> A["Conversation A (+ New reply)"]
>     Conv --> B["Conversation B"]

**🎙️ Spoken Transcript:**
* **[07:36]** Uh so how do we actually do that? Well, let me walk it through like kind of case
* **[07:40]** by case. The first thing is just the database, right? And, you know, we can take an example of application services, but here I'm going to talk about just even storing the conversation state for an agent.
* **[07:51]** When you fork or branch an agent, you actually might want to inherit the history and you might even, if you have a team of agents, give access to a given member of that team to what the other
* **[08:00]** members of the team are doing. Uh and we found the database to be a convenient abstraction for this. Uh the key was that hey, like when a new reply comes in on branch A, it shouldn't necessarily
* **[08:10]** change anything about the other one. Uh and this is possible because Neon has a branched database. But then we actually found that agents need more than
* **[08:20]** just structured databases.

💡 **Visual-Speech Alignment:** At 08:04 the green 'New reply' bar appears inside branch A right as Ankit says 'when a new reply comes in on branch A, it shouldn't necessarily change anything about the other one'.

---

## [08:24 - 09:35] Scene #15: Memory is an unstructured database for agents
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Diagram showing 'Agents' connected to a 'Lakebase' container housing 'Conversations' (via 'Record' arrow) and 'Memories' (via 'Save' arrow). At 08:48 a dashed orange 'Dreaming (Distill · Consolidate)' process connects 'Conversations' and 'Memories', and at 09:20 a green 'Recall' arrow links 'Memories' back to 'Agents'.
> * **On-Screen OCR:** databricks ; Memory is an unstructured database for agents ; Agents ; Lakebase ; Record ; Save ; Recall ; Conversations ; Memories ; Dreaming ; Distill · Consolidate
> * **Structured Reconstruction:**
>   flowchart TB
>     Agents["Agents"] -->|Record| Conv["Conversations"]
>     Agents -->|Save| Mem["Memories"]
>     Mem -->|Recall| Agents
>     subgraph Lakebase
>       Conv <-->|"Dreaming (Distill & Consolidate)"| Mem
>     end

**🎙️ Spoken Transcript:**
* **[08:24]** Of course, they need structured databases, but they also like to write these things called memories. And memories are, you know, at a very high level, they compile down to an unstructured
* **[08:31]** database for agents. There are two ways that memories get generated. The first is just by synthesizing the context and the conversations that someone's already had with them. And the
* **[08:40]** second, by agents actually explicitly saving content to an unstructured place. The key thing here is that you actually want to consolidate and distill that information.
* **[08:50]** There's a ton of information coming in through there and if you just let it kind of go on its own, you have problems of staleness, you have conflicts in the information,
* **[09:00]** and all of those can be extremely damaging to teams. So we have this thing that basically dreams overnight. We use offline compute and it takes the conversations, a
* **[09:10]** different agent essentially highlights things that are conflicts, and consolidates the ad hoc notes that were written by various members of the team. And then all members
* **[09:20]** of the team can actually recall from that memory database. And you can use this in a bunch of different ways. We use this within our Slack agents but we also use this when we're launching
* **[09:30]** a parallel set of agents to investigate a deep issue. For example, in the data platform.

💡 **Visual-Speech Alignment:** The 'Dreaming (Distill · Consolidate)' box appears at 08:48 when Ankit introduces consolidation/distillation, and the 'Recall' arrow lights up at 09:20 when he explains team members recalling from the memory database.

---

## [09:36 - 10:39] Scene #16: Memory is an unstructured database for agents (Branching)
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Continuation slide showing an 'Agent' reading from 'Memory database' inside 'Lakebase' and emitting 'Propose a memory' (09:36). At 09:52, 'Memory database' branches into 'Memory database branch' containing the orange 'Proposed memory' document.
> * **On-Screen OCR:** databricks ; Memory is an unstructured database for agents ; Agent ; Propose a memory ; Lakebase ; Memory database ; Memory database branch ; Proposed memory
> * **Structured Reconstruction:**
>   flowchart LR
>     subgraph Lakebase
>       MD["Memory database"] --> MDB["Memory database branch (+ Proposed memory)"]
>     end
>     MD --> Agent["Agent"]
>     Agent -->|"Propose a memory"| MDB

**🎙️ Spoken Transcript:**
* **[09:36]** Now how does branching come into this? Well, some of the agents, like in many of the use
* **[09:40]** cases, they propose memories. And it's not clear whether those memories generalize to the actual broader set of agents or if that's a specific thing for just that agent. And so with the
* **[09:50]** branchable database for memory which is built on top of this Neon database, we can actually just propose that memory somewhere in there. And that branch can continue to iterate. And at some point,
* **[10:00]** we can find a way to merge it back in if it's necessary. We found this to be an important layer of flexibility because without the ability to completely branch the memory we found
* **[10:10]** it was very hard to maintain the memory for a team of agents. Especially as we increase parallelism, you can actually experience significantly reduced quality if all the agents are pursuing
* **[10:20]** different goals. I like to think a little bit of it as kind of similar to dynamic programming. Right, if you've explored a branch of exploration and then you have a different
* **[10:30]** agent that happens upon that same pathway, it's very damaging to always revisit that, but sometimes you want to. And so, the ability to propose a memory is extremely important to us.

💡 **Visual-Speech Alignment:** The transition from 'Propose a memory' into a dedicated 'Memory database branch' at 09:52 illustrates isolating unverified agent memories before merging.

---

## [10:40 - 11:11] Scene #17: Separate compute from storage.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** System diagram of Neon's decoupled architecture: initially showing 'Compute A' ('Postgres' with 'RAM + local NVMe') over 'Neon storage' ('Shared history'), then at 10:56 adding 'Compute B' ('Postgres' with 'RAM + local NVMe') and copy-on-write delta layers 'A writes' and 'B writes' above 'Shared history'.
> * **On-Screen OCR:** databricks ; Separate compute from storage. ; Compute A ; Compute B ; Postgres ; RAM + local NVMe ; Neon storage ; A writes ; B writes ; Shared history
> * **Structured Reconstruction:**
>   flowchart TB
>     subgraph CA["Compute A"]
>       PGA["Postgres (RAM + local NVMe)"]
>     end
>     subgraph CB["Compute B"]
>       PGB["Postgres (RAM + local NVMe)"]
>     end
>     subgraph NS["Neon storage"]
>       AW["A writes"]
>       BW["B writes"]
>       SH["Shared history"]
>       AW --> SH
>       BW --> SH
>     end
>     PGA --> AW
>     PGB --> BW

**🎙️ Spoken Transcript:**
* **[10:40]** How is all of this kind of branchable database possible? Well, the way that Neon does this is that it separates compute from storage. Compute for Postgres is running
* **[10:50]** in some separate place and then we actually have the shared history and the storage in a different layer. And what that lets us do is copy on write for branching.
* **[11:00]** So when we have a branched version of the database, you can actually have A's compute—A's writes separated from compute B. And that's the core layer of infrastructure that allows us to build these applications on top
* **[11:10]** of that database.

💡 **Visual-Speech Alignment:** At 10:56 'Compute B', 'A writes', and 'B writes' appear exactly as Ankit explains copy-on-write branching separating compute A's writes from compute B.

---

## [11:12 - 12:15] Scene #18: Branch local filesystem.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Diagram of a 'Sandbox' directory '/outage-123' containing 'notes.md' and 'plan.md' (11:12), branching at 11:44 into isolated sandboxes 'A' and 'B', and at 12:00 adding '+ findings.md' and highlighting 'notes.md' in branch 'A' only.
> * **On-Screen OCR:** databricks ; Branch local filesystem. ; Sandbox ; /outage-123 ; notes.md ; plan.md ; A ; B ; + findings.md
> * **Structured Reconstruction:**
>   flowchart LR
>     SB["Sandbox: /outage-123 (notes.md, plan.md)"] --> A["Branch A: /outage-123 (notes.md updated, plan.md, + findings.md)"]
>     SB --> B["Branch B: /outage-123 (notes.md, plan.md)"]

**🎙️ Spoken Transcript:**
* **[11:12]** But then we found, you know, obviously agents are far more than storage and branching storage wasn't enough.
* **[11:21]** We also found that as they were running in sandboxes, agents like to take notes on stuff and write down scripts and use those to actually iterate on various kinds of problems.
* **[11:30]** It's one of the most exciting things about agents that I've found that they're able to generalize this capability that's needed maybe for testing code and things like that
* **[11:40]** and solve other more broader general problems using that same construct. But then when you branch it, you actually need to give the future agent a similar context. We
* **[11:50]** found that when we started the branched agents without the same files that that agent had to begin with, it just wasn't as effective. So when you're investigating an outage, for example, with an agent,
* **[12:00]** you might have notes and plans, and a future branch of that agent might update those notes. It might find new things. But we don't want that to go back because we're actually exploring
* **[12:10]** 10 different pathways at the same time. Uh so building a branchable file system was extremely important and allowed us to build what we call a branchable sandbox.

💡 **Visual-Speech Alignment:** The appearance of '+ findings.md' and highlighted 'notes.md' in branch A at 12:00 directly illustrates 'a future branch of that agent might update those notes. It might find new things' without polluting branch B.

---

## [12:16 - 13:03] Scene #19: Branchable sandbox storage.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Storage architecture showing 'Compute A' ('Code' -> 'Local cache') connected via a bidirectional red 'Smart Sync' arrow to 'Filesystem A' inside 'Remote storage' (12:16). At 12:48 'Filesystem A' branches to 'Filesystem B', and at 12:52 'Compute B' ('Code' -> 'Local cache') connects to 'Filesystem B' via 'Attach'.
> * **On-Screen OCR:** databricks ; Branchable sandbox storage. ; Compute A ; Compute B ; Code ; Local cache ; Smart Sync ; Attach ; Remote storage ; Filesystem A ; Filesystem B
> * **Structured Reconstruction:**
>   flowchart TB
>     subgraph CA["Compute A"]
>       CodeA["Code"] <--> LCA["Local cache"]
>     end
>     subgraph CB["Compute B"]
>       CodeB["Code"] <--> LCB["Local cache"]
>     end
>     subgraph RS["Remote storage"]
>       FSA["Filesystem A"] --> FSB["Filesystem B"]
>     end
>     LCA <-->|Smart Sync| FSA
>     FSB -->|Attach| LCB

**🎙️ Spoken Transcript:**
* **[12:16]** Because then what we can
* **[12:20]** do is we can launch that sandbox compute—and that's a hard problem in and of itself, it's not one we're going to talk about today. But that compute can be attached to storage,
* **[12:30]** and critically, the agents actually really aggressively leverage files very often. Uh and so it can be very painful to make all your storage fully remote. Uh and so the really core piece
* **[12:40]** of what we've been building here is a syncing process between what we call a local cache and the remote cache. Uh and then what that allows us to do is as we're able to make progress
* **[12:51]** on that, when we want a branch, we can actually branch a second sandbox, use that similar file system, and it reduces our latency for branching while also keeping
* **[13:00]** performance of the regular agent reasonable.

💡 **Visual-Speech Alignment:** The 'Smart Sync' arrow corresponds to the local-to-remote cache synchronization explained at 12:40, and 'Filesystem B -> Attach -> Compute B' appears at 12:52 as Ankit describes branching a second sandbox with low latency.

---

## [13:04 - 13:39] Scene #20: Branch the whole working state.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Unified state diagram showing an 'Agent' container with three state tracks—'Conversation', 'Memory', and 'Storage'—branching simultaneously into two complete, independent copies 'A' and 'B'.
> * **On-Screen OCR:** databricks ; Branch the whole working state. ; Agent ; Conversation ; Memory ; Storage ; A ; B
> * **Structured Reconstruction:**
>   flowchart LR
>     Agent["Agent: Conversation, Memory, Storage"] --> A["Branch A: Conversation, Memory, Storage"]
>     Agent --> B["Branch B: Conversation, Memory, Storage"]

**🎙️ Spoken Transcript:**
* **[13:04]** So what this allows us to do at a high level is branch the entire working state.
* **[13:11]** And this gives us the platform layer to actually go do that. Now this isn't obviously sufficient, you're going to want to branch even more. If you're building on top of software, you want to find a way to branch
* **[13:20]** that too. And so this is along the lines of how we're thinking, right? Like the data platform was built on top of some of these things, but there's a lot more that we've been able to branch there as well.
* **[13:30]** Uh but we're really excited about this layer for just even building agents. And just to kind of separate a little bit even from software development, like another thing a lot of us are spending

💡 **Visual-Speech Alignment:** The diagram consolidates the three previously discussed primitives (Conversation, Memory, Storage) into a single atomic branch operation.

---

## [13:40 - 14:59] Scene #21: Example: Agentic Security
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Case study slide showing an 'Investigation workspace' ('Captured evidence') on a green timeline with an 'Agent' node above it. At 14:24 the prompt '"Why is there suddenly network traffic egressing to a new domain?"' appears, followed at 14:32 by the agent advancing and outputting '"I've assembled the incident timeline."'
> * **On-Screen OCR:** databricks ; Example: Agentic Security ; Agent ; Investigation workspace ; Captured evidence ; "Why is there suddenly network traffic egressing to a new domain?" ; "I've assembled the incident timeline."
> * **Structured Reconstruction:**
>   flowchart LR
>     IW["Investigation workspace (Captured evidence)"] --> T1(( )) --> T2(( )) --> T3(( ))
>     Agent["Agent: Why is there suddenly network traffic egressing to a new domain?"] --> Timeline["I've assembled the incident timeline."]

**🎙️ Spoken Transcript:**
* **[13:40]** a lot of time thinking about is security. I mean, just taking a step back, I think this is probably the single most important thing for any product that anyone sells
* **[13:50]** at this point, because trust is kind of the most important thing that we're selling when we work with other people. And uh with agents being the ones who generate the vulnerability,
* **[14:00]** it's kind of impossible to find a different solution than having agents be the ones who are monitoring for those exact vulnerabilities in your code. So you should
* **[14:10]** be thinking about how you can build an agent factory that's detecting security issues in your codebase. Um, and so this is something we're spending a lot of time on. So,
* **[14:20]** typically what happens in a security incident? Well, let's say you suspect something, an agent might be always looking for it: why is there this network traffic that's egressing all of a sudden from my control
* **[14:30]** plane? Well, I can assemble an incident timeline and that's obviously the first step in an investigation. But anyone who's been a part of a serious security investigation knows that time is
* **[14:40]** of the essence. It's a perfect problem for parallelism. And that's exactly what you do when a security incident happens, you bring everyone online so you can explore 10, 15, 20 different theories at once
* **[14:50]** because an hour earlier that you can detect the real issue, it is an hour that you're actually more safe. So, okay, what if we did that with a branchable agent?

💡 **Visual-Speech Alignment:** The on-screen alert quote at 14:24 and incident timeline message at 14:32 match Ankit's narration verbatim as he walks through the initial triage phase.

---

## [15:00 - 15:23] Scene #22: Two paths to investigate.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** The agent node forks into two white hypothesis paths (15:04): '"Did a recent deployment introduce a new integration?"' and '"Is a compromised identity accessing this data?"', while a red 'Branch here' marker highlights the fork point on the workspace timeline at 15:20.
> * **On-Screen OCR:** databricks ; Two paths to investigate. ; Agent ; Investigation workspace ; Captured evidence ; "Did a recent deployment introduce a new integration?" ; "Is a compromised identity accessing this data?" ; Branch here
> * **Structured Reconstruction:**
>   flowchart LR
>     IW["Investigation workspace"] --> BH((Branch here))
>     Agent["Agent"] --> P1["Did a recent deployment introduce a new integration?"]
>     Agent --> P2["Is a compromised identity accessing this data?"]

**🎙️ Spoken Transcript:**
* **[15:00]** Let's say there's two paths to investigate. Uh, so, you know, the agent has assembled the incident timeline, and now you can ask two questions. Hey, did a recent deployment
* **[15:10]** introduce some kind of new integration, like, maybe I can go look at the code? Or I can explore a totally different theory: is a compromised identity accessing this data? And the
* **[15:20]** core thing that we are able to do here is we branch that whole original agent that was starting the investigation.

💡 **Visual-Speech Alignment:** The two hypothesis questions appear at 15:04 as Ankit reads them aloud, followed by 'Branch here' at 15:20 as he explains branching the original investigation agent.

---

## [15:24 - 16:27] Scene #23: Branch the investigation.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** From the red 'BRANCH' point on the 'Investigation workspace' timeline, a red branch enters an 'ISOLATED COPY' dashed container holding 'Conversation, Memory, Storage' (15:24). At 15:40 the branch executes 'Trace credential use', and at 16:20 it reaches 'Linked access to egress' while the main line continues as 'Source workspace continues'.
> * **On-Screen OCR:** databricks ; Branch the investigation. ; Investigation workspace ; Captured evidence ; BRANCH ; ISOLATED COPY ; Trace credential use ; Conversation, Memory, Storage ; Linked access to egress ; Source workspace continues
> * **Structured Reconstruction:**
>   flowchart LR
>     IW["Investigation workspace (Captured evidence)"] --> BP((BRANCH)) --> SW["Source workspace continues"]
>     BP --> IC["ISOLATED COPY: Conversation, Memory, Storage"]
>     IC --> Trace["Trace credential use"] --> Link["Linked access to egress"]

**🎙️ Spoken Transcript:**
* **[15:24]** And then the new one is able to work in a completely isolated copy of
* **[15:30]** the world. And in some cases, when we're able to, we can even branch the actual service that we're investigating. Uh, and so when you have this isolated copy of conversation, memory and storage,
* **[15:40]** you can fully explore that security risk and let the agent loop on its own. And that's kind of the key thing here. The way that these agents are good is that they're able to
* **[15:50]** loop, verify, try new theories. I think Andrej Karpathy said it really well: they're far more tenacious than any human, probably in the history of
* **[16:00]** software. But we keep getting in the way by inserting ourselves as an approval layer. And so this is a solution that we think helps with that. Just take
* **[16:10]** away the consequences of making a mistake a little bit. Branch the entire state so that you're not actually, you know, worrying about that same risk.
* **[16:20]** And then we've been able to find this to actually come to a reasonable conclusion as well.

💡 **Visual-Speech Alignment:** The 'ISOLATED COPY' box with 'Conversation, Memory, Storage' tracks Ankit's explanation of letting the agent loop autonomously without human approval gates, culminating in 'Linked access to egress' at 16:20 as he mentions reaching a conclusion.

---

## [16:28 - 16:44] Scene #24: Your infrastructure needs to be branchable.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Closing takeaway slide with Databricks logo at top, large statement 'Your infrastructure needs to be branchable.' ('branchable.' in teal), and the NEON logo below splitting into three parallel green branches.
> * **On-Screen OCR:** databricks ; Your infrastructure needs to be branchable. ; NEON ; The Rise of the Agent Workforce: Rethinking Agent Infrastructure ; Ankit Mathur / Member of Technical Staff | databricks

**🎙️ Spoken Transcript:**
* **[16:28]** So what does this all add up to? For us, we think that
* **[16:30]** your infrastructure needs to be branchable and that's what we're building with Neon, with Databricks. Uh and we're super excited about that branchable future because we think that teams are going
* **[16:40]** to be the next generation of agents both for software and the way that we actually build products.

💡 **Visual-Speech Alignment:** Ankit delivers the closing summary while the slide reinforces the Neon + Databricks branchable infrastructure message.

---

## [16:45 - 16:47] Scene #25: Stage View - Closing
> **[SCREEN INTERPRETATION | Type: `SPEAKER_ONLY`]**
> * **Visual Summary:** Full-screen camera cut to Ankit Mathur on stage standing in front of the large projected Neon branching graphic as he concludes his talk.
> * **On-Screen OCR:** NEON

**🎙️ Spoken Transcript:**
* **[16:45]** Thank you.

💡 **Visual-Speech Alignment:** The broadcast cuts back to the full-frame stage shot as Ankit thanks the audience and exits.

---

## [16:48 - 17:04] Scene #26: AI Engineer Code Summit Outro
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Closing bumper card on black background displaying 'AI Engineer Code Summit' and 'HTTPS://AI.ENGINEER'.
> * **On-Screen OCR:** AI Engineer Code Summit ; HTTPS://AI.ENGINEER

**🎙️ Spoken Transcript:**
* **[17:00]** What was your favorite vacation?

💡 **Visual-Speech Alignment:** An ambient off-stage microphone pickup occurs at 17:00 over the static event outro card.

---
