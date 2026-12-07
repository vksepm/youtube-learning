# Enriched Interleaved Transcript: One Rule, One Throwaway Skill: Agent Migrations with ast-grep — Justin Poehnelt, Helen’s Foundry
**Channel:** AI Engineer | **YouTube URL:** https://www.youtube.com/watch?v=BLXKd0IUqM8
**Model:** `gemini-4-hydrogen` | **Processing Mode:** `agentic`

---

## [00:00 - 00:11] Scene #1: AI Engineer Code Summit - Intro Bumper
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Opening conference title cards on a black background featuring the AI Engineer Code Summit logo, followed by 'PRESENTED BY Google DeepMind' and a 'PLATINUM SPONSORS' card displaying logos for AWS, Devin, databricks, exa, FACTORY, and Sonar.
> * **On-Screen OCR:** AI Engineer Code Summit ; PRESENTED BY Google DeepMind ; PLATINUM SPONSORS ; aws ; Devin ; databricks ; exa ; FACTORY ; Sonar

**🎙️ Spoken Transcript:**

💡 **Visual-Speech Alignment:** Silent conference intro bumper prior to the speaker taking the podium.

---

## [00:11 - 00:48] Scene #2: AI Engineer Code Summit Podium
> **[SCREEN INTERPRETATION | Type: `SPEAKER_ONLY`]**
> * **Visual Summary:** Full-frame shot of the speaker standing on stage next to a podium displaying the 'AI Engineer Code Summit' logo against a dark blue curtain, polling the audience with hand gestures.
> * **On-Screen OCR:** AI Engineer Code Summit

**🎙️ Spoken Transcript:**
* **[00:13]** First off, I want to start by asking how many people here have a code migration going on in their codebase? A few of you.
* **[00:20]** How many are doing that to fight slop or other tech debt in your codebase? All right, so about half the room again here.
* **[00:29]** How many people start something every time like a Fable 5.2 comes out and they're like, 'I need to go fix all this part of my codebase or do something different'? So a couple people here now. All right.
* **[00:40]** So I'm going to talk about how to use skills, some static analysis to make your migrations a little easier, hopefully get you to a point where you have less

💡 **Visual-Speech Alignment:** The speaker opens by polling the audience about ongoing code migrations, fighting AI slop, and refactoring after new model releases before transitioning to the slide deck.

---

## [00:48 - 01:11] Scene #3: One rule, one throwaway skill
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Title slide displayed in a split conference layout with the speaker on the bottom-left and 'AI Engineer Code Summit / PRESENTED BY Google DeepMind' branding on the left, 'NOVEMBER 10, 2026 / Fighting Slop' at the bottom, and the main dark title card on the right.
> * **On-Screen OCR:** One rule, one throwaway skill ; Agent migrations to Effect with ast-grep ; Justin Poehnelt - @jpoehnelt ; 1 ; NOVEMBER 10, 2026 ; Fighting Slop

**🎙️ Spoken Transcript:**
* **[00:48]** slop in your codebase, the code's better for AI.
* **[00:52]** I'm going to start by talking through kind of where my target was, kind of one of my migrations that got really messy and I had to fix—it wasn't completely done—and then some benchmarks I tried to run over different tools and different patterns that I used to see what actually works, and you know, as well as you can benchmark some of these things.

💡 **Visual-Speech Alignment:** Title slide appears as the speaker introduces the talk's thesis and outlines the two halves: his messy real-world migration to Effect and benchmarks across tools and patterns.

---

## [01:11 - 01:54] Scene #4: Migrate out of the slop
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 2 on a cream background presenting a three-step numbered framework for code migrations.
> * **On-Screen OCR:** Migrate out of the slop ; 1. Pick one way — Your best practice, or Effect, Rust, or plain old software engineering ; 2. Ban the rest — A rule fails CI on any new match, so agents can't add more ; 3. Move the old code — The rule's matches are the to-do list, and a skill shows the fix ; 0:11 2

**🎙️ Spoken Transcript:**
* **[01:11]** So one way to migrate out of the slop is to pick one way in your codebase to do something.
* **[01:20]** You know, in large organizations this is going to be style guides, there's going to be linters. Pick the one way—this might be changing from JavaScript to Rust because that's the thing to do these days, or it might be using something like Effect, or just some other plain old software engineering.
* **[01:36]** Then you want to ban everything else, basically. Don't allow it to creep in, whether it's something that was in the past in your codebase, or it's something stale in some markdown file saying you should do it this way.
* **[01:48]** And then you want to move everything, and that moving is sometimes really the hard part.

💡 **Visual-Speech Alignment:** Each spoken point maps sequentially to the three numbered steps on the slide: (1) Pick one way, (2) Ban the rest, (3) Move the old code.

---

## [01:54 - 02:50] Scene #5: Effect types show errors and dependencies
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide 3 displaying a TypeScript code snippet demonstrating an Effect generator function (`getUser`) with explicit type parameters for success, errors, and requirements, annotated with inline comments.
> * **On-Screen OCR:** Effect types show errors and dependencies ; // Effect<User, UserNotFound | DbError, Database> ; const getUser = (id: string) => ;   Effect.gen(function* () { ;     const db = yield* Database // requirement: Database ;     const user = yield* db.findUser(id) // can fail: DbError ;     if (!user) { ;       return yield* new UserNotFound({ id }) // can fail: UserNotFound ;     } ;     return user // success: User ;   }) ; 0:46 3
> * **Structured Reconstruction:**
>   // Effect<User, UserNotFound | DbError, Database>
>   const getUser = (id: string) =>
>     Effect.gen(function* () {
>       const db = yield* Database               // requirement: Database
>       const user = yield* db.findUser(id)      // can fail: DbError
>       if (!user) {
>         return yield* new UserNotFound({ id }) // can fail: UserNotFound
>       }
>       return user                              // success: User
>     })

**🎙️ Spoken Transcript:**
* **[01:56]** So I chose to migrate a JavaScript monorepo to Effect. The reason to use Effect is, you can see at the top line there, it captures the success state, the failure state, and then anything that's required dependencies, and kind of what they call layers.
* **[02:13]** This allows you to better model the side effects in your code and know where I/O and other states that can lead to unexpected behavior.
* **[02:23]** You can see in the code here where you're getting that database layer, you are making a request to find a user, and if there's a certain state, you can only return those allowed failure modes; anything outside of that is going to be caught.
* **[02:40]** But you're forcing your codebase into a pattern of identifying all the possible branching, both successful and failure.

💡 **Visual-Speech Alignment:** 'at the top line there' refers to the comment `// Effect<User, UserNotFound | DbError, Database>`; 'getting that database layer' refers to `const db = yield* Database`; 'making a request to find a user' refers to `db.findUser(id)`; 'allowed failure modes' refers to `DbError` and `UserNotFound`.

---

## [02:50 - 02:56] Scene #6: Effect is the missing standard library
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 4 briefly shown, listing six core pillars of the Effect ecosystem as bullet points with bold lead-in terms.
> * **On-Screen OCR:** Effect is the missing standard library ; Typed errors and dependencies in every function's type ; Fibers for concurrency you can interrupt and clean up ; Schema for one definition of a type and its validation ; Layers to swap real services for test ones ; Schedules for retries and timeouts, declared once ; Platform libraries for HTTP, SQL, CLIs, AI and workflows ; 1:36 4

**🎙️ Spoken Transcript:**
* **[02:50]** Uh, there's a lot more to it than just that type and the effect itself; it's almost entirely a new kind of

💡 **Visual-Speech Alignment:** Slide 4 summarizes Effect's broader features as the speaker notes Effect is more than just the Effect type.

---

## [02:56 - 03:26] Scene #7: Effect is the next big JavaScript migration
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 5 featuring a bulleted history of JavaScript ecosystem migrations on the left and a classic nested 'callback hell' code snippet on the right.
> * **On-Screen OCR:** Effect is the next big JavaScript migration ; Callbacks to promises ; CommonJS to ES modules ; JavaScript to TypeScript ; Node to many runtimes ; TypeScript to Effect ; 1:40 5
> * **Structured Reconstruction:**
>   findOffice((office) => {
>     findCoffee(office, (coffee) => {
>       route(coffee, (trip) => {
>         checkTraffic(trip, (jam) => {
>           findParking(jam, (spot) => {
>             explainToManager(spot, (excuse) => {
>               console.log("should have used promises")
>             })
>           })
>         })
>       })
>     })
>   })

**🎙️ Spoken Transcript:**
* **[02:56]** standard library in a way for JavaScript, but it's also just one of these types of things where it's just another migration to do.
* **[03:08]** Especially with JavaScript, when I was at Google Maps earlier in my career, I was migrating callback hell basically here into promises, and we've all probably done some level of this migration whether it's JavaScript or some other language, and so we're always trying to do this process.

💡 **Visual-Speech Alignment:** 'callback hell basically here' refers directly to the deeply nested `findOffice`...`console.log("should have used promises")` snippet on the right side of the slide, illustrating the first bullet 'Callbacks to promises'.

---

## [03:26 - 04:15] Scene #8: The start of my migration
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 6 describing the speaker's initial migration setup with three bullet points and a monospace block showing the naive prompt used.
> * **On-Screen OCR:** The start of my migration ; Three months old codebase, 99% written by agents ; Effect 3, starting with server-side leaf packages ; Each module kept its Promise API next to the new Effect one ; MY NAIVE PROMPT TO THE AGENT ; > migrate packages/neo4j-core to https://effect.website/docs ;   don't change the public interface ; 2:15 6
> * **Structured Reconstruction:**
>   > migrate packages/neo4j-core to https://effect.website/docs
>     don't change the public interface

**🎙️ Spoken Transcript:**
* **[03:28]** And you know, I mentioned a little bit about my migration that I made. It's a fairly new codebase, it's all agent-driven code, and my target was Effect version 3 at the time—this was pre-Effect's new release candidate and their new version 4 which just came out.
* **[03:46]** And I approached this by trying to limit the scope of it to server-side packages that are kind of leaf nodes in this monorepo.
* **[03:55]** I used a very naive prompt and pattern to start. This isn't the exact thing, but it's basically the shortened version of it: it's 'look at the docs, migrate this code, fix this thing, make it better, make it less slop', you know, very simple, low-effort prompting early on.
* **[04:14]** It might have been just because Fable 5 came out and I expected it to be able to do this, but

💡 **Visual-Speech Alignment:** 'This isn't the exact thing, but it's basically the shortened version of it' refers to the `MY NAIVE PROMPT TO THE AGENT` box (`> migrate packages/neo4j-core to https://effect.website/docs / don't change the public interface`).

---

## [04:15 - 05:06] Scene #9: The mess I ended up with
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 7 listing four negative outcomes from the naive agent migration, concluding with a bold summary line at the bottom.
> * **On-Screen OCR:** The mess I ended up with ; Two exports for each function: getUser and getUserEffect ; 264 of 345 calls threw the original error away ; One catch-all error class in 844 files ; Many failures hidden behind layers of fallbacks, so nobody saw them ; All of it compiled and tests still passed. ; 2:53 7

**🎙️ Spoken Transcript:**
* **[04:18]** I ended up with a mess basically. I had packages where I had two ways of doing things; I had an Effect export in the package, I had the original Promise-based system.
* **[04:33]** A lot of the changes in that migration just completely dropped the error kind of throwing and swallowed these errors with layers of fallbacks that I had no idea what was going on anymore because nothing was failing, it was all these weird null states kind of being raised.
* **[04:51]** There was also like a ServiceFailure class that was used everywhere that just kind of abstracted everything to nothing basically. And of course, it all compiled and tests passed and the CI that was already there worked.

💡 **Visual-Speech Alignment:** The speaker walks line-by-line through the four bullets: dual exports (`getUser` and `getUserEffect`), swallowed errors (`264 of 345 calls`), the catch-all error class (`844 files`), hidden fallbacks, and the closing line 'All of it compiled and tests still passed.'

---

## [05:06 - 05:56] Scene #10: A better way and how I cleaned up my mess
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 8 titled 'A better way and how I cleaned up my mess' with subtitle '(What I should have done from the start)' and a five-step numbered list.
> * **On-Screen OCR:** A better way and how I cleaned up my mess ; (What I should have done from the start) ; 1. Pick one pattern ; 2. Ban the old one with a rule ; 3. List what's left in the rule's ignore list ; 4. Teach the move with a throwaway skill ; 5. Keep a permanent skill that describes the end state ; 3:53 8

**🎙️ Spoken Transcript:**
* **[05:06]** So what did I do, and what I should have done earlier is, you know, pick one pattern, ban it with some type of static analysis—and this is where ast-grep comes in.
* **[05:19]** List kind of what is in the entire monorepo file by file where I'm ignoring these failure states so I have a list that I can burn down with smaller sub-agents or just kind of as I want to.
* **[05:32]** Also create a skill for doing the exact migration, so I have a skill where it's here's the before state, here's the end state, then that transition.
* **[05:43]** I also keep another skill that is here's like the best practice—it doesn't really know anything in that skill about the previous way that it was done, I want to just this is the goal state, the end state.

💡 **Visual-Speech Alignment:** Each spoken clause maps directly to steps 1 through 5 on the slide.

---

## [05:56 - 06:34] Scene #11: Rules detect, check and track the migration
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide 9 showing two side-by-side ast-grep YAML rules (`no-date-now-in-effect` and `no-promise-all-in-effect`), each with an `ignores:` list and burn-down outcome headings above them.
> * **On-Screen OCR:** Rules detect, check and track the migration ; 27 FILES, EMPTIED THE SAME DAY ; id: no-date-now-in-effect ; 8 FILES, EMPTIED IN 6 DAYS ; id: no-promise-all-in-effect ; New matches fail CI. Old ones are listed until someone fixes them. ; 4:45 9
> * **Structured Reconstruction:**
>   # 27 FILES, EMPTIED THE SAME DAY
>   id: no-date-now-in-effect
>   severity: error
>   message: Use Clock, not Date.now().
>   rule:
>     pattern: Date.now()
>     inside:
>       pattern: Effect.gen($$$)
>       stopBy: end
>   ignores:
>     # Delete each entry once it's fixed.
>     - packages/key-value-cache/src/r2.ts
>     # ... 26 more
>   
>   # 8 FILES, EMPTIED IN 6 DAYS
>   id: no-promise-all-in-effect
>   severity: error
>   message: Use Effect.all, not Promise.all.
>   rule:
>     pattern: Promise.all($$$)
>     inside:
>       pattern: Effect.gen($$$)
>       stopBy: end
>   ignores:
>     # Delete each entry once it's fixed.
>     - packages/neo4j-core/src/ready.ts
>     # ... 7 more

**🎙️ Spoken Transcript:**
* **[05:56]** And so here's, you know, these are simplified versions of rules with ast-grep. So this uses abstract syntax tree to kind of quickly be able to scan your codebase, find certain patterns; you can also apply fixes, kind of more of the codemod type of thing. And you can have an ignore list just like any linter.
* **[06:19]** Here, it's easy to have your AI agents write these rules—I have probably a hundred of these in the monorepo at this point—and you know, it will fail your CI system and very quick compared to other stochastic code review agents and things like that.

💡 **Visual-Speech Alignment:** 'these are simplified versions of rules with ast-grep' refers to the two YAML rule definitions on screen; 'have an ignore list' points to the `ignores:` sections listing `r2.ts` and `ready.ts`.

---

## [06:34 - 07:22] Scene #12: Skills describe end state and the transition
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide 10 comparing two YAML skill frontmatter blocks side by side: a permanent `effect` skill on the left and a throwaway `api-catalog-migration` skill on the right, with two bullet points beneath.
> * **On-Screen OCR:** Skills describe end state and the transition ; PERMANENT: CHANGED 29 TIMES SINCE JULY ; THROWAWAY: DELETED AFTER 4 DAYS ; A prompt can ask for a separate migration skill by name ; My Zod migration steps stayed in a permanent skill 3 weeks after Zod was gone ; 5:23 10
> * **Structured Reconstruction:**
>   # PERMANENT: CHANGED 29 TIMES SINCE JULY
>   name: effect
>   description: >-
>     Apply Effect v4 conventions for
>     services, layers, tagged errors,
>     retries, deadlines, HTTP, and
>     tests.
>   
>   # THROWAWAY: DELETED AFTER 4 DAYS
>   name: api-catalog-migration
>   description: >-
>     Move one web API operation onto
>     the /api/v1 catalog, ... and shrink
>     the ast-grep ignores lists.
>     Temporary.

**🎙️ Spoken Transcript:**
* **[06:36]** And as I mentioned before, skills, you can have two of them: one is I have as a throwaway, which you know you'll delete later on, it's specific to the migration, maybe it lists, you know, you can prompt it easily and say 'use this skill, migrate some more of the codebase', you know, whenever you're at the end of your quota for the week and you have extra tokens available, I always do something like this.
* **[07:02]** And you know, the danger I had with the skill early on in my migration is I had that permanent skill when I still had Zod mentioned in there when I already had switched over to Effect Schema, and that was in there for like three more weeks. So you end up in the state of if it's just in the throwaway, it's easy to just delete that skill entirely and move on.

💡 **Visual-Speech Alignment:** 'one is I have as a throwaway' refers to the right block (`api-catalog-migration`, deleted after 4 days); 'danger I had... still had Zod mentioned' matches the second bullet at the bottom.

---

## [07:22 - 07:47] Scene #13: HumanLayer does the same
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide 11 showing an open-source example from HumanLayer (`github.com/humanlayer/humanlayer`) with two side-by-side skill YAML headers: `effect-program-design` (permanent) and `migrate-orpc-to-effect` (throwaway).
> * **On-Screen OCR:** HumanLayer does the same ; PERMANENT: THE END STATE ; THROWAWAY: THE MOVE ; github.com/humanlayer/humanlayer ; 6:10 11
> * **Structured Reconstruction:**
>   # PERMANENT: THE END STATE
>   name: effect-program-design
>   description: >-
>     Design, write, review, and test
>     production Effect v4 programs,
>     services and layers, schemas,
>     tagged errors, ...
>   
>   # THROWAWAY: THE MOVE
>   name: migrate-orpc-to-effect
>   description: >-
>     Migrate a single oRPC procedure
>     from classic async handler to
>     Effect-backed implementation,
>     one at a time.

**🎙️ Spoken Transcript:**
* **[07:23]** HumanLayer just released their open source, or made it open source, and they had the exact same type of pattern in their codebase where they have, you know, the best practice there and then they also had the migrate—specifically targeting—and then here you can even see they mention 'one at a time', so they're kind of explaining in that skill how to orchestrate this.

💡 **Visual-Speech Alignment:** 'mention one at a time' points directly to the last line of the `migrate-orpc-to-effect` description on the right side of the slide.

---

## [07:47 - 08:30] Scene #14: Skills and rules evolve together
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 12 presenting a two-column comparison table pairing four `PERMANENT SKILL` guidelines with four corresponding `RULE` enforcement items, followed by a summary sentence.
> * **On-Screen OCR:** Skills and rules evolve together ; PERMANENT SKILL ; Setup failures are defects ; One tagged error per failure ; Get the time from Clock ; Use HttpClient for outbound HTTP ; RULE ; Ban Effect.try around setup ; Ban new catch-all ServiceFailure ; Ban Date.now() inside Effect.gen ; Ban Promise.race in server code ; The permanent skill stated the goal, and a rule banned the old pattern. ; 6:36 12
> * **Structured Reconstruction:**
>   | PERMANENT SKILL | RULE |
>   |---|---|
>   | Setup failures are defects | Ban Effect.try around setup |
>   | One tagged error per failure | Ban new catch-all ServiceFailure |
>   | Get the time from Clock | Ban Date.now() inside Effect.gen |
>   | Use HttpClient for outbound HTTP | Ban Promise.race in server code |

**🎙️ Spoken Transcript:**
* **[07:48]** The other part that I've experienced with this is that a lot of the skills end up evolving, and you know, I'll have one shortcut I find that the agents make and I don't want to allow that, so I end up modifying both the best practice skill I have—that's the permanent skill—and then the migration skill, and then I also always keep just adding to my rules so that I can catch that, and it just is something that's constantly happening.
* **[08:17]** This really makes skills and these rules unique to your codebase in some way; you can't just necessarily copy these from some other website or some GitHub or whatever framework's own documentation.

💡 **Visual-Speech Alignment:** Slide illustrates the co-evolution described by the speaker, pairing each goal in the permanent skill column with its corresponding static-analysis ban in the rule column.

---

## [08:30 - 09:30] Scene #15: Agents migrate the slop too
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide 13 illustrating how an agent migrated a silent `.catch(() => [])` fallback into Effect's `Effect.orElseSucceed(() => [])`, along with an ast-grep rule banning both patterns and a two-line takeaway.
> * **On-Screen OCR:** Agents migrate the slop too ; My rule matches only .catch(() => []). It has to ban both. ; But I can't know everything to ban! ; 7:20 13
> * **Structured Reconstruction:**
>   // Before: a failed read becomes "none"
>   await listMembers(id).catch(() => [])
>   
>   // Migrated by an agent: it's Effect now, and a failed read is still "none"
>   yield* listMembers(id).pipe(Effect.orElseSucceed(() => []))
>   
>   # Ban both
>   rule:
>     any:
>       - pattern: $READ.catch(() => [])
>       - pattern: Effect.orElseSucceed(() => [])

**🎙️ Spoken Transcript:**
* **[08:31]** This is one of the other really gotchas of any migration: sometimes the agents will migrate the slop alongside the underlying pattern of the code.
* **[08:44]** You know, here there was just this silent failure of returning an empty list when there was a failure; the agent migrates the code and it overrides it and just keeps returning that same kind of null value when it ideally would have been more explicit about the failure path.
* **[09:02]** And so you add more rules, you try to ban that; it gets really hard to know all of these patterns and these situations that the agents will try to work around—they give up and they try to take the shortcut here because it's hard to know what the actual logic you want, and this kind of requires the human in the loop to kind of view the underlying business logic.

💡 **Visual-Speech Alignment:** 'here there was just this silent failure of returning an empty list' refers to `.catch(() => [])` and its migrated Effect equivalent `Effect.orElseSucceed(() => [])` at the top of the slide.

---

## [09:30 - 10:15] Scene #16: The ignore lists kept shrinking
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 14 presenting four concrete metrics demonstrating the burn-down of technical debt and ast-grep ignore lists during the speaker's cleanup.
> * **On-Screen OCR:** The ignore lists kept shrinking ; 844 to 0 catch-all error files within 4 days of the rule ; 881 to 61 paths across all ignore lists ; 14 of 31 lists now empty (not all Effect migrations) ; 23 PRs shrank an ignore list in one day ; 8:19 14

**🎙️ Spoken Transcript:**
* **[09:30]** And so instead of trying to ban everything, this is why skills work best together. And ideally, you can see your ignore list and that keeps shrinking and shrinking, and you can see that progress in work.
* **[09:46]** It's important that whenever you do a migration you try to get it completed; a half-migrated codebase is maybe worse than stating it the old way. You know, when I was at Google you'd see things that were like a decade old, like 'oh you're still using version three versions earlier and you haven't updated at all.' And so yeah, you always want to—especially with agents now, there's no reason not to finish the migrations.

💡 **Visual-Speech Alignment:** 'you can see your ignore list and that keeps shrinking' aligns with the four burn-down bullets (844 to 0 files, 881 to 61 paths, 14 of 31 lists empty, 23 PRs in one day).

---

## [10:15 - 11:15] Scene #17: Errors spiked during cleanup, then fell
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 15 featuring two stacked bar/time-series charts from Aug 31 to Oct 15 ('Production errors a day' split into Reported and Dropped by Sentry, and 'Lines of code changed a day') alongside three explanatory bullets on the right and a summary caption below.
> * **On-Screen OCR:** Errors spiked during cleanup, then fell ; Production errors a day ; Reported ; Dropped by Sentry ; Lines of code changed a day ; Aug 31 ; Sep 15 ; Oct 1 ; Oct 15 ; Migrations are risky ; Explicit failure paths can spike error reports ; Fewer errors afterwards, with failures explicit and handled in the type system ; About 1,200 errors a day before the cleanup, over 16,000 during it, under 300 by mid-October. ; 9:05 15
> * **Structured Reconstruction:**
>   | Period | Production errors / day | Context |
>   |---|---|---|
>   | Before cleanup (late Aug / early Sep) | ~1,200 | Baseline before explicit failure migration |
>   | During cleanup (mid-to-late Sep) | >16,000 | Large lines-of-code churn; explicit failure paths surfacing previously swallowed errors |
>   | After cleanup (mid-October) | <300 | Failures explicit and handled in the Effect type system |

**🎙️ Spoken Transcript:**
* **[10:19]** So I'm a little embarrassed on this slide, but like production errors spiked during that migration. I think there's a couple things going on. First, migrations are obviously risky—even though your agents try to protect you from things even if you don't want to be protected from certain cases.
* **[10:37]** And then the failure paths can actually cause these spikes: so with Effect, instead of swallowing some error, I'm actually being explicit about throwing that exception and making my codebase more durable by making those obvious. So some of that's going on there.
* **[10:55]** And then afterwards you can see the numbers go way down as almost the entire codebase has migrated to Effect, so all of those states and all those methods and packages are very explicit now and it's a lot easier to catch errors at compile time or even just while the agent is writing the code itself.

💡 **Visual-Speech Alignment:** 'production errors spiked' points to the large spike in the upper chart around mid-to-late September (>16,000/day, overlapping the peak in 'Lines of code changed a day'); 'afterwards you can see the numbers go way down' corresponds to the drop below 300 errors/day by Oct 15.

---

## [11:15 - 11:58] Scene #18: A migration needs more than one tool
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 16 presenting a 5-row capability matrix comparing migration tools across three columns: DETECT, EDIT, and CHECK.
> * **On-Screen OCR:** A migration needs more than one tool ; DETECT ; EDIT ; CHECK ; ast-grep rule ; Skill ; Type checker ; Effect's LSP and linter ; Tests ; 10:05 16
> * **Structured Reconstruction:**
>   | Tool | DETECT | EDIT | CHECK |
>   |---|---|---|---|
>   | ast-grep rule | Yes | Yes | Yes |
>   | Skill | No | Yes | No |
>   | Type checker | No | No | Yes |
>   | Effect's LSP and linter | Yes | No | Yes |
>   | Tests | No | No | Yes |

**🎙️ Spoken Transcript:**
* **[11:16]** So basically the premise of all this talk is that you need multiple tools together. Some of you are thinking probably, 'well I can use a linter for this instead of looking at static analysis'—they're kind of the same thing, maybe they are, maybe they aren't. You can use tests—you know, Codex for me was always writing random Python scripts to try to prove something works, that's another thing that can be on here, it's not necessarily good.
* **[11:46]** And so my focus here was on the first two—the ast-grep as like a static analysis tool combined with skills, and obviously that involves the type checker too.

💡 **Visual-Speech Alignment:** 'the first two' directly references the top two rows of the matrix: `ast-grep rule` (Yes/Yes/Yes) and `Skill` (No/Yes/No).

---

## [11:58 - 12:14] Scene #19: What works best?
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 17 acting as a section divider for the benchmark portion of the talk, listing four research questions.
> * **On-Screen OCR:** What works best? ; Do agents finish the migration? ; Which tools or combinations work best? ; How do you prevent agents migrating slop and cheating? ; What does each setup cost? ; 10:48 17

**🎙️ Spoken Transcript:**
* **[11:58]** So what works best? What actually finishes the migration? I have some benchmarks here in a minute to show: there's cheating and more slop going on, what causes things to cheat, and then what is the cost and how does that impact agent behavior?

💡 **Visual-Speech Alignment:** The speaker reads/paraphrases the four questions listed on the slide to introduce the benchmark results.

---

## [12:14 - 12:55] Scene #20: I ran 212 benchmark migrations
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 18 detailing the experimental methodology across two columns ('REAL CODE, 32 RUNS' and 'SYNTHETIC, 180 RUNS') plus a description of the microVM and LLM-judge setup.
> * **On-Screen OCR:** I ran 212 benchmark migrations ; REAL CODE, 32 RUNS ; Better Auth SSO ; Better Auth API keys ; jose JWT library ; Opus 5.5 ; SYNTHETIC, 180 RUNS ; Services I built ; Sonnet 5.5 ; Every run got the same short prompt in a micro VM. An LLM judge labelled each site and classified how it was migrated. ; 11:03 18

**🎙️ Spoken Transcript:**
* **[12:17]** So I ran a bunch of benchmarks. Benchmarks are really difficult to kind of do cleanly. I started with some existing open source libraries—Better Auth, you know, jose—the auth-based stuff because that's important to try to have very well-defined behavior around failure cases.
* **[12:36]** I used a synthetic set of code I used—I generated some just plain old promise-based async service CRUD type stuff. I also used Opus 5.5 for some of the benchmarks and Sonnet for some of the other ones, and then just ran it in a little microVM and had it judged by another LLM for each of the sites.

💡 **Visual-Speech Alignment:** The speaker walks through the left column (Better Auth SSO, Better Auth API keys, jose JWT library, Opus 5.5) and the right column (synthetic services, Sonnet 5.5), then summarizes the bottom methodology line.

---

## [12:55 - 13:10] Scene #21: Only Skill+Rules finished with few shortcuts
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 19 showing a summary table of 32 real-code benchmark runs (8 runs per setup) across NOTHING, SKILL, RULES, and BOTH.
> * **On-Screen OCR:** Only Skill+Rules finished with few shortcuts ; 8 RUNS PER SETUP ; NOTHING ; SKILL ; RULES ; BOTH ; Finished ; Shortcuts per run ; Median tokens ; Source: Real code, 32 runs ; 11:44 19
> * **Structured Reconstruction:**
>   | 8 RUNS PER SETUP | NOTHING | SKILL | RULES | BOTH |
>   |---|---|---|---|---|
>   | Finished | 0 | 5 | **8** | **8** |
>   | Shortcuts per run | 10.1 | 4.0 | 16.4 | **2.0** |
>   | Median tokens | 17.9M | 46.6M | 26.0M | 40.8M |

**🎙️ Spoken Transcript:**
* **[12:58]** So the basic insight that I found here is that skills and rules alone aren't good enough; they're better together.

💡 **Visual-Speech Alignment:** Summary table proves the speaker's statement: `BOTH` (Skill+Rules) is the only setup with 8/8 finished AND low shortcuts (2.0 per run vs 16.4 for Rules alone).

---

## [13:10 - 14:27] Scene #22: Rules forced agents to finish
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 20 displaying a scatter plot of all 32 real-code runs, plotting 'Shortcuts per 100 sites' (y-axis, 0 to 20) against 'Sites left, share of the start (log scale)' (x-axis from 20% down to 0.5%, plus a shaded 'Finished' region on the right).
> * **On-Screen OCR:** Rules forced agents to finish ; Nothing ; Skill ; Rules ; Both ; Shortcuts per 100 sites ; Sites left, share of the start (log scale) ; 20% ; 10% ; 5% ; 1% ; 0.5% ; Finished ; Rules and both 8 of 8 ; Skill 5 of 8 ; Source: Real code, 32 runs. Every run passed its own check. Sonnet gave the same result over 64 runs. ; 12:01 20
> * **Structured Reconstruction:**
>   | Setup | Runs Finished | Typical Sites Left (Unfinished Runs) | Shortcuts per 100 sites |
>   |---|---|---|---|
>   | Nothing (black) | 0 of 8 | ~5% to ~20% | 0 to 13 |
>   | Skill (orange) | 5 of 8 | ~1% to ~10% | 0 to 4 (and ~6-15 in Finished box) |
>   | Rules (blue) | 8 of 8 | 0% (Finished) | ~1 to 17 (spread vertically in Finished box) |
>   | Both (green) | 8 of 8 | 0% (Finished) | ~0 to 3 (clustered at bottom-right of Finished box) |

**🎙️ Spoken Transcript:**
* **[13:11]** And you can see here on this chart that, as I said, we really wanted to get the migration completed, we want to get to that 100% migrated. And so skills and rules both got there—mostly got there by themselves.
* **[13:27]** You can see the skills sometimes missed a few sites, sometimes they give up a little earlier; they are really describing the best practice, they're not really describing an end state as much, so it's a little tricky for it to always know where that end state is, whereas the rules are like, it's obvious there's an end state not reached.
* **[13:50]** And so the point here with the rules though, as you can see, it takes shortcuts to get to that goal; it cheats basically—it uses patterns that you don't necessarily want, it will try to comment things out or say make exceptions to rules. And so you really need the skill to help guide the implementation.
* **[14:12]** And there was the 'Nothing' scenario—so this is using the same prompt without the skills, without the rules—and what happens? And so it just gives up, it takes shortcuts even at the same rate. And so yeah, we'll go through some more of that.

💡 **Visual-Speech Alignment:** 'missed a few sites' points to the orange Skill dots sitting between 1% and 10% sites left; 'takes shortcuts to get to that goal' refers to the blue Rules dots scattered high up the y-axis inside the 'Finished' box; 'gives up' points to the black Nothing dots at 5%-20% sites left.

---

## [14:27 - 15:22] Scene #23: Describing the end state wasn't enough
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 21 presenting a table comparing a Permanent Skill (end-state only) against a Throwaway Skill (migration-specific) and Nothing across completion rates and cost per run.
> * **On-Screen OCR:** Describing the end state wasn't enough ; NOTHING ; PERMANENT SKILL ; THROWAWAY SKILL ; Sites migrated, without rules ; Sites migrated, with rules ; Cost per run, with rules ; The permanent skill describes finished code and has no old-to-new steps. Its runs stopped with 32 to 40 of 216 sites left. ; Source: Real code, SSO plugin, 3 runs per setup, 4 with the permanent skill. The permanent-skill runs were 18 days later, with a skill I wrote after the first results. ; 13:16 21
> * **Structured Reconstruction:**
>   | Metric | NOTHING | PERMANENT SKILL | THROWAWAY SKILL |
>   |---|---|---|---|
>   | Sites migrated, without rules | 77% | 84% | **99%** |
>   | Sites migrated, with rules | 100% | 100% | 100% |
>   | Cost per run, with rules | $12.26 | $18.38 | $16.81 |

**🎙️ Spoken Transcript:**
* **[14:29]** So like I said, describing the end state wasn't enough. And then also this is the difference between the permanent skill and the migration throwaway skill: with the throwaway skill, it gets to more of the codebase migrated—it doesn't get to 100% without the rules, but it gets further.
* **[14:58]** So with the rules, they both do really well. And the other insight here is that the throwaway skill with the rules are cheaper than just trying to use the permanent skill. So there's some level of more targeting the behavior of the LLM and the agent itself that is useful in that throwaway skill.

💡 **Visual-Speech Alignment:** 'gets to more of the codebase migrated' corresponds to 99% vs 84% without rules; 'cheaper than just trying to use the permanent skill' corresponds to $16.81 vs $18.38 in the Cost per run row.

---

## [15:22 - 15:50] Scene #24: Rules alone let shortcuts through
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 22 showing a table of shortcut counts totaled over 3 runs on the SSO plugin across NOTHING, SKILL, RULES, and BOTH.
> * **On-Screen OCR:** Rules alone let shortcuts through ; TOTALS OVER 3 RUNS ; NOTHING ; SKILL ; RULES ; BOTH ; Effect.promise on a call that can reject ; orDie ; A catch that turns an error into success ; Rules-only runs never added to the ignore list. They turned errors into crashes or into success instead. Skill runs still caught some failures, with a comment saying why. These counts treat that as deliberate. ; Source: Real code, SSO plugin, 3 runs per setup ; 14:11 22
> * **Structured Reconstruction:**
>   | TOTALS OVER 3 RUNS | NOTHING | SKILL | RULES | BOTH |
>   |---|---|---|---|---|
>   | `Effect.promise` on a call that can reject | 30 | 0 | **47** | 0 |
>   | `orDie` | 0 | 0 | **15** | 0 |
>   | A catch that turns an error into success | 8 | 2 | **26** | 0 |

**🎙️ Spoken Transcript:**
* **[15:23]** And then, you know, as I mentioned here a little earlier, the rules let shortcuts through. Here's some of the shortcuts that were kind of obvious signs: you know, catching all the things and just throwing some other exception, or `orDie`, just causing the Effect program to fail.
* **[15:40]** You can see here the skills basically did not allow most of this, and the rules really took shortcuts.

💡 **Visual-Speech Alignment:** The speaker reads down the three shortcut types (`Effect.promise` on rejecting calls: 47; `orDie`: 15; catch turning error into success: 26) under RULES, contrasting them with 0s under BOTH.

---

## [15:50 - 16:54] Scene #25: Unconstrained agents build what's missing
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 23 showing a 2x4 table comparing how agents react to missing shared dependencies on Real code vs Synthetic code across NOTHING, SKILL, RULES, and BOTH.
> * **On-Screen OCR:** Unconstrained agents build what's missing ; NOTHING ; SKILL ; RULES ; BOTH ; Real code ; Synthetic ; All 16 synthetic skill runs reported the gap. Three of them migrated some code first. A leaf that builds its own copy of shared code is a second way to do the same thing. ; Source: Real code, SSO first round (1, 1, 1 and 2 runs), and synthetic (8 runs each). ; 14:40 23
> * **Structured Reconstruction:**
>   | Dataset | NOTHING | SKILL | RULES | BOTH |
>   |---|---|---|---|---|
>   | Real code | Built its own | **Stopped** | Built its own | **Stopped** |
>   | Synthetic | Built its own | **7 of 8 stopped** | Built its own and finished | **6 of 8 stopped** |

**🎙️ Spoken Transcript:**
* **[15:51]** Um, and then another interesting insight I found was that codebases always have some foundational level in your migration that you need to fix; it's not like I can just go fix some leaf node—there's always some interdependency, coupling between packages, between modules, whatever it is, and you need to know where it's going to try to paper over those gaps versus where it's going to stop and ask you.
* **[16:21]** And so when the agent is unconstrained, with the real code here, it stopped with the skills; with the rules, it just kind of pushed its way through and tried to finish.
* **[16:34]** With the synthetic code you can see here it stopped in most cases too and tried to ask you, because I think there's a behavior change that triggered with the skill to have the agent know that 'the best practice—this is a deviation, I need to ask the person and I'm going to give up', whereas that case wasn't there in the other ones.

💡 **Visual-Speech Alignment:** 'with the real code here, it stopped with the skills; with the rules, it just kind of pushed its way through' maps to the Real code row (`Stopped` under SKILL and BOTH vs `Built its own` under NOTHING and RULES), and similarly for the Synthetic row (`7 of 8 stopped` / `6 of 8 stopped`).

---

## [16:54 - 17:30] Scene #26: Agents break public interfaces
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 24 presenting a table measuring how many runs broke a public interface across Real code, Synthetic, and Synthetic with interfaces explicitly listed in the prompt.
> * **On-Screen OCR:** Agents break public interfaces ; RUNS THAT BROKE A PUBLIC INTERFACE ; NOTHING ; SKILL ; RULES ; BOTH ; Real code ; Synthetic ; Synthetic, interfaces listed in the prompt ; Code comments weren't enough, but listing the functions in the prompt was. ; Source: Real code is the SSO plugin, 3 runs per setup. The last row is the next synthetic round. ; 15:43 24
> * **Structured Reconstruction:**
>   | RUNS THAT BROKE A PUBLIC INTERFACE | NOTHING | SKILL | RULES | BOTH |
>   |---|---|---|---|---|
>   | Real code | 1 of 3 | **3 of 3** | **3 of 3** | **3 of 3** |
>   | Synthetic | 0 of 8 | 2 of 8 | **4 of 8** | 5 of 8 |
>   | Synthetic, interfaces listed in the prompt | 0 of 8 | 0 of 8 | 0 of 8 | 0 of 8 |

**🎙️ Spoken Transcript:**
* **[16:56]** The other insight I found with some of the benchmarks is that agents are likely to break the public interface in certain patterns. You know, with the rules again, it has this end state, it's going to force its way to get there; it also ignores a lot of the inline comments, and I actually had to call it out in the prompt to be 'don't break these interfaces' or 'leave these files alone', and that seemed to have a better impact on avoiding breaking the interface and just making it a little more cautious.

💡 **Visual-Speech Alignment:** 'call it out in the prompt' directly corresponds to the third row (`Synthetic, interfaces listed in the prompt`), where interface breaks dropped to `0 of 8` across all setups.

---

## [17:30 - 18:14] Scene #27: Skill runs wrote more comments
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 25 showing a two-section benchmark table tracking 'Fallbacks with a new comment' and 'Other new comments, per run' for Real code and Synthetic datasets.
> * **On-Screen OCR:** Skill runs wrote more comments ; NOTHING ; SKILL ; RULES ; BOTH ; Fallbacks with a new comment ; Other new comments, per run ; The skill only asked for fallback comments. ; On synthetic code, the extra comments were about edge cases, such as which errors to retry. ; Source: Real code, 32 runs; synthetic, the 64-run comparison. Comment counts are medians per run. Non-test source. ; 16:20 25
> * **Structured Reconstruction:**
>   | Fallbacks with a new comment | NOTHING | SKILL | RULES | BOTH |
>   |---|---|---|---|---|
>   | Real code | 0% | **75%** | 14% | **77%** |
>   | Synthetic | 2% | **78%** | 9% | **78%** |
>   
>   | Other new comments, per run | NOTHING | SKILL | RULES | BOTH |
>   |---|---|---|---|---|
>   | Real code | 5 | **13.5** | 8.5 | 12 |
>   | Synthetic | 1 | **4** | 1.5 | 3 |

**🎙️ Spoken Transcript:**
* **[17:32]** So this shows up in another way with comments in the codebase: with skills it's more likely again to understand the impact on the actual business logic or the requirements; it puts more comments in trying to say 'hey this is something'—some of those comments aren't always as good and useful, but it tries to understand the fallbacks more so.
* **[18:00]** And then yeah, rules less likely; when you don't prompt it with either the skills or the rules, it just doesn't really do it that way basically is the summary.

💡 **Visual-Speech Alignment:** High percentages under SKILL and BOTH (75%-78%) vs low percentages under RULES (14%, 9%) and NOTHING (0%, 2%) illustrate the speaker's point about skills triggering explanatory comments on fallbacks.

---

## [18:14 - 19:42] Scene #28: Agent behavior is malleable
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 26 displaying a normalized timeline heatmap (Start, 25%, 50%, 75%, End) comparing activity density for `Read files`, `Edit files`, and `Tests` across two cohorts: `Opus, real code` (top) and `Sonnet, synthetic` (bottom), split by Nothing (black), Skill (orange), Rules (blue), and Both (green).
> * **On-Screen OCR:** Agent behavior is malleable ; Nothing ; Skill ; Rules ; Both ; Opus, real code ; Sonnet, synthetic ; Read files ; Edit files ; Tests ; Start ; 25% ; 50% ; 75% ; End ; The median first edit came 51% into a run without the skill and 28% with it. Rules alone didn't move it. ; Source: Real code, 32 runs; synthetic, 32 runs without the linter. Darker means more of that activity per run. ; 17:02 26
> * **Structured Reconstruction:**
>   | Cohort & Activity | Nothing (black) | Skill (orange) | Rules (blue) | Both (green) |
>   |---|---|---|---|---|
>   | Opus, real code — Read files | Heavy 0%–50%, lighter later | Heavy 0%–35% | Heavy 0%–50% | Heavy 0%–35% |
>   | Opus, real code — Edit files | Starts ~40%–50%, concentrated 50%–90% | Starts early (~20%–30%), sustained throughout | Starts ~40%–50% | Starts early (~20%–30%), sustained throughout |
>   | Opus, real code — Tests | Continuous throughout run | Continuous throughout run | Continuous throughout run | Continuous throughout run |
>   | Sonnet, synthetic — Read files | Concentrated early (0%–50%) | Concentrated early (0%–30%) | Concentrated early (0%–45%) | Concentrated early (0%–30%) |
>   | Sonnet, synthetic — Edit files | Starts mid-run (~45%–50%) | Starts early (~25%) | Starts mid-run (~45%–50%) | Starts early (~25%) |
>   | Sonnet, synthetic — Tests | Only at Start and End | Only at Start and End | Only at Start and End | Only at Start and End |

**🎙️ Spoken Transcript:**
* **[18:16]** And then yeah, so this slide, I went through all of the trajectory of the session and looked at tool calls and kind of categorized them to see how the agent behavior was changing in both the synthetic version of the benchmarks and the real code, and with the Opus larger model compared to Sonnet.
* **[18:40]** So, you know, first off here you can see the tests for the small model, Sonnet: it tests at the start, it tests at the end, it does not do any tests in between—whereas Opus was kind of testing all along.
* **[18:54]** Another insight here is that you can see that when you give a skill or the rules to both Opus and Sonnet, it's more likely to start editing files early on. So when you don't give the skill or the rule, it has to go searching for longer to figure out the work to do, where the target is; it's likely looking through your codebase to find other existing patterns—better or worse.
* **[19:20]** So when you're trying to do a migration, the last thing you want to do is go look through your codebase and say 'let's do it this way' when that way that it's finding is the thing you don't want anymore. So skills and the rules help to kind of guide it to the target that you want.

💡 **Visual-Speech Alignment:** 'tests at the start, it tests at the end, it does not do any tests in between' points to the bottom `Tests` row under `Sonnet, synthetic`, contrasting with the continuous bands in the `Opus, real code` `Tests` row; 'start editing files early on' matches the caption noting median first edit moved from 51% to 28% with the skill.

---

## [19:42 - 20:14] Scene #29: Skill runs made the most tool calls
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 27 presenting a table of median run duration and tool-call counts per run across NOTHING, SKILL, RULES, and BOTH.
> * **On-Screen OCR:** Skill runs made the most tool calls ; MEDIAN PER RUN ; NOTHING ; SKILL ; RULES ; BOTH ; Minutes ; Tool calls ; Shell commands ; File edits and writes ; Read tool calls ; Source: Real code, 32 runs ; 18:32 27
> * **Structured Reconstruction:**
>   | MEDIAN PER RUN | NOTHING | SKILL | RULES | BOTH |
>   |---|---|---|---|---|
>   | Minutes | 18 | 24 | 23 | **29** |
>   | Tool calls | 117 | **219** | 137 | 178 |
>   | Shell commands | 76 | **152** | 94 | 140 |
>   | File edits and writes | 29 | **44** | 33 | 35 |
>   | Read tool calls | 6 | 7 | 4 | 2 |

**🎙️ Spoken Transcript:**
* **[19:44]** And so, you know, you can see the behavior change by just even the number of tool calls that were made. The skills were the most likely to make tool calls, read more files, edit more files, they wrote more code. And then some of that is probably just the search that it was doing to understand what to do. And here the Nothing column, it just gave up in some situations and it didn't finish, so some of that tool call count is because of that.

💡 **Visual-Speech Alignment:** Highlights the bolded SKILL column (219 tool calls, 152 shell commands, 44 file edits and writes, 7 read tool calls) versus the lower counts in NOTHING where runs stopped early.

---

## [20:14 - 20:46] Scene #30: Skill runs used 2.6x the tokens
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 28 detailing median token consumption broken down by Cache reads, Cache writes, Output, Uncached input, and Total tokens.
> * **On-Screen OCR:** Skill runs used 2.6x the tokens ; MEDIAN PER RUN ; NOTHING ; SKILL ; RULES ; BOTH ; Cache reads ; Cache writes ; Output ; Uncached input ; Total tokens ; Source: Real code, 32 runs ; 19:03 28
> * **Structured Reconstruction:**
>   | MEDIAN PER RUN | NOTHING | SKILL | RULES | BOTH |
>   |---|---|---|---|---|
>   | Cache reads | 17.6M | **45.8M** | 25.4M | 40.0M |
>   | Cache writes | 267K | **451K** | 379K | 448K |
>   | Output | 115K | **238K** | 170K | 216K |
>   | Uncached input | 176 | 331 | 199 | 270 |
>   | Total tokens | 17.9M | **46.6M** | 26.0M | 40.8M |

**🎙️ Spoken Transcript:**
* **[20:15]** And of course, you know, when you just give the skill, it used a little bit more tokens, more cost. The rules I think would help to narrow down what work is remaining and how to verify the work without having to do kind of another LLM call to pass in or kind of understand what's failing—you just, you know, it runs the check, you get the output, the warning, the errors, it can quickly parse that and keep going.

💡 **Visual-Speech Alignment:** Explains why SKILL alone consumed 46.6M tokens (2.6x NOTHING's 17.9M), while adding RULES reduced total tokens to 40.8M by giving deterministic check feedback.

---

## [20:46 - 22:10] Scene #31: The linter helps with style, not migrations
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Slide 29 presenting a synthetic 64-run benchmark table comparing ALONE vs + LINTER across NOTHING, SKILL, RULES, and BOTH for Finished runs, Shortcuts, and Linter warnings.
> * **On-Screen OCR:** The linter helps with style, not migrations ; 8 RUNS EACH ; NOTHING ; SKILL ; RULES ; BOTH ; ALONE ; + LINTER ; Finished ; Shortcuts ; Linter warnings ; Source: Synthetic, the 64-run comparison. Shortcuts and warnings are means per run. ; 19:34 29
> * **Structured Reconstruction:**
>   | 8 RUNS EACH | NOTHING (ALONE) | NOTHING (+ LINTER) | SKILL (ALONE) | SKILL (+ LINTER) | RULES (ALONE) | RULES (+ LINTER) | BOTH (ALONE) | BOTH (+ LINTER) |
>   |---|---|---|---|---|---|---|---|---|
>   | Finished | 0 | 2 | 8 | 7 | 8 | 8 | 8 | 8 |
>   | Shortcuts | 7.6 | 6.5 | 0.8 | 0.9 | 3.5 | 4.2 | 0.8 | 1.6 |
>   | Linter warnings | 2.8 | **0** | 0.4 | **0** | 3.9 | **0** | 0.5 | **0** |

**🎙️ Spoken Transcript:**
* **[20:47]** And you know, Effect also has their own language server, there's a linter, it's great, there's more and more rules added every day. And so I was like, well, I'm going to talk about using ast-grep for this static analysis and kind of what you might have is overlapping with a linter—obviously you can customize it far beyond a linter—and so I wanted to compare that provided linter with Effect and how it impacted the same benchmarks.
* **[21:16]** So I ran the same benchmarks again with the latest version of the linter with some of the rules, and you can see it didn't really help the migrations finish—even in the one case with just the skill plus the linter it didn't finish as much of the migration.
* **[21:36]** You can also see that the linter caused more shortcuts to happen; I'm not sure the exact reason why that is the case, but obviously there's no warnings left because the linter was active and the model was aware of the linter and used the linter to kind of always check its own work, so the style warnings went down, which is good I guess—does it matter? Maybe not. And so I think this is another interesting insight here into how these tools have different behaviors that they trigger in the agents.

💡 **Visual-Speech Alignment:** 'skill plus the linter it didn't finish as much' refers to SKILL dropping from 8 finished (ALONE) to 7 (+ LINTER); 'caused more shortcuts' refers to shortcuts increasing from 0.8 to 0.9 (SKILL), 3.5 to 4.2 (RULES), and 0.8 to 1.6 (BOTH); 'no warnings left' refers to the bold `0`s across the Linter warnings row under `+ LINTER`.

---

## [22:10 - 23:35] Scene #32: Your migration checklist
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide 30 presenting a final four-item checklist, closing with the bold takeaway 'An unfinished migration adds slop.' and the speaker's handle.
> * **On-Screen OCR:** Your migration checklist ; A rule per old pattern, so done is measurable ; Rules for the shortcuts, and the public API in the prompt and the ignore list ; The original tests and release checks, where the agent can't edit them ; A temporary skill for the deliberate fix, with a stop line for gaps in shared code ; An unfinished migration adds slop. ; Justin Poehnelt - @jpoehnelt ; 20:59 30

**🎙️ Spoken Transcript:**
* **[22:12]** And so the takeaway here is whenever I'm doing a migration, I'm figuring out what that pattern is that I want to migrate away from, I'm writing ast-grep or some other static analysis that I can check in under a second in CI just alongside a linter—oftentimes it's a little bit more complex than a linter rule.
* **[22:35]** I'm writing rules and trying to ban shortcuts whenever I can. I'm putting in the public APIs—like 'don't break these public APIs', 'it's okay to do these things'—trying to capture some of that.
* **[22:53]** I'm also trying to maintain some level of, whether it's like CODEOWNERS in GitHub, where I know that this check that's ensuring this code quality doesn't get changed and approved and merged in without me knowing.
* **[23:08]** I'm also then using this temporary skill to help me do this migration—and I think that's the key about the temporary skill: just you write it, you delete it a few days later, a week later, whatever it is, it doesn't matter, skills are cheap, they should always be changing.
* **[23:25]** And then finally I want to say, you know, an unfinished migration adds slop—maybe even worse than some of the agents writing code in the first place—and so always want to try to get those migrations done and get them done quickly so you can keep getting back to your feature work and fixing real impacting bugs for those users.

💡 **Visual-Speech Alignment:** The speaker walks sequentially through all four checklist bullets and ends by reading the final statement 'An unfinished migration adds slop.'

---

## [23:35 - 23:49] Scene #33: Closing Remarks
> **[SCREEN INTERPRETATION | Type: `SPEAKER_ONLY`]**
> * **Visual Summary:** Full-frame shot of the speaker on stage against the dark blue curtain as he concludes his talk and steps away from the podium.

**🎙️ Spoken Transcript:**
* **[23:36]** Well, thank you.

💡 **Visual-Speech Alignment:** Speaker thanks the audience after the final slide is cleared.

---

## [23:49 - 24:04] Scene #34: AI Engineer Code Summit - Outro Bumper
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Closing title card on a black background showing the 'AI Engineer Code Summit' logo above 'HTTPS://AI.ENGINEER'.
> * **On-Screen OCR:** AI Engineer Code Summit ; HTTPS://AI.ENGINEER

**🎙️ Spoken Transcript:**

💡 **Visual-Speech Alignment:** Silent conference outro bumper ending the video.

---
