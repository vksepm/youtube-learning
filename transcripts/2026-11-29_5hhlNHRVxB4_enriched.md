# Enriched Interleaved Transcript: Autocomplete for Actions: System One from the UI to the DB — Scott Roberts, Workday
**Channel:** AI Engineer | **YouTube URL:** https://www.youtube.com/watch?v=5hhlNHRVxB4
**Model:** `gemini-4-hydrogen` | **Processing Mode:** `agentic`

---

## [00:00 - 00:12] Scene #1: AI Engineer Code Summit — Intro Bumper
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Black title cards introducing the conference ('AI Engineer Code Summit'), presenter ('PRESENTED BY Google DeepMind'), and platinum sponsors ('aws', 'Devin', 'databricks', 'exa', 'FACTORY', 'Sonar').
> * **On-Screen OCR:** AI Engineer Code Summit ; PRESENTED BY Google DeepMind ; PLATINUM SPONSORS ; aws ; Devin ; databricks ; exa ; FACTORY ; Sonar

**🎙️ Spoken Transcript:**

💡 **Visual-Speech Alignment:** Pre-talk conference bumper before the speaker takes the stage.

---

## [00:12 - 00:31] Scene #2: Autocomplete for Actions: System One from the UI to the DB
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Scott Roberts walks onto the stage behind the podium and in front of the large presentation screen displaying the talk title slide on a white-to-blue gradient background.
> * **On-Screen OCR:** Autocomplete for Actions ; System One from the UI to the DB ; Scott Roberts / Director, Agent Factory, Workday | AI Engineer Code Summit 2026

**🎙️ Spoken Transcript:**
* **[00:13]** Hey everyone. I promise I'm the last person on the hype train for Jev. Uh, I'm Scott.
* **[00:20]** I'm from, uh, I'm from Workday and I'm going to go through how we're experimenting with Jev, uh, to drive uh new innovations in HR and finance
* **[00:30]** tasks. Uh, exciting stuff.

💡 **Visual-Speech Alignment:** Scott introduces himself, Workday, and the focus of the talk on Jev as the title slide frames the scope ('from the UI to the DB').

---

## [00:31 - 01:02] Scene #3: Two kinds of work, across more than 11,500 organizations
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Dark blue Workday slide divided into two columns comparing quick daily tasks ('QUICK, MANY TIMES A DAY') on the left and deep analytical work ('DEEP, LONG-RUNNING') on the right. Picture-in-picture stage view on the bottom left and talk banner at the bottom.
> * **On-Screen OCR:** workday. ; Two kinds of work, across more than 11,500 organizations ; QUICK, MANY TIMES A DAY ; See my pay. ; Take next Wednesday off. ; Book a meeting. ; Find a person. ; DEEP, LONG-RUNNING ; Find the right person in a pile of 1,000 resumes. ; One judgment, made a thousand times. ; Autocomplete for Actions: System One from the UI to the DB ; Scott Roberts / Principal Engineer, Agent Factory workday.
> * **Structured Reconstruction:**
>   | Category | Examples | Pattern |
>   |---|---|---|
>   | QUICK, MANY TIMES A DAY | See my pay. / Take next Wednesday off. / Book a meeting. / Find a person. | Fast everyday employee actions |
>   | DEEP, LONG-RUNNING | Find the right person in a pile of 1,000 resumes. | One judgment, made a thousand times. |

**🎙️ Spoken Transcript:**
* **[00:31]** So, uh, at Workday, we have over 11,000 different organizations that use our tools. And a lot
* **[00:40]** of the problems that we deal with breakdown into kind of two different categories. So one is very quick actions they have to take. I want to see my pay, I want to ask for a day off.
* **[00:51]** The other ones are, I have to dive into a ton of data, weed through it, try to figure out what's going on. And like many of your companies as well, we're trying to
* **[01:00]** you know, put agentic workflows around this.

💡 **Visual-Speech Alignment:** Spoken examples ('see my pay', 'ask for a day off', 'dive into a ton of data') correspond directly to the 'QUICK, MANY TIMES A DAY' left card and the 'DEEP, LONG-RUNNING' right card.

---

## [01:02 - 01:22] Scene #4: The basic agent loop
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Flowchart illustrating a standard agentic loop where 'User request' leads to 'DECIDE (Which tool next?)', then 'Tool runs', then 'JUDGE (Did that step work?)', then 'DECIDE (Done, or loop again?)', looping back or proceeding to 'Answer'. Every gold decision box carries a blue badge 'LLM call today'. A callout panel on the right explains the cost.
> * **On-Screen OCR:** The basic agent loop ; User request ; DECIDE Which tool next? [LLM call today] ; Tool runs ; JUDGE Did that step work? [LLM call today] ; DECIDE Done, or loop again? [LLM call today] ; loop ; done ; Answer ; EVERY GOLD BOX ; is a small decision: a choice, or a yes/no. ; Each one was a call to a frontier LLM, on every turn.
> * **Structured Reconstruction:**
>   flowchart LR
>       UR[User request] --> D1[DECIDE: Which tool next? / LLM call today]
>       D1 --> TR[Tool runs]
>       TR --> J[JUDGE: Did that step work? / LLM call today]
>       J --> D2[DECIDE: Done, or loop again? / LLM call today]
>       D2 -->|loop| D1
>       D2 -->|done| A[Answer]

**🎙️ Spoken Transcript:**
* **[01:02]** And so if you look at just a very simple uh agentic loop, you know, we have user request, we try to decide what to do, we're
* **[01:10]** running tools, we're judging, did we do a good job, uh and then over and over again until we finally get a result. Uh now one of the problems here is that
* **[01:20]** on each one of those we're doing LLM calls.

💡 **Visual-Speech Alignment:** As Scott walks through 'user request', 'decide what to do', 'running tools', and 'judging, did we do a good job', he traces the exact nodes in the diagram, noting that 'each one of those' corresponds to the blue 'LLM call today' tags on every gold box.

---

## [01:22 - 01:38] Scene #5: Problem 1: too much intelligence
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide featuring a humorous image of Albert Einstein pondering while holding a wrench and a hammer, paired with a comparison of Kahneman's System 1 vs System 2 thinking on the right.
> * **On-Screen OCR:** Problem 1: too much intelligence ; SYSTEM 1 ; Fast, automatic, cheap. ; SYSTEM 2 ; Slow, deliberate, expensive. ; Every gold box is a System 1 decision. We were paying System 2 prices and energy ; Daniel Kahneman, Thinking, Fast and Slow (2011)

**🎙️ Spoken Transcript:**
* **[01:22]** And there's two major problems with that. So one is there's too much intelligence. So if we look at the System 1
* **[01:30]** versus System 2 thinking, uh we're doing a lot of slow deliberate, very expensive thought processes at each one of those steps.

💡 **Visual-Speech Alignment:** The spoken phrase 'slow deliberate, very expensive thought processes' quotes the 'SYSTEM 2' box ('Slow, deliberate, expensive.') while contrasting it with the blue callout stating those gold-box steps are System 1 decisions.

---

## [01:38 - 01:54] Scene #6: Problem 2: the wrong tool for the job
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Illustration of a claw hammer labeled 'LLM router', 'LLM as reranker', and 'LLM as judge' striking a Phillips screw driven into wood. Text on the right explains the parsing overhead.
> * **On-Screen OCR:** Problem 2: the wrong tool for the job ; LLM router ; LLM as reranker ; LLM as judge ; We need a choice or a yes/no. ; An LLM gives us JSON or a paragraph, and we parse out the choice. ; The parse is its own source of bugs, even when the model got the decision right.

**🎙️ Spoken Transcript:**
* **[01:38]** Another problem is it's just the wrong tool for the job. So, you know, LLMs a lot of times are just a hammer, uh looking for a nail. And, you know,
* **[01:50]** we want to figure out like what do we actually need uh because clearly LLMs are not doing it.

💡 **Visual-Speech Alignment:** The metaphor 'LLMs a lot of times are just a hammer, looking for a nail' directly matches the graphic of a hammer labeled 'LLM router / LLM as reranker / LLM as judge' trying to drive a screw.

---

## [01:54 - 02:07] Scene #7: What we were looking for
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Requirements slide listing five yellow pill badges ('FAST', 'SMART', 'EASY', 'GENERALIZED', 'CHEAP') with single-line criteria descriptions next to each.
> * **On-Screen OCR:** What we were looking for ; FAST: Under 100 ms, so it fits anywhere in the loop ; SMART: Reads the context and gets the obvious answer right ; EASY: No labels, no training run, no model to maintain ; GENERALIZED: One model for routing, judging, matching and UI ; CHEAP: Cheap enough to ask on every turn

**🎙️ Spoken Transcript:**
* **[01:54]** So we want something that is fast, uh
* **[02:00]** smart, easy to use, uh it's generalized and it's very, very cheap.

💡 **Visual-Speech Alignment:** Scott reads down the five yellow requirement pills in order: FAST, SMART, EASY, GENERALIZED, and CHEAP.

---

## [02:07 - 02:47] Scene #8: In code, it's a conditional
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide showing two dark-blue code blocks at the top ('IF / THEN' and 'SWITCH / CASE' with '???' placeholders). At 02:24, a bottom row titled 'JEV HAS A PRIMITIVE FOR EACH' animates in with three cards: 'NOUL' (fills the if), 'CHOICE' (fills the switch), and 'SCORE' (fills the sort).
> * **On-Screen OCR:** In code, it's a conditional ; IF / THEN ; # every harness is full of these ; if ???: ;     continue_plan() ; elif ???: ;     retry_with_refined_query() ; else: ;     escalate_to_llm_review() ; SWITCH / CASE ; match ???: ;     case "time_off": open_card() ;     case "pay_slip": open_card() ;     case "find_person": open_card() ;     case _: just_chat() ; JEV HAS A PRIMITIVE FOR EACH ; NOUL fills the if ; if noul(step, q) > 0.8: ; The probability that a yes/no is true. ; CHOICE fills the switch ; match choice(msg, cards): ; One of up to 255 options, with a probability for each. ; SCORE fills the sort ; sorted(rows, key=score) ; Places each item at levels you describe, so you can rank.
> * **Structured Reconstruction:**
>   # IF / THEN
>   # every harness is full of these
>   if ???:
>       continue_plan()
>   elif ???:
>       retry_with_refined_query()
>   else:
>       escalate_to_llm_review()
>   
>   # SWITCH / CASE
>   match ???:
>       case "time_off": open_card()
>       case "pay_slip": open_card()
>       case "find_person": open_card()
>       case _: just_chat()
>   
>   # JEV PRIMITIVES
>   # NOUL (fills the if)
>   if noul(step, q) > 0.8:
>   
>   # CHOICE (fills the switch)
>   match choice(msg, cards):
>   
>   # SCORE (fills the sort)
>   sorted(rows, key=score)

**🎙️ Spoken Transcript:**
* **[02:07]** So when we look at like
* **[02:10]** from a code perspective, you know, what are we really looking at from a Jev-like model? It's really just a conditional. If this happens, this should happen. Which
* **[02:20]** one of these cases are the ones that I want to explore. And, you know, you've seen it among many of these presentations already, uh but Jev has the primitives
* **[02:31]** to allow us to do this. Uh there's the probability, is it, you know, this or that and what's the probability? Uh what are the different categories that this uh particular thing could
* **[02:40]** fall into? And then you have the uh the scoring mechanism, which is basically probability and sorted.

💡 **Visual-Speech Alignment:** At 02:24, as Scott introduces 'Jev has the primitives', the three bottom cards appear: 'probability' aligns with NOUL (`if noul(step, q) > 0.8:`), 'different categories' aligns with CHOICE (`match choice(msg, cards):`), and 'scoring mechanism' aligns with SCORE (`sorted(rows, key=score)`).

---

## [02:47 - 02:58] Scene #9: My first thought...
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide displaying the 'ACKCHYUALLY' cartoon meme with a speech bubble: "We've had fine-tuned classifiers for years. What's new?"
> * **On-Screen OCR:** My first thought... ; ACKCHYUALLY ; We've had fine-tuned classifiers for years. What's new?

**🎙️ Spoken Transcript:**
* **[02:47]** So, you know,
* **[02:50]** this has been brought up as well. You know, my first thought when I saw, you know, the Jev models was, well, we already have classifiers. I've been doing this for a long time.

💡 **Visual-Speech Alignment:** The meme's speech bubble echoes Scott's initial skepticism about how Jev differs from traditional fine-tuned classifiers.

---

## [02:58 - 03:50] Scene #10: An artificial general classifier
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Comparison slide contrasting 'TRADITIONAL CLASSIFIER' ('One question per model') on the left with 'JEV' ('Any question, written as text') on the right. Around 03:24, a bottom section 'ONE MODEL, NO TRAINING, VERY DIFFERENT QUESTIONS' animates in with four example cards.
> * **On-Screen OCR:** An artificial general classifier ; TRADITIONAL CLASSIFIER: One question per model ; Collect labeled examples ; Run a training job ; Retrain when the question changes ; JEV: Any question, written as text ; No labels, no training run ; Ask a new question at runtime ; A typed answer with a probability ; ONE MODEL, NO TRAINING, VERY DIFFERENT QUESTIONS ; Which card does this person want? — routing ; Did that step work? — 0.9 confidence ; Has this person shipped ML? — matching ; Is a fish a pet? — simple question
> * **Structured Reconstruction:**
>   | Dimension | TRADITIONAL CLASSIFIER | JEV |
>   |---|---|---|
>   | Scope | One question per model | Any question, written as text |
>   | Data / Training | Collect labeled examples; Run a training job | No labels, no training run |
>   | Flexibility | Retrain when the question changes | Ask a new question at runtime |
>   | Output | Model-specific output | A typed answer with a probability |

**🎙️ Spoken Transcript:**
* **[02:58]** How is it actually different? And as many of the speakers have talked about already, you know, with classifiers, I need to figure out, you know, what's my golden data set, I have
* **[03:10]** to train it, new data comes out, I have to iterate over and over. With Jev, just out of the box, it just worked. We plugged in our question, we classified it,
* **[03:20]** we didn't really have to do anything, it generalized to our question. Uh, and so we started using it for a lot of the use cases that you've seen from some of the presenters already.
* **[03:30]** Uh, so we use it for routing. That's kind of the canonical example. Um, you know, figuring out did this step work, you know, as a judge. Uh, we looked at, uh, you
* **[03:40]** know, resumes, you know, is this person qualified for ML work. Uh, and I want to do kind of an overly simplified example as well.

💡 **Visual-Speech Alignment:** From 03:30 to 03:45, Scott lists the exact four bottom cards left-to-right: 'routing' ('Which card does this person want?'), 'judge' ('Did that step work?'), 'resumes/ML work' ('Has this person shipped ML?'), and 'overly simplified example' ('Is a fish a pet?').

---

## [03:50 - 04:22] Scene #11: Nobody trained it on fish
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Progressive 3-step live evaluation slide showing 'MEASURED · LIVE JEV CALL' (`jev-1, 2026-09-28`, `~$0.00001` per call) using the `NOUL` primitive on three variations of the fish-as-pet question, plotting probabilities on a 0 to 1 ('no' to 'yes') slider.
> * **On-Screen OCR:** Nobody trained it on fish ; MEASURED · LIVE JEV CALL ; NOUL ; Same question, new context ; 1: QUESTION Is a fish a pet? | No ownership or situation given | 0.52 ; 2: QUESTION Is a fish in a bowl a pet? | Suggests a pet | 0.79 ; 3: QUESTION Is a fish on my plate a pet? | Suggests dinner | 0.07 ; 0 — no | 0.5 — unsure | 1 — yes ; Live Jev calls, jev-1 (v.1.0.2), 2026-09-28. The marker is the returned probability. Each call cost about $0.00001.
> * **Structured Reconstruction:**
>   | Step | Question | Context Hint | Returned Probability (`NOUL`) |
>   |---|---|---|---|
>   | 1 | Is a fish a pet? | No ownership or situation given | 0.52 |
>   | 2 | Is a fish in a bowl a pet? | Suggests a pet | 0.79 |
>   | 3 | Is a fish on my plate a pet? | Suggests dinner | 0.07 |

**🎙️ Spoken Transcript:**
* **[03:51]** Um, so no one taught Jev like what a fish is. And so this is actually a question we asked, like is a fish a pet? Well, 50/50, it might be a pet sometimes,
* **[04:00]** might not be. Um, and so, you know, if I ran into this, then I have to figure out um, what do I do next? Maybe I can give it some more context. Oh, is a fish
* **[04:10]** in a bowl a pet? You know, and after 20 milliseconds I can ask this again. All right. That's great. Oh, is a fish on my plate a pet? Clearly not. Uh so
* **[04:20]** this is something that wasn't trained out of the box in seconds, it just worked.

💡 **Visual-Speech Alignment:** Each context update spoken by Scott triggers the appearance of cards 1 (0.52), 2 (0.79 at ~04:08), and 3 (0.07 at ~04:16), moving the probability marker along the 0–1 slider.

---

## [04:22 - 04:46] Scene #12: Autocomplete for Actions
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Section divider slide with a soft yellow-to-teal gradient bar on the left and the title 'Autocomplete for Actions' on a white background.
> * **On-Screen OCR:** Autocomplete for Actions

**🎙️ Spoken Transcript:**
* **[04:22]** All right, so now onto some of the demos that we're that
* **[04:30]** um, you know, we've done at Workday. So, just a caveat on some of these. Um, it's not real data, so we're not using any of your, you know, resumes or payroll data.
* **[04:40]** Uh, these are also not in production now and may or may not be in the future. So that's something our legal asked me to say. So let's get into, you know, some of the demos.

💡 **Visual-Speech Alignment:** Transition slide while Scott delivers the legal/synthetic-data disclaimer before starting the UI demos.

---

## [04:46 - 05:10] Scene #13: Autocomplete for words
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Two sequential screenshots of Google Search dark-mode autocomplete: first typing 'I want to take next week' (suggesting 'week', 'weekend', 'week off from work', 'week in spanish'), then typing 'I want to take next week o' (suggesting 'off', 'off from work', etc.).
> * **On-Screen OCR:** Autocomplete for words ; Google ; I want to take next week ; week / weekend / week off from work / week in spanish ; I want to take next week o ; off / off from work / or next week / on general hospital / on american horror story / or so

**🎙️ Spoken Transcript:**
* **[04:52]** All right, so starting with autocomplete. So autocomplete starts to predict what you're trying to ask. It's just predicting the question. It's not
* **[05:00]** helping you get to the answer. So, as you start to type more, it's going to guess like, oh, I want to figure out if this person wants to take a day off work. Great, you've guessed
* **[05:10]** the question, but you really haven't, you know, helped me get to the answer.

💡 **Visual-Speech Alignment:** At ~05:00 the slide advances from 'I want to take next week' to 'I want to take next week o' right as Scott says 'as you start to type more'.

---

## [05:10 - 05:22] Scene #14: From words to actions
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Three stacked cards comparing autocomplete paradigms: 'SEARCH: your next word' (`next week off`), 'CODE EDITOR: your next line of code' (`import pandas as pd`), and 'WORKDAY: your next task' (`next week o` -> `Time-off request, filled in`).
> * **On-Screen OCR:** From words to actions ; SEARCH: your next word — next week off ; CODE EDITOR: your next line of code — import pandas as pd ; WORKDAY: your next task — next week o -> Time-off request, filled in

**🎙️ Spoken Transcript:**
* **[05:10]** So what we want to do is move from just predicting the word or the next block of code and actually
* **[05:20]** help you finish the task.

💡 **Visual-Speech Alignment:** Spoken contrast between 'predicting the word' (SEARCH), 'next block of code' (CODE EDITOR), and 'finish the task' (WORKDAY).

---

## [05:22 - 05:31] Scene #15: Same keystrokes. Jump to the task.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Side-by-side comparison showing Google's word autocomplete on the left ('AUTOCOMPLETE FOR WORDS: Guesses what you're trying to say.') and the Workday assistant home screen ('Good afternoon, Betty') on the right ('AUTOCOMPLETE FOR ACTIONS: Jumps to what you're trying to accomplish.').
> * **On-Screen OCR:** Same keystrokes. Jump to the task. ; AUTOCOMPLETE FOR WORDS: Guesses what you're trying to say. ; AUTOCOMPLETE FOR ACTIONS: Jumps to what you're trying to accomplish. ; Good afternoon, Betty

**🎙️ Spoken Transcript:**
* **[05:22]** And so this is best shown with a demo that we have where we go from predicting what you want to say to predicting
* **[05:30]** what you want to do.

💡 **Visual-Speech Alignment:** Sets up the transition into the full-screen recorded UI demos.

---

## [05:31 - 05:59] Scene #16: UI Demo 1: Request time off (Workday Assistant)
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Screen recording of the Workday assistant home screen ('Good afternoon, Betty'). As the user types 'I need to take time off next week on wednesday for jury duty', a 'Request time off' modal dynamically pops open, selects November 16–22 then narrows to Wednesday Nov 18, fills 'Type: Jury Duty', switches the button from 'Continue in chat' to 'Submit', and confirms 'Request sent: Jury Duty · Wed, Nov 18'.
> * **On-Screen OCR:** Good afternoon, Betty ; I need to take time off next week on wednesday for jury duty ; Request time off / Request leave ; November 2026 ; 18 (selected) ; Type: Jury Duty ; Continue in chat -> Submit ; Request sent: Jury Duty · Wed, Nov 18
> * **Structured Reconstruction:**
>   Query typed progressively:
>   "I need to take time off next week on wednesday for jury duty"
>   -> Card triggered: Request time off / Request leave
>   -> Date auto-selected: Wed, Nov 18, 2026
>   -> Leave type auto-filled: Jury Duty
>   -> Action completed: Request sent

**🎙️ Spoken Transcript:**
* **[05:31]** So, hopefully the video, there we go. All right, so I need to take time off next week.
* **[05:40]** And as I start to ask this, Jev is actually figuring out under the hood, okay, what more context do I
* **[05:50]** have? How can I adjust this UI based on the information that I'm getting? This is not something that we could have done with an LLM. We're getting, you know, we're doing this, you know, in a loop while someone's
* **[05:58]** asking.

💡 **Visual-Speech Alignment:** As each word of the prompt is typed in the search box (05:34–05:48), the calendar selection updates in real time (entire next week -> Nov 18 -> Jury Duty), illustrating Jev updating the UI in a tight loop during typing.

---

## [05:59 - 06:24] Scene #17: Your pay slip shouldn't need an agent
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Starts with a slide titled 'Your pay slip shouldn't need an agent' (05:59–06:06), then plays a UI demo on 'Good afternoon, Betty' where typing 'what was my last payslip' opens the Payslip card ('Reading your payslip...'), reveals '$3,403.58 Net pay · paid Feb 15, 2013', and lets the user unblur Gross pay ($4,445.12) and Net pay ($3,403.58).
> * **On-Screen OCR:** Your pay slip shouldn't need an agent ; Good afternoon, Betty ; what was my last payslip ; Payslip ; $3,403.58 ; Net pay · paid Feb 15, 2013 ; Pay period: Feb 1 - Feb 15, 2013 ; Gross pay: $4,445.12 ; Net pay: $3,403.58
> * **Structured Reconstruction:**
>   Query typed: "what was my last payslip"
>   -> Card triggered: Payslip
>   -> Displayed: $3,403.58 Net pay (Feb 1 - Feb 15, 2013)
>   -> Interactive toggle: Reveal/hide pay amounts

**🎙️ Spoken Transcript:**
* **[06:00]** The pay slip, you know, you shouldn't have to go in and ask an agent, 'Hey, can you go find out how much I was paid?' Uh what you can do is just
* **[06:10]** in the search say, 'What was my pay last period?' Pops up an interface, allows you to unhide it, you know, see what your pay was in the
* **[06:20]** last period. Very simple, gets you to the action.

💡 **Visual-Speech Alignment:** At 06:12 the Payslip modal pops open on screen and at 06:18–06:20 the cursor clicks the eye/unhide icons next to Gross pay and Net pay, matching 'allows you to unhide it'.

---

## [06:24 - 06:44] Scene #18: Book a meeting
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide titled 'Book a meeting' transitions into a UI demo on 'Good evening, Betty'. Typing 'schedule a meeting on friday at 2pm with logan mcneil' opens a 'New meeting' calendar card, selects Friday Nov 13 from 2:00 PM - 2:30 PM, adds Logan McNeil, renames the event 'Betty + Logan 1:1', and clicks 'Send invite'.
> * **On-Screen OCR:** Book a meeting ; Good evening, Betty ; schedule a meeting on friday at 2pm with logan mcneil ; New meeting -> Betty + Logan 1:1 ; Friday, Nov 13 · 2:00 PM - 2:30 PM ; Google Meet ; Betty Liu (manager ...) ; Logan McNeil (CHRO ...) ; Send invite
> * **Structured Reconstruction:**
>   Query typed progressively:
>   "schedule a meeting on friday at 2pm with logan mcneil"
>   -> Event title: Betty + Logan 1:1
>   -> Time slot: Friday, Nov 13, 2:00 PM - 2:30 PM
>   -> Attendees: Betty Liu, Logan McNeil (CHRO)
>   -> Action: Send invite

**🎙️ Spoken Transcript:**
* **[06:24]** Book a meeting. So, I know that I want to book a meeting
* **[06:30]** and I get—I want to do it for next Friday. Let me do it at 2:00 p.m. Oh, I want to do it with my boss, make sure that I
* **[06:40]** get my, you know, my boss on this, uh Logan McNeil, there we go, meeting's booked.

💡 **Visual-Speech Alignment:** Each spoken clause ('next Friday', '2:00 p.m.', 'Logan McNeil', 'meeting's booked') tracks the live form updates and final 'Send invite' click at 06:43.

---

## [06:44 - 07:08] Scene #19: Find a person
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide titled 'Find a person' transitions into a UI demo on 'Hey there, Logan'. After briefly showing an inline autocomplete hint ('who is your Ideal Customer?'), the user types 'who is Ashanti Singh', popping up a contact card for 'Ashanti Singh, Office Manager, New York' with email, phone, and location fields.
> * **On-Screen OCR:** Find a person ; Hey there, Logan ; who is Ashanti Singh ; Ashanti Singh ; Office Manager, New York ; Email ; Phone: +1 917-462-1195 (Mobile) ; Location: New York · United States ; Return to open profile / Esc to dismiss
> * **Structured Reconstruction:**
>   Query typed: "who is Ashanti Singh"
>   -> Card triggered: Person Profile
>   -> Result: Ashanti Singh (Office Manager, New York)
>   -> Quick actions: Email, Phone, Open profile

**🎙️ Spoken Transcript:**
* **[06:44]** And then a final one that we have just for this example, but
* **[06:50]** there's many more, uh is finding a person. So in this one, I may have some semantic knowledge, like find the person who owns this part of the organization,
* **[07:00]** or just like who's Ashanti, I want to contact her, uh pop it up, click on email, good to go.

💡 **Visual-Speech Alignment:** At 07:03 the Ashanti Singh profile card renders cleanly with an Email row, matching 'pop it up, click on email, good to go'.

---

## [07:08 - 07:33] Scene #20: A judgment on every word
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide showing the sentence 'I need to take time off next week' with blue underline bars beneath each word ('Jev answers again at every word, or after a short pause.'), paired with two big metric cards: '55–105 ms per judgment' and '≈ $20 per million judgments'.
> * **On-Screen OCR:** A judgment on every word ; I need to take time off next week ; Jev answers again at every word, or after a short pause. ; 55–105 ms per judgment ; ≈ $20 per million judgments
> * **Structured Reconstruction:**
>   | Metric | Value |
>   |---|---|
>   | Latency | 55–105 ms per judgment |
>   | Cost | ≈ $20 per million judgments |

**🎙️ Spoken Transcript:**
* **[07:11]** All right, so what's happening under the hood? So because Jev is fast and cheap, uh just like a type ahead, we could start to render a UI
* **[07:20]** on that same cadence. We can look at as the words are coming, do a prediction of intent and start to render in an interface. And you know,
* **[07:30]** we could do this at, you know, about 20 bucks for a million judgments.

💡 **Visual-Speech Alignment:** Scott cites the exact '≈ $20 per million judgments' card on the right while explaining the word-by-word inference cadence shown at the top.

---

## [07:33 - 07:54] Scene #21: Two questions, then the right screen
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Four-step illustrative architecture diagram showing how dynamic UI routing works: (1) 'User types' query -> (2) 'Which card?' using 'One shared Choice' ('Jev Picks Card' badge, confidence scores: Request time off 94%, Time-off balance 3%, Book a meeting 1%, Just chat 2%; threshold gate 'Code: above card owner's bar?') -> (3) 'The card' ('Jev Answers Domain Questions Simultaneously' badge, filling Kind of leave: Jury Duty, When: Wed 18 Nov) -> (4) 'User checks and send'. Bottom banner notes fallback to chat if uncertain.
> * **On-Screen OCR:** Two questions, then the right screen ; ILLUSTRATIVE ; 1. User types: "I need to take time off next week on Wednesday for jury duty" ; 2. Which card? | Jev Picks Card | One shared Choice ; Request time off 94% | Time-off balance 3% | Book a meeting 1% | Just chat 2% ; Code: above card owner's bar? ; 3. The card | Jev Answers Domain Questions Simultaneously ; Which kind of leave? Jury Duty ; When? Wed 18 Nov ; All questions in a single request ; 4. User checks and send ; Not sure? Nothing pops up, you just chat. Falling back to chat is always safe.
> * **Structured Reconstruction:**
>   flowchart LR
>       S1["1. User types<br/>'I need to take time off next week on Wednesday for jury duty'"] --> S2["2. Which card? (Jev Picks Card)<br/>One shared Choice:<br/>Request time off 94% / Time-off balance 3% / Book a meeting 1% / Just chat 2%"]
>       S2 --> Gate{"Code: above card<br/>owner's bar?"}
>       Gate -->|Yes| S3["3. The card (Jev Answers Domain Questions Simultaneously)<br/>Which kind of leave? Jury Duty<br/>When? Wed 18 Nov"]
>       Gate -->|No / Not sure| Fallback["Fallback: Just chat"]
>       S3 --> S4["4. User checks and send"]

**🎙️ Spoken Transcript:**
* **[07:33]** And the way that we're doing it is kind of twofold, um or two parts, I should say.
* **[07:40]** So first, Jev is picking the card, of saying, what's the intent? All right, there's a card that's going to help you out. And then the team that's responsible in that domain then can decide, what are the
* **[07:50]** questions to progressively fill out that card? And so there's sort of this two-step process.

💡 **Visual-Speech Alignment:** 'First, Jev is picking the card' maps to Step 2 ('Jev Picks Card'), and 'the team that's responsible in that domain... questions to progressively fill out that card' maps to Step 3 ('Jev Answers Domain Questions Simultaneously').

---

## [07:54 - 08:27] Scene #22: Built so teams don't break each other
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide detailing team-isolation architecture ('Two Steps' and 'Eval for Merge') on the left and a large dark-blue metric card on the right reading '96% of test messages routed to the right place, across 7 cards plus "just chat"'. Credits at bottom: 'Built in Stockholm by: Neha Hirve and Viktor Malmedal'.
> * **On-Screen OCR:** Built so teams don't break each other ; Two Steps: The front door asks one shared question. Each team owns the questions on its own card. ; Eval for Merge: A team adding a card must pass the shared test messages first. ; 96% of test messages routed to the right place, across 7 cards plus "just chat" ; Built in Stockholm by: Neha Hirve and Viktor Malmedal

**🎙️ Spoken Transcript:**
* **[07:54]** The first step is getting people in the front door, getting the right card up.
* **[08:00]** And then the second one is making sure that you fill in that card to help them accomplish the task that they're after. Now, we have an eval on here before we merge any card,
* **[08:10]** we want to make sure that it doesn't collide with any other one. And at least in our initial experiments, you know, we've done seven cards or a 'just chat', because it should, if there's no card
* **[08:20]** to actually solve it, it should allow you to just continue chatting. Uh we were able to get, you know, 96% accuracy on that.

💡 **Visual-Speech Alignment:** Scott walks through 'Two Steps', 'Eval for Merge' ('make sure that it doesn't collide'), and reads the '96%' accuracy figure across '7 cards plus "just chat"'.

---

## [08:27 - 08:48] Scene #23: Now the recruiter
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Section divider slide with a yellow-to-teal gradient bar on the left and text 'Now the recruiter / A pile of resumes and a shortlist to build'.
> * **On-Screen OCR:** Now the recruiter ; A pile of resumes and a shortlist to build

**🎙️ Spoken Transcript:**
* **[08:28]** All right, so now onto the recruiter. So let's talk about the recruiter problem. All right, so this is not like a fast uh task, it's something where a recruiter has a pile of hundreds of resumes
* **[08:40]** and has to figure out who has the best resume to accomplish the uh or fill the req that they're trying to fill.

💡 **Visual-Speech Alignment:** Transitions from fast UI actions to the deep, batch-filtering recruiting scenario.

---

## [08:48 - 09:32] Scene #24: Retrieval three ways: Qwen, Cohere and Jev
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Pipeline comparison diagram across EMBEDDING, RETRIEVAL, and RERANKING stages. Initially shows QWEN and COHERE columns alongside a 'QWEN RERANKER INPUT' prompt box on the right; at ~09:16, the JEV column animates in showing 'No embeddings', 'No retrieval', 'Any typed judgment', and 'Whatever question you ask'. Bottom banner highlights that the reranker already asks a yes/no question.
> * **On-Screen OCR:** Retrieval three ways: Qwen, Cohere and Jev ; QWEN: Embedding -> Vector database -> Similarity search -> Instructed yes/no judgment -> P(match) ; COHERE: Embedding -> Vector database -> Similarity search -> Relevance scoring -> Relevance score ; JEV: No embeddings -> No retrieval -> Any typed judgment -> Whatever question you ask ; QWEN RERANKER INPUT: Instruction: Determine whether this candidate's resume is relevant to this job requirement. Query: <JOB DESCRIPTION> Document: <RESUME> ; The reranker already asks a yes/no question. Jev asks it of every row directly: no embeddings, no vector database, no retrieval.
> * **Structured Reconstruction:**
>   flowchart TB
>       subgraph QWEN
>           QE[Embedding] --> QV[Vector database] --> QS[Similarity search] --> QR[Instructed yes/no judgment] --> QP["P(match)"]
>       end
>       subgraph COHERE
>           CE[Embedding] --> CV[Vector database] --> CS[Similarity search] --> CR[Relevance scoring] --> CP[Relevance score]
>       end
>       subgraph JEV
>           JE[No embeddings] --> JR[No retrieval] --> JT[Any typed judgment] --> JQ[Whatever question you ask]
>       end

**🎙️ Spoken Transcript:**
* **[08:48]** Now, I first want to look at like how we would have done
* **[08:50]** this before. Uh, we would have done, you know, an embedding, put the vectors in a vector DB, then had a retrieval layer, then have a reranker,
* **[09:00]** and then figure out based on the reranker, which ones that we want to put in front of the recruiter. Uh one interesting call-out is the Qwen reranker
* **[09:10]** looks surprisingly similar to uh the uh the Jev process as well. Uh and so that that's kind of an interesting corollary if you've used that one before.
* **[09:21]** Uh but with Jev, we basically take out all the embedding steps. I don't have to train anything up, I don't have to do embedding, I don't have to put things in a vector database.
* **[09:31]** Um what I can do is just do a function on my database.

💡 **Visual-Speech Alignment:** At 09:05 Scott points out the 'QWEN RERANKER INPUT' box on the right ('Instructed yes/no judgment'), and at 09:16–09:21 the JEV column appears as he explains removing embeddings, vector DB, and retrieval.

---

## [09:32 - 09:51] Scene #25: Natural language inside the query
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide displaying a dark-blue code block for `scratch.sql` (`./run/jev_shell.py — 117 RESUMES, MADE UP NAMES`) showing a SQL SELECT query using `jev_noul` with a natural language question highlighted in yellow, and caption 'No classifier to train. No index to build.'
> * **On-Screen OCR:** Natural language inside the query ; scratch.sql · ./run/jev_shell.py · 117 RESUMES, MADE UP NAMES ; SELECT substr(name, 1, 22) AS candidate, ;        round(jev_noul(resume_body, ;          'Has this person worked on fraud, or trust and safety problems?' ;        ), 2) AS score ; FROM pool ; ORDER BY score DESC ; LIMIT 20; ; a question in plain English ; No classifier to train. No index to build.
> * **Structured Reconstruction:**
>   SELECT substr(name, 1, 22) AS candidate,
>          round(jev_noul(resume_body,
>            'Has this person worked on fraud, or trust and safety problems?'
>          ), 2) AS score
>   FROM pool
>   ORDER BY score DESC
>   LIMIT 20;

**🎙️ Spoken Transcript:**
* **[09:32]** So put all the resumes into a database, uh use
* **[09:40]** natural language to query it, iterate over every single one of them and then just figure out which ones match my criteria.
* **[09:50]** So uh I'll go into uh, you know, an actual demo of this exact same one.

💡 **Visual-Speech Alignment:** The yellow-highlighted string inside `jev_noul(...)` corresponds to 'use natural language to query it'.

---

## [09:51 - 10:29] Scene #26: Demo: Jev in SQL
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Brief title header 'Demo: Jev in SQL' followed by a full-screen split terminal/editor demo. Left pane edits `scratch.sql` (comments and SQL query calling `jev_noul(resume_body, 'Has this person worked on fraud, or trust and safety problems?')` on `candidates`, `LIMIT 20`). Right pane runs `jev` DuckDB shell (`./env/bin/python jev_shell.py --no-cache`). Executing `.read` runs across all 117 synthetic resumes in `2.71s wall` (`117 request(s)`, `0 cache hit(s)`, `$0.002922`) and outputs top 20 candidates scoring `0.98` to `0.96`.
> * **On-Screen OCR:** Demo: Jev in SQL ; scratch.sql ; SELECT substr(name, 1, 22) AS candidate, round(jev_noul(resume_body, 'Has this person worked on fraud, or trust and safety problems?'), 2) AS score FROM candidates ORDER BY score DESC LIMIT 20; ; jev + DuckDB resume screening shell ; Functions: jev_noul, jev_noul_c, jev_score, jev_score_conf, jev_choice, jev_choice_p, jev_choice_d, jev_choice_d_conf ; cache: off, every call goes to Jev live ; jev> .read ; reading scratch.sql ; question: Has this person worked on fraud, or trust and safety problems? ; Eitan Shalev 0.98 | Oliver Brandt 0.98 | Elena Vasquez 0.98 | ... | Sage Yilmaz 0.96 ; 20 rows | 2 columns ; [2.71s wall | 117 request(s), 117 question(s), 0 cache hit(s) | 40595+14015 tokens, 22.86s API, $0.002922]
> * **Structured Reconstruction:**
>   -- scratch.sql
>   SELECT substr(name, 1, 22) AS candidate,
>          round(jev_noul(resume_body,
>            'Has this person worked on fraud, or trust and safety problems?'
>          ), 2) AS score
>   FROM candidates
>   ORDER BY score DESC
>   LIMIT 20;
>   
>   # CLI execution in jev + DuckDB shell:
>   jev> .read
>   # Output: 20 rows (scores 0.98 down to 0.96)
>   # [2.71s wall | 117 request(s), 117 question(s), 0 cache hit(s) | 40595+14015 tokens, 22.86s API, $0.002922]

**🎙️ Spoken Transcript:**
* **[09:52]** So here we have a select statement, and so this is against a DuckDB where we have
* **[10:00]** a function that is going to call Jev to figure out what's the probability that someone matches this criteria. We're going to get it a score and then we're going to order by that score.
* **[10:10]** Now I'm going to do about 20, and as I said, these are all fakes, and none of your resumes are in here, I promise. And then here we see, uh, these are very, uh, ML focused,
* **[10:20]** uh, synthetic data as well, so it's not a surprise that we would have, uh, very high hit rates against someone who's worked in fraud, trust, safety problems.

💡 **Visual-Speech Alignment:** Scott highlights lines 11–24 in the left `scratch.sql` pane while describing `jev_noul`, `score`, `ORDER BY score DESC`, and `LIMIT 20`, then runs `.read` in the right pane at 10:12 to display the 20 candidates scoring 0.96–0.98.

---

## [10:29 - 10:50] Scene #27: Demo: change the question
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide framing the live IDE/terminal screenshot under the heading 'Demo: change the question', spotlighting the commented-out line `'Is this person qualified to perform plumbing?'` in `scratch.sql`.
> * **On-Screen OCR:** Demo: change the question ; -- 'Is this person qualified to perform plumbing?'
> * **Structured Reconstruction:**
>   -- Swap active question in scratch.sql:
>   -- 'Has this person worked on fraud, or trust and safety problems?'
>   'Is this person qualified to perform plumbing?'

**🎙️ Spoken Transcript:**
* **[10:29]** Um, but let's look at—let's change this question, let's, uh, be a little bit more adversarial on this one. So a lot of these resumes have the word pipeline in them. So whether
* **[10:40]** it's a data pipeline or an AI pipeline, uh, 'pipe' is going to come out. So let's just ask like, is this person qualified to do plumbing? If you were going to just do a lexical search,
* **[10:50]** it might pick up some of these.

💡 **Visual-Speech Alignment:** The slide zooms onto the second SQL string (`'Is this person qualified to perform plumbing?'`) while Scott explains the adversarial lexical trap ('data pipeline' / 'AI pipeline' vs 'plumbing').

---

## [10:50 - 11:31] Scene #28: Live Demo: Jev in SQL (Adversarial Plumbing Query)
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Back in the live split-screen editor/terminal, the presenter uncomments `'Is this person qualified to perform plumbing?'`, comments out the fraud query, changes `LIMIT 20` to `LIMIT 5`, saves `scratch.sql`, and executes `.read` in the `jev` shell. It scans all 117 resumes in `2.32s wall` (`$0.002890`) and returns top scores of only `0.15` to `0.11`.
> * **On-Screen OCR:** scratch.sql ; SELECT substr(name, 1, 22) AS candidate, round(jev_noul(resume_body, 'Is this person qualified to perform plumbing?'), 2) AS score FROM candidates ORDER BY score DESC LIMIT 5; ; jev> .read ; reading scratch.sql ; question: Is this person qualified to perform plumbing? ; Priya Balasubramanian 0.15 | Kofi Gyimah 0.12 | Daniel Whittaker 0.12 | Sanvi Venkatesan 0.11 | Chiara Silva 0.11 ; 5 rows | 2 columns ; [2.32s wall | 117 request(s), 117 question(s), 0 cache hit(s) | 40997+3967 tokens, 20.94s API, $0.002890]
> * **Structured Reconstruction:**
>   -- scratch.sql (edited)
>   SELECT substr(name, 1, 22) AS candidate,
>          round(jev_noul(resume_body,
>            'Is this person qualified to perform plumbing?'
>          ), 2) AS score
>   FROM candidates
>   ORDER BY score DESC
>   LIMIT 5;
>   
>   # CLI execution in jev + DuckDB shell:
>   jev> .read
>   # Output: 5 rows (scores 0.15 down to 0.11)
>   # [2.32s wall | 117 request(s), 117 question(s), 0 cache hit(s) | 40997+3967 tokens, 20.94s API, $0.002890]

**🎙️ Spoken Transcript:**
* **[10:51]** So we put it into Jev and asked it, you know, of all these ML resumes, let's, you know, trim the limit down to five here,
* **[11:00]** uh, go ahead and run it. And we could see, you know, that, um, very, very low probability on these. So these are ones that we would
* **[11:10]** almost definitely throw out. Uh and you can see the speed, so we went over 117 records, uh we had 2.3 seconds of wall time and spent almost nothing on this query
* **[11:20]** to just iterate over everything. Uh, so Jev really kind of changed the game for us because every place where we're thinking is either this is too expensive
* **[11:30]** or it's too slow, we thought of new places to inject Jev into our pipeline.

💡 **Visual-Speech Alignment:** Scott points to the scores (0.15–0.11) and the bottom status footer (`2.32s wall | 117 request(s) | $0.002890`) as he says '117 records, 2.3 seconds of wall time and spent almost nothing'.

---

## [11:31 - 12:08] Scene #29: Summary: QUICK WORK / DEEP WORK
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Closing summary slide with a yellow-to-teal left gradient bar and two takeaway blocks: 'QUICK WORK' and 'DEEP WORK', signed 'Scott Roberts · Workday'. Around 12:04 the camera cuts to a wide stage shot showing Scott at the podium.
> * **On-Screen OCR:** QUICK WORK ; Decide intent quickly and solve the problem. ; DEEP WORK ; Cut large amounts of data down easily, with plain-language questions anyone can write. ; Scott Roberts · Workday

**🎙️ Spoken Transcript:**
* **[11:31]** And so just to summarize, you know, the two areas that I went through
* **[11:40]** are one, where can we decide very quickly and get to the intent and get the person on their way? And then the second one is to cut down on some of the,
* **[11:50]** you know, really deep work, how do we filter those out for, you know, our customers? And so I hope that this gave you a little bit of insight into the things that you can take
* **[12:00]** back to, you know, your own companies and imagine the things that you can do with Jev and decision models as well. And that's my time. Thank you very much.

💡 **Visual-Speech Alignment:** Scott recaps the two core themes matching the 'QUICK WORK' and 'DEEP WORK' boxes on screen before thanking the audience.

---

## [12:08 - 12:26] Scene #30: Safe harbor & AI Engineer Code Summit Outro
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Wide stage shot shows the 'Safe harbor' legal disclaimer slide briefly (12:08–12:10) as Scott closes his laptop, followed by a fade to the black 'AI Engineer Code Summit — HTTPS://AI.ENGINEER' outro card (12:11–12:26).
> * **On-Screen OCR:** Safe harbor ; AI Engineer Code Summit ; HTTPS://AI.ENGINEER

**🎙️ Spoken Transcript:**

💡 **Visual-Speech Alignment:** Post-talk Safe harbor slide flash and conference outro bumper.

---
