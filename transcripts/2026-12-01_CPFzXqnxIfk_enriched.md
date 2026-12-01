# Enriched Interleaved Transcript: Scaling Enterprise AI: Platform Challenges Beyond MCP — Utkarsh Shrivastava, Netflix
**Channel:** AI Engineer | **YouTube URL:** https://www.youtube.com/watch?v=CPFzXqnxIfk
**Model:** `gemini-4-hydrogen` | **Processing Mode:** `agentic`

---

## [00:00 - 00:13] Scene #1: AI Engineer Code Summit
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Conference intro motion graphics showing the AI Engineer Code Summit logo, followed by 'Presented by Google DeepMind', a Platinum Sponsors bumper (AWS, Devin, Databricks, Exa, Factory, Sonar), and a brief fade-in of speaker Utkarsh Shrivastava adjusting his mic at the podium.
> * **On-Screen OCR:** AI Engineer Code Summit ; PRESENTED BY Google DeepMind ; PLATINUM SPONSORS: aws, Devin, databricks, exa, FACTORY, Sonar

**🎙️ Spoken Transcript:**

💡 **Visual-Speech Alignment:** Silent conference intro bumper transitioning to the speaker taking the stage at 00:12.

---

## [00:13 - 00:21] Scene #2: Scaling Enterprise AI: platform challenges beyond MCP
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Title slide on a cream background with the Netflix 'N' logo, speaker name, company, and conference event details. Speaker Utkarsh Shrivastava stands on the left in a picture-in-picture stage view.
> * **On-Screen OCR:** Scaling Enterprise AI: platform challenges beyond MCP ; N Utkarsh Shrivastava • Netflix • AI Engineer Code Summit 2026 ; NOVEMBER 10, 2026 | Fighting Slop

**🎙️ Spoken Transcript:**
* **[00:13]** Hi everyone. This is Utkarsh Shrivastava and today I will be talking about scaling Enterprise AI: platform challenges that go beyond MCP.

💡 **Visual-Speech Alignment:** The speaker introduces himself and reads the talk title displayed on the title slide.

---

## [00:21 - 00:55] Scene #3: What you will leave with
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Agenda slide listing three core takeaways in bullet points and a closing italic prompt at the bottom explaining why the topic matters.
> * **On-Screen OCR:** What you will leave with ; How to roll out an agentic suite to your company ; Three judges that settle the platform vs domain ownership ; Three things you can do next week ; Why care: the tools you add this year will start answering the same question differently.

**🎙️ Spoken Transcript:**
* **[00:21]** Right, so, what you will all be leaving with today. First, we will talk about how to roll out an agentic suite to your entire company. We did this with more than 10,000 employees. It's a very different experience building that at scale.
* **[00:38]** We will also talk about three judges that settle the platform versus domain ownership, and really try to tease out who should own what and how do we scale this across the company.
* **[00:51]** Last but not least, we leave with three things that you can do next week.

💡 **Visual-Speech Alignment:** Each spoken point maps sequentially to the three bullet points on screen.

---

## [00:55 - 02:24] Scene #4: So many tools. Which one do you pick?
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Three-circle Venn diagram centered on 'Enterprise'. Top-left circle ('Frontier labs') contains logos for OpenAI, Anthropic, Google, and xAI. Top-right circle ('Open-weight models with enterprise support') contains logos including Mistral and NVIDIA. Bottom circle ('Custom in-house tools') contains 'Code review bots, incident agents'.
> * **On-Screen OCR:** So many tools. Which one do you pick? ; Frontier labs ; Open-weight models with enterprise support ; Enterprise ; Code review bots, incident agents ; Custom in-house tools

**🎙️ Spoken Transcript:**
* **[00:56]** Right, so there are so many tools to pick from, what do you really choose? On one hand, you have Frontier Labs. We really started our journey very seriously towards building a GenAI-focused agentic suite when the Frontier Labs like Anthropic and OpenAI were coming up with their enterprise solutions, and by the week, there were newer solutions being added. Very recently Google spun off their enterprise Gemini offering, xAI also has something coming up. So on one hand we had Frontier Labs giving us an offering.
* **[01:30]** On the other hand, open-weight models were evolving throughout the year, and they also started adding enterprise support. And so the tricky part was while we are evaluating one set of suite, you always have these new and exciting players come in, and suddenly there were many models to choose from.
* **[01:55]** And lastly, because this has been going on for a while, each of our domain teams had their own code review bots, incident agents—they had their own mini agentic suite to do localized skills. So that was the ecosystem. It was messy to say the least, and we needed one solution to rule it all.
* **[02:13]** And the focus here, if you look at my Venn diagram closely right at the center, you will see the big word 'Enterprise'. And that's the focus of this talk.

💡 **Visual-Speech Alignment:** The speaker walks through the three circles of the Venn diagram—Frontier labs (left), Open-weight models (right), and Custom in-house tools (bottom)—before pointing directly to 'Enterprise' in the central overlap.

---

## [02:24 - 04:05] Scene #5: Company context is the key
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Iceberg analogy slide. On the left is a photograph of an iceberg showing a small peak above water and a massive submerged base. On the right, a dashed line separates 'Above the water' (The AI tool you adopt) from 'Below the surface: company context' (Agent harness, Enterprise skills and MCPs, Human in the loop).
> * **On-Screen OCR:** Company context is the key ; Above the water: The AI tool you adopt ; Below the surface: company context ; Agent harness ; Enterprise skills and MCPs ; Human in the loop ; Photo: AWeith, CC BY-SA 4.0, via Wikimedia Commons

**🎙️ Spoken Transcript:**
* **[02:24]** So, the company context is the key here. Taking this as an iceberg analogy, the AI tool that you adopt is only the tip of the iceberg. Now, it really doesn't matter which tool you are adopting because the technology around us is changing so quickly. By the time you sign your contract and you release, you will already have more features that they are offering as part of their suite. So that's how fast the world around us is changing.
* **[02:58]** What does matter most is below the surface that you see. It's agent harness, enterprise skills and MCPs, and human in the loop. Agent harness is your runtime execution environment, which also you can swap for another one of these open source or one of the frontier labs, but the enterprise skills and MCPs is where you really need to spend your time on.
* **[03:26]** So let's do a before and after scenario. Before AI, what used to happen? Your enterprise will have a database, you will have a backend, you will have a very nice UI on top of it, and it will have particular workflows which then you will give to your finance, marketing, legal—all of these domains, each domain has their own suite of applications. That world has very quickly transitioned.
* **[03:52]** And it has transitioned to the following: your database has an MCP offering above it, and your data can now be seamlessly connected. But what the Agentic Suite offers here—let's go to the next slide.

💡 **Visual-Speech Alignment:** From 02:24 to 03:25, the speaker explains the above-water tip vs. below-water layers shown in the iceberg visual; from 03:26 to 04:05, he verbally describes the before-and-after MCP transition while still on this slide before advancing.

---

## [04:05 - 05:05] Scene #6: Internal agentic suite: One experience, connects data across the teams.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Text slide explaining that unifying enterprise pillars into one agentic experience lowers integration friction but introduces tool-selection ambiguity.
> * **On-Screen OCR:** Internal agentic suite: One experience, connects data across the teams. ; Enterprise pillars can now connect information that used to live in separate systems. ; The same reach creates ambiguity. Every tool you add is another way for the agent to choose wrong.

**🎙️ Spoken Transcript:**
* **[04:05]** The internal Agentic Suite gives you one experience that connects data across the teams. And so while this is not something which could not have been done before, it really reduces the cost of adding multiple workstreams together, and that was a big win here.
* **[04:25]** So before we had disparate, disjoint systems which had very specific access to your data, and with the Agentic Suite all of that is now connected. And so it's only a matter of turning on that particular toggle and voila, you get access to much more information that you did not previously. And that leads to higher velocity and a lot of excitement.
* **[04:51]** But that also creates a lot of ambiguity, and that's what we noticed: every connector, every tool that you add is another way for the agent to choose wrong.

💡 **Visual-Speech Alignment:** The speaker concludes by reading the bolded thesis sentence at the bottom of the slide verbatim.

---

## [05:05 - 05:27] Scene #7: Rousey vs. Carano, May 19
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Case study intro slide showing the title 'Rousey vs. Carano, May 19', source citation 'Figure: Netflix, May 19, 2026.', and a promotional graphic on the right celebrating '17 MILLION Global Peak Viewership on Netflix'.
> * **On-Screen OCR:** Rousey vs. Carano, May 19 ; Figure: Netflix, May 19, 2026. ; ROUSEY vs CARANO ; 17 MILLION ; Global Peak Viewership on Netflix

**🎙️ Spoken Transcript:**
* **[05:05]** On May 19th, Netflix launched one of our premier live offerings with a Rousey versus Carano MMA fight. And it was a very, very successful event for us. So this was the same time when we were launching our internal suite, Netflix's internal agentic suite.

💡 **Visual-Speech Alignment:** Introduces the May 19 live event displayed on the slide as the concrete example for the remainder of the talk.

---

## [05:27 - 05:49] Scene #8: You: How many people watched the Rousey vs. Carano fight? (T1)
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Chat UI mockup showing a single user prompt in the top right and an agent response below it attributed to 'analytics-tools' returning '12.4M viewers.'
> * **On-Screen OCR:** You: How many people watched the Rousey vs. Carano fight? ; Agent • via analytics-tools: 12.4M viewers. ; Tool answers are illustrative.

**🎙️ Spoken Transcript:**
* **[05:27]** And so a user went into the suite and asked, how many people watched the Rousey versus Carano fight? At that time, let's call it T1, we had hooked up our analytics connector. And so the answer that we got from the tool was 12.4 million, which was very right at the time.

💡 **Visual-Speech Alignment:** Speaker describes the T1 state shown in the first chat exchange using analytics-tools.

---

## [05:49 - 06:09] Scene #9: You • a few weeks later: How many people watched the Rousey vs. Carano fight?
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Incremental chat UI update adding a second user prompt ('a few weeks later') asking the exact same question, and a new agent response via 'live-tools' returning 'Nearly 17M viewers.'
> * **On-Screen OCR:** You: How many people watched the Rousey vs. Carano fight? ; Agent • via analytics-tools: 12.4M viewers. ; You • a few weeks later: How many people watched the Rousey vs. Carano fight? ; Agent • via live-tools: Nearly 17M viewers. ; Tool answers are illustrative.

**🎙️ Spoken Transcript:**
* **[05:49]** After a few weeks, some other user went into the same tool again and asked, how many people watched the Rousey versus Carano fight? And this time the answer was nearly 17 million, from another connector that we added—this was the transactional connector that we added which gives the information around the live tools.

💡 **Visual-Speech Alignment:** Speaker links 'another connector' to the newly revealed 'via live-tools' card showing 'Nearly 17M viewers.'

---

## [06:09 - 06:20] Scene #10: Who is right?
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Adds a red question 'Who is right?' to the bottom-right corner next to the two conflicting chat answers (12.4M vs. Nearly 17M).
> * **On-Screen OCR:** Who is right?

**🎙️ Spoken Transcript:**
* **[06:09]** So who is right? Does anybody in the audience want to take a wild guess? Both—we are the ones who are so silly. I think you got it very right.

💡 **Visual-Speech Alignment:** Speaker poses the red 'Who is right?' prompt directly to the audience.

---

## [06:20 - 06:39] Scene #11: Both.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide with large heading 'Both.' explaining the semantic difference between the two data sources (card average vs. peak traffic).
> * **On-Screen OCR:** Both. ; Analytics meant the average across the card: 12.4M. ; Live meant the peak at the fight: nearly 17M.

**🎙️ Spoken Transcript:**
* **[06:20]** Both are correct. Because this is a classic OLAP versus OLTP debate where your analytics meant the average across the card was really 12.4 million, but the live was more or less catering to the peak traffic on the site.

💡 **Visual-Speech Alignment:** Clarifies the OLAP (analytics / card average) vs. OLTP (live / peak traffic) distinction shown in the two lines on screen.

---

## [06:39 - 06:57] Scene #12: The agent picked one: a silent choice.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide explaining why silent single-tool routing breaks user expectations even when the tool returns an accurate number.
> * **On-Screen OCR:** The agent picked one: a silent choice. ; The user never knew there was a second answer. Routing depends on the wording, the tool descriptions, what is in context, and which tools are in the catalog at that moment.

**🎙️ Spoken Transcript:**
* **[06:39]** So when you have one way to get it right, what would that be? In both cases, if you see, there was only one answer which the tool picked. And so if you were expecting the other answer, you would be very disappointed. But the tool was never wrong—it just was not the information you were looking for.

💡 **Visual-Speech Alignment:** Explains the silent failure mode summarized on the slide.

---

## [06:57 - 08:09] Scene #13: Three tool collisions to watch out for
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Numbered list detailing three root causes of tool collisions: semantic ambiguity, overlapping scope, and lack of clear ownership.
> * **On-Screen OCR:** Three tool collisions to watch out for ; 1 Same word, different meaning — "watched" = card average, or peak at the fight ; 2 Overlapping scope — two tools both claim the same question ; 3 Nobody owns it — when the answer is wrong, nobody fixes it. Trust erodes

**🎙️ Spoken Transcript:**
* **[06:57]** So there are specifically a few kinds of collisions, I'm calling three. First is: same word can have a lot of different meaning. When you say 'watched', it can mean card average, it can mean peak at the fight, it can mean some other information. Now this is very company-specific context. Your LLM cannot solve this for you. This is something which your business needs to come up with standard terms and solve.
* **[07:22]** The second is overlapping scope. Both tools can claim 'yes, we have the information' because they do. So, while you are figuring your routing strategy, where would you route?
* **[07:34]** And the third thing is nobody truly owns it. The MCPs have made it very cheap to make a lot of information accessible, but did we ever resolve the authorship, authority, or the ownership debate? No. And so, very early in our journey when we started enabling these things, the people were excited, they came to our tooling, and then they didn't get the answer they were looking for. And so the trust started eroding very quickly. And we learned it the hard way via a lot of escalations. And that's why I'm here to share our learnings with you.

💡 **Visual-Speech Alignment:** Speaker walks through items 1, 2, and 3 in order, connecting item 3 ('Trust erodes') to early internal escalations.

---

## [08:09 - 08:31] Scene #14: MCP solved connection. It did not solve disagreement.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** High-contrast statement slide contrasting MCP's capability (connecting tools, prompts, resources) with its gap (no overlap detection or resolution framework).
> * **On-Screen OCR:** MCP solved connection. ; It did not solve disagreement. ; MCP gives you tools, prompts, and resources. ; It has no way to detect or settle overlaps between them, and no standard framework does yet.

**🎙️ Spoken Transcript:**
* **[08:09]** So MCP did solve the connection, but did not solve the disagreement, as I mentioned before. We had no way to detect or settle overlaps and no standard framework existed. I'll say it once and I'll say it again towards the end of my slides: this is a hard problem to solve. There is no one magic wand which exists and nobody has truly solved it for the company.

💡 **Visual-Speech Alignment:** Reiterates the slide's core claim that no standard framework yet exists to settle tool overlaps.

---

## [08:31 - 09:15] Scene #15: Where our first boundaries broke
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide detailing three early failure patterns where domain boundaries broke down, plus an italic governance note at the bottom.
> * **On-Screen OCR:** Where our first boundaries broke ; One entity lived in several domains, and each was right. ; A question about one live record ("status of order 123?") looks like a report question ("orders last month?"). ; Wrapped third-party data: who answers for it? ; What needed agreement: when two domains disagree, a time-boxed group with one captain decides.

**🎙️ Spoken Transcript:**
* **[08:31]** So where did our first boundaries start to break? There was one entity which lived in several domains, and each was right, as you saw. Sometimes a question about one live record can exist; however, it can be answered from a reporting solution or your transactional systems.
* **[08:56]** Moreover, if you have worked with legacy companies or have had your system run for a number of years, you will see a lot of reporting happens via third party. And so those third-party tools have now offered MCPs and they have access to this information. That just makes it all the more confusing for the tool to pick the right one.

💡 **Visual-Speech Alignment:** Speaker covers the three bulleted failure modes (multi-domain entities, live record vs. reporting queries, and wrapped third-party MCPs).

---

## [09:15 - 10:14] Scene #16: Start by routing teams to their own MCP
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Three-step interim mitigation slide introducing RBAC-scoped MCP routing as a temporary measure before introducing the evaluation suite and three judges.
> * **On-Screen OCR:** Start by routing teams to their own MCP ; 1 Who you are picks the tool. — Context is the key: RBAC routes each team to the MCP server that has its context. ; 2 It fixes some collisions. — Each person sees fewer tools. Cross-team questions still collide. ; 3 We use it until we have a better fix. — Evidence, owners, and intuition handle the rest.

**🎙️ Spoken Transcript:**
* **[09:15]** So how do we solve it? Now, we are going to focus the next section on a series of steps which a workforce can take to start solving these things. First, start with implementing role-based access control. While the internal suite has given you a way to connect everything, do not start giving access to each other directly.
* **[09:42]** RBAC is a great middle way to start with so that you are still giving an agentic tool to your workforce and keeping some of these collisions away. It fixes some of that; however, it does not solve the underlying problem. So this is just the very first step—this is not our North Star. We use it until we have a better fix, and I will be next talking about the three judges and really the evaluation suite which can help answer some of these things.

💡 **Visual-Speech Alignment:** Maps points 1–3 on screen to RBAC scoping as a temporary bridge until the three judges (evidence, owners, intuition) are introduced.

---

## [10:14 - 11:41] Scene #17: Evaluations suite: Without them, you debug by waiting for complaints
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide outlining the lifecycle from early manual testing to production breaking points and reactive debugging without evaluations.
> * **On-Screen OCR:** Evaluations suite: Without them, you debug by waiting for complaints ; Early on: Manual testing, dogfooding, and intuition get you surprisingly far. ; Breaking point: In production and scaling, users say the agent feels worse after a change, and you can only guess and check. ; No evals: Debugging is reactive: wait for complaints, reproduce by hand, fix, and hope nothing else regressed. ; Without evals you cannot tell real regressions from noise, test changes against hundreds of scenarios before shipping, or measure improvement.

**🎙️ Spoken Transcript:**
* **[10:14]** So, introducing the evaluation suite. Now, this is not new for anyone of you. However, I do want to relay the importance of having an evaluation suite. So what happens if you don't have one? First, you're able to connect to the data and you're able to go quite far and everything works like a charm. And there's a lot of initial excitement because earlier your enterprise users would have to rely on data teams, go to them to build their dashboards, get access to that information. All of that is possible now via LLMs.
* **[10:49]** However, when you hit production, as you add more connectors and skills and plugins into your agentic suite, a lot of collision starts happening. And so it starts to feel that people are not getting what they are looking for, and I shared one such example.
* **[11:06]** And so, if you do not have an evaluation suite to begin with right through your journey, you run the risk of debugging in a very reactive way. So, you will receive an escalation and then you will start replicating the problem yourself, and you will have to go through each log to identify what routing behavior is happening. And it's going to take a really long time. If you don't solve it even in the next three months, the cost of debugging would get exponentially harder from that point onwards.

💡 **Visual-Speech Alignment:** Follows the three rows ('Early on', 'Breaking point', 'No evals') from initial excitement to reactive log-diving escalations.

---

## [11:41 - 13:03] Scene #18: CI runs the cases on every change
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide describing continuous integration practices for agent evals: triggers, multiple trials per task, and starting with 20–50 real failure cases.
> * **On-Screen OCR:** CI runs the cases on every change ; Triggers: A new connector, a changed tool description, a prompt change, or a model upgrade. ; Trials: Run each task several times, because agent behavior varies between runs. ; Start: 20 to 50 cases drawn from real failures is enough to begin.

**🎙️ Spoken Transcript:**
* **[11:41]** The other big tool is CI checks. Again, continuous integration is something which has been in the software industry for a while. However, we have to now more than ever really rely on CI. And this reliance is with the domain teams. Before you add any skill or any plugin or any connector, with each commit, you need to start running the entire regression suite. And that prevents you from introducing collisions into the internal suite.
* **[12:20]** Running with each commit is one way. The other way to do that is when a user changes models—that can also run the risk of getting a different answer altogether. And I'm sharing all of our learnings; we've hit every single one of them pretty much. And so while your regression suite test is passing with one particular model, let's say Opus 4.5, it might give a very different answer with a different model. And so, regression suite needs to cover all of your model offerings.
* **[12:50]** And then finally, you start with a solid 20 to 50 use cases curated by the failure scenarios that you are already experiencing in your systems today. That can be a good starting point and then eventually build on top of it.

💡 **Visual-Speech Alignment:** Speaker aligns 'Triggers' with new connectors and model upgrades, and 'Start' with curating 20 to 50 real failure scenarios.

---

## [13:03 - 13:34] Scene #19: Judge 1 of 3: Owners — What tool owners actually see
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Mockup of an automated GitHub/CI pull request comment posted by 'catalog-ci' on the 'add live_peak_audience' PR, flagging an 'overlaps with existing tool' warning and tagging both owning teams.
> * **On-Screen OCR:** Judge 1 of 3: Owners ; What tool owners actually see ; catalog-ci commented on add live_peak_audience ; overlaps with existing tool ; "How many people watched the Rousey vs. Carano fight?" ; analytics.card_average_audience  12.4M average across the card. ; live.peak_audience  Nearly 17M peak at the fight. ; Likely cause: "watched" means two different things. @analytics @live ; Often this is how a data-owning team first learns that someone else built on its data.
> * **Structured Reconstruction:**
>   catalog-ci commented on add live_peak_audience
>   [overlaps with existing tool]
>   
>   "How many people watched the Rousey vs. Carano fight?"
>   
>   analytics.card_average_audience  12.4M average across the card.
>   live.peak_audience               Nearly 17M peak at the fight.
>   
>   Likely cause: "watched" means two different things. @analytics @live

**🎙️ Spoken Transcript:**
* **[13:03]** So that's Judge number one, where if you truly run your eval suite and the check fails, it sends an alert to the team which owns the data. And this is for the first time that they learn that even though we claim ownership of this tool, there's another team out there which is also claiming ownership of the tool. All of these problems already existed, they were just never caught, and your internal suite is now finally allowing all of these things to be exposed.

💡 **Visual-Speech Alignment:** The speaker describes the CI failure notification shown in the catalog-ci comment box, highlighting how @analytics and @live discover overlapping claims on the same metric.

---

## [13:34 - 14:31] Scene #20: Judge 2 of 3: Evidence — Evidence decides facts, not recency bias
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide introducing the second judge ('Evidence'), contrasting good disambiguation behavior against bad silent-confidence behavior.
> * **On-Screen OCR:** Judge 2 of 3: Evidence ; Evidence decides facts, not recency bias ; A real question: "How many people watched the Rousey vs. Carano fight?" ; Why it's tricky: two answers are both true. ; Good behavior: ask which one, or give both and say so. ; Bad behavior: one confident answer, with no label.

**🎙️ Spoken Transcript:**
* **[13:34]** The second judge is evidence: evidence decides facts, not the recency bias. So what does it mean? Going back to my example of how many people watched the Rousey versus Carano fight, you had one tool give one answer and the other tool give another answer. If you don't settle the debate, which connector will the internal suite pick? Sometimes it is because of recency—a newer tool got added, it gets picked, it has advertised information better than others and so that tool is picked. Sometimes the internal suite favors a more tenured approach, that this tool has been with us for a while and so we would rather pick the original which has always been with us. But regardless, the bad behavior is one confident answer, because the right thing to do is you label both.

💡 **Visual-Speech Alignment:** Speaker contrasts recency/tenure routing bias with the slide's 'Good behavior' vs. 'Bad behavior' criteria.

---

## [14:31 - 14:40] Scene #21: When context can't decide, say both.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Chat UI example showing the agent properly disambiguating both meanings of 'watched' with explicit source labels, accompanied by a callout stating this is a fallback, not a rule.
> * **On-Screen OCR:** When context can't decide, say both. ; You: How many people watched the Rousey vs. Carano fight? ; Agent: It depends what you mean by "watched": ; Card average: 12.4M (analytics). ; Peak at the fight: nearly 17M (live). ; A fallback, not a rule. The label is what makes it safe.

**🎙️ Spoken Transcript:**
* **[14:31]** So, in this case, the right thing to do would be show both card average and peak at the fight. This is a fallback, not a rule.

💡 **Visual-Speech Alignment:** Reads the labeled agent output and the callout box on the right verbatim.

---

## [14:40 - 15:42] Scene #22: Judge 3 of 3: Intuition — Intuition: defaults, not rules
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide detailing the third judge ('Intuition') across three factors: user identity/role, most likely meaning, and interactive vs. long-running doubt handling.
> * **On-Screen OCR:** Judge 3 of 3: Intuition ; Intuition: defaults, not rules ; 1 Who is asking — Role, earlier turns, memory. A business planner likely means the card average. ; 2 The most likely meaning — Most people hear "how many watched" as the average across the event. ; 3 How the platform handles doubt — An interactive agent can ask. A long-running agent should pick, state its assumption, and keep going.

**🎙️ Spoken Transcript:**
* **[14:40]** And then finally, the third judge is intuition. Who is asking at the company really has the key. So, let's take an example: if I'm an engineer working on adding on-call support to support my live traffic, I would want to know peak traffic. But if I'm a business user who would want to know how many people watched, I can very well plan the next set of live events for my company. So, very different examples and this is where context on who's asking is really helpful.
* **[15:14]** Then of course you have the usuals like what is the most likely meaning and how the platform handles that. In this case an interactive agent can simply ask, 'what did you really mean?' and you have seen those prompts. But a long-running agent, especially for a multi-turn event, should just pick one, state its assumption, and continue building. I'm absolutely sure you have all seen that in coding agents, how quickly it runs through that.

💡 **Visual-Speech Alignment:** Maps points 1, 2, and 3 on screen to role-based examples (on-call engineer vs. business planner) and interactive vs. autonomous coding-agent behavior.

---

## [15:42 - 16:38] Scene #23: Two judges run before you ship. One runs live.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Summary comparison table contrasting Evidence, Owners, and Intuition across execution timing, ownership (platform vs. domain vs. agent), and outputs.
> * **On-Screen OCR:** Two judges run before you ship. One runs live. ; Columns: Judge | When it runs | Who owns it | What it produces ; Evidence | Before you ship; the results guide live routing | Platform: the harness. Domain teams: the cases | Eval cases and a conflict report ; Owners | Before you ship, when CI flags an overlap | Teams that own the data | A decision on what the word means ; Intuition | Live, on every question | The agent | Ask, assume and say so, or label both ; Evidence and owners keep collisions out of the catalog. Intuition handles the ones that still get through.
> * **Structured Reconstruction:**
>   | Judge | When it runs | Who owns it | What it produces |
>   | --- | --- | --- | --- |
>   | Evidence | Before you ship; the results guide live routing | Platform: the harness. Domain teams: the cases | Eval cases and a conflict report |
>   | Owners | Before you ship, when CI flags an overlap | Teams that own the data | A decision on what the word means |
>   | Intuition | Live, on every question | The agent | Ask, assume and say so, or label both |

**🎙️ Spoken Transcript:**
* **[15:42]** So, just to summarize here, the evidence and the owners are the two judges that run before you ship. And intuition is live when you run your internal suite—it bakes into the context and the intuition. The regression tests are owned by domain teams; however, a platform is truly responsible for the harness and providing a thin layer of test cases which otherwise cannot be captured by a domain.
* **[16:12]** So, for example, if you take finance and talent—two different domains altogether—but there is financially relevant talent data, then who really owns this? In this case, the answer is neither, or maybe both. And maybe this debate is never settled to begin with. And so the platform has the additional burden of figuring out these edge cases which fail and then running it across your evals.

💡 **Visual-Speech Alignment:** Walks across the table columns ('When it runs', 'Who owns it') and elaborates on cross-domain edge cases requiring platform-owned harness tests.

---

## [16:38 - 17:57] Scene #24: Stakes decide how hard you look
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Risk-tier matrix categorizing agent actions into Read, Reversible write, and Irreversible (highlighted in red: 'stop and ask a human').
> * **On-Screen OCR:** Stakes decide how hard you look ; Read: answer, label each meaning — e.g. "How many watched?" A wrong number can be corrected. ; Reversible write: one clear owner, logged — e.g. update a dashboard tile. The owner can roll it back. ; Irreversible: stop and ask a human — e.g. email the number to execs or put it in an earnings deck.

**🎙️ Spoken Transcript:**
* **[16:38]** This gets even trickier when the stakes are high. So, if it's only a read operation, you can answer 'how many watched', you give a number, fine. If it's wrong, even though a little bit of trust is eroded, you can learn and correct it. The stakes are not as high.
* **[16:54]** For reversible writes, the stakes are higher than read. For example, if you're updating a dashboard: you run a query and then you issue a command to update the dashboard, which is visible by all. You still have the chance to revert it back. And this is where observability is the key. We need state-of-the-art observability and reliability practices so that you can focus on the trail of the data and really trace it back and roll back if possible.
* **[17:24]** The stakes are high, but not as high as irreversible. So what's an irreversible use case? I issue a bunch of commands and then the email goes out to the company. Yeah, that's pretty irreversible, especially if your execs are involved—you don't want to be in that situation. Or worse, you're putting an earnings deck together and it updates some numbers and then the next thing you know is you want to go to Wall Street to share your numbers. You definitely don't want to be in this situation. So, just wanted to highlight how important evals are, and merely enabling it via MCPs is not enough.

💡 **Visual-Speech Alignment:** Progresses down the three risk tiers on the slide (Read -> Reversible write -> Irreversible), citing the exact on-screen examples.

---

## [17:57 - 18:45] Scene #25: How we will know if the three judges are working
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Success metrics slide listing four observable indicators that the three-judge framework is functioning properly.
> * **On-Screen OCR:** How we will know if the three judges are working ; 1 Fewer hard conflicts — A new connector should not take questions that belong to an existing one. ; 2 The right tool, more often — Routing accuracy on the benchmark, re-run on every change. ; 3 Fewer fallbacks and retries — The agent should stop bouncing between tools to find an answer. ; 4 Conflicts fixed faster — They should arrive as tickets with owners, not Slack escalations.

**🎙️ Spoken Transcript:**
* **[17:57]** How will we know if the three judges are working? It's pretty straightforward. We have fewer hard conflicts: a new connector should not take questions that belong to an existing one; in an ideal way when it does, the evals check should fail as a result.
* **[18:13]** Your routing, which is owned by the platform org, implements routing accuracy on the benchmark and then reruns on every change.
* **[18:22]** Your internal suite has to have fewer fallbacks and retries ideally, and that's a very easy way to measure how often you are getting your accuracy right—it should build over time.
* **[18:35]** And finally, conflicts fixing is easier where you raise a ticket and each conflict does not become an escalation which then you have to go back and figure out the hard way.

💡 **Visual-Speech Alignment:** Covers all four numbered success criteria in sequence.

---

## [18:45 - 20:16] Scene #26: Still open
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide listing four unresolved organizational and technical challenges around authority, eval coverage, connector deprecation, and coordination cost.
> * **On-Screen OCR:** Still open ; Who owns the authoritative entity? ; What did users mean? Evals cover only what we tested. ; How do we retire a connector others depend on? ; When is sharing worth its coordination cost?

**🎙️ Spoken Transcript:**
* **[18:45]** We have not solved everything. I just took you on a journey; there are still very many open questions. First, who owns the authoritative entity? In some cases the teams have very strong opinions; in other cases they tell us 'we have never discussed this, like we really don't know.' And you keep going up their leadership chain and then you get a lot of opinions. So that's still open.
* **[19:12]** What do users mean? Of course I only shared a couple of contexts, but it can vary very differently. So again just to reiterate, only a company has the relevant context and you still have to solve that—there's no LLM which can solve it for you.
* **[19:29]** How do we retire a connector? I believe we did a very good job in adding more connectors and skills and plugins, but we have not reached a point where we are doing a good job in retiring connectors. And so I'm afraid that if we are in this same situation for long periods of time, we will end up with a series of connectors and these problems will get much harder for us to solve. So a good teardown—for those of us who have done a lot of unit tests, teardown is one of the most important things—and that's just something that remains to be seen here.
* **[20:01]** And then truly, when is sharing worth its coordination cost? Sometimes people don't want to spend a bunch of time debating on each and everything, and so things remain as is and we don't really have a clear owner.

💡 **Visual-Speech Alignment:** Walks down each of the four open questions presented on the slide.

---

## [20:16 - 20:35] Scene #27: Next week
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Actionable three-step checklist for attendees to implement immediately.
> * **On-Screen OCR:** Next week ; 1 Write 20 eval cases. — Real questions, expected tool and owner. Mark the ambiguous ones. ; 2 Add an overlap check to CI. — Every new MCP server runs against the catalog before it ships. ; 3 Decide how your platform handles doubt. — Ask, assume and say so, or label both. Never one silent answer.

**🎙️ Spoken Transcript:**
* **[20:16]** So, next week: you can write 20 eval cases. You can add overlap checks to CI, as we talked about. And then you can decide how your platform handles doubt. We spoke in great detail across all of these three.

💡 **Visual-Speech Alignment:** Briefly recaps the three numbered action items on screen.

---

## [20:35 - 21:37] Scene #28: Recap: Tools will disagree. Build the court.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Summary slide structured as 'I promised / We covered / You learned', emphasizing joint governance between platform and domain teams.
> * **On-Screen OCR:** Recap ; Tools will disagree. Build the court. ; I promised: a way to handle tools that disagree. ; We covered: the silent choice, three kinds of collision, and three judges. ; You learned: evidence decides facts, owners fix what they can see, intuition tells the agent when to ask.

**🎙️ Spoken Transcript:**
* **[20:35]** To recap, tools will disagree and so there is no one-size-fits-all. There is no magic wand, there is no one platform team which can solve all your needs, neither is there one domain team which can figure out all of these choices. The real way is to have both domains and platform teams come together and build the joint court.
* **[21:00]** Admit that this is the first time you're handling that. You'll hit a lot of new roadblocks, but the key is to figure out things together—it can do wonders. Sometimes what I've seen in the past is take one good example of one good domain team and use that as a way to convince others to start embarking on this journey and building your internal suite collectively.
* **[21:21]** So we covered the silent choice, the kinds of collisions, and the three judges. And then you learned that evidence decides facts, and really your ownership and intuition go a long way in solving some of the more complex cases that you all hit.

💡 **Visual-Speech Alignment:** Reads through the 'We covered' and 'You learned' recap lines while emphasizing joint platform-domain collaboration.

---

## [21:37 - 22:06] Scene #29: Don't crown a winner. Build the court.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Dark closing slide featuring the core motto with 'Build the court.' highlighted in orange, plus the speaker's name below.
> * **On-Screen OCR:** Don't crown a winner. ; Build the court. ; Utkarsh Shrivastava

**🎙️ Spoken Transcript:**
* **[21:37]** So to end: don't crown a winner, but build the court. Thank you.
* **[21:48]** All right, what I'm hearing is we do have some minutes to take questions, so I'm happy to take maybe a few here and then you will find me backstage after this talk. So, if you want to chat with me or take more questions offline, I'm happy to. So, please go ahead. You can raise your hand and she has the mic, she can give you the mic.

💡 **Visual-Speech Alignment:** Speaker delivers the closing tagline matching the slide and transitions into audience Q&A.

---

## [22:06 - 27:15] Scene #30: Audience Q&A
> **[SCREEN INTERPRETATION | Type: `SPEAKER_ONLY`]**
> * **Visual Summary:** Full-screen camera shot of Utkarsh Shrivastava standing behind the AI Engineer Code Summit podium with his MacBook, answering three audience questions.
> * **On-Screen OCR:** AI Engineer Code Summit

**🎙️ Spoken Transcript:**
* **[22:16]** [Audience Question 1]: I have like many questions, but maybe I'll just ask a couple and then we can talk backstage. So you touched a really important point, the OLAP and OLTP data. And I just want to know, do you have any standards or principles in place telling who can actually create these MCPs, because everybody wants to create these MCPs? So it's like everyone creating their MCPs, as you said, will only create data quality issues. So what is that you follow at Netflix?
* **[22:45]** [Speaker]: That is an excellent question. I'll walk you through our journey and then how we solved it. When we were launching this for the first time, both the transactional systems and analytics systems, they both claimed they have the information. Transactional because everything starts there, they are the source of truth. And then the data warehouse, they do the roll-ups, and so they not only have access to information, but they have better access to information, something which business directly consumes from there.
* **[23:18]** So our starting point was the internal agentic suite would query the analytics first and if the answer is no, we'll come back to transactional. And then we reversed it. And the reason for that was not all the information travels to your analytics connector—only the relevant information for the business lives there. But the transactional system has answers to everything. So over time as we learned that the number of questions were more answered from your transactional systems, we let the transactional systems get the first routing, and let them decide to hand it over to analytics as needed. And that was a big change that we encountered and did. I hope that answers your question.
* **[24:10]** [Audience Question 1 follow-up]: Yeah. The next one is: with APIs, there were standards around OpenAPI and then every organization had their own platforms to see if someone has already built an API, so you don't have to create a new one. So are you using any of these platforms at Netflix for the MCPs—like if there is a tool already existing, you don't have to create it again, so that people have one-place visibility?
* **[24:36]** [Speaker]: Yeah, again, the goal was not to create more busy work for the teams that have already done the work. So there were APIs which already existed for all of our systems. The part was how do you integrate those APIs into the agentic suite? So in our case, we had a layer above API—there are many solutions which offer that—so what we did was we created an MCP on that layer, and that meant that each of these enterprise teams do not have to individually solve for it. There was a default connector which would make all of that information available. But I will still say the flip side, which is now that you have access to all that information, you very quickly need to go back to evals. But the goal was not to have a multi-year journey of creating MCPs because now we're in the new world—we want to fail fast and have a vision across the horizon.
* **[25:40]** [Audience Question 2]: I have a question about RBAC. We may have a similar challenge, and how do you recommend to handle that—on the tool level or on the data level, to restrict access to specific rows or specific columns? In both cases, the answer will be different. How do you keep consistency with RBAC?
* **[26:03]** [Speaker]: Yeah, so at what layer—I mean, this is something which you all have to figure out—at what layer these mechanisms such as RBAC should be implemented. And what we have observed is at the platform where the query comes in from the very beginning, you want to implement RBAC at that level so that any other mechanisms and routing that you have remain intact. Because this is something you are doing only as a starting point and very quickly this will change, like at some point you might want to relax the RBAC rules. So to begin with, we implemented it at the platform level: only the enterprise orgs which had access to the information should have access to information. For example, marketing—only marketing would have access to marketing data with MCPs, and RBAC will take care of that mechanism. And then as they needed more information, we slowly relaxed the rules.
* **[27:00]** [Audience]: Yes, thank you. [Speaker]: All right. Thank you everyone.

💡 **Visual-Speech Alignment:** Full-stage Q&A without slides; the speaker uses hand gestures at the podium to illustrate reversing routing priority (analytics -> transactional vs. transactional -> analytics) and layering RBAC at the platform entry point.

---

## [27:15 - 27:30] Scene #31: AI Engineer Code Summit
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Closing conference bumper card displaying the 'AI Engineer Code Summit' logo and URL 'HTTPS://AI.ENGINEER'.
> * **On-Screen OCR:** AI Engineer Code Summit ; HTTPS://AI.ENGINEER

**🎙️ Spoken Transcript:**

💡 **Visual-Speech Alignment:** Silent closing title card after the speaker wraps up Q&A.

---
