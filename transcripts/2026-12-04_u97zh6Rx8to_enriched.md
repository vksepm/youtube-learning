# Enriched Interleaved Transcript: Should This Merge? — Itamar Friedman, Qodo
**Channel:** AI Engineer | **YouTube URL:** https://www.youtube.com/watch?v=u97zh6Rx8to
**Model:** `gemini-4-hydrogen` | **Processing Mode:** `agentic`

---

## [00:00 - 00:04] Scene #1: Speaker Webcam View
> **[SCREEN INTERPRETATION | Type: `SPEAKER_ONLY`]**
> * **Visual Summary:** At 00:00, a dark placeholder screen with a loading spinner and a small bottom-left webcam inset briefly appears before expanding to a full-screen webcam view of the speaker (Itamar Friedman) wearing glasses and a purple Qodo t-shirt, speaking into a black condenser microphone against a purple gradient backdrop.

**🎙️ Spoken Transcript:**
* **[00:00]** We're probably all playing this game, should this PR merge?

💡 **Visual-Speech Alignment:** The speaker opens with the central question of the presentation directly to the camera just before advancing to the first animated slide.

---

## [00:04 - 00:07] Scene #2: Should this merge?
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 01 / 16 titled 'CODE REVIEW AT AGENT SPEED — Should this merge?' with the speaker webcam overlay in the bottom-left corner. On the right are three animated slot-machine-style PR cards (#4312, #4313, #4314 · PULL TO MERGE). Each card displays 'LGTM - ???' in a purple header, spins through review phrases ('LGTM', 'APPROVE', 'SHIP IT', '+1'), and shows green 'APPROVE' and pink 'BLOCK' buttons at the bottom.
> * **On-Screen OCR:** CODE REVIEW AT AGENT SPEED ; Should this merge? ; LGTM - ??? ; LGTM ; APPROVE ; SHIP IT ; +1 ; #4312 · PULL TO MERGE ; #4313 · PULL TO MERGE ; #4314 · PULL TO MERGE ; APPROVE ; BLOCK ; 01 / 16

**🎙️ Spoken Transcript:**
* **[00:04]** Thanks to all the AI code generation tools out there, we can now take a task, break it down

💡 **Visual-Speech Alignment:** The spinning 'LGTM / APPROVE / SHIP IT' PR cards visually illustrate the 'should this PR merge?' guessing game caused by rapid AI-generated PRs.

---

## [00:07 - 00:49] Scene #3: Agents write PRs faster than humans can read them.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Slide 02 / 16 titled 'THE NEW BOTTLENECK — Agents write PRs faster than humans can read them.' with the speaker webcam in the bottom-right corner. On the left, 'AGENT-AUTHORED PRS ->' streams PR badges (#4512 through #4520) into a central pink-to-purple funnel labeled 'IN QUEUE' (counter rising continuously from 44 PRs at 00:07 to 200 PRs at 00:49) and 'AI-EMPOWERED HUMAN REVIEW'. Above the funnel, a 'TIME TO REVIEW' bar climbs from P50 13h past the 'SLA 24H' threshold ('WITHIN SLA') into 'SLA BREACHED' (reaching 2d 9h). To the right, 'REVIEWED · ONE AT A TIME' lists PR statuses (#4503 APPROVED, #4499 CHANGES REQUESTED, #4505 APPROVED · 2 COMMENTS, #4501 APPROVED · 1 COMMENT, #4497 APPROVED · 5 COMMENTS). Bottom-right caption reads: 'Authoring scaled. Review capacity stayed flat. You need a risk signal before anyone opens the diff.'
> * **On-Screen OCR:** THE NEW BOTTLENECK ; Agents write PRs faster than humans can read them. ; AGENT-AUTHORED PRS -> ; #4512, #4513, #4514, #4515, #4516, #4517, #4518, #4519, #4520 ; TIME TO REVIEW · P50 13h -> 2d 9h ; SLA 24H ; WITHIN SLA ; SLA BREACHED ; IN QUEUE 44 -> 200 PRS -> ; AI-EMPOWERED HUMAN REVIEW ; REVIEWED · ONE AT A TIME ; #4503 APPROVED ; #4499 CHANGES REQUESTED ; #4505 APPROVED · 2 COMMENTS ; #4501 APPROVED · 1 COMMENT ; #4497 APPROVED · 5 COMMENTS ; Authoring scaled. Review capacity stayed flat. ; You need a risk signal before anyone opens the diff. ; qodo ; 02 / 16
> * **Structured Reconstruction:**
>   flowchart LR
>       A[Agent-Authored PRs: #4512..#4520] --> B{In Queue Funnel: 44 to 200+ PRs}
>       B --> C[AI-Empowered Human Review]
>       C --> D[Reviewed One at a Time]
>       D --> E[#4503 Approved]
>       D --> F[#4499 Changes Requested]
>       D --> G[#4505 Approved - 2 Comments]
>       B -.-> H[Time to Review P50: 13h -> 2d 9h / SLA Breached]

**🎙️ Spoken Transcript:**
* **[00:08]** really quickly to many subtasks, act on each one of them quickly, but even simultaneously. Then it means that we have a pile of PRs that we need to deal
* **[00:20]** with and review, and the SLA are getting worse. Now, the first thing you're all probably doing is injecting or using an AI empowered
* **[00:30]** code review tool. That's helpful, most AI code review tools, and Codo is one of them, is providing findings, telling us what's wrong like in different
* **[00:41]** part of the code. That's great, but we're still having humans needing to review that, and that's not good. We have to automate this bottleneck.

💡 **Visual-Speech Alignment:** As the speaker describes PRs piling up and SLAs worsening (00:13–00:22), the visual queue counter climbs past 100 and the 'TIME TO REVIEW' bar flips from 'WITHIN SLA' to 'SLA BREACHED'. When mentioning 'AI empowered code review tool' (00:29–00:35), the funnel labels 'AI-EMPOWERED HUMAN REVIEW' and 'REVIEWED ONE AT A TIME' highlight the remaining human bottleneck.

---

## [00:50 - 01:25] Scene #4: Should this merge?
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Formal title slide for 'AI ENGINEER · 2026', titled 'Should this merge?' with subtitle 'Merge Risk: teaching AI code review when to stop and call a human.' and presenter credit 'Itamar Friedman — CEO & CO-FOUNDER · QODO'. On the right, an animated illustration shows the Qodo mascot dressed as a detective with a magnifying glass inspecting code footprints, orbited by three pill tags: 'BLAST RADIUS', 'COMPLEXITY', and 'DAMAGE'.
> * **On-Screen OCR:** AI ENGINEER · 2026 ; Should this merge? ; Merge Risk: teaching AI code review when to stop and call a human. ; Itamar Friedman ; CEO & CO-FOUNDER · QODO ; qodo ; BLAST RADIUS ; COMPLEXITY ; DAMAGE

**🎙️ Spoken Transcript:**
* **[00:51]** So in this call, I'm going to talk about a killer feature for AI, should this PR merge? It's not only about telling
* **[01:00]** what are the findings that we can act on, rather if it's okay to actually merge? And what's important in order to get there is understanding the merge risk.
* **[01:11]** So we're going to talk about how to teach AI code review, when to stop and stop the PR and not approve it or when it can auto-approve,
* **[01:20]** where it needs to call a human for like high-level judgment or specialty.

💡 **Visual-Speech Alignment:** The subtitle 'Merge Risk: teaching AI code review when to stop and call a human' directly mirrors the speaker's statement at 01:11–01:20.

---

## [01:26 - 02:00] Scene #5: It's not a PR anymore. It's a work package.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Slide titled 'THE UNIT OF CHANGE MOVED — It's not a PR anymore. It's a work package.' Left panel shows a multi-repository dependency DAG titled 'WORK PACKAGE · ONE USER STORY · MERGE ORDER 1 -> 9' across four rows (REPO A, REPO B, REPO C, REPO D), with numbered nodes 1 through 9 connected by dashed edges and animated green highlights. Right panel shows four metric tiles ('9 PRS', '4 REPOS', '100k+ LINES', '93 FINDINGS') and caption 'One real work package from our own codebase: Perforce support.' Bottom caption: 'We split work into PRs to break merge danger into small units — but review must see the package and each PR.'
> * **On-Screen OCR:** THE UNIT OF CHANGE MOVED ; It's not a PR anymore. It's a work package. ; WORK PACKAGE · ONE USER STORY · MERGE ORDER 1 -> 9 ; REPO A: 1, 4, 8 ; REPO B: 2, 5, 7 ; REPO C: 3, 6 ; REPO D: 4, 9 ; 9 PRS ; 4 REPOS ; 100k+ LINES ; 93 FINDINGS ; One real work package from our own codebase: Perforce support. ; We split work into PRs to break merge danger into small units — but review must see the package and each PR.
> * **Structured Reconstruction:**
>   flowchart LR
>       subgraph REPO_A[REPO A]
>           P1((1))
>           P4A((4))
>           P8((8))
>       end
>       subgraph REPO_B[REPO B]
>           P2((2))
>           P5((5))
>           P7((7))
>       end
>       subgraph REPO_C[REPO C]
>           P3((3))
>           P6((6))
>       end
>       subgraph REPO_D[REPO D]
>           P4D((4))
>           P9((9))
>       end
>       P1 --> P2 --> P5 --> P8
>       P1 --> P3 --> P4D --> P9
>       P2 --> P4A --> P6
>       P5 --> P7

**🎙️ Spoken Transcript:**
* **[01:26]** Okay, so, one thing that we talked about and, I guess, like we don't need additional motivation, but it's still important is that these days, like PRs are not getting arriving one by one, there might be arriving nine of them and four
* **[01:40]** different repos and we want them all to be approved all at once. At the same time, there's some usefulness in having the PR unit, for example,
* **[01:51]** if you need to reverse, recover, uh you need to blame a small change that made some issue. So that's why PR are still useful so far.

💡 **Visual-Speech Alignment:** The speaker's reference to 'nine of them and four different repos' (01:36–01:41) maps directly to the '9 PRS' and '4 REPOS' metric tiles and the 9-node graph spanning REPO A through REPO D.

---

## [02:00 - 02:35] Scene #6: Findings tell you what's wrong. Not what could go wrong.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide titled 'TWO DIFFERENT QUESTIONS — Findings tell you what's wrong. Not what could go wrong.' Features two side-by-side cards: left card 'FINDINGS · DEFECTS' ('FIX -> BETTER CODE') lists four items that sequentially animate to checked-off/strikethrough state ('Bug: cancellation swallowed as a fallback result', 'Rule violation: exception handler too broad', 'Requirements gap: provider rendering untested', '+ 24 more critical findings'); right card 'MERGE RISK · SHIPPING' ('DECIDE -> SAFE MERGE') poses three questions ('Can a revert undo it?', 'How far does a failure reach?', 'How bad is it, and what does recovery take?') above a horizontal red-magenta status bar labeled 'STILL HIGH'. Bottom quote: '"Resolving findings does not automatically lower Merge Risk." — HUSSAM LAWIN, QODO'.
> * **On-Screen OCR:** TWO DIFFERENT QUESTIONS ; Findings tell you what's wrong. Not what could go wrong. ; FINDINGS · DEFECTS ; FIX -> BETTER CODE ; Bug: cancellation swallowed as a fallback result ; Rule violation: exception handler too broad ; Requirements gap: provider rendering untested ; + 24 more critical findings ; MERGE RISK · SHIPPING ; DECIDE -> SAFE MERGE ; Can a revert undo it? ; How far does a failure reach? ; How bad is it, and what does recovery take? ; STILL HIGH ; "Resolving findings does not automatically lower Merge Risk." — HUSSAM LAWIN, QODO

**🎙️ Spoken Transcript:**
* **[02:00]** Now we want to automate both the PR process, the PR approval and the work package approval. The first thing is that AI code review
* **[02:10]** tools help us with findings tell us what's wrong with certain parts of the change that we're doing. But in order
* **[02:20]** to automate, we also need to know what can go wrong. These are a different question, for example, can I revert, can I undo what I just pushed? What
* **[02:30]** are the possible failure modes? Is it recoverable? How bad it will be if it goes wrong and so on?

💡 **Visual-Speech Alignment:** As the speaker contrasts findings ('what's wrong') with risk ('what can go wrong', 'can I revert', 'how bad it will be') between 02:10 and 02:34, the left Findings list checks off all defects while the right Merge Risk card remains 'STILL HIGH' with those exact three questions.

---

## [02:36 - 03:03] Scene #7: Damage depends on what the code is for.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Slide titled 'Q1 · POTENTIAL DAMAGE: HOW MUCH DOES IT MATTER? — Damage depends on what the code is for.' Left side diagrams six components: 'payments-api' (HIGH | DECLARED), 'web-app' (MEDIUM | REPO, /billing -> HIGH), 'auth-service' (HIGH? | DISCOVERED), 'docs-site' (LOW | DECLARED), 'shared-lib' (CHANGED; LOW ITSELF -> HIGH VIA WHAT IT REACHES, with dependency arrows to payments-api, web-app, and auth-service), and 'internal-tools' (UNDECLARED, 'Shown as a gap. Never Low.'). Right side lists four numbered rules (01–04) and footer 'Owned by the platform. Read by the Risk Agent and the review cockpit.' Bottom bar displays 'SHIP IN PHASES': '1 Optional: agent judges, gap shown', '2 Repo level', '3 Sub-folder level'.
> * **On-Screen OCR:** Q1 · POTENTIAL DAMAGE: HOW MUCH DOES IT MATTER? ; Damage depends on what the code is for. ; payments-api · HIGH · DECLARED · Owner + reason + verify-after ; web-app · MEDIUM · REPO · /billing -> HIGH ; auth-service · HIGH? · DISCOVERED · A suggestion, with reasoning, until confirmed ; docs-site · LOW · DECLARED · Same diff, different stakes ; shared-lib · CHANGED · LOW ITSELF · HIGH VIA WHAT IT REACHES · Take the highest across dependents ; internal-tools · UNDECLARED · Shown as a gap. Never Low. ; 01 Auto-discovered, with reasoning — or nobody fills it in. ; 02 Declared beats discovered. Folder > repo > discovered. ; 03 Undeclared is never Low. A wrong Low hides damage. ; 04 Score what the change reaches, not only what it touches. ; Owned by the platform. Read by the Risk Agent and the review cockpit. ; SHIP IN PHASES: 1 Optional: agent judges, gap shown | 2 Repo level | 3 Sub-folder level
> * **Structured Reconstruction:**
>   flowchart BT
>       SL[shared-lib: CHANGED / LOW ITSELF -> HIGH VIA WHAT IT REACHES] --> PA[payments-api: HIGH / DECLARED]
>       SL --> WA[web-app: MEDIUM / REPO]
>       SL --> AS[auth-service: HIGH? / DISCOVERED]
>       DS[docs-site: LOW / DECLARED]
>       IT[internal-tools: UNDECLARED / Never Low]

**🎙️ Spoken Transcript:**
* **[02:36]** So there are a few question we want to ask because we don't want just like review merge risk to, merge risk medium. We need to break it down in order to be able to act upon. So the first question we want to ask, what's the potential
* **[02:50]** damage? For example, if you're making a change in a shared library that is in charge of transaction, it's probably worse than something on your documentation.
* **[03:00]** which is important as well, of course, but it's not the same damage.

💡 **Visual-Speech Alignment:** When the speaker compares a change in a 'shared library that is in charge of transaction' against 'documentation' (02:50–03:02), the diagram explicitly depicts 'shared-lib' propagating HIGH damage via 'payments-api' vs. 'docs-site' marked 'LOW | DECLARED · Same diff, different stakes'.

---

## [03:04 - 03:25] Scene #8: How far does it reach? Can we take it back?
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide titled 'MERGE DANGER · Q2 AND Q3 — How far does it reach? Can we take it back?' Split into two sections: left side 'Q2 · BLAST RADIUS' shows expanding concentric radar rings from a glowing center node ('ONE BUTTON') out to 'EVERY CONSUMER' with caption 'If it breaks, how much breaks with it?'; right side 'Q3 · CAN WE RECOVER? ONE-WAY OR TWO-WAY DOOR' shows an open green-lit 'TWO-WAY' door ('Revert the commit and you're back where you started.') next to a shut red-lit 'ONE-WAY' door with an X ('A migration drops a column. A rollback doesn't unsend the emails.').
> * **On-Screen OCR:** MERGE DANGER · Q2 AND Q3 ; How far does it reach? Can we take it back? ; Q2 · BLAST RADIUS ; ONE BUTTON ; EVERY CONSUMER ; If it breaks, how much breaks with it? ; Q3 · CAN WE RECOVER? ONE-WAY OR TWO-WAY DOOR ; TWO-WAY: Revert the commit and you're back where you started. ; ONE-WAY: A migration drops a column. A rollback doesn't unsend the emails. ; FRAMING INSPIRED BY MATT... SKILL

**🎙️ Spoken Transcript:**
* **[03:04]** The second question you want to ask yourself, what is the blast radius? Like what's the reach? What are the user
* **[03:10]** different user stories or different component that this change might impact implicitly? And then we want to understand, is it a one way door or a two-way
* **[03:20]** door? Can we go back and return back? Or once we push this code to production, we cannot go back. One great example, although there are many, is migration
* **[03:24]** of databases that is usually really hard to go back from.

💡 **Visual-Speech Alignment:** The speaker's 'one-way door or a two-way door' and 'migration of databases' example (03:18–03:24) directly align with the Q3 door graphics and the text 'A migration drops a column.'

---

## [03:25 - 03:32] Scene #9: Speaker Webcam View
> **[SCREEN INTERPRETATION | Type: `SPEAKER_ONLY`]**
> * **Visual Summary:** Full-screen webcam shot of the speaker transitioning to the fourth risk question (complexity).

**🎙️ Spoken Transcript:**
* **[03:25]** Now, the last thing I want you to think about is complexity. It's important. By the way, size doesn't mean

💡 **Visual-Speech Alignment:** The full-screen speaker introduces the next slide's headline thesis ('size doesn't mean complexity') right before the slide appears at 03:33.

---

## [03:33 - 04:08] Scene #10: Size isn't complexity.
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide titled 'Q4 · HOW HARD IS IT TO GET RIGHT? — Size isn't complexity.' Compares two diff snippets side-by-side: left card ('1 LINE CHANGED', 'Complexity: High') shows a complex regex lookaround diff with caption 'Lookarounds, edge cases, every caller's input.'; middle card ('+3,214 -3,214 · 84 FILES', 'Complexity: Low') shows repetitive Python import path renames with caption 'A mechanical rename. Big diff, nothing to reason about.' Right column separates 'COUNTS' ('Interacting conditions and states', 'Concurrency, ordering, retries', 'Subtle algorithms and invariants') from 'DOESN'T COUNT' ('Lines changed, files touched', 'Reach (that's Q2)', 'What it's for (that's Q1)'). Bottom caption: 'The one question diff size lies about. It's also where agents slip — and reviewers skim.'
> * **On-Screen OCR:** Q4 · HOW HARD IS IT TO GET RIGHT? ; Size isn't complexity. ; 1 LINE CHANGED · Complexity High ; Lookarounds, edge cases, every caller's input. ; +3,214 -3,214 · 84 FILES · Complexity Low ; A mechanical rename. Big diff, nothing to reason about. ; COUNTS: Interacting conditions and states | Concurrency, ordering, retries | Subtle algorithms and invariants ; DOESN'T COUNT: Lines changed, files touched | Reach (that's Q2) | What it's for (that's Q1) ; The one question diff size lies about. It's also where agents slip — and reviewers skim.
> * **Structured Reconstruction:**
>   # High Complexity (1 LINE CHANGED)
>   - re.match(r"^[a-z]+$", name)
>   + re.match(r"^(?!.*--)[a-z0-9_]{3,20}$", name)
>   
>   # Low Complexity (+3,214 -3,214 · 84 FILES)
>   - from billing.format import fmt
>   + from billing.utils import fmt
>   - from billing.format import fmt
>   + from billing.utils import fmt
>   - from billing.format import fmt
>   + from billing.utils import fmt

**🎙️ Spoken Transcript:**
* **[03:33]** complexity. Of course, there is correlation. But you can have like some uh change, algorithm change or concurrency uh change, ordering
* **[03:50]** uh change and things like that uh that are really complex. And the problem is that not only human could, you know, have higher chance to
* **[04:00]** to have issues understanding it but also AI. So, you might want to treat differently that the PR of high complexity or low complexity.

💡 **Visual-Speech Alignment:** The speaker's examples of 'algorithm change or concurrency change, ordering change' (03:43–03:51) correspond to the 'COUNTS' panel on the right, and 'not only human... but also AI' aligns with the bottom caption 'It's also where agents slip — and reviewers skim.'

---

## [04:09 - 04:43] Scene #11: Three orthogonal questions, not one score.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Slide titled 'PUTTING IT TOGETHER · THE RISK AGENT — Three orthogonal questions, not one score.' Left side shows an animated 3-axis radar triangle plotting 'BLAST RADIUS' (top), 'COMPLEXITY' (bottom-left), and 'DAMAGE' (bottom-right), cycling through three sample shapes labeled underneath: 'Auth rule in a shared helper -> HIGH · HUMAN REVIEW', 'New scheduling algorithm -> HIGH · HUMAN REVIEW', and 'Shared CSS spacing tweak -> MEDIUM · CAN AUTO-APPROVE'. Right side shows three stacked definition boxes ('01 BLAST RADIUS: How far can a fault reach?', '02 BEHAVIORAL COMPLEXITY: How hard is the change to get right? Not lines changed.', '03 POTENTIAL DAMAGE: How bad is it where it lands? Criticality, consequence, recovery.') and footer 'THE SHAPE IS A PICTURE · TWO DECISION TABLES · UNKNOWN IS NEVER SAFE.'
> * **On-Screen OCR:** PUTTING IT TOGETHER · THE RISK AGENT ; Three orthogonal questions, not one score. ; BLAST RADIUS ; COMPLEXITY ; DAMAGE ; Auth rule in a shared helper -> HIGH · HUMAN REVIEW ; New scheduling algorithm -> HIGH · HUMAN REVIEW ; Shared CSS spacing tweak -> MEDIUM · CAN AUTO-APPROVE ; 01 BLAST RADIUS: How far can a fault reach? ; 02 BEHAVIORAL COMPLEXITY: How hard is the change to get right? Not lines changed. ; 03 POTENTIAL DAMAGE: How bad is it where it lands? Criticality, consequence, recovery. ; THE SHAPE IS A PICTURE · TWO DECISION TABLES ; UNKNOWN IS NEVER SAFE.
> * **Structured Reconstruction:**
>   flowchart TD
>       PR[Pull Request / Work Package] --> RA[The Risk Agent]
>       RA --> Q1[01 Blast Radius: How far can a fault reach?]
>       RA --> Q2[02 Behavioral Complexity: How hard is the change to get right?]
>       RA --> Q3[03 Potential Damage: How bad is it where it lands?]
>       Q1 --> DT[Two Decision Tables / Orthogonal Shape]
>       Q2 --> DT
>       Q3 --> DT
>       DT --> R1[High -> Human Review]
>       DT --> R2[Medium/Low -> Can Auto-Approve]

**🎙️ Spoken Transcript:**
* **[04:09]** So kind of recap, and I'm going to summarize into three topics: blast radius, behavioral complexity and potential damage.
* **[04:20]** These three are orthogonal, and that's why each one of them is useful. Considering if you, especially if you consider blast radius as the reach and not, you know, business
* **[04:30]** criticality, I put that in the potential damage. So, these are the three things you want to teach your AI code review tool to be able to estimate in high accuracy
* **[04:40]** in order to automate the pull request process, pull request review process.

💡 **Visual-Speech Alignment:** The speaker clarifies the orthogonality between blast radius ('reach') and potential damage ('business criticality') while boxes 01 and 03 on the right define those exact distinctions.

---

## [04:44 - 04:58] Scene #12: Put the signal where triage already happens.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide titled 'FACTOR ONE, ALREADY SHIPPED — Put the signal where triage already happens.' Left side shows a GitHub-style 'PULL REQUESTS · 5 OPEN' queue with PR titles and colored blast-radius badges ('Fix typo in onboarding copy' -> BLAST · SMALL, 'Add retry to webhook dispatcher' -> BLAST · MEDIUM, 'One-line Terraform change: shared VPC' -> BLAST · LARGE, 'Bump lint config' -> BLAST · SMALL, 'Persist resolving commit on findings' -> BLAST · MEDIUM) and caption 'A label isn't enough. Every factor ships with its reason.' Right side lists four bullet points ('Native label in GitHub, GitLab and Azure DevOps', 'Built on the review-effort judge', 'One label per PR. It only goes up.', 'Drives auto-approve: Small + no high findings') above a pink quote card 'THE FIRST QUESTION DEVS ASKED: "Why Medium?"'.
> * **On-Screen OCR:** FACTOR ONE, ALREADY SHIPPED ; Put the signal where triage already happens. ; PULL REQUESTS · 5 OPEN ; Fix typo in onboarding copy | BLAST · SMALL ; Add retry to webhook dispatcher | BLAST · MEDIUM ; One-line Terraform change: shared VPC | BLAST · LARGE ; Bump lint config | BLAST · SMALL ; Persist resolving commit on findings | BLAST · MEDIUM ; A label isn't enough. Every factor ships with its reason. ; Native label in GitHub, GitLab and Azure DevOps ; Built on the review-effort judge ; One label per PR. It only goes up. ; Drives auto-approve: Small + no high findings ; THE FIRST QUESTION DEVS ASKED: "Why Medium?"

**🎙️ Spoken Transcript:**
* **[04:44]** So, once you have these, okay, the first thing that people think about
* **[04:50]** is putting them in the labels for triage. I think it's important, but it's not enough. It doesn't like enable you enough information to act on it.

💡 **Visual-Speech Alignment:** The caption 'A label isn't enough. Every factor ships with its reason' and the 'Why Medium?' callout correspond directly to the speaker's critique that labels alone lack actionable context.

---

## [04:59 - 05:50] Scene #13: Explain it like a senior reviewer would.
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide titled 'A REAL READOUT · ONE OF OUR PRS — Explain it like a senior reviewer would.' Left side displays a rendered 'MERGE RISK ASSESSMENT · BY QODO' PR comment card showing 'Merge risk: Medium', one-line factor justifications for Blast radius (High), Behavioral complexity (Medium), and Potential damage (Medium), 'Review priorities', an 'EVIDENCE: PARTIAL' warning bar ('Resolve outstanding evidence gaps before approval.'), and four action/collapsible links ('FULL REPORT', 'SUPPORTING CODE', 'CHECKS', 'COPY-TO-AGENT PROMPT'). Right side lists four numbered design principles ('1 Rating first', '2 One reason per factor', '3 Where to look', '4 What we don't know').
> * **On-Screen OCR:** A REAL READOUT · ONE OF OUR PRS ; Explain it like a senior reviewer would. ; MERGE RISK ASSESSMENT · BY QODO ; Merge risk: Medium ; Blast radius: High — two capabilities; attribution analysis and resolved-finding review integration. ; Behavioral complexity: Medium — persistence, legacy/v2 rendering, provider compatibility branches. ; Potential damage: Medium — recoverable, but a rollback alone does not repair persisted values. ; Review priorities: keep the resolving commit across updates; verify provider-specific rendering; make sure cancellation isn't swallowed as a fallback. ; EVIDENCE: PARTIAL | Resolve outstanding evidence gaps before approval. ; FULL REPORT · SUPPORTING CODE · CHECKS · COPY-TO-AGENT PROMPT ; 1 Rating first: Readable in 20 seconds. ; 2 One reason per factor: Linked to the code that supports it. ; 3 Where to look: Recommended review depth and checks. ; 4 What we don't know: Evidence gaps, said out loud.
> * **Structured Reconstruction:**
>   ### Merge risk: Medium
>   - **Blast radius: High** — two capabilities; attribution analysis and resolved-finding review integration.
>   - **Behavioral complexity: Medium** — persistence, legacy/v2 rendering, provider compatibility branches.
>   - **Potential damage: Medium** — recoverable, but a rollback alone does not repair persisted values.
>   
>   **Review priorities:** keep the resolving commit across updates; verify provider-specific rendering; make sure cancellation isn't swallowed as a fallback.
>   
>   **EVIDENCE: PARTIAL** — Resolve outstanding evidence gaps before approval.
>   
>   [FULL REPORT] · [SUPPORTING CODE] · [CHECKS] · [COPY-TO-AGENT PROMPT]

**🎙️ Spoken Transcript:**
* **[04:59]** what you want is like a senior reviewer level of description, it means not too much, not too little, concise. So here's an example of how you can do it.
* **[05:11]** Merge risk overall medium because blast radius is high, complexity is medium and potential damage is medium. And here's a little like one sentence of information
* **[05:21]** for each and maybe some summary or property or what to do next. I do feel it's useful if you have more information that you can link to, like a
* **[05:30]** full report supporting code and checks, whatever, which is to justify this. And also very useful to have some prompt for an agent if it wants to, you know,
* **[05:40]** try to make a change that moves the merge risk from medium to low. We'll talk about it. That's like one of the major use cases for this estimation.

💡 **Visual-Speech Alignment:** The speaker walks line-by-line through the readout card: rating and one-sentence factor explanations (05:11–05:23), 'full report, supporting code, checks' links (05:28–05:34), and 'COPY-TO-AGENT PROMPT' (05:35–05:46).

---

## [05:51 - 06:37] Scene #14: Risk is re-scored every review round.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Slide titled 'MITIGATE, THEN RE-ASSESS · A REAL PR — Risk is re-scored every review round.' Depicts a 3-column iterative workflow on PR `CODIUM-AI/PR-AGENT-PRO #8310` (`INTERNAL DOGFOODING`): '1 · ASSESS' (round 1 `a2c09d9`: Blast radius Medium, Complexity Medium, Potential damage Medium -> Risk: Medium, 'Qodo also finds 4 real correctness bugs.'); '2 · MITIGATE' (contrasts 'FOCUSED · CHOSEN HERE: Fix the findings. The author fixed all four bugs, each pinned by a test.' with 'BROADER · FOR A WORK PACKAGE: Feed the risk report to your coding agent. It changes the design across PRs.'); '3 · RE-ASSESS' (round 2 `47bcd20`: Blast radius `-> Small`, Complexity `^ High`, Potential damage `Medium` -> 'Risk: still Medium', 'The fixes narrowed the reach, but added an ordering dependency.'). Bottom caption: 'Fixing findings changed the shape, not the verdict. Show the change every review round. Still High? A human reviews.'
> * **On-Screen OCR:** MITIGATE, THEN RE-ASSESS · A REAL PR ; Risk is re-scored every review round. ; 1 · ASSESS (round 1 a2c09d9): Blast radius Medium, Complexity Medium, Potential damage Medium -> Risk: Medium. Qodo also finds 4 real correctness bugs. ; 2 · MITIGATE: FOCUSED · CHOSEN HERE — Fix the findings. The author fixed all four bugs, each pinned by a test. | BROADER · FOR A WORK PACKAGE — Feed the risk report to your coding agent. It changes the design across PRs. ; 3 · RE-ASSESS (round 2 47bcd20): Blast radius -> Small, Complexity ^ High, Potential damage Medium -> Risk: still Medium. The fixes narrowed the reach, but added an ordering dependency. ; Fixing findings changed the shape, not the verdict. Show the change every review round. Still High? A human reviews. ; CODIUM-AI/PR-AGENT-PRO #8310 · INTERNAL DOGFOODING
> * **Structured Reconstruction:**
>   flowchart LR
>       A[1. Assess - Round 1 a2c09d9: Blast Medium, Complexity Medium, Damage Medium -> Risk: Medium] --> B[2. Mitigate: Fix 4 correctness bugs OR Feed risk report to coding agent]
>       B --> C[3. Re-Assess - Round 2 47bcd20: Blast Small, Complexity High, Damage Medium -> Risk: still Medium]
>       C -->|If Still High| D[Human Reviews]

**🎙️ Spoken Transcript:**
* **[05:51]** Okay? Now, once you have this risk, I suggest it's not a one-time thing, that you run at the end of the review and decide
* **[06:00]** to merge or not. Basically what you want to do is being able to mitigate and act upon. And it also helps you to change the mindset of your developers. If you can reach the same specification,
* **[06:11]** especially if it's exactly the same, but even similar specification but with lower risk, that's exactly what you want to do in order to automate. So basically, you
* **[06:20]** want this estimation to be independent to the findings review. You can have them in one commit if you don't want too many commits. But I suggest to also have it independent. Because
* **[06:30]** you want to have the risk being mitigated if possible and then reestimated again. And that's like a separate unit.

💡 **Visual-Speech Alignment:** The speaker emphasizes mitigating risk and re-estimating iteratively rather than running a single check at the end, mirroring the Assess -> Mitigate -> Re-Assess loop shown across rounds 1 and 2.

---

## [06:38 - 08:00] Scene #15: Risk decides who reviews, and how deep.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Slide titled 'POLICY · STRONG DEFAULT, CONFIGURABLE — Risk decides who reviews, and how deep.' On the left, the Qodo mascot sits at a judge's bench labeled 'MERGE RISK' with a gavel. On the right, PRs are routed into three horizontal policy lanes with animated colored squares flowing through: green 'LOW · AUTO-APPROVE' ('Only if findings pass too. Unknown never does.'), yellow 'MEDIUM · FOCUSED REVIEW' ('The riskiest parts first. Minutes, not an hour.'), and pink/red 'HIGH · DEEP GUIDED REVIEW' ('A human — even with zero findings.', with a 'HUMAN REVIEWER' badge). Bottom banner: 'L4 · Verified, bounded autonomy: routine calls run alone, risky ones escalate.'
> * **On-Screen OCR:** POLICY · STRONG DEFAULT, CONFIGURABLE ; Risk decides who reviews, and how deep. ; MERGE RISK ; LOW · AUTO-APPROVE: Only if findings pass too. Unknown never does. ; MEDIUM · FOCUSED REVIEW: The riskiest parts first. Minutes, not an hour. ; HIGH · DEEP GUIDED REVIEW: A human — even with zero findings. (HUMAN REVIEWER) ; L4 Verified, bounded autonomy: routine calls run alone, risky ones escalate.
> * **Structured Reconstruction:**
>   flowchart LR
>       MR[Merge Risk Policy Judge] -->|Low + Findings Pass| L1[Green Lane: Low · Auto-Approve]
>       MR -->|Medium| L2[Yellow Lane: Medium · Focused Review - Riskiest parts first]
>       MR -->|High or Unknown| L3[Red Lane: High · Deep Guided Review - Human Reviewer even with zero findings]

**🎙️ Spoken Transcript:**
* **[06:38]** Now, eventually when you have that, this is the framework I suggest to think about. You're probably not going to automate your entire software. But you want to have three lanes. In case of low risk,
* **[06:50]** then you want to, even if it's just 30%, by the way, you want to auto approve. That's amazing because that lane of 30% have really high throughput, right?
* **[07:00]** because it's auto-approved and you can make it more than 30% because of it, eventually on the overall throughput. And then, if you think about additional lane,
* **[07:10]** I actually suggest to divide into two: medium and high, and why? Because you might want to have different policies, if it's medium, maybe you want
* **[07:20]** a human reviewer on the PR or on the work package as a whole. But if it's high, not only you want a reviewer on the PR, maybe on the work package, maybe
* **[07:30]** you want to review also the specification, the plans, and so on, okay? So you choose your policy, but these are the three lanes, and this
* **[07:40]** is the setup that will actually help you to push towards software factory, level 4 of automation. Because now that when you have this, basically what you're
* **[07:50]** trying to do is have as many PRs in the green lane, and then less in the yellow and as much as possible, less in the red, although I don't think like in the near future it will be zero, of course.

💡 **Visual-Speech Alignment:** The speaker explicitly references the 'three lanes' (green, yellow, red) and 'level 4 of automation' (07:40–07:55), matching the three animated tracks and the 'L4' footer on screen.

---

## [08:01 - 08:53] Scene #16: How to build a risk signal people trust.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide titled 'FIVE LESSONS, EACH ONE PAID FOR — How to build a risk signal people trust.' Presents five numbered cards in a horizontal row, with an animated border cycling sequentially across cards 01 through 05: '01 Orthogonal beats one number', '02 Explain, don't label', '03 Unknown is not Low', '04 Score the package', and '05 Make it composable'.
> * **On-Screen OCR:** FIVE LESSONS, EACH ONE PAID FOR ; How to build a risk signal people trust. ; 01 Orthogonal beats one number: Three factors you can argue with. One score hides the Terraform one-liner. ; 02 Explain, don't label: A reason per factor, linked to code, plus where to look. Pictures over walls of text. ; 03 Unknown is not Low: Partial evidence and undeclared criticality are said out loud, never rounded down. ; 04 Score the package: Each PR as a unit, and the work package as a whole: merge order, cross-PR interactions. ; 05 Make it composable: Every part can be turned off. Bring your own blast-radius agent, keep the policy.

**🎙️ Spoken Transcript:**
* **[08:01]** So, kind of summarizing orthogonal metrics is better than one number because you can act on and explain. You
* **[08:10]** don't only want the label, you want explanation. Do not allow unknown. That's high risk and improve your software factory and all the signals you can bring
* **[08:20]** to make it high accuracy signal. You want to score to PR, but you also want to score a work package. You don't want PRs that are not going to be used because other parts of the PRs are going
* **[08:30]** to be wasted. Don't tell me that it's easy these days to change code etc. Let's talk about a different talk about software drift and if it is really easy
* **[08:40]** to fight that drift with AI. And then eventually, I'm suggesting to make this signal, the ultimate signal of merge risk as composable,
* **[08:50]** independent because you might want to rerun it quite a few times.

💡 **Visual-Speech Alignment:** The speaker walks sequentially through all five cards (01 Orthogonal -> 02 Explain -> 03 Unknown -> 04 Score the package -> 05 Make it composable) from 08:01 to 08:53.

---

## [08:54 - 09:26] Scene #17: L4 isn't humans watching. It's the system knowing when to call one.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Purple closing slide titled 'THE TAKEAWAY' displaying large white text 'L4 isn't humans watching. It's the system knowing when to call one.', a 'THANK YOU' badge, 'QODO.AI', 'Itamar Friedman · Qodo', and an illustration on the right of the Qodo mascot meditating in a white circle.
> * **On-Screen OCR:** THE TAKEAWAY ; L4 isn't humans watching. ; It's the system knowing when to call one. ; THANK YOU ; QODO.AI ; Itamar Friedman · Qodo ; qodo

**🎙️ Spoken Transcript:**
* **[08:54]** So basically as you are on your process to automate your software development and want to reach L4 automation. The idea is that humans are not watching and making all the little annoying
* **[09:10]** judgment points like reviewing every PR. It's about system that knows when to call a human. Okay, and that's exactly what we talk about today and why merge risk is a killer signal,
* **[09:20]** the ultimate signal for that. Okay, the talk ended, but I do have some appendix for those who want to hear a bit more.

💡 **Visual-Speech Alignment:** The speaker reads and expands on the slide's exact headline ('L4 isn't humans watching. It's the system knowing when to call one.') before transitioning into the appendix slides.

---

## [09:27 - 09:56] Scene #18: The author can't grade its own merge.
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Slide titled 'APPENDIX · SEPARATION OF DUTIES — The author can't grade its own merge.' Top half contrasts 'CODING AGENT' ('Goal: finish this task', green box around 'TASK A + TESTS' while B, C, D remain dark; 'Its self-check passes. It only measures the task it is optimizing. The damage lands in capabilities it never looks at.') against 'INDEPENDENT RISK AGENT' ('Goal: what else could break', inspecting A, B, C, D; 'Reach found: 3 capabilities · HIGH · HUMAN. Assesses the whole system, with no stake in the task getting merged.'). Bottom half displays four academic/industry research cards: 'SELF-GATES ONE BAD TASK' (Chen et al. 2025), 'SHARED CONTEXT CUTS BOTH WAYS' (Chen et al. 2026 — 6.8 points), 'MODELS FAVOR THEIR OWN WORK' (Panickssery et al. · NeurIPS 2024), and 'TRUSTED MONITORING' (Greenblatt et al. 2024).
> * **On-Screen OCR:** APPENDIX · SEPARATION OF DUTIES ; The author can't grade its own merge. ; CODING AGENT | Goal: finish this task | TASK A + TESTS | B | C | D ; Its self-check passes. It only measures the task it is optimizing. The damage lands in capabilities it never looks at. ; INDEPENDENT RISK AGENT | Goal: what else could break | A | B | C | D ; Reach found: 3 capabilities · HIGH · HUMAN. Assesses the whole system, with no stake in the task getting merged. ; SELF-GATES ONE BAD TASK: An agent that accepts its own edits by scoring the active task looks stable only because it rejects half the fixes of them. Drop the gate and it breaks other tasks. (CHEN ET AL. 2025 · DEEPSWE-MILA 2025) ; SHARED CONTEXT CUTS BOTH WAYS: A rule learned for SQL tasks cut accuracy on a tool-use task by 6.8 points — before that task ever arrived. (CHEN ET AL. 2026) ; MODELS FAVOR THEIR OWN WORK: LLM evaluators rate their own generations higher, and the bias grows with how well they recognize them. (PANICKSSERY ET AL. 2024 · NEURIPS 2024) ; TRUSTED MONITORING: A separate trusted model watches the untrusted model's code and escalates the suspicious cases to a human. (GREENBLATT ET AL. 2024)
> * **Structured Reconstruction:**
>   flowchart LR
>       subgraph CodingAgent[Coding Agent - Goal: Finish This Task]
>           TA[Task A + Tests] --> SC[Self-Check Passes]
>       end
>       subgraph RiskAgent[Independent Risk Agent - Goal: What Else Could Break]
>           SYS[System Capabilities A, B, C, D] --> RF[Reach Found: 3 Capabilities -> HIGH · HUMAN]
>       end
>       CodingAgent -. vs .- RiskAgent

**🎙️ Spoken Transcript:**
* **[09:27]** So, first of all, one thing I'm hearing, why not, you know, use a coding agent to score themselves, provide their own merge risk? So, there's plenty of papers and tweets out there, basically, just one example, if you do that in the same session,
* **[09:40]** then there is bias there inside the session itself that agents and LLMs love to comply with. And even the harness
* **[09:50]** itself has some bias that you want to counterpart, okay? I suggest you look for some material and you'll find.

💡 **Visual-Speech Alignment:** The speaker cites 'plenty of papers' and in-session/harness bias (09:33–09:52), pointing visually to the four citation cards along the bottom and the Coding Agent vs. Independent Risk Agent comparison above.

---

## [09:57 - 11:12] Scene #19: Risk lives where triage happens: PR labels.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide titled 'APPENDIX · REAL PRS · INTERNAL DOGFOODING — Risk lives where triage happens: PR labels.' Compares two GitHub PR label sets side-by-side: left 'PR #8146 · ENHANCEMENT · ROUTER MODEL CONFIG' ('Blast radius: Large', 'Complexity: Low', 'enhancement', 'Potential Damage: Medium', 'Qodo: eligible for approval', 'Risk: Medium'; summary 'One setting, two capabilities reach it. Simple change, recoverable.'; status 'RISK · MEDIUM | ELIGIBLE FOR APPROVAL') versus right 'PR #8310 · BUG FIX · APPROVAL GUARDS' ('Blast radius: Small', 'bug', 'Complexity: High', 'Potential Damage: Medium', 'Risk: Medium'; summary 'Fixes narrowed the reach, but added an ordering dependency.'; status 'RISK · MEDIUM | NOT ELIGIBLE YET'). Bottom bar reads: 'Same rating, different shape. Labels re-run every review round; eligibility is re-earned each time. The comment explains why.' (Page marker A3).
> * **On-Screen OCR:** APPENDIX · REAL PRS · INTERNAL DOGFOODING ; Risk lives where triage happens: PR labels. ; PR #8146 · ENHANCEMENT · ROUTER MODEL CONFIG ; Labels: Blast radius: Large | Complexity: Low | enhancement | Potential Damage: Medium | Qodo: eligible for approval | Risk: Medium ; One setting, two capabilities reach it. Simple change, recoverable. ; RISK · MEDIUM | ELIGIBLE FOR APPROVAL ; PR #8310 · BUG FIX · APPROVAL GUARDS ; Labels: Blast radius: Small | bug | Complexity: High | Potential Damage: Medium | Risk: Medium ; Fixes narrowed the reach, but added an ordering dependency. ; RISK · MEDIUM | NOT ELIGIBLE YET ; Same rating, different shape. Labels re-run every review round; eligibility is re-earned each time. The comment explains why. ; A3
> * **Structured Reconstruction:**
>   | Attribute | PR #8146 (Enhancement - Router Model Config) | PR #8310 (Bug Fix - Approval Guards) |
>   | :--- | :--- | :--- |
>   | **Blast Radius** | Large | Small |
>   | **Complexity** | Low | High |
>   | **Potential Damage** | Medium | Medium |
>   | **Overall Risk** | Medium | Medium |
>   | **Approval Eligibility** | `Qodo: eligible for approval` | `NOT ELIGIBLE YET` |
>   | **Summary** | One setting, two capabilities reach it. Simple change, recoverable. | Fixes narrowed the reach, but added an ordering dependency. |

**🎙️ Spoken Transcript:**
* **[09:57]** The second thing is like how these labels could look like. I got this question a few times. And I suggest not only to put the label of the risk, but actually putting the labels that are the independent
* **[10:10]** orthogonal metrics. It really helps with different type of automation. So this is how it could look like. And then another question is why is the left side, the
* **[10:20]** left example got Qodo eligible for approval and the right side did not. Yeah, the risk is the same but orthogonal are different. Is it because of that? Spoiler,
* **[10:31]** no. So, indeed complexity is high versus low, blast radius large versus small, um but potential damage is medium and I think it's one of the most important by the way
* **[10:40]** metrics out of the three. Um but it's not because of these differences. Because I want to make sure that do not mistake the fact that I think that merge risk
* **[10:50]** is a very important signal with the fact that there should be other signals. For example, were all the rest of the findings being addressed. Doesn't mean like agreeing with
* **[11:00]** everything, but being addressed. Security, AI code review findings and so on. This is by the way the kind of findings and merge risk information that you
* **[11:10]** can get from Qodo. Everything I just presented so far, you can get from Qodo.

💡 **Visual-Speech Alignment:** The speaker directly contrasts the left card ('PR #8146', labeled 'Qodo: eligible for approval') with the right card ('PR #8310', 'NOT ELIGIBLE YET') between 10:18 and 10:50, explaining that both share 'Risk: Medium' while differing in Blast Radius and Complexity, and that approval eligibility also depends on addressing other review findings.

---

## [11:13 - 11:41] Scene #20: Every label comes with its reason.
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide titled 'APPENDIX · EXPLAINABILITY · INTERNAL DOGFOODING — Every label comes with its reason.' Left side displays a real GitHub PR UI screenshot (`qodo-pantoai-1` comment on a PR with top labels `Risk: Pending`, `Medium: Risk (partial)`, `Medium potential damage`, `Medium complexity`, `Large blast radius`). Inside the `Merge Risk Assessment` comment box: `Medium risk`, one-line summaries for Blast radius (`High · 2 capabilities`), Behavioral complexity (`Medium · Compatibility cases, interacting branches`), and Potential damage (`Medium · Recoverable`), followed by three collapsed accordion sections (`Risk overview`, `Risk mitigation`, `Risk analysis report`). Right side lists four numbered callouts (`1 Labels for triage`, `2 One overall rating`, `3 Three factors, each with a reason`, `4 Depth on demand`) and footer `SOURCE: CODIUM-AI/PR-AGENT-PRO · RISK AGENT · HUSSAM LAWIN`.
> * **On-Screen OCR:** APPENDIX · EXPLAINABILITY · INTERNAL DOGFOODING ; Every label comes with its reason. ; Merge Risk Assessment ; Medium risk ; Blast radius: High · 2 capabilities ; Behavioral complexity: Medium · Compatibility cases, interacting branches ; Potential damage: Medium · Recoverable ; > Risk overview ; > Risk mitigation ; > Risk analysis report ; 1 Labels for triage: Overall risk and each factor land as PR labels: PR lists and workflows can filter on them. ; 2 One overall rating: Medium risk, at a glance. ; 3 Three factors, each with a reason: Blast radius High - 2 capabilities; Complexity Medium - interacting branches; Damage Medium - recoverable. ; 4 Depth on demand: Overview, mitigation and the full report stay folded. ; SOURCE: CODIUM-AI/PR-AGENT-PRO · RISK AGENT · HUSSAM LAWIN

**🎙️ Spoken Transcript:**
* **[11:13]** So this is how Qodo looks like, as it's one user interface, we have a few. Basically, Qodo will give you like the general risk and this is in addition to the label of course. And give you like high level, really high level explanation about the blast radius,
* **[11:30]** behavioral complexity, potential damage. And if you open it up, there will be that one sentence that I talked about. And even there is more information that you can get and that helps humans and agents
* **[11:40]** if they want to dig into.

💡 **Visual-Speech Alignment:** The speaker describes the general risk rating ('2 One overall rating'), the three factor summaries ('3 Three factors, each with a reason'), and the expandable sections ('4 Depth on demand': Risk overview, Risk mitigation, Risk analysis report) shown in the GitHub PR screenshot.

---

## [11:41 - 11:42] Scene #21: Speaker Webcam View
> **[SCREEN INTERPRETATION | Type: `SPEAKER_ONLY`]**
> * **Visual Summary:** Brief closing cut back to the full-screen webcam view of the speaker as the video ends.

**🎙️ Spoken Transcript:**

💡 **Visual-Speech Alignment:** Final visual sign-off frame after the speaker concludes his explanation of the Qodo UI.

---
