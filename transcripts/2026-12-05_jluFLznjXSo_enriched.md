# Enriched Interleaved Transcript: UPDATED: The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran
**Channel:** AI Engineer | **YouTube URL:** https://www.youtube.com/watch?v=jluFLznjXSo
**Model:** `gemini-4-hydrogen` | **Processing Mode:** `agentic`

---

## [00:00 - 00:11] Scene #1: AI Engineer Code Summit — Title & Sponsor Cards
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Animated conference title card for AI Engineer Code Summit, transitioning to 'PRESENTED BY Google DeepMind' and a 'PLATINUM SPONSORS' card displaying six sponsor logos on a black background.
> * **On-Screen OCR:** AI Engineer Code Summit ; PRESENTED BY Google DeepMind ; PLATINUM SPONSORS ; aws ; Devin ; databricks ; exa ; FACTORY ; Sonar

**🎙️ Spoken Transcript:**

💡 **Visual-Speech Alignment:** Opening conference bumper plays silently before the speaker takes the stage.

---

## [00:11 - 00:49] Scene #2: Speaker Introduction at Podium
> **[SCREEN INTERPRETATION | Type: `SPEAKER_ONLY`]**
> * **Visual Summary:** George Fraser stands at the AI Engineer Code Summit podium with his laptop open in front of him against a dark blue curtain backdrop, speaking without slides displayed.
> * **On-Screen OCR:** AI Engineer Code Summit

**🎙️ Spoken Transcript:**
* **[00:13]** I'm going to talk to you about the data team. So Fivetran serves data teams. Fivetran and dbt Labs—if you're in the data world, you probably heard earlier this year that these two companies merged, a match made in heaven.
* **[00:23]** Now we can move your data and transform it, and we do it for thousands of companies. We've been doing it for over 10 years. This is almost the only job I've ever had—it's the only job after I was a scientist. So we've been doing this for a while.
* **[00:34]** But this, like many worlds, is in an era of rapid change. And it's an era of rapid change for us as vendors, but it is also an era of rapid change for engineers who work with data in any way, and for data teams in particular.

💡 **Visual-Speech Alignment:** Camera stays on the speaker at the podium as he introduces Fivetran, dbt Labs, and the theme of rapid change for data teams before bringing up his first slide.

---

## [00:49 - 01:13] Scene #3: The new job of the data team is providing context to AI
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Title slide in picture-in-picture layout showing George Fraser at the podium on the left, conference branding ('AI Engineer Code Summit', 'PRESENTED BY Google DeepMind', 'NOVEMBER 10, 2026 | Fighting Slop'), and Slide 01 on the right with a dark navy background, bold white title text, speaker bio, and headshot.
> * **On-Screen OCR:** The new job of the data team is providing context to AI ; George Fraser ; CEO, Fivetran + dbt Labs ; 01 ; AI Engineer Code Summit ; PRESENTED BY Google DeepMind ; NOVEMBER 10, 2026 | Fighting Slop

**🎙️ Spoken Transcript:**
* **[00:51]** AI agents are really good at writing SQL queries and making charts, and a lot of the activities of the data team are things that AIs can do.
* **[01:02]** But there is good news, which is that data teams have a new job, which is to connect that AI to context.

💡 **Visual-Speech Alignment:** The speaker states the core thesis of his talk ('connect that AI to context') directly matching the slide headline 'The new job of the data team is providing context to AI'.

---

## [01:13 - 02:38] Scene #4: Business intelligence is dead. Long live context!
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 02 with a light cream background, blue bold heading, a quote from a hypothetical Head of Sales on the left, and a browser-style chat UI illustration on the right.
> * **On-Screen OCR:** Business intelligence is dead. Long live context! ; "Give me your 3 best ideas for improving pipeline conversion." ; When your head of sales asks their AI assistant this question, can it give a good answer? ; 02

**🎙️ Spoken Transcript:**
* **[01:13]** So their old job was business intelligence, but business intelligence is dead. We have artifacts now instead of dashboards. Don't call them dashboards—they are artifacts.
* **[01:24]** But this is not just vacuous marketing speak. Something really has changed. A lot of the dashboard work that used to be done by humans really can and should be done by AIs now, and we should probably have more dashboards that are shorter lived because they're so fast to make now. But those dashboards need to give correct answers.
* **[01:48]** And not only do we need to build dashboards, but we want to connect autonomous AI agents to data. And those autonomous AI agents have questions as well that they need data-grounded answers to.
* **[02:02]** And so we have to ask: how do we make this possible? How do we make it so that your head of sales, when he goes into their AI assistant—Claude or ChatGPT or Slack—and asks, 'Give me your three best ideas for improving pipeline conversion'—people love asking very open-ended questions of AI agents—how do we make sure that it will actually give real, high-quality answers to these kinds of questions?
* **[02:30]** Well, in the last six months a pattern has started to emerge of how to do this well, and we've seen it in a bunch of different tech-forward companies.

💡 **Visual-Speech Alignment:** At 02:02–02:20, the speaker reads verbatim the prompt shown on the slide ('Give me your 3 best ideas for improving pipeline conversion') and gestures toward the chat assistant illustration.

---

## [02:38 - 03:46] Scene #5: Everyone is building data agents
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 03 featuring three engineering blog post screenshots on the left (Ramp, Stripe, DoorDash) and corresponding architectural summaries on the right.
> * **On-Screen OCR:** Everyone is building data agents ; ramp | Business blog — Meet Ramp Research: Our Agentic Data Analyst (September 18, 2025) ; Meet Stripe's Knowledge AI Platform ; Blog | Inside Vera, DoorDash's Data Agent ; Ramp Research: Business context from dbt, Looker and Snowflake ; Stripe Kai: Company tools and expertise, available where people work ; DoorDash Vera: Modeled data with business knowledge ; 03

**🎙️ Spoken Transcript:**
* **[02:39]** So here are some examples. Ramp, a company a lot of you probably know—they make corporate credit cards and tools connected to that—they have been out ahead in this area for a while. They started doing this last year. What they did is they made an agentic data analyst that is connected to their data, which they model with dbt and store in Snowflake. They made an agentic data analyst that connects to that data.
* **[03:13]** Stripe has done something similar. People like to give their analysts fun names—they call it Kai, and it's their knowledge AI agent. You know, I just realized that Kai is an acronym five seconds ago—I put that together. So Kai, similar to Ramp, connects to their data in Stripe's data platform.
* **[03:33]** DoorDash has one they call Vera, which again connects to modeled data. DoorDash is actually a big Fivetran customer—Fivetran and dbt. They replicate their data, they model it, and then they connect AI to that modeled data.

💡 **Visual-Speech Alignment:** The speaker walks down the three examples on the right ('Ramp Research', 'Stripe Kai', 'DoorDash Vera') while referencing the corresponding blog cards on the left.

---

## [03:46 - 04:34] Scene #6: Even the AI labs
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 04 with a dark background showcasing two engineering blog cards side by side: OpenAI's in-house data agent on the left and Anthropic's self-service data analytics post on the right, with summaries beneath each.
> * **On-Screen OCR:** Even the AI labs ; January 29, 2026 | Engineering — Inside OpenAI's in-house data agent ; How Anthropic enables self-service data analytics with Claude ; OpenAI: Warehouse queries enriched with company context ; Anthropic: Data foundations, shared definitions and skills ; 04

**🎙️ Spoken Transcript:**
* **[03:47]** And it's not just startups—the AI labs are doing the same thing. OpenAI and Anthropic, both longtime Fivetran customers since they set up their first data stack, have both built in-house data agents that connect to their data platforms.
* **[04:06]** And they've written about it on their blog, and I encourage you to go read about it as a way to learn about best practices. What all these have in common is that they are connecting their AIs to the same data stack that they built for serving business intelligence. So the same data stack that has been serving humans for years at these companies, they are using as the source of truth for AI agents who have questions about data.

💡 **Visual-Speech Alignment:** Speaker points to the OpenAI and Anthropic blog screenshots and encourages the audience to read them for best practices on connecting agents to existing warehouse foundations.

---

## [04:34 - 06:26] Scene #7: AI is a new consumer of the data stack
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Slide 05 displaying a left-to-right data flow diagram: 'Business systems' feeds into a blue 'Data warehouse or lakehouse' box, which splits out to two consumers on the right: 'Business intelligence' and 'AI agents', with a blue question at the bottom.
> * **On-Screen OCR:** AI is a new consumer of the data stack ; Business systems ; Data warehouse or lakehouse ; Business intelligence ; AI agents ; How do we help AI agents navigate the data warehouse? ; 05
> * **Structured Reconstruction:**
>   flowchart LR
>     BS[Business systems] --> DW[Data warehouse or lakehouse]
>     DW --> BI[Business intelligence]
>     DW --> AI[AI agents]

**🎙️ Spoken Transcript:**
* **[04:34]** It looks kind of like this. AI is, from this point of view, a new consumer of the data stack. You have all of your business systems, you replicate the data into a data warehouse or data lake, and you used to connect your business intelligence tools to that data warehouse—you still do for a little while longer—and now you connect your AI agents to that same data stack, and this turns out to work extremely well.
* **[05:01]** One of the funny things about AIs is they are so anthropomorphic—they act a lot like people. And so the very same things that make data work well for people make data work well for AIs. You have to take the data from all the business systems, you want to put it in one database so that you can do joins across systems, and you want to model that data in a way that is specific to your business.
* **[05:30]** And modeling is fundamentally an exercise of simplification. You're presenting a simplified view of what is probably some very messy and complicated data that lives in the systems of record. So all of the investments that you've been making to organize your data estate for humans for years are the exact same ones that you want to build on for AIs.
* **[05:48]** There are some new things you want to do. AIs can traverse domains that previously were difficult for people. The big one is unstructured data—you can actually do meaningful things with unstructured data with AI, because their ability to speed read is so extraordinary that they can actually go and read like a thousand transcripts of calls with customers who meet certain characteristics and things like that. So there's some new things that you need to do, but there's a lot of existing patterns that work well that you should build on when you want to connect AI to data.

💡 **Visual-Speech Alignment:** Speaker gestures from left to right across the diagram, tracing 'Business systems' into 'Data warehouse or lakehouse' and branching to 'Business intelligence' and 'AI agents'.

---

## [06:26 - 09:02] Scene #8: The anti-pattern: an MCP server for every app
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Slide 06 showing a hub-and-spoke anti-pattern diagram where a blue 'AI assistant' box connects directly via arrows to four separate app MCP boxes ('Salesforce MCP', 'Jira MCP', 'Slack MCP', 'Other app MCPs'), alongside three bullet points explaining why this fails.
> * **On-Screen OCR:** The anti-pattern: an MCP server for every app ; AI assistant ; Salesforce MCP ; Jira MCP ; Slack MCP ; Other app MCPs ; The data is messy ; The query "language" is terrible (SOQL, JQL, Slack Search) ; You can't join across sources ; 06
> * **Structured Reconstruction:**
>   flowchart LR
>     Assistant[AI assistant] --> SF[Salesforce MCP]
>     Assistant --> Jira[Jira MCP]
>     Assistant --> Slack[Slack MCP]
>     Assistant --> Other[Other app MCPs]

**🎙️ Spoken Transcript:**
* **[06:26]** Now, what you should not do—and what none of these companies that I just mentioned are doing—is the MCP web approach, where you connect your AI assistant via MCP connections to all of your different systems of record.
* **[06:41]** This is a little counterintuitive. You might ask, 'If I want to connect my AI agent to my Salesforce data, shouldn't I connect it to the Salesforce connector?' That sounds like a good idea. I agree. This does not work well.
* **[06:55]** And the reason it does not work well: think about a person. If you told an analyst, 'I want you to answer a question about what's happening in our business, and I want you to do it by just logging into all these different systems and clicking around,' they could do it, it would take them like a year, and they would make a lot of mistakes. It's a very error-prone process. Trying to answer questions about data through MCP tools is kind of like that.
* **[07:22]** You run into these problems: the data is very messy in these source systems. If you do not have a messy Salesforce, get the hell out of here—I am mad at you if you do not have a messy Salesforce. We have an especially messy Salesforce, though I would not claim to be the champion because that is a contest which has a champion. So the data is very messy. The data in the data warehouse has been cleaned up and organized according to the rules of your business—that's why we have data warehouses—but it is not that way in the systems of record.
* **[07:49]** Also, the query languages are terrible. If you ask questions about data to an agent and that agent is connected to these MCP servers, it's going to have to run SOQL queries, which is Salesforce's dumb dialect of SQL. It's going to have to run JQL queries, which is so dumb it's not even a dialect of SQL—if you know JQL, I'm sorry; I know JQL because I wrote our original Jira connector long ago. Or if you connect with the Slack MCP server, all you have is the search terms that you type in the Slack bar. That's your tool for searching through the data. Imagine trying to answer a data question with those query languages.
* **[08:25]** And you can't even do joins across sources, right? The data all lives in different systems. So even though it sounds like a good idea to use MCP to solve this problem of getting context for your AI agents, it's actually a terrible idea because it fails in practice.
* **[08:38]** MCP tools are still useful—they're useful for taking action, or for retrieving individual records that have just been updated. MCPs are federated, so they have no latency. So they have a role to play in this system, but they are not the way that you should gather context about the world and your business for your AI agents. You should build it on your data stack like all those companies I just mentioned do.

💡 **Visual-Speech Alignment:** The speaker walks through the three bullet points beneath 'AI assistant'—messy data, poor query languages ('SOQL, JQL, Slack Search'), and inability to join across sources—corresponding directly to the 'Salesforce MCP', 'Jira MCP', and 'Slack MCP' boxes.

---

## [09:02 - 11:06] Scene #9: Database-native AI at Fivetran
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Slide 07 illustrating Fivetran's internal architecture: three clients on the left ('Slack', 'Claude', 'Support agent') connect through a central blue 'MCP' box into a dark 'Data warehouse' container holding four blue boxes ('Structured data', 'Unstructured data', 'AGENTS schema', 'Embeddings + search indexes'). Below the warehouse, 'Looker' feeds 'Metadata' into 'AGENTS schema'.
> * **On-Screen OCR:** Database-native AI at Fivetran ; Conversational analytics and automated support use the same context. ; Slack ; Claude ; Support agent ; MCP ; Data warehouse ; Structured data ; Unstructured data ; AGENTS schema ; Embeddings + search indexes ; Metadata ; Looker ; 07
> * **Structured Reconstruction:**
>   flowchart LR
>     Slack[Slack] --> MCP[MCP]
>     Claude[Claude] --> MCP
>     Support[Support agent] --> MCP
>     MCP --> DW
>     subgraph DW[Data warehouse]
>       SD[Structured data]
>       UD[Unstructured data]
>       AS[AGENTS schema]
>       ESI[Embeddings + search indexes]
>     end
>     Looker[Looker] -->|Metadata| AS

**🎙️ Spoken Transcript:**
* **[09:02]** And this is how we do it at Fivetran—we've been doing it this way for a couple years. So this is a little diagram of how this actually looks at Fivetran.
* **[09:12]** We have several different clients that read the data. We have Slack—actually we have a data bot in Slack like a lot of those companies I mentioned earlier. We have Claude connected directly, so you can ask questions of Claude—I asked a question of Claude on the train on the way over here, and it's still working on it, I don't know the answer yet.
* **[09:34]** And you can connect autonomous agents to the same infrastructure. So at Fivetran, our autonomous support agent, which will answer some of your questions if you're a Fivetran user and you ask the right kind of question where the agent can be highly confident that it knows the right answer, will just go ahead and answer your question. And the way it does that is it connects to this very same data stack. The same data stack we originally built to serve BI now supports an autonomous support agent, and it works great.
* **[10:04]** They all connect through an MCP server, because MCP is at its bottom a protocol that you just use for connecting external tools of any kind. There's nothing good or bad about MCP, even though I just said don't rely on MCP servers in the previous slide—it's not actually MCP that's the problem there, it's the tools.
* **[10:21]** And they connect to our BigQuery data warehouse, which has inside of it a giant dbt model that has been gradually evolved over the last 10 years, that again is the same one that supports our BI tools.
* **[10:36]** There are a couple of problems you have to find solutions to in order to bring in the unstructured domain and in order to give the agent a map of the database. You do not just want to connect the agent to the database and then say, 'Go look around and see what you find.' You will not get good answers—we have tried it. You will get better answers than you did six months ago because they are getting better at that, but in general, that is not a good approach. You have to give it some kind of map of the database.

💡 **Visual-Speech Alignment:** Speaker maps each box on the slide to Fivetran's production stack: the three client boxes ('Slack', 'Claude', 'Support agent'), the single 'MCP' server bridge, and the BigQuery 'Data warehouse' containing modeled dbt tables plus unstructured data and metadata.

---

## [11:06 - 12:22] Scene #10: AGENTS schema
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Slide 08 showing a clean tree diagram on a cream background of the AGENTS schema: 'root' at the top pointing to 'dbt_tables', which branches down via dashed lines to 'dbt_columns' and 'dbt_joins'.
> * **On-Screen OCR:** AGENTS schema ; root ; dbt_tables ; dbt_columns ; dbt_joins
> * **Structured Reconstruction:**
>   flowchart TD
>     root[root] --> dbt_tables[dbt_tables]
>     dbt_tables -.-> dbt_columns[dbt_columns]
>     dbt_tables -.-> dbt_joins[dbt_joins]

**🎙️ Spoken Transcript:**
* **[11:06]** So the way that we recommend that you solve this—there are a lot of vendors that will sell you tools to give you some kind of context catalog to put in front of your database, and I am here to tell you that you do not need any of them.
* **[11:22]** Database metadata is a kind of data. Do you know where you could put that metadata about what's in your database? Also in your database. And this is our modest proposal for solving it—it has a website, it's a standard, it's the world's simplest standard, kind of like agents.md but for databases.
* **[11:42]** We suggest that a great way to solve this problem—the way that we solve this problem—is you make a special schema in your database called AGENTS. And then you put in a table called root, which literally has a column of markdown blobs that describe the rest of the tables in the AGENTS schema. And the rest of the tables are dependent—I'm going to show you a demo here where it looks like this, but the Fivetran production instance actually has a bunch of metadata from Looker in it, so the tables after the root table are a representation of the Looker model because that's the best source of metadata at Fivetran right now.

💡 **Visual-Speech Alignment:** Speaker explains the exact hierarchy shown on screen: starting at 'root' (markdown blobs describing metadata tables) and pointing down to 'dbt_tables', 'dbt_columns', and 'dbt_joins' (noting Fivetran internally mirrors Looker metadata there).

---

## [12:22 - 13:51] Scene #11: Agents and databases: Besties!
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 09 on a dark blue background featuring a cartoon illustration of an AI agent robot high-fiving a cylinder database icon, flanked by three complementary bullet points under 'Agents' on the left and three under 'Databases' on the right.
> * **On-Screen OCR:** Agents and databases: Besties! ; Agents ; Interprets open-ended questions ; Connects ideas across sources ; Explains findings in plain language ; Databases ; Stores facts over time ; Makes relationships explicit ; Runs repeatable calculations

**🎙️ Spoken Transcript:**
* **[12:22]** And this pattern works extremely well because agents and databases are just like this perfect combination—they have exactly the mirror image of each other's strengths and weaknesses.
* **[12:34]** So agents—they are kind of crazy if you're used to deterministic software—they can interpret open-ended questions, which is not really a thing that any other kind of software can do. They can actually exhibit some kind of comprehension of ideas, and they can explain answers back to you in plain language.
* **[12:55]** Those are amazing attributes; however, they cannot remember literally anything. They're like the guy in Memento who has to write notes for himself. I don't know if you ever saw that movie—if you haven't, great movie—it's kind of the one that made Christopher Nolan famous. There's probably some Christopher Nolan fan here who's like, 'That is not the one, there was this other movie before it.' So the agents can't remember anything, and they are very non-deterministic.
* **[13:21]** Databases are like the exact opposite. They only remember things—they can't do anything else. And so they represent this perfect marriage to agents. You can store the data about your business in there, and then you can also store, in a bunch of little tables in a special schema, a map of the rest of the database that acts as a guide for that agent. And you haven't even had to buy anything you didn't already have if you're a user of the modern data stack.

💡 **Visual-Speech Alignment:** Speaker contrasts the left column (agent strengths: open-ended interpretation, synthesis, plain-language explanation) with the right column (database strengths: persistent facts, explicit relationships, deterministic repeatable calculations).

---

## [13:51 - 13:55] Scene #12: AGENTS schema (transition back)
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Brief four-second view of Slide 08 ('AGENTS schema') as the speaker clicks backward two slides to return to the Fivetran architecture diagram.
> * **On-Screen OCR:** AGENTS schema ; root ; dbt_tables ; dbt_columns ; dbt_joins
> * **Structured Reconstruction:**
>   flowchart TD
>     root[root] --> dbt_tables[dbt_tables]
>     dbt_tables -.-> dbt_columns[dbt_columns]
>     dbt_tables -.-> dbt_joins[dbt_joins]

**🎙️ Spoken Transcript:**
* **[13:47]** So I'm going to show you a little demo of—oh, and one last thing about unstructured data, which I showed you in this previous slide.

💡 **Visual-Speech Alignment:** Speaker steps backward past Slide 08 to reach Slide 07 in order to discuss unstructured data and vector indexes.

---

## [13:55 - 14:44] Scene #13: Database-native AI at Fivetran (Unstructured data focus)
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Slide 07 revisited, showing the Data warehouse container with 'Unstructured data' and 'Embeddings + search indexes' on the right side of the warehouse diagram.
> * **On-Screen OCR:** Database-native AI at Fivetran ; Conversational analytics and automated support use the same context. ; Slack ; Claude ; Support agent ; MCP ; Data warehouse ; Structured data ; Unstructured data ; AGENTS schema ; Embeddings + search indexes ; Metadata ; Looker ; 07
> * **Structured Reconstruction:**
>   flowchart LR
>     Slack[Slack] --> MCP[MCP]
>     Claude[Claude] --> MCP
>     Support[Support agent] --> MCP
>     MCP --> DW
>     subgraph DW[Data warehouse]
>       SD[Structured data]
>       UD[Unstructured data]
>       AS[AGENTS schema]
>       ESI[Embeddings + search indexes]
>     end
>     Looker[Looker] -->|Metadata| AS

**🎙️ Spoken Transcript:**
* **[13:55]** The unstructured domain, which is kind of new in the world of analytics—usually we didn't really bother with unstructured data if we're just building dashboards because dashboards can't really do anything with unstructured data, but now agents can just read it.
* **[14:10]** You need a way to make that unstructured data searchable. And another thing that you do not need to buy is a separate vector database, because all of the major data platforms are now offering built-in vector indexes, and they also work great.
* **[14:26]** And it's really convenient to have everything in one database—a theme I will return to again and again. Even if there are other vector indexes that are slightly better, having it all in a single system where you can write hybrid queries is really helpful, as you will see. So use the vector indexes of the database.

💡 **Visual-Speech Alignment:** Speaker refers directly to the 'Unstructured data' and 'Embeddings + search indexes' boxes inside the 'Data warehouse' block on Slide 07.

---

## [14:44 - 16:14] Scene #14: DEMO: OpenF1
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** After briefly clicking forward through Slides 08 and 09 (14:44–14:46), Slide 10 ('DEMO: OpenF1') appears with a Formula 1 race background photo and two translucent glass boxes overlaying the cars: 'Structured data' (left) and 'Unstructured data' (right).
> * **On-Screen OCR:** DEMO: OpenF1 ; Structured data: Races, laps, telemetry ; Unstructured data: Rules and glossary, Press conferences

**🎙️ Spoken Transcript:**
* **[14:47]** So I'm going to give you a little demo of how we can actually put this together. And we need a use case—I'm not actually going to show you Fivetran's internal data, which is all very large and would take a long time to explain; I'd have to onboard you to the company first.
* **[15:02]** Instead, I'm going to give a demo of some data from F1. Hopefully there's some F1 fans in the audience who can ask questions. There we go—there's always a couple.
* **[15:15]** And the F1 dataset is really nice because, first of all, there's a great public data portal that has all of the F1 data. It's very detailed—it has even things like telemetry of where each car is at each moment in time. So it's a meaty structured dataset, but then it also has an unstructured domain: there's the rules of F1 and a glossary of all the terminology, which is on the F1 website, which we're also going to ingest to the database.
* **[15:44]** Fun fact: you can put unstructured text in SQL databases. Unless you are in 1975 and you're using Oracle from 1975, you can put giant blobs of text in databases—they are great at that now. Sometimes people seem to think that anytime you have a file or a long string of text you got to put it over in S3 or something. Not so—text columns work great. So we're going to put that unstructured data right in the same database. And we also have the transcripts of the press conferences. So it's a nice meaty dataset, but it's something everyone knows something about—everyone knows what cars are and what races are.

💡 **Visual-Speech Alignment:** Speaker introduces the two data domains depicted in the two glass overlay cards: structured telemetry/race data on the left and unstructured F1 rules, glossary, and press conference transcripts on the right.

---

## [16:14 - 18:30] Scene #15: The complete system, from API to agent
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** End-to-end architecture diagram across four columns ('Sources', 'Fivetran', 'dbt defines the data workflow', 'Experience'): OpenF1 APIs and Documents flow through Fivetran connectors into 'Source tables', which branch via dbt into 'Normalized models' -> 'AGENTS context' and 'Incremental passages' -> 'Embeddings + indexes'. On the right, 'F1 Analyst data agent' uses a 'System prompt' and connects to 'Evals: 100 questions', which feeds 'BigQuery eval results' inside the warehouse.
> * **On-Screen OCR:** The complete system, from API to agent ; Sources ; OpenF1 APIs: Races, laps, telemetry ; Documents: Rules, glossary, transcripts ; Fivetran ; OpenF1 connector ; Documents connector ; dbt defines the data workflow ; Source tables ; Normalized models ; AGENTS context ; Incremental passages ; Embeddings + indexes ; BigQuery eval results ; Experience ; F1 Analyst data agent ; System prompt ; Evals: 100 questions
> * **Structured Reconstruction:**
>   flowchart LR
>     subgraph Sources
>       API[OpenF1 APIs: Races, laps, telemetry]
>       Docs[Documents: Rules, glossary, transcripts]
>     end
>     subgraph Fivetran
>       OC[OpenF1 connector]
>       DC[Documents connector]
>     end
>     subgraph Warehouse[dbt defines the data workflow]
>       ST[Source tables]
>       NM[Normalized models]
>       AC[AGENTS context]
>       IP[Incremental passages]
>       EI[Embeddings + indexes]
>       BER[BigQuery eval results]
>     end
>     subgraph Experience
>       Agent[F1 Analyst data agent / System prompt]
>       Evals[Evals: 100 questions]
>     end
>     API --> OC --> ST
>     Docs --> DC --> ST
>     ST --> NM --> AC
>     ST --> IP --> EI
>     AC <--> Agent
>     EI <--> Agent
>     Agent --> Evals --> BER

**🎙️ Spoken Transcript:**
* **[16:14]** So our sources are there on the left: we have the OpenF1 API which has all the structured data, and we have the F1 website which has all of the unstructured domain and all the transcripts of all the post-match press conferences.
* **[16:36]** And then we're going to use Fivetran to write and run a couple of connectors that replicate all this data. So I—and by I, I mean my friend Codex—made two connectors using the Fivetran Connector SDK, which is a way to write the capture portion of a Fivetran connector that you can then run on the Fivetran platform. It reflects all the lessons that we've learned over the years about how to make great connectors in a nice Python API. And I recommend that you don't use it—I recommend that you just have your AI agent use it with our Connector SDK skill, and it will write you beautiful connectors to any data source you desire.
* **[17:14]** And that lands all the data in BigQuery in this demo—I used BigQuery—in a bunch of source tables. And then we use dbt to model that data. The data comes out of the API in a little bit of a funky format—APIs are often kind of funky—and so we have to normalize the data some to make it easy for the agent to navigate and understand.
* **[17:35]** And that's where we do our vectorization. So we just use a regular dbt model in the data warehouse to incrementally vectorize the unstructured domain so that we can search it.
* **[17:47]** And then we're going to use a Gemini agent just because it was convenient when I set this up to set it up in Google Cloud, but you could use anything—it could be your own agent, it could be Claude, it could be ChatGPT. None of these components are really proprietary; this is really just a pattern of how you put these things together. And the system prompt of that agent just says, 'Go look at agents.root and you'll find out everything else you need to know there.' So as the data in the database evolves, the agent is automatically going to pick up those changes because its system prompt is like one line.
* **[18:20]** And then we have a bunch of evals. All agentic systems need evals—they're the equivalent of performance benchmarks. These are just questions that have known correct answers, and they're used to make sure you don't break it after you build it in the first place.

💡 **Visual-Speech Alignment:** Speaker walks sequentially from left to right across the four columns of the diagram: 'Sources', 'Fivetran' connectors, the 'dbt defines the data workflow' BigQuery container, and 'Experience' ('F1 Analyst data agent' and 'Evals: 100 questions').

---

## [18:30 - 18:47] Scene #16: Connector: sync the OpenF1 API
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Code slide displaying Python excerpts from 'connectors/openf1/connector.py' showing an HTTP request to OpenF1 API, Fivetran SDK row upserts, and state checkpointing.
> * **On-Screen OCR:** Connector: sync the OpenF1 API ; connectors/openf1/connector.py (selected excerpts) ; Fetch API records. Upsert typed rows. Checkpoint progress.
> * **Structured Reconstruction:**
>   # OpenF1 API client
>   r = requests.get(
>       "https://api.openf1.org/v1/" + endpoint, params=params, timeout=180
>   )
>   r.raise_for_status()
>   rows = r.json()
>   
>   # Fivetran SDK ingestion
>   for raw in rows:
>       row = typed_row(endpoint, raw)
>       op.upsert(table=endpoint, data=row)
>   
>   state["completed"][token] = generation
>   op.checkpoint(state)

**🎙️ Spoken Transcript:**
* **[18:32]** So a quick whirlwind tour of what these pieces look like. This is a little snippet of the connector: it calls the APIs, it interprets the responses, it sticks the rows into the destination.

💡 **Visual-Speech Alignment:** Speaker summarizes the three sections shown in the Python excerpt: requests.get API call, op.upsert ingestion loop, and op.checkpoint state saving.

---

## [18:47 - 19:26] Scene #17: dbt: prepare passages for search
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Code slide displaying a Jinja-templated dbt SQL model ('models/documents/glossary_sections.sql') configured for incremental merge materialization, a post-hook to ensure the document index, and embedding generation.
> * **On-Screen OCR:** dbt: prepare passages for search ; models/documents/glossary_sections.sql ; Preserve passage boundaries. Embed new text. Merge by document and position.
> * **Structured Reconstruction:**
>   {{ config(materialized='incremental',
>             incremental_strategy='merge',
>             unique_key=['document_id', 'position'],
>             on_schema_change='append_new_columns',
>             full_refresh=false,
>             post_hook="{{ ensure_document_index() }}") }}
>   
>   select
>       document_id,
>       position,
>       text,
>       section,
>       _fivetran_synced,
>       [embedding_fn]('embed_text')(text) as embedding
>   from {{ source('documents', 'glossary_sections') }}
>   {% if is_incremental() %}
>   where _fivetran_synced > (
>       select coalesce(max(_fivetran_synced), timestamp('1970-01-01'))
>       from {{ this }}
>   )
>   {% endif %}

**🎙️ Spoken Transcript:**
* **[18:48]** This is an example of what a dbt model looks like. If you are not a dbt user, dbt models are basically just SQL queries with some little sort of pragmas in Jinja blocks that tell things like how to turn this into a data pipeline.
* **[19:07]** And you can see that what we're basically saying here is I want to vectorize the text of the F1 glossary into embeddings, and then another part of the dbt model says please create a vector index so that I can search this thing.

💡 **Visual-Speech Alignment:** Speaker points out the Jinja config block ('{{ config(...) }}'), the incremental embedding generation expression for the F1 glossary, and the 'post_hook="{{ ensure_document_index() }}"' line that ensures the vector index.

---

## [19:26 - 19:46] Scene #18: An eval: check a grounded racing answer
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Code slide showing a Python dictionary entry from 'evals/questions.py' defining a 10-choice structured evaluation question about Nico Hulkenberg's position gain at the 2025 British Grand Prix.
> * **On-Screen OCR:** An eval: check a grounded racing answer ; evals/questions.py ; Shuffle the choices, ask F1 Analyst, then check its returned letter.
> * **Structured Reconstruction:**
>       {
>           'id': '04_hulkenberg_gain',
>           'category': 'structured',
>           'question': (
>               'How many positions did Nico Hulkenberg gain from his '
>               'starting-grid position to his classified finish in the '
>               '2025 British Grand Prix?'
>           ),
>           'choices': [
>               '10', '11', '12', '13', '14',
>               '15', '16', '17', '18', '19',
>           ],
>           'answer': '16',
>       },

**🎙️ Spoken Transcript:**
* **[19:26]** And then the evals look like this: they're just a bunch of questions in a simple bit of Python code that runs in CI that have correct answers. I set it up as like 10 options and then one of them is correct. There's multiple ways people do evals, but this works well for this demonstration.

💡 **Visual-Speech Alignment:** Speaker explains the 10-option multiple-choice structure visible in 'choices' ('10' through '19') and the expected ground-truth 'answer': '16'.

---

## [19:46 - 20:42] Scene #19: SQL and hybrid search
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Code slide presenting a BigQuery SQL query that combines 'vector_search' (with 'ai.generate_embedding' and lexical search parameters) over 'f1.transcript_passages' with relational joins to 'f1.transcripts' and 'f1.meetings' filtered to 2025 post-race conferences.
> * **On-Screen OCR:** SQL and hybrid search ; 2025 post-race comments about tyre degradation
> * **Structured Reconstruction:**
>   select
>       m.meeting_name, t.title, t.source_url,
>       p.speaker_name, p.text
>   from vector_search(
>       table `f1.transcript_passages`, 'embedding',
>       query => ai.generate_embedding(
>           'tyre degradation',
>           connection_id => 'us.f1_document_embeddings',
>           endpoint => 'gemini-embedding-2').result,
>       lexical_search_columns => ['text'],
>       lexical_search_query_value => 'tyre degradation',
>       top_k => 100, distance_type => 'COSINE'
>   ) as p
>   join `f1.transcripts` as t
>     on p.base.document_id = t.document_id
>   join `f1.meetings` as m
>     on t.meeting_key = m.meeting_key
>   where t.conference_type = 'post-race'
>     and m.year = 2025
>   order by p.distance, t.document_id, p.base.position
>   limit 5;

**🎙️ Spoken Transcript:**
* **[19:47]** And then the agent is going to write queries that look like this. This is a fun example of a query because we're trying to find out what did people say about tire problems in 2025. It's hybrid—it has both structured and unstructured elements.
* **[20:03]** A lot of the questions that people ask and agents ask end up having one predicate that's like an unstructured search looking for content about a topic, and that's what you see higher up there in the vector_search function, which is just the BigQuery function for doing vector search—and all of the major data platforms have this now.
* **[20:20]** And then at the bottom it says, 'Okay, I want post-race transcripts and I want them from 2025.' So that's a structured predicate, and that's a very common pattern. One of the advantages of putting everything in one database is it's very easy to do stuff like this.

💡 **Visual-Speech Alignment:** Speaker points to the upper 'vector_search' block for unstructured semantic/lexical search on 'tyre degradation' and the lower 'where t.conference_type = "post-race" and m.year = 2025' clause for structured filtering.

---

## [20:42 - 21:30] Scene #20: The same system, seen as tables
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Entity-relationship diagram grouped into three columns: 'SOURCE' ('f1_openf1 + f1_documents'), 'NORMALIZED' ('f1'), and 'AGENTS' ('agents'). The AGENTS schema shows exact table schemas for 'dbt_tables', 'dbt_columns', and 'dbt_joins'.
> * **On-Screen OCR:** The same system, seen as tables ; SOURCE (f1_openf1 + f1_documents): drivers, laps, location, pit, position, race_control, session_result ; NORMALIZED (f1): session_entries, session_result, stints, intervals, team_radio, laps, car_data ; AGENTS (agents): dbt_tables (string table_name, string description, array primary_key, string row_filter), dbt_columns (string table_name, string column_name, string column_type, string description), dbt_joins (string join_name, string from_table, string to_table, string join_type, string sql_express...)
> * **Structured Reconstruction:**
>   erDiagram
>     SOURCE_drivers ||--o{ SOURCE_laps : ""
>     SOURCE_drivers ||--o{ SOURCE_location : ""
>     SOURCE_drivers ||--o{ SOURCE_pit : ""
>     SOURCE_drivers ||--o{ SOURCE_position : ""
>     SOURCE_drivers ||--o{ SOURCE_race_control : ""
>     SOURCE_drivers ||--o{ SOURCE_session_result : ""
>     NORMALIZED_session_entries ||--o{ NORMALIZED_session_result : ""
>     NORMALIZED_session_entries ||--o{ NORMALIZED_stints : ""
>     NORMALIZED_session_entries ||--o{ NORMALIZED_intervals : ""
>     NORMALIZED_session_entries ||--o{ NORMALIZED_team_radio : ""
>     NORMALIZED_session_entries ||--o{ NORMALIZED_laps : ""
>     NORMALIZED_session_entries ||--o{ NORMALIZED_car_data : ""
>     AGENTS_dbt_tables {
>       string table_name
>       string description
>       array primary_key
>       string row_filter
>     }
>     AGENTS_dbt_columns {
>       string table_name
>       string column_name
>       string column_type
>       string description
>     }
>     AGENTS_dbt_joins {
>       string join_name
>       string from_table
>       string to_table
>       string join_type
>       string sql_expression
>     }
>     AGENTS_dbt_tables ||--o{ AGENTS_dbt_columns : ""
>     AGENTS_dbt_tables ||--o{ AGENTS_dbt_joins : ""

**🎙️ Spoken Transcript:**
* **[20:42]** This is what it looks like as tables. The schemas are reasonably large, so this is kind of a zoomed-in view of pieces of the schemas. But basically, you've got a source schema—that's what comes out of the connectors. You've got a normalized schema—that's what dbt produces, that's the one that has the vectorization and indexes on it.
* **[21:01]** And then you have an AGENTS schema, which is just three tables in this example: it's just tables, joins, and columns—which is basically just descriptions of what's in the normalized tables that get described, descriptions of what's in the columns, and how to join these things together. If you tell the agent those three things, it will take you a long way. We're still experimenting with what is the best amount of information to give the agent in order to make this work well—it's still kind of an open question—but it doesn't take much.

💡 **Visual-Speech Alignment:** Speaker walks left to right across the three schema columns: 'SOURCE', 'NORMALIZED', and 'AGENTS' ('dbt_tables', 'dbt_columns', 'dbt_joins').

---

## [21:30 - 21:46] Scene #21: github.com/fivetran/f1-demo
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide showing the public GitHub repository link 'github.com/fivetran/f1-demo', the build effort '~5 hours of total human time', and a four-row technology stack table with vendor logos.
> * **On-Screen OCR:** github.com/fivetran/f1-demo ; ~5 hours of total human time ; Connectors | Fivetran ; Transformation | dbt ; Database | BigQuery ; Agent | Gemini Enterprise
> * **Structured Reconstruction:**
>   | Layer | Tool |
>   | --- | --- |
>   | Connectors | Fivetran |
>   | Transformation | dbt |
>   | Database | BigQuery |
>   | Agent | Gemini Enterprise |

**🎙️ Spoken Transcript:**
* **[21:30]** And I think I spent about five hours in total building this thing. I spent about two hours building it without really looking at it, then I gave the talk once, and then I went back and looked at the code and I was like, 'Oh man, this needs a little architecture,' and I spent about another three hours cleaning it up.

💡 **Visual-Speech Alignment:** Speaker cites the '~5 hours of total human time' figure displayed below the GitHub URL.

---

## [21:46 - 21:58] Scene #22: Let's ask some questions!
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Blue Keynote slide reading 'Let's ask some questions!' with a white 'link' button; at 21:50 the speaker exits full-screen slideshow mode into the macOS Keynote editor window to click the link.
> * **On-Screen OCR:** Let's ask some questions! ; link

**🎙️ Spoken Transcript:**
* **[21:48]** So let's ask some questions of our friend, the data agent here. Uh, where's my cursor?

💡 **Visual-Speech Alignment:** Speaker exits presentation mode to locate his cursor and open the live demo link in Chrome.

---

## [21:58 - 23:22] Scene #23: Gemini Enterprise — F1 Analyst Setup & Wi-Fi Recovery
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Speaker switches to Google Chrome ('Gemini Enterprise' at business.gemini.google) showing the 'F1 Analyst' agent. Clicking to open a new chat triggers a 'No internet' Chrome dinosaur screen (22:28–22:50); he connects via iPhone hotspot, encounters an initial 'HTTP Error 400' / 'Something went wrong' error, and types a live prompt into 'Ask F1 Analyst'.
> * **On-Screen OCR:** Gemini Enterprise ; F1 Analyst ; No internet — Press space to play ; Agent failed with error: ADK request failed: HTTP Error 400: Invalid request: content cannot be empty. ; Something went wrong while answering your question. Please try again later. ; who is the most improved driver this year?

**🎙️ Spoken Transcript:**
* **[22:00]** So this is what it looks like in Gemini. This is just Google Gemini's basic interface. Like I said, you could do this with any—whoops, come here. This is my little F1 Analyst agent. And why did it disappear? The curse of demos.
* **[22:34]** Oh, I'm not on the Wi-Fi. That's why. Slight problem. All right, we're going to use my iPhone as a hotspot here. Is there conference Wi-Fi here? What is it?
* **[23:01]** Oh, you know what? Oh, that's right there. Okay, cool. I think my phone might be getting the job done here. Yeah, yeah. For some reason Gemini has been giving me error messages today, but it is working. So let's say: 'who is the most improved driver this year?' All right.

💡 **Visual-Speech Alignment:** Speaker troubleshoots his laptop's dropped Wi-Fi connection (visible via Chrome's 'No internet' screen), tethers to his phone, and submits the live query.

---

## [23:22 - 24:03] Scene #24: F1 Analyst — Reasoning Trace & Metric Clarification
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Gemini Enterprise streams the 'F1 Analyst' thinking trace: 'Analyzing request', 'Content retrieved: Retrieved context from 30 tables', 'Determining the "Most Improved Driver"', and 'Running a query' to probe seasons. It then responds with four numbered definitions of 'most improved driver' and asks the user to pick one.
> * **On-Screen OCR:** F1 Analyst ; Analyzing request — Retrieving context for 30 tables ; Content retrieved — Retrieved context from 30 tables ; Determining the "Most Improved Driver" ; Running a query — Query execution completed ; "Most improved driver" can be measured in several ways across the dataset. Could you please clarify how you would like to evaluate improvement for the 2025 season? ; 1. Year-Over-Year Points Increase: Greatest increase in championship points earned from 2024 to 2025. ; 2. Year-Over-Year Championship Position Improvement: Largest jump in championship standings from 2024 to 2025. ; 3. Race Positions Gained (Grid vs. Finish): Most positions gained on track on average from starting grid to finishing position in 2025. ; 4. Average Finishing Position Improvement: Biggest improvement in average classified finishing position between 2024 and 2025.

**🎙️ Spoken Transcript:**
* **[23:27]** Let's see what it's got. So you can see the thinking trace of this thing. And the first thing it does—because this is what we told it to do—is it looks at the three tables in the AGENTS schema, and that tells it about the 30 tables in the normalized schema.
* **[23:43]** And then it's thinking about how to interpret that. It does a little reconnaissance query to understand what's in the database—that's what that was—which is a common thing for it to do. It'll often do these little queries to kind of probe and find out what's in there.
* **[23:58]** And let's say it wants us to clarify the question. Let's say it's race positions gained, all right?

💡 **Visual-Speech Alignment:** Speaker narrates the live collapsible thinking trace ('Retrieving context for 30 tables' and 'Running a query') and selects option 3 ('Race Positions Gained') in response to the agent's clarification prompt.

---

## [24:03 - 24:45] Scene #25: F1 Analyst — Multi-Join SQL Execution
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Speaker submits 'Race Positions Gained'. The agent expands a long thinking trace showing BigQuery SQL generation with multiple joins across 'f1.session_result', 'f1.starting_grid', 'f1.sessions', 'f1.meetings', and 'f1.drivers', executes the query, and begins streaming the narrative answer.
> * **On-Screen OCR:** Running a query ; FROM `f1.session_result` AS sr ; JOIN `f1.starting_grid` AS sg ; JOIN `f1.sessions` AS s ; JOIN `f1.meetings` AS m ; JOIN `f1.drivers` AS d ; Query execution completed ; Ambiguity Approach to Determining "Race Positions Gained (Grid vs. Finish)" for the 2025 Season ; Among regular drivers in the 2024 season, Lance Stroll (+3.50 average positions gained across 4 races) and Sergio Perez (+1.37 average across 14 races, with a season-high +11) led the field in net positions gained from their starting grid to final race finish.

**🎙️ Spoken Transcript:**
* **[24:09]** And it's thinking again, and it's going to write probably a more complicated query this time.
* **[24:22]** And there's our longer query—lots of joins in there. These look a lot like the queries that human analysts write. That's what happens when you have a big schema. And let's see.

💡 **Visual-Speech Alignment:** Speaker highlights the multi-join BigQuery SQL query visible inside the agent's 'Running a query' trace block before the result table renders.

---

## [24:45 - 25:22] Scene #26: F1 Analyst — Positions Gained Result Table & Chart
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Gemini Enterprise renders a 10-row BigQuery SQL result table ('query result for positions gained (2024)') and a horizontal bar chart below it ('Average Positions Gained (Grid vs. Finish)'). At 25:15, the speaker scrolls down to reveal 'Top Net Gainers' and 'Single-Race Overtakes' highlights.
> * **On-Screen OCR:** Here is the query result for positions gained (2024): ; driver_name | team_name | races | avg_positions_gained | total_positions_gained | total_points | avg_grid_pos ; 1: Lance STROLL | Aston Martin | 4 | 3.50 | 14 | 11.0 | 14.50 ; 2: Sergio PEREZ | Red Bull Racing | 14 | 1.36 | 19 | 152.0 | 10.50 ; Average Positions Gained (Grid vs. Finish) ; Top Net Gainers: Sergio Perez led all drivers in total positions gained (+19 over 14 races)...
> * **Structured Reconstruction:**
>   | # | driver_name | team_name | races | avg_positions_gained | total_positions_gained | total_points | avg_grid_pos |
>   | --- | --- | --- | --- | --- | --- | --- | --- |
>   | 1 | Lance STROLL | Aston Martin | 4 | 3.50 | 14 | 11.0 | 14.50 |
>   | 2 | Sergio PEREZ | Red Bull Racing | 14 | 1.36 | 19 | 152.0 | 10.50 |
>   | 3 | Esteban OCON | Alpine | 14 | 1.14 | 16 | 23.0 | 14.57 |
>   | 4 | Pierre GASLY | Alpine | 14 | 1.00 | 14 | 26.0 | 13.57 |
>   | 5 | Kevin MAGNUSSEN | Haas F1 Team | 13 | 1.00 | 13 | 16.0 | 13.85 |
>   | 6 | Zhou GUANYU | Kick Sauber | 14 | 0.86 | 12 | 4.0 | 17.36 |
>   | 7 | Nico HULKENBERG | Haas F1 Team | 14 | 0.64 | 9 | 41.0 | 10.86 |
>   | 8 | Valtteri BOTTAS | Kick Sauber | 14 | 0.64 | 9 | 0.0 | 16.43 |
>   | 9 | Alexander ALBON | Williams | 14 | 0.57 | 8 | 12.0 | 13.71 |
>   | 10 | Yuki TSUNODA | RB | 14 | 0.50 | 7 | 30.0 | 12.00 |

**🎙️ Spoken Transcript:**
* **[24:43]** There we go. So the most improved driver by this metric is Lance Stroll. I am not an F1 nerd, so I don't actually know a lot about F1—I chose this because it's such a good dataset.
* **[25:00]** [Audience member: He's like the worst driver.] Is he? But most improved, right? Like that often is the worst. It's like your fastest-growing product, right? Is always kind of a questionable endorsement, right? And that poor guy has gone way down.

💡 **Visual-Speech Alignment:** Speaker reads the top row ('Lance STROLL', avg_positions_gained 3.50, avg_grid_pos 14.50) from the rendered table and laughs with an audience member about why starting far back on the grid makes 'positions gained' favor struggling drivers.

---

## [25:22 - 25:42] Scene #27: Toughest corners — Saved Conversation
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Speaker clicks a previously saved chat ('Toughest corners') in the left sidebar. The main pane displays a Markdown table answering 'What are the toughest corners this season?' combining driver quotes from 2025/2026 press conference transcripts with clickable original transcript links.
> * **On-Screen OCR:** Toughest corners ; What are the toughest corners this season? ; Corner | Why It Is Challenging | Speaker | Original F1 Transcript URL ; Monaco (Turns 5 / 6...) | ... | Charles LECLERC | Monaco GP Transcript ; Montreal (Circuit Gilles-Villeneuve - Turn 8 & Turn 10) | Bumpy curbs trigger hard braking into the Turn 10 hairpin, while severe offline bumps at Turn 8 cause straight-line braking instability | Alex ALBON | Canadian GP Post-Qualifying ; Barcelona (Circuit de Barcelona-Catalunya - Turn 3) | Very intense load through the high-speed right-hander stresses front-left tires, leading to thermal loss and instability entering Turn 4 | Lewis HAMILTON | Spanish GP Transcript ; Corner Demands Under 2026 Regulations
> * **Structured Reconstruction:**
>   | Corner | Why It Is Challenging | Speaker | Original F1 Transcript URL |
>   | --- | --- | --- | --- |
>   | Monaco (Turns 5 / 6) | Slow-speed bumpy corners where drivers "grind at the limit" without run-off | Charles LECLERC | Monaco GP Transcript |
>   | Montreal (Circuit Gilles-Villeneuve - Turn 8 & Turn 10) | Bumpy curbs trigger hard braking into the Turn 10 hairpin, while severe offline bumps at Turn 8 cause straight-line braking instability | Alex ALBON | Canadian GP Post-Qualifying |
>   | Barcelona (Circuit de Barcelona-Catalunya - Turn 3) | Very intense load through the high-speed right-hander stresses front-left tires, leading to thermal loss and instability entering Turn 4 | Lewis HAMILTON | Spanish GP Transcript |

**🎙️ Spoken Transcript:**
* **[25:21]** And I've got zillions more examples of questions here I asked recently. So, you know, I asked it like, 'What are the toughest corners this season?' and it'll go and it'll look at the actual crash data and the press conference transcripts and say which are the hardest corners.

💡 **Visual-Speech Alignment:** Speaker opens the 'Toughest corners' thread from the history sidebar to demonstrate unstructured press conference retrieval with citations.

---

## [25:42 - 26:20] Scene #28: Handsomest F1 driver — Saved Conversation
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Speaker clicks the 'Handsomest F1 driver' chat in the left sidebar. The screen shows the initial prompt ('Who is the handsomest F1 driver?'), the agent's refusal noting the database only contains objective metrics, the user's follow-up ('c'mon there must be something in the press conferences.'), and the agent's answer quoting Lewis Hamilton describing Charles Leclerc in the 2025 Australian Grand Prix Thursday press conference alongside the underlying BigQuery result row.
> * **On-Screen OCR:** Handsomest F1 driver ; Who is the handsomest F1 driver? ; The database contains objective Formula 1 telemetry, race results, standings, and regulations, so there is no metric or ranking for "handsomest" driver. ; c'mon there must be something in the press conferences. ; While attractiveness isn't an official metric, in the 2025 Australian Grand Prix Thursday press conference, Lewis Hamilton praised his Ferrari teammate Charles Leclerc... ; "Beside me, great hair? No, I mean, he's a good looking lad, you know." — Lewis Hamilton ; Here is the query result for search press conferences:

**🎙️ Spoken Transcript:**
* **[25:42]** And I asked it who the handsomest F1 driver was—very important question. At first it refused to answer, which I think is AI safety run amok. And then I really had to push it, and it said Charles Leclerc, which we all know is the correct answer.
* **[26:02]** So you can see it has structured data, it has unstructured data. It's ultimately a very simple pattern, and as the AI models have gotten smarter, this pattern has worked better and better. This way of connecting AI to data works better the smarter the models get, because you're really putting them in charge rather than trying to hamstring them with some elaborate, over-engineered context assistant.

💡 **Visual-Speech Alignment:** Speaker points to the initial refusal message, the follow-up prompt nudging it to check press conferences, and the retrieved Lewis Hamilton quote about Charles Leclerc with its BigQuery source row.

---

## [26:20 - 26:47] Scene #29: Your data team should own your context
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Speaker switches back to Keynote (briefly passing the blue 'Let's ask some questions!' slide at 26:20–26:26) and lands on the final takeaway slide inside the Keynote editor window: white background with bold dark heading and three takeaway bullets.
> * **On-Screen OCR:** Your data team should own your context ; Use standard components: SQL, database, skills, MCP. ; Keep your definitions and logic in code. ; Don't get trapped in a walled garden.

**🎙️ Spoken Transcript:**
* **[26:30]** And my takeaway for you is that you should really think about this as a responsibility of your data team. The data team should own your context—the exact same skills that made them good at delivering analytics are going to make them good at delivering context.
* **[26:44]** And use standard components to do this—don't get locked in to anyone's walled garden. Agents and databases are really all you need; you can go a long way with that pattern. And keep your definitions in code, because then the agents can write the code for you.

💡 **Visual-Speech Alignment:** Speaker reads and elaborates on the three final takeaway bullets visible on the closing Keynote slide.

---

## [26:47 - 27:05] Scene #30: Closing Remarks at Podium
> **[SCREEN INTERPRETATION | Type: `SPEAKER_ONLY`]**
> * **Visual Summary:** Full-frame view of George Fraser at the podium wrapping up his talk, closing his laptop, and thanking the audience as applause begins.

**🎙️ Spoken Transcript:**
* **[26:56]** And that's it. And we're at time. Thank you very much.

💡 **Visual-Speech Alignment:** Camera cuts back to the speaker alone at the podium for his final sign-off.

---

## [27:05 - 27:21] Scene #31: AI Engineer Code Summit — Outro Card
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Closing conference title card on a black background displaying 'AI Engineer Code Summit' and the URL 'HTTPS://AI.ENGINEER' while audience applause fades.
> * **On-Screen OCR:** AI Engineer Code Summit ; HTTPS://AI.ENGINEER

**🎙️ Spoken Transcript:**

💡 **Visual-Speech Alignment:** Closing conference outro card concludes the video.

---
