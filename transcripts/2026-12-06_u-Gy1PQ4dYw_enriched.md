# Enriched Interleaved Transcript: Inference Engineering for Coding Agents — Philip Kiely, Baseten
**Channel:** AI Engineer | **YouTube URL:** https://www.youtube.com/watch?v=u-Gy1PQ4dYw
**Model:** `gemini-4-hydrogen` | **Processing Mode:** `agentic`

---

## [00:00 - 00:12] Scene #1: AI Engineer Code Summit
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Conference intro bumper sequence showing the AI Engineer Code Summit logo, followed by 'Presented by Google DeepMind', and a Platinum Sponsors card.
> * **On-Screen OCR:** AI Engineer Code Summit ; PRESENTED BY Google DeepMind ; PLATINUM SPONSORS ; aws ; Devin ; databricks ; exa ; FACTORY ; Sonar

**🎙️ Spoken Transcript:**

💡 **Visual-Speech Alignment:** Silent conference intro bumper preceding the speaker's entrance.

---

## [00:12 - 00:16] Scene #2: AI Engineer Code Summit
> **[SCREEN INTERPRETATION | Type: `SPEAKER_ONLY`]**
> * **Visual Summary:** Philip Kiely stands at the podium behind an AI Engineer Code Summit lectern with his laptop, greeting the audience.
> * **On-Screen OCR:** AI Engineer Code Summit

**🎙️ Spoken Transcript:**
* **[00:13]** Hello everyone. My name is Philip, I work at Baseten, I work on inference and recently that

💡 **Visual-Speech Alignment:** Full-screen camera shot of the speaker at the podium as he begins introducing himself.

---

## [00:16 - 00:30] Scene #3: Hi I'm Philip
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Title slide introducing Philip and his role at Baseten alongside colorful pixel-art block graphics on a dark grid background, with a lower-third conference overlay.
> * **On-Screen OCR:** Hi I'm Philip ; I work on inference and agents at Baseten ; NOVEMBER 10, 2026 ; Fighting Slop

**🎙️ Spoken Transcript:**
* **[00:16]** means I also work a lot on agents. I've been speaking at AI Engineer of various forms one or another since 2024.
* **[00:28]** Um, in June July over the summer at the AI Engineer World's Fair,

💡 **Visual-Speech Alignment:** The slide text 'I work on inference and agents at Baseten' mirrors Philip's opening introduction of his work on inference and agents.

---

## [00:30 - 01:26] Scene #4: What I talked about last time
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Review slide listing three topics from Philip's July 2026 talk on the left, paired with a YouTube video thumbnail of that previous talk on the right.
> * **On-Screen OCR:** IN REVIEW ; What I talked about last time ; TurboQuant ; KV Compaction ; DFlash Speculation ; AI Engineer World's Fair July 2026 ; What is TurboQuant? ; The Hyped Quantization Trick That Failed

**🎙️ Spoken Transcript:**
* **[00:32]** I gave a talk called what's new in inference engineering.
* **[00:41]** Um and it's just it's fun. This was four months ago. And when we look up there and we look at the topics that were on the menu back then,
* **[00:52]** I was like, all right, TurboQuant, like we're not really doing that anymore. Uh KV compaction. Okay, yeah, people do that. Uh DFlash got replaced
* **[01:00]** pretty much instantly by DSpark, because you need that extra Markov head to create a sort of meaningfully sequential chain so that you have a higher token acceptance rate. Anyway, so all of this stuff is moving extremely fast in the inference
* **[01:20]** space. Very fun, gives me, you know, always a new topic to talk about every time I come here.

💡 **Visual-Speech Alignment:** Philip gestures toward the three listed topics ('TurboQuant', 'KV Compaction', 'DFlash Speculation') while giving a quick four-month status update on each.

---

## [01:26 - 02:20] Scene #5: What we'll cover
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Agenda slide displaying four color-coded topic cards on the right side.
> * **On-Screen OCR:** What we'll cover ; REQUEST ROUTING ; KV CACHE MANAGEMENT ; SPECULATION ; AGENTS FOR INFERENCE

**🎙️ Spoken Transcript:**
* **[01:26]** So, today we're going to talk about a few topics that are specifically relevant to coding agents. Um the first thing we're going to talk about is routing, um which is not exactly an inference problem, but we've
* **[01:40]** just built some really cool stuff here that I want to talk about, um and it helps sort of set up the problem by making sure that we are already optimizing all of the other layers in the stack to make sure that we're not, you know, trying to save 5% here on inference where we could save 50% somewhere else.
* **[01:58]** I will talk a little bit about speculation. I'll give that update on DSpark. Um, we're going to talk about KV cache management, um, just a little bit of stuff with subagent session affinity.
* **[02:11]** Um, and then we're going to look at agents for inference. We're going to look at optimizing kernels and why that isn't always enough to make your inference faster.

💡 **Visual-Speech Alignment:** Speaker walks through each of the four agenda cards on screen: Request Routing, Speculation, KV Cache Management, and Agents for Inference.

---

## [02:20 - 02:25] Scene #6: Request routing
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Bright green section divider slide announcing 'Request routing'.
> * **On-Screen OCR:** Request routing

**🎙️ Spoken Transcript:**
* **[02:21]** Cool, so let's start with request routing.

💡 **Visual-Speech Alignment:** Transition divider into the first main section of the talk.

---

## [02:25 - 02:32] Scene #7: Before we spend time on optimization...
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Large statement slide on a pale yellow background reading 'Before we spend time on optimization...'.
> * **On-Screen OCR:** Before we spend time on optimization...

**🎙️ Spoken Transcript:**
* **[02:26]** Before we spend time on optimization, before we go do all of this difficult inference engineering work,

💡 **Visual-Speech Alignment:** First half of a two-slide setup statement.

---

## [02:32 - 02:45] Scene #8: ...let's be sure we're optimizing the right thing
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Continuation statement slide on a pale yellow background reading '...let's be sure we're optimizing the right thing'.
> * **On-Screen OCR:** ...let's be sure we're optimizing the right thing

**🎙️ Spoken Transcript:**
* **[02:33]** let's make sure that we're optimizing the right thing. Let's make sure that we're using the correct model, that we're using whatever the sort of like balance of cheapest, fastest, most intelligent model for our specific task is.

💡 **Visual-Speech Alignment:** Completes the framing thesis before introducing model routing.

---

## [02:45 - 03:46] Scene #9: Agents can use many models
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide stating 'Agents can use many models / But they only need two: One frontier model, One flash model' on the left, paired with a screenshot of a multi-model spending and usage bar chart on the right.
> * **On-Screen OCR:** Agents can use many models ; But they only need two ; One frontier model ; One flash model

**🎙️ Spoken Transcript:**
* **[02:46]** And the way we do that is by using a router. And there's a lot of models out there in the world. Uh, there's something like 3 million of them on Hugging Face these days, plus all of the frontier ones. And I think that routing becomes a little bit of an overwhelming topic when you think about okay, we have this Pareto frontier with dozens of models and dozens of different use cases.
* **[03:11]** And how am I supposed to build a router that can most appropriately, you know, pick across all of this landscape? And the answer right now is that you kind of don't. Most coding agent routers have like two, sometimes three models, you know, you've got your frontier model and you've got your flash model. And maybe if you're feeling really fancy, you've got a model in the middle. We see this, you know, if you look at Claude Code and Codex, you've got two or three models that you're picking from, we also see this in many of the open source harnesses.

💡 **Visual-Speech Alignment:** The dashboard chart on the right illustrates the overwhelming landscape of models, contrasting with the two-bullet simplification on the left ('One frontier model', 'One flash model').

---

## [03:46 - 04:34] Scene #10: What is a router?
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** System flow diagram showing a 'PROMPT' passing into a green 'ROUTER' block, which routes to one of five candidate models on the right, with 'GLM 5.3 FLASH' highlighted in bright green.
> * **On-Screen OCR:** What is a router? ; PROMPT ; ROUTER ; MODELS ; SGL 0.1 ; OPUS 5.5 ; KIMI K2.1 PRO ; GLM 5.3 FLASH ; DEEPSEEK V4.1 FLASH
> * **Structured Reconstruction:**
>   flowchart LR
>     Prompt["PROMPT"] --> Router["ROUTER"]
>     subgraph Models["MODELS"]
>       M1["SGL 0.1"]
>       M2["OPUS 5.5"]
>       M3["KIMI K2.1 PRO"]
>       M4["GLM 5.3 FLASH"]
>       M5["DEEPSEEK V4.1 FLASH"]
>     end
>     Router -.-> M1
>     Router -.-> M2
>     Router -.-> M3
>     Router --> M4
>     Router -.-> M5

**🎙️ Spoken Transcript:**
* **[03:48]** So, a router is going to, you know, take your input, decide based on some heuristic what model to send it to, and send it to that model. Um, I have a question for the folks in the room here.
* **[04:00]** Can anyone tell me about a time where you—this sounds like an interview question, 'Tell me about a time when you...', but it's not—tell me about a time when you accurately estimated how long a task would take in your own work. Like 'I'm going to sit down and I'm going to write this code and it's going to take me two hours' and it actually took two hours. Has that happened to anybody ever in the last year? Okay, yeah. Me neither. Hasn't happened to me either. It's actually like very, very difficult to estimate how difficult a task is going to be before you get started on it. And it turns out that it's also difficult for language models.

💡 **Visual-Speech Alignment:** Diagram depicts the basic routing flow from Prompt through Router to a selected model while the speaker poses the core difficulty estimation challenge.

---

## [04:34 - 05:06] Scene #11: Start by routing between two models
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Side-by-side comparison cards for 'GLM 5.3 Flash' and 'Opus 5.5' detailing Artificial Analysis v5 intelligence scores and per-million-token pricing.
> * **On-Screen OCR:** Start by routing between two models ; GLM 5.3 Flash ; Intelligence: 28 (AA v5 composite) ; Input: $0.15 / 1M tokens ; Cached input: $0.03 / 1M tokens ; Output: $0.50 / 1M tokens ; Opus 5.5 ; Intelligence: 59 (AA v5, Max) ; Input: $4.00 / 1M tokens ; Cached input: $0.20 / 1M tokens ; Output: $20.00 / 1M tokens
> * **Structured Reconstruction:**
>   | Metric | GLM 5.3 Flash | Opus 5.5 |
>   |---|---|---|
>   | Intelligence | 28 (AA v5 composite) | 59 (AA v5, Max) |
>   | Input | $0.15 / 1M tokens | $4.00 / 1M tokens |
>   | Cached input | $0.03 / 1M tokens | $0.20 / 1M tokens |
>   | Output | $0.50 / 1M tokens | $20.00 / 1M tokens |

**🎙️ Spoken Transcript:**
* **[04:36]** So how do we do this? How do we, you know, let's say we're going to start with routing between two models. Let's say we've got Opus 5.5, which is, you know, very smart and pretty expensive. And we've got GLM 5.3 Flash, which is good at some things and going to be substantially cheaper and substantially faster. How do we decide just looking at like, hey, build me this web page, build me this application, fix my code, which model is actually going to be up to the task?

💡 **Visual-Speech Alignment:** The table concretely quantifies the cost and intelligence gap between GLM 5.3 Flash and Opus 5.5.

---

## [05:06 - 05:46] Scene #12: Formulating the problem
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide defining the mathematical objective function for routing as predicted success minus a cost penalty.
> * **On-Screen OCR:** Formulating the problem ; Predicted success rate minus a penalty proportional to the predicted cost. ; score(m, x) = p_success(m, x) - λ · cost(m, x) ; This favors Opus when its higher predicted success justifies its additional cost.

**🎙️ Spoken Transcript:**
* **[05:08]** And basically the routing decision that we want to make is—you could model it as like if GLM is smart equals true, route there, because it's cheap and fast, else route Opus. But if you want to do it a little bit more mathematically, you want to say, okay, we're going to make a score and that's going to be the probability of success minus the penalty, which is the cost. And that cost is not just expressed in per million tokens cost, it's actually going to be a task-based cost, because if our model uses 10 times as many tokens, if the tokens are 10 times cheaper, actual cost per task is the same.

💡 **Visual-Speech Alignment:** Speaker translates the on-screen formula score(m, x) = p_success(m, x) - λ * cost(m, x) and emphasizes that cost(m, x) is task-based rather than per-token.

---

## [05:46 - 06:42] Scene #13: Building the training and test sets
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Horizontal bar chart titled 'Training data mix' grouping benchmarks into Software Engineering (92.7%), Coding (2.9%), and Terminal Use (4.4%).
> * **On-Screen OCR:** Building the training and test sets ; Training data mix ; 92.7% SOFTWARE ENGINEERING ; SWE-REBENCH 28.8% ; R2E-GYM 17.2% ; MULTI-SWE-RL 14.6% ; SWE-BENCH-PRO 4.1% ; FEATUREBENCH 3.2% ; 2.9% CODING ; 4.4% TERMINAL USE ; TERMINUS-2 2.6%
> * **Structured Reconstruction:**
>   | Category | Share | Key Benchmarks |
>   |---|---|---|
>   | Software Engineering | 92.7% | SWE-REBENCH (28.8%), 24.8% benchmark, R2E-GYM (17.2%), MULTI-SWE-RL (14.6%), SWE-BENCH-PRO (4.1%), FEATUREBENCH (3.2%) |
>   | Coding | 2.9% | 1.8% benchmark, 1.1% benchmark |
>   | Terminal Use | 4.4% | TERMINUS-2 (2.6%), 1.8% terminal benchmark |

**🎙️ Spoken Transcript:**
* **[05:48]** So, how do we, you know, build some kind of predictive model to figure this out? Um, to train the router, we need to generate a bunch of traces on coding tasks. And you could theoretically, if you have your own custom data set of a bunch of traces from your coding agent, you could train a router that's more applicable to what you're working on. We ended up having to use generalized public benchmark data. So we ran all of these benchmarks a bunch of times with each model.
* **[06:20]** Uh we did do some cleaning of these data sets, corrected some grader errors, some broken task environments, added some safeguards against cheating, removed some tasks that were sort of in distribution. But overall, we were able to use these public benchmarks and as you can see, more than 90% of the data came from software engineering type benchmarks, like SWE-bench.

💡 **Visual-Speech Alignment:** Speaker points to the '92.7% SOFTWARE ENGINEERING' bar group on the slide when noting that over 90% of the training mix came from software engineering benchmarks.

---

## [06:42 - 07:10] Scene #14: Why start with coding benchmarks
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Two-column slide explaining the rationale for starting with public coding benchmarks under three cards: Shared Tasks, Data Quality, and Production.
> * **On-Screen OCR:** Why start with coding benchmarks ; Coding benchmarks provide a controlled and transparent framework. ; SHARED TASKS: Compare different routers on shared tasks with clear success criteria and cost calculations. ; DATA QUALITY: Being methodical about data quality, quantifying noise, and comparing against meaningful baselines. ; PRODUCTION: Strong performance on coding benchmarks as an important milestone toward deploying in production.

**🎙️ Spoken Transcript:**
* **[06:44]** So, you know, why did we choose this data set? Um it's mostly just about having a standard ground to work from. Um if you have a production data set, that's fantastic. Um but again, we wanted to have something that was fairly standardized that we could compare across models and where we could build in our own sharing and soundness around data quality.

💡 **Visual-Speech Alignment:** Speaker summarizes the three justification cards ('SHARED TASKS', 'DATA QUALITY', 'PRODUCTION').

---

## [07:10 - 07:54] Scene #15: Controlling for noise
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Side-by-side comparison cards defining 'LABEL NOISE' (grey) and 'SELECTION NOISE' (bright green).
> * **On-Screen OCR:** Controlling for noise ; LABEL NOISE: The same model can pass the same task during one run and fail it during another. ; SELECTION NOISE: A random router can route tasks, by chance, to GLM where it succeeds, making it seem more effective than it actually is.

**🎙️ Spoken Transcript:**
* **[07:12]** So, you know, if you just run this sort of thing once, you're going to have a lot of noise in this. Your results are also really noisy and that can actually materially impact the quality of your router. Um so there's two different types of noise. The first is the label noise, like the idea that the model can pass a test during one run and fail it during another. Um so that's kind of like the difference between pass@k and pass^k.
* **[07:44]** And then selection noise, so if we have a random router, it might by chance route to GLM and have it succeed, which could make the random router seem more effective than it actually is.

💡 **Visual-Speech Alignment:** Speaker defines each of the two noise boxes displayed side by side.

---

## [07:54 - 08:30] Scene #16: Label noise
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Table quantifying variance and signal-to-noise ratio (SNR) across benchmarks when increasing from single runs to 4 Opus runs and 8 GLM runs per task.
> * **On-Screen OCR:** Label noise ; Test benchmark ; r^2 ; σ^2_O ; σ^2_G ; SNR (K_O = K_G = 1) ; SNR (K_O = 4, K_G = 8) ; DeepSWE: 0.068 | 0.097 | 0.137 | 0.29 | 1.63 ; SWE Atlas QnA: 0.030 | 0.097 | 0.108 | 0.15 | 0.80 ; Terminal-Bench 2.1: 0.063 | 0.040 | 0.097 | 0.46 | 2.77 ; Pooled: 0.054 | 0.082 | 0.116 | 0.27 | 1.51 ; Four Opus runs and eight GLM runs per task: pooled SNR 0.27 -> 1.51.
> * **Structured Reconstruction:**
>   | Test benchmark | r^2 | σ^2_O | σ^2_G | SNR (K_O = K_G = 1) | SNR (K_O = 4, K_G = 8) |
>   |---|---|---|---|---|---|
>   | DeepSWE | 0.068 | 0.097 | 0.137 | 0.29 | 1.63 |
>   | SWE Atlas QnA | 0.030 | 0.097 | 0.108 | 0.15 | 0.80 |
>   | Terminal-Bench 2.1 | 0.063 | 0.040 | 0.097 | 0.46 | 2.77 |
>   | **Pooled** | **0.054** | **0.082** | **0.116** | **0.27** | **1.51** |

**🎙️ Spoken Transcript:**
* **[07:56]** So, to control for this noise, create a high signal-to-noise ratio so that we can precisely measure the router's performance, we wanted to run multiple times. So we ended up running each task four times through Opus and eight times with GLM, which massively increased the signal-to-noise ratio versus just running once on each model.
* **[08:20]** Um so everything after this is based on an average over runs. Yes, it costs a lot more tokens, but like one thing that we got a lot of hanging around is tokens. And it's worth it to have a much better signal-to-noise ratio.

💡 **Visual-Speech Alignment:** The bottom caption 'Four Opus runs and eight GLM runs per task: pooled SNR 0.27 -> 1.51' directly backs up the speaker's multi-run methodology.

---

## [08:30 - 09:05] Scene #17: Selection noise
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Scatter plot titled 'Beating random routing' plotting Pass Rate (%) against Cost per Task (USD), showing the 95% confidence envelope of random routers between Always GLM 5.3 Flash and Always Opus 5.5, with Router-0 inside the band and Router-1 above it.
> * **On-Screen OCR:** Selection noise ; Beating random routing ; PASS RATE (%) ; COST PER TASK (USD) ; ALWAYS GLM 5.3 FLASH: 60.7% | $0.02 ; ALWAYS OPUS 5.5: 66.2% | $0.15 ; ROUTER-0 - IN THE NOISE: 62.6% PASS | $0.045 COST | +0.2 PTS | RANDOM: 62.4% | p = 0.72 ; ROUTER-1 - OVER THE BAR: 65.2% PASS | $0.072 COST | +2.1 PTS | RANDOM: 63.1% | p = 0.002 ; ORACLE MODEL ; RANDOM ROUTING (MEAN) ; 95% OF RANDOM ROUTERS ; EVALUATED ROUTERS
> * **Structured Reconstruction:**
>   | Strategy / Point | Pass Rate (%) | Cost per Task (USD) | Delta vs Random | p-value |
>   |---|---|---|---|---|
>   | Always GLM 5.3 Flash | 60.7% | $0.020 | - | - |
>   | Always Opus 5.5 | 66.2% | $0.150 | - | - |
>   | Router-0 (In the noise) | 62.6% | $0.045 | +0.2 pts (vs 62.4% random) | 0.72 |
>   | Router-1 (Over the bar) | 65.2% | $0.072 | +2.1 pts (vs 63.1% random) | 0.002 |

**🎙️ Spoken Transcript:**
* **[08:32]** Cool. So, let's look at a random router. Um, a random router is basically the request comes in, you flip a coin, if it's heads, you send it to Opus, if it's tails, you send it to GLM. Uh, this might work if you're lucky. Um, I think that luck-based routing is perhaps an underexplored area. But no, in seriousness, like if we want to demonstrate that the router has actually learned a useful signal, it needs to, you know, beat these random routers in a statistically significant way.

💡 **Visual-Speech Alignment:** The pink callout 'ROUTER-1 - OVER THE BAR' (p = 0.002) visually demonstrates the statistically significant win above the grey '95% OF RANDOM ROUTERS' cloud, unlike the blue 'ROUTER-0 - IN THE NOISE' (p = 0.72).

---

## [09:05 - 09:18] Scene #18: Experimenting with architectures
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Pale yellow statement slide framing the architecture search objective.
> * **On-Screen OCR:** Experimenting with architectures ; Find signals in a task that predict the value of choosing one model over the other.

**🎙️ Spoken Transcript:**
* **[09:06]** So, you know, we want to find signals in a task that predict the value of choosing one model over another. Those signals can be around the difficulty of the task or the cost of the task.

💡 **Visual-Speech Alignment:** Speaker reads and elaborates on the statement shown on the slide.

---

## [09:18 - 10:09] Scene #19: Exploring embeddings
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Line chart titled 'Gain over random routing' plotting Gain Over Random (%) against Cost per Task (USD) for three predictor setups: Cost + Success Predictor (green), Success Pred. Only (purple), and Cost Pred. Only (blue), relative to the 95% random router band.
> * **On-Screen OCR:** Exploring embeddings ; Gain over random routing ; GAIN OVER RANDOM (%) ; COST PER TASK (USD) ; COST + SUCCESS PREDICTOR ; SUCCESS PRED. ONLY ; COST PRED. ONLY ; 95% OF RANDOM ROUTERS ; ALWAYS GLM 5.3 FLASH ; ALWAYS OPUS 5.5
> * **Structured Reconstruction:**
>   | Predictor Setup | Relative Peak Gain Over Random (%) | Position vs 95% Random Band |
>   |---|---|---|
>   | Cost + Success Predictor (green) | ~2.7% | Well above 95% random band across cost range |
>   | Success Pred. Only (purple) | ~1.9% | Above 95% random band at lower/mid cost |
>   | Cost Pred. Only (blue) | ~0.9% | Mostly within 95% random band |

**🎙️ Spoken Transcript:**
* **[09:20]** So, maybe one thing to look at is some kind of semantic embedding, right? If we can embed the task instructions and fit separate heads to predict each model's probability of success and expected cost, you can take a model like Qwen3-Embedding or EmbeddingGemma as a starting point to capture the semantic features of the task without training an entire model from scratch.
* **[09:42]** And so we wanted to look at three different setups: one where we would predict the success advantage alone, one where we would predict the cost advantage alone, and one where we'd compare the two relative to one another. Um it turns out that what you want to do, no surprises, is compare the two relative to one another. You want to have some kind of encoding of a cost predictor, some kind of encoding of a success predictor, and route based on that ratio.

💡 **Visual-Speech Alignment:** The three plotted lines correspond directly to the three setups described: predicting success alone (purple), cost alone (blue), and combining cost + success predictors (green, highest curve).

---

## [10:09 - 10:46] Scene #20: Looking beyond semantic similarity
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide analyzing whether embedding models rely on benchmark identity shortcuts versus genuine task attributes, with three callout cards on the right.
> * **On-Screen OCR:** Looking beyond semantic similarity ; Benchmark identity was available as a routing shortcut. ; 89% BALANCED ACCURACY: We trained a linear probe to test whether benchmark identity was encoded in the embeddings. ; WEAKLY CORRELATED: The observed advantage of Opus over GLM on those tasks was only weakly correlated. ; STRUCTURED TASK ATTRIBUTES: A task's scope, the domain knowledge it requires, and its level of ambiguity.

**🎙️ Spoken Transcript:**
* **[10:11]** So, you know, beyond similarity, we wanted to see which of these features were actually responsible for driving the gains. So, like task category actually emerged as a fairly legitimate routing category, but not every feature that you encode in these embedding models—you know, these things are going to spit out vectors of hundreds or thousands of numbers—not every single one of those is actually going to be like a legitimate signal that you're going to want your router to move based on.

💡 **Visual-Speech Alignment:** Slide highlights the probe finding (89% accuracy predicting benchmark identity, weakly correlated with actual advantage) and points toward structured task attributes.

---

## [10:46 - 11:26] Scene #21: Reading cost signals from model activations
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Line chart showing Spearman correlation with number of agent steps across GLM 5.3 Flash transformer layers (0 to 47), peaking at layers 28 and 34.
> * **On-Screen OCR:** Reading cost signals from model activations ; Intermediate layers predict agent step count ; SPEARMAN CORRELATION WITH NUM AGENT STEPS ; GLM 5.3 FLASH LAYER ; 0.596 (Layer 28) ; 0.625 (Layer 34) ; SELECTED LAYERS TO READ ACTIVATION SIGNAL
> * **Structured Reconstruction:**
>   | GLM 5.3 Flash Layer | Approximate Spearman Correlation |
>   |---|---|
>   | 0 | ~0.07 |
>   | 7 | ~0.12 |
>   | 14 | ~0.17 |
>   | 21 | ~0.35 |
>   | 28 (Selected) | 0.596 |
>   | 34 (Selected) | 0.625 |
>   | 40 | ~0.58 |
>   | 44 | ~0.54 |
>   | 47 | ~0.50 |

**🎙️ Spoken Transcript:**
* **[10:48]** So in parallel to this, another really interesting source of data was looking at the model's internal state for useful routing information. Obviously, we can't do this for Opus 5.5, but for GLM-5.3 Flash, if we run it on the task without generating a response and capture the intermediate activations, we can fit a prediction head on that to estimate the number of steps in the subsequent response. Um and this actually ended up being like a very strong signal because if the model was like working very hard on a task as expressed by that internal state, then that's a pretty good signal of the difficulty of said task.

💡 **Visual-Speech Alignment:** The two green-highlighted bars at layers 28 (0.596) and 34 (0.625) show the exact intermediate layers selected to extract the activation signal.

---

## [11:26 - 11:42] Scene #22: Putting the experiments together
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Summary slide listing the three signal groups combined in the final router: Structured Task Attributes, Internal Model Activations, and Success and Expected Cost.
> * **On-Screen OCR:** Putting the experiments together ; Our final router combines the most useful signals from our experiments. ; STRUCTURED TASK ATTRIBUTES: The scope, domain knowledge, and ambiguity of a task. ; INTERNAL MODEL ACTIVATIONS: Intermediate activations predicted the number of agent steps with a Spearman correlation of approximately 0.6. ; SUCCESS AND EXPECTED COST: Predict each model's success and expected cost.

**🎙️ Spoken Transcript:**
* **[11:28]** So when you put all of this together, you have your structured task attributes, your internal model activations, your success and expected cost predictions—all of these signals together can be combined to form a Pareto optimal router.

💡 **Visual-Speech Alignment:** Speaker enumerates the three right-hand cards as the combined inputs to the final router.

---

## [11:42 - 11:54] Scene #23: 72% cheaper / -0.8 pts
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Benchmark scatter chart comparing 'OUR ROUTER' (highlighted green) against Always Opus 5.5, Always GLM 5.3 Flash, random routing, and external routers on Pass Rate (%) vs Cost per Task (USD), topped by two pink KPI boxes showing '72% cheaper' and '-0.8 pts'.
> * **On-Screen OCR:** OUR ROUTER vs. OPUS 5.5: 72% cheaper ; OUR ROUTER vs. OPUS 5.5: -0.8 pts ; OUR ROUTER ; PASS RATE (%) ; COST PER TASK (USD) ; ALWAYS OPUS 5.5 ; ALWAYS GLM 5.3 FLASH ; 95% OF RANDOM ROUTERS
> * **Structured Reconstruction:**
>   | Metric (Our Router vs. Opus 5.5) | Value |
>   |---|---|
>   | Cost Savings | 72% cheaper |
>   | Quality / Pass Rate Delta | -0.8 pts |
>   | Cost per Task (Our Router) | ~$0.043 USD |
>   | Pass Rate (Our Router) | ~65.4% |

**🎙️ Spoken Transcript:**
* **[11:44]** Um so this is where we ended up. You know, it's always tough to put your thing on a graph and put a bunch of other people's thing on the graph and make that graph like actually plausible whatsoever.

💡 **Visual-Speech Alignment:** Slide displays the multi-router comparison plot; the speaker immediately caveats external comparisons before moving to the fairness slide.

---

## [11:54 - 12:34] Scene #24: Comparing the routers fairly
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Two-column slide explaining caveats around comparing routers across different training distributions and model pools.
> * **On-Screen OCR:** Comparing the routers fairly ; TRAINING DISTRIBUTION ; Router performance depends on the underlying training distribution and optimization objective. ; Relative router performance may differ on other benchmarks. ; MODEL POOLS ; Model pools are not identical across routers. ; Our comparison evaluates each router as offered.

**🎙️ Spoken Transcript:**
* **[11:56]** So I do want to say that like this is our benchmark, other people's routers might be trained for a different benchmark or trained for a different purpose. The real outcome to look at here is less that like this particular router is the best router in the world, although it's quite good, and more to say like okay this is the process of creating a router between two models. And so for your application, for the models that you might care to route between, these are the kinds of signals that you're going to want to capture in order to train that router and the kind of methodology you would want to use to test its quality.

💡 **Visual-Speech Alignment:** Speaker reinforces the 'TRAINING DISTRIBUTION' and 'MODEL POOLS' caveats on screen.

---

## [12:34 - 13:04] Scene #25: End-to-end latency
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Line chart plotting router end-to-end latency (ms) against concurrent requests (2, 4, 8) for P95 and P50.
> * **On-Screen OCR:** End-to-end latency ; LATENCY (MS) ; CONCURRENT REQUESTS ; 2 ; 4 ; 8 ; P95 ; P50
> * **Structured Reconstruction:**
>   | Concurrent Requests | P50 Latency (ms) | P95 Latency (ms) |
>   |---|---|---|
>   | 2 | ~110 | ~195 |
>   | 4 | ~275 | 429 |
>   | 8 | ~500 | ~660 |

**🎙️ Spoken Transcript:**
* **[12:36]** The other thing of course is like the router will add a little bit of latency and cost, you want to make sure that the gains that you're getting from the router outweigh that. So we measure the end-to-end latency of our router, the actual routing model. We're adding, you know, at most 429 milliseconds on a P95 basis. So this is well worth it

💡 **Visual-Speech Alignment:** The speaker cites '429 milliseconds on a P95 basis' corresponding to the P95 curve at 4 concurrent requests.

---

## [13:04 - 13:11] Scene #26: 72% cheaper / -0.8 pts
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Speaker clicks back briefly past 'Comparing the routers fairly' (13:05) to the '72% cheaper / -0.8 pts' Pareto chart (13:06-13:11) to reference the exact savings and quality figures.
> * **On-Screen OCR:** OUR ROUTER vs. OPUS 5.5: 72% cheaper ; OUR ROUTER vs. OPUS 5.5: -0.8 pts ; OUR ROUTER
> * **Structured Reconstruction:**
>   | Metric (Our Router vs. Opus 5.5) | Value |
>   |---|---|
>   | Cost Savings | 72% cheaper |
>   | Quality / Pass Rate Delta | -0.8 pts |

**🎙️ Spoken Transcript:**
* **[13:04]** for, you know, well worth it to be able to save substantially. Let's see, in this one, it was 72% cheaper with a less than one point reduction in output quality.

💡 **Visual-Speech Alignment:** Speaker explicitly navigates back to this slide to read '72% cheaper' and '-0.8 pts' ('less than one point reduction') directly off the pink KPI boxes.

---

## [13:11 - 13:15] Scene #27: End-to-end latency
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Speaker clicks forward through 'End-to-end latency' while concluding the latency trade-off point.
> * **On-Screen OCR:** End-to-end latency ; P95 ; P50
> * **Structured Reconstruction:**
>   | Concurrent Requests | P50 Latency (ms) | P95 Latency (ms) |
>   |---|---|---|
>   | 2 | ~110 | ~195 |
>   | 4 | ~275 | 429 |
>   | 8 | ~500 | ~660 |

**🎙️ Spoken Transcript:**
* **[13:11]** Um, well worth a half second penalty to get that outcome.

💡 **Visual-Speech Alignment:** Speaker refers to the ~429 ms P95 router latency as 'a half second penalty' while stepping forward to the next slide.

---

## [13:15 - 14:06] Scene #28: Proving out performance in production
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide outlining three real-world production challenges for coding agent routing: less explicit requests, harder-to-measure success, and inherently multi-turn tasks.
> * **On-Screen OCR:** Proving out performance in production ; Routing in production introduces three new challenges. ; REQUESTS ARE LESS EXPLICIT: An engineer might simply write "fix this" and paste a stack trace. ; SUCCESS IS HARDER TO MEASURE: Deriving signals from the session, such as whether the user corrects the agent and whether the code is kept in subsequent turns. ; TASKS ARE INHERENTLY MULTI-TURN: Switching models can mean reprocessing conversation context and forfeiting the benefits of a warm KV cache.

**🎙️ Spoken Transcript:**
* **[13:16]** So, of course, in production, you have different data that you're looking at. Um, I know that my prompts are not quite as nice as the prompts that, you know, maybe are in a coding benchmark. Uh, I am a little nicer in this. Sometimes I say, 'please fix this.' Um, but that's not necessarily going to be a super strong signal. Um, and the other thing is that these tasks are inherently multi-turn. So, if you start off saying, 'Hey, I need you to do this like very complex implementation,' and then you say, 'Also, you messed up, please center the div afterwards,' uh, you might not actually want to send that separate request to the cheaper model even though it is a much easier request, because you have the KV cache and context preloaded into your more expensive model.

💡 **Visual-Speech Alignment:** Speaker illustrates the first card ('write "fix this"') and the third card ('TASKS ARE INHERENTLY MULTI-TURN' / forfeiting a warm KV cache) with concrete examples.

---

## [14:06 - 14:34] Scene #29: KV-aware routing
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Bright green section divider slide announcing 'KV-aware routing'.
> * **On-Screen OCR:** KV-aware routing

**🎙️ Spoken Transcript:**
* **[14:08]** So, uh, speaking of that, we'll get to KV-aware routing here in a second. But generally, before we get into inference optimization of a given model, let's make sure that we're using the right model—is the general idea behind adding that routing layer on top of our inference engineering work for coding agents. Cool, so looking at prefix caching,

💡 **Visual-Speech Alignment:** Section divider transitioning from model routing to KV-aware routing and prefix caching.

---

## [14:34 - 15:38] Scene #30: Subagent session affinity
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide explaining subagent session affinity with an OpenAI Python SDK code snippet showing how to pass the `x-session-affinity` HTTP header.
> * **On-Screen OCR:** Subagent session affinity ; Keep the value stable for one conversation or agent task, including its subagents. ; Use a different value for unrelated work.
> * **Structured Reconstruction:**
>   import os
>   import uuid
>   from openai import OpenAI
>   
>   client = OpenAI(
>       base_url="https://inference.baseten.co/v1",
>       api_key=os.environ["BASETEN_API_KEY"],
>   )
>   session_id = str(uuid.uuid4())
>   
>   response = client.chat.completions.create(
>       model="zai-org/GLM-5.3",
>       messages=[
>           {"role": "user", "content": "Add tests for parser.py"},
>       ],
>       extra_headers={
>           "x-session-affinity": session_id,
>       },
>   )

**🎙️ Spoken Transcript:**
* **[14:35]** the one thing I really wanted to point out around KV-aware routing for coding agents is the subagent session affinity. So when we have a coding agent, we are sending requests iteratively. And in the client, whether it's chat completions or any other client, there's going to be some kind of header where you can say like, 'Hey, this is my session ID.' This is something that you're doing to help out us as the inference provider. Basically we really appreciate it when you do this. Please do this, um, and it lets us know that like, hey, this is part of an ongoing coding session. We're going to expect that this turn of the conversation is going to have a very, very long prefix match with something that is already very recent in cache.
* **[15:22]** Um, and the big question is for a subagent, whether you should keep the same session ID or whether you should pop out a new one. That really comes down to the degree of compaction involved with the subagent.

💡 **Visual-Speech Alignment:** The highlighted green line `"x-session-affinity": session_id` in the code block shows the exact header Philip asks developers to send.

---

## [15:38 - 16:30] Scene #31: Compaction has an upfront cost
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Cost comparison slide for compacting 1M cached tokens down to 250K compacted tokens on GLM-5.3-Flash, comparing Keep Cached Prefix ($0.0300) vs Compact ($0.1375).
> * **On-Screen OCR:** Compaction has an upfront cost ; The next request: 1M cached tokens -> 250K compacted tokens ; KEEP CACHED PREFIX: $0.0300 | 1,000,000 tokens at the cached-input price ; COMPACT: $0.1375 | 250,000 tokens at the input price + $0.10 to compact ; GLM-5.3-Flash: $0.15 / 1M input tokens · $0.03 / 1M cached tokens
> * **Structured Reconstruction:**
>   | Option | Next Request Cost | Calculation Details |
>   |---|---|---|
>   | Keep Cached Prefix | $0.0300 | 1,000,000 tokens at cached-input price ($0.03/1M) |
>   | Compact | $0.1375 | 250,000 tokens at input price ($0.15/1M) + $0.10 to compact |

**🎙️ Spoken Transcript:**
* **[15:40]** So, if we look at compaction, that's the process of taking your context of your coding agent and like squishing it down. By the way, if anyone—this is just like a PSA—if anyone is, you know, using some kind of deterministic process or letting the harness do the compaction, our research lead Charlie was telling me the other week like, 'Please stop doing that, the models are really good at compaction now, just let them do their own summarization work.' It's actually part of the RL environment that they're trained in that they have to do that themselves. So yeah, the compaction cost is going to be now just a prompt to the model. Um and we want to see if we're going to make up for that in the operation of our multi-turn inference on that subagent based on the number of turns.

💡 **Visual-Speech Alignment:** The $0.10 compaction fee inside the COMPACT card represents the model summarization prompt cost discussed by the speaker.

---

## [16:30 - 17:25] Scene #32: But it pays off over multiple turns
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Cumulative cost comparison table across 1, 5, 6, and 20 future requests showing that compaction breaks even at 6 turns (-2.8% savings) and saves 53.3% at 20 turns.
> * **On-Screen OCR:** But it pays off over multiple turns ; Total cost over future requests ; Future requests | Keep cached prefix | Compact | Cost / savings ; 1 | $0.0300 | $0.1375 | +358.3% ; 5 | $0.1500 | $0.1675 | +11.7% ; 6 | $0.1800 | $0.1750 | -2.8% ; 20 | $0.6000 | $0.2800 | -53.3% ; Assumes the compacted prefix stays cached on every later request.
> * **Structured Reconstruction:**
>   | Future requests | Keep cached prefix | Compact | Cost / savings |
>   |---|---|---|---|
>   | 1 | $0.0300 | $0.1375 | +358.3% |
>   | 5 | $0.1500 | $0.1675 | +11.7% |
>   | **6** | **$0.1800** | **$0.1750** | **-2.8%** |
>   | 20 | $0.6000 | $0.2800 | -53.3% |

**🎙️ Spoken Transcript:**
* **[16:32]** So in this kind of arbitrary example you get a very different break-even depending on the exact models you're using and the exact amount of compaction, the ratio of cost between cached input and standard input tokens. But generally what you're going to look at is: okay, do I expect that I'm going to do this many steps on my compacted context? If so, it's going to be worth it, you're going to get a good payoff over time, actually save quite a bit of money despite the fact that for one time you need to go recalculate these non-cached input tokens. If you're not—if your subagent's only doing like a single turn or a very short sequence—it's probably best to not compact, keep your same affinity header, run that quick side prompt, and then loop back into the main agent.

💡 **Visual-Speech Alignment:** Row 6 (highlighted in bright green at -2.8%) marks the break-even threshold discussed by the speaker.

---

## [17:25 - 17:33] Scene #33: Domain-specific speculation
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Bright green section divider slide reading 'Domain-specific speculation'.
> * **On-Screen OCR:** Domain-specific speculation

**🎙️ Spoken Transcript:**
* **[17:25]** Cool. Um, I am in the interest of time going to skip the domain-specific speculation part.

💡 **Visual-Speech Alignment:** Speaker announces he will skip through this section due to time constraints.

---

## [17:33 - 17:34] Scene #34: DSpark: Diffusion for speculation
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Briefly shown architecture diagram of DSpark diffusion-based speculative decoding showing Target Embedding, Target Model, Draft Layer 0 with KV Cache, Bidirectional Attention, MLP, RMS Norm, and Target LM Head.
> * **On-Screen OCR:** DSpark: Diffusion for speculation ; FUSED TARGET CONTEXT FEATURE ; TARGET DECODE TOKEN ; MASK TOKEN ; TARGET MODEL ; TARGET EMBEDDING ; DRAFT LAYER 0 ; KV CACHE ; BIDIRECTIONAL ATTN ; MLP ; RMS NORM ; TARGET LM HEAD
> * **Structured Reconstruction:**
>   flowchart LR
>     Tokens["FOR + MASK Tokens"] --> Emb["TARGET EMBEDDING"]
>     Emb --> Target["TARGET MODEL"]
>     Target --> Fused["FUSED Context + Decode Token"]
>     Fused --> Draft["DRAFT LAYER 0 (KV CACHE, BIDIRECTIONAL ATTN, MLP)"]
>     Draft --> Norm["RMS NORM"]
>     Norm --> Head["TARGET LM HEAD"]
>     Head --> Out["FOR / SPECULATIVE / DECODING / FOR"]

**🎙️ Spoken Transcript:**
* **[17:33]** Basically DSpark is good,

💡 **Visual-Speech Alignment:** Speaker flashes the DSpark architecture diagram for one second while summarizing 'Basically DSpark is good'.

---

## [17:34 - 17:44] Scene #35: Workload-specific speculator training data
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide explaining that narrower, deployment-representative training datasets improve speculator acceptance rates, detailing Exact Languages, Real Agent Trajectories, and Held-Out Repositories.
> * **On-Screen OCR:** Workload-specific speculator training data ; A narrower dataset that is representative of expected usage for that specific deployment results in higher acceptance rates ; EXACT LANGUAGES: Limit the corpus to the programming languages actually used by the deployment. ; REAL AGENT TRAJECTORIES: Keep the harness' prompts, tool calls, diffs, tests, and multi-turn context; generate traces with the deployed target model. ; HELD-OUT REPOSITORIES: Separate train and evaluation repositories. Measure accepted tokens and end-to-end decode speed on the real task mix.

**🎙️ Spoken Transcript:**
* **[17:35]** and if you're doing coding agents make sure that you are, you know, limiting the training data for your DSpark speculator.

💡 **Visual-Speech Alignment:** Speaker briefly summarizes the three cards on narrowing speculator training data.

---

## [17:44 - 17:54] Scene #36: N-gram speculation: no draft model
> **[SCREEN INTERPRETATION | Type: `CODE_DEMO`]**
> * **Visual Summary:** Slide describing draft-model-free n-gram speculation for code completion and revision alongside a Python code snippet and diff example.
> * **On-Screen OCR:** 02. ; N-gram speculation: no draft model ; Mostly used for code completion and code revision ; N-gram dictionary built during prefill in place of draft model
> * **Structured Reconstruction:**
>   # Prefill: build the dictionary from input code.
>   ngrams = {"return": "name.strip().lower()"}
>   
>   # Decode: propose a suffix, then let the target verify it.
>   draft = ngrams["return"]
>   # Accepted: name.strip().
>   # Rejected: lower() -> target generates casefold()
>   
>   def normalize(name):
>   -   return name.strip().lower()
>   +   return name.strip().casefold()

**🎙️ Spoken Transcript:**
* **[17:45]** Um and if you want to do code completion or code revision, you actually maybe don't even need a speculation model, you can do n-grams.

💡 **Visual-Speech Alignment:** Speaker summarizes the left panel's use cases ('code completion and code revision') and draft-free n-gram approach.

---

## [17:54 - 18:15] Scene #37: Agentic kernels in production
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Bright green section divider slide announcing 'Agentic kernels in production'.
> * **On-Screen OCR:** Agentic kernels in production

**🎙️ Spoken Transcript:**
* **[17:55]** Anyway, the thing that I really want to talk about in the remaining five minutes that we have together is agentic kernels in production. Um, this is a lot, a lot more relevant and interesting. So, okay, agentic kernels in production. This is what like I thought this was when I first saw it and what I think a lot of people see is like, all right,

💡 **Visual-Speech Alignment:** Section divider introducing the final part of the talk on agent-optimized GPU kernels.

---

## [18:15 - 18:18] Scene #38: My GEMM takes 0.03ms
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Pale yellow statement slide reading 'My GEMM takes 0.03ms'.
> * **On-Screen OCR:** My GEMM takes 0.03ms

**🎙️ Spoken Transcript:**
* **[18:15]** my GEMM takes 0.03 milliseconds.

💡 **Visual-Speech Alignment:** First step of a 4-slide visual punchline about isolated kernel optimization.

---

## [18:18 - 18:21] Scene #39: AI happens
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Pale yellow statement slide reading 'AI happens'.
> * **On-Screen OCR:** AI happens

**🎙️ Spoken Transcript:**
* **[18:18]** Then some AI happens,

💡 **Visual-Speech Alignment:** Second step of the 4-slide sequence.

---

## [18:21 - 18:26] Scene #40: My GEMM takes 0.02ms
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Pale yellow statement slide reading 'My GEMM takes 0.02ms'.
> * **On-Screen OCR:** My GEMM takes 0.02ms

**🎙️ Spoken Transcript:**
* **[18:21]** um, and then my GEMM takes 0.02 milliseconds. Success.

💡 **Visual-Speech Alignment:** Third step showing the microbenchmark improvement.

---

## [18:26 - 18:42] Scene #41: My model isn't faster
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Pale yellow statement slide reading 'My model isn't faster'.
> * **On-Screen OCR:** My model isn't faster

**🎙️ Spoken Transcript:**
* **[18:27]** Uh, but my model isn't any faster. So, like, why does this happen? Why is optimizing the performance of an individual kernel using some kind of coding agent not actually all that useful for improving the end-to-end performance of a language model?

💡 **Visual-Speech Alignment:** Punchline slide highlighting the gap between kernel microbenchmarks and end-to-end serving speed.

---

## [18:42 - 19:38] Scene #42: Why vibe coded kernels aren't enough
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Four-card grid detailing why isolated agent-written kernels fail to accelerate production serving.
> * **On-Screen OCR:** Why vibe coded kernels aren't enough ; 01 The best kernel configuration depends on the production workload. ; 02 A faster microbenchmark doesn't necessarily translate to a faster model. ; 03 Optimizing kernels individually can miss higher-level opportunities. ; 04 Integrating a new kernel into a production serving engine is nontrivial.

**🎙️ Spoken Transcript:**
* **[18:44]** Well, it's a few different things. Um, the first is that like the best kernel configuration does depend a ton on the production workload. So, if you change the batch size, if you change the nature of the traffic, if you change how full your batches are, there's a bunch of different things that can affect the performance of a given kernel in practice.
* **[19:08]** The second thing is that like the faster kernel benchmark doesn't necessarily translate to a faster model. Uh there's a lot of other overhead that we're going to talk about that in many cases is more important to optimize. Um, optimizing these kernels can miss these higher-level opportunities, and then integrating this new kernel into your production serving engine is not trivial. Um if you look at something like vLLM, SGLang, TensorRT-LLM, it's not as simple as just like, uh you know, rip this one out, drop this one in, and it's going to have ripple effects over the rest of the engine.

💡 **Visual-Speech Alignment:** Speaker walks sequentially through cards 01, 02, 03, and 04.

---

## [19:38 - 20:06] Scene #43: The stack: model-level + kernel-level optimizations
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Two-column optimization loop diagram combining Model-Level Optimization (green) and Kernel-Level Optimization (blue) with a shared End-to-End Model Benchmark and bottleneck feedback loop.
> * **On-Screen OCR:** The stack: model-level + kernel-level optimizations ; MODEL-LEVEL OPTIMIZATION ; READ MODEL SOURCE CODE AND BENCHMARK HARNESS ; PROFILE BASELINE RUN ; IDENTIFY FUSION & GRAPH-LEVEL OPPORTUNITIES ; PROPOSE HIGH-LEVEL OPTIMIZATIONS ; FOR EXAMPLE: REDUCE PYTHON LAUNCH OVERHEAD ; FOR EXAMPLE: SEQUENCE & QUANTIZATION FUSION ; PROPOSE CHANGE ; GENERATE CANDIDATE KERNELS ; APPLY CHANGES TO MODEL SOURCE ; EVALUATE ; COMPARE AGAINST PREVIOUS BEST ; KERNEL-LEVEL OPTIMIZATION ; SELECT HIGH-IMPACT KERNELS FROM PROFILER ; ANALYZE BOTTLENECKS (MEMORY, COMPUTE, LAUNCH) ; PROPOSE TARGETED KERNEL CHANGES ; EVALUATE CORRECTNESS AND END-TO-END PERFORMANCE ; RETAIN SUCCESSFUL KERNEL CANDIDATES ; END-TO-END MODEL BENCHMARK ; GET KEY BOTTLENECKS
> * **Structured Reconstruction:**
>   flowchart TB
>     subgraph ModelLevel["MODEL-LEVEL OPTIMIZATION"]
>       M1["READ MODEL SOURCE CODE AND BENCHMARK HARNESS"] --> M2["PROFILE BASELINE RUN"]
>       M2 --> M3["IDENTIFY FUSION & GRAPH-LEVEL OPPORTUNITIES"]
>       M3 --> M4["PROPOSE HIGH-LEVEL OPTIMIZATIONS"]
>       M4 --> M5["REDUCE PYTHON LAUNCH OVERHEAD / SEQUENCE & QUANTIZATION FUSION"]
>       M5 --> M6["APPLY CHANGES TO MODEL SOURCE"]
>       M6 --> M7["EVALUATE & COMPARE AGAINST PREVIOUS BEST"]
>     end
>     subgraph KernelLevel["KERNEL-LEVEL OPTIMIZATION"]
>       K1["SELECT HIGH-IMPACT KERNELS FROM PROFILER"] --> K2["ANALYZE BOTTLENECKS (MEMORY, COMPUTE, LAUNCH)"]
>       K2 --> K3["PROPOSE TARGETED KERNEL CHANGES"]
>       K3 --> K4["EVALUATE CORRECTNESS AND END-TO-END PERFORMANCE"]
>       K4 --> K5["RETAIN SUCCESSFUL KERNEL CANDIDATES"]
>     end
>     M7 --> E2E["END-TO-END MODEL BENCHMARK"]
>     K5 --> E2E
>     E2E --> Bottlenecks["GET KEY BOTTLENECKS"]
>     Bottlenecks --> K1
>     Bottlenecks --> M3

**🎙️ Spoken Transcript:**
* **[19:40]** So when we look at, you know, our stack for optimizing kernels with language models, with coding agents, um, it's really looking at both layers at the same time. We want to look at the model-level optimization where we're understanding the full workload, profiling where the time is spent, and propose changes that actually address the bottlenecks. And then yes, on the kernel-level optimization, we are going to do that, but only once we've identified certain kernels as performance critical.

💡 **Visual-Speech Alignment:** Speaker contrasts the left green box ('MODEL-LEVEL OPTIMIZATION') with the right blue box ('KERNEL-LEVEL OPTIMIZATION') and their shared profiler/benchmark loop.

---

## [20:06 - 20:38] Scene #44: Learning across optimization runs
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Architecture flowchart showing how both successful and unsuccessful kernel optimization attempts feed into a Kernel Database and Knowledge Base for subsequent optimization loops.
> * **On-Screen OCR:** Learning across optimization runs ; SUCCESSFUL OPTIMIZATIONS ; KERNEL DATABASE ; KERNEL PATCH + TEST CASES + BENCHMARKS + WORKLOAD DATA ; KNOWLEDGE BASE ; SUMMARIZE OPTIMIZATION + MEASUREMENTS ; UNSUCCESSFUL OPTIMIZATIONS ; CAUSE + REASON(S) IT FAILED ; FEED INTO NEXT OPTIMIZATION LOOP
> * **Structured Reconstruction:**
>   flowchart LR
>     Succ["SUCCESSFUL OPTIMIZATIONS"] --> KD["KERNEL DATABASE: KERNEL PATCH + TEST CASES + BENCHMARKS + WORKLOAD DATA"]
>     Succ --> KB1["KNOWLEDGE BASE: SUMMARIZE OPTIMIZATION + MEASUREMENTS"]
>     Fail["UNSUCCESSFUL OPTIMIZATIONS"] --> KB2["KNOWLEDGE BASE: CAUSE + REASON(S) IT FAILED"]
>     KD --> Next["FEED INTO NEXT OPTIMIZATION LOOP"]
>     KB1 --> Next
>     KB2 --> Next

**🎙️ Spoken Transcript:**
* **[20:08]** And then our framework also will have like some kind of self-improving mechanism. Um, you want your kernels to pass a correctness and end-to-end performance check, retain those as candidates, and then try again, see if you make another change to those kernels. Get lessons from both the successful and the failed attempts to, you know, record that in your agent memory, build this sort of evolving knowledge base of what it looks like to generate, you know, a useful optimization versus something that looks good in an isolated run, but doesn't actually improve end-to-end performance.

💡 **Visual-Speech Alignment:** Speaker maps 'successful and failed attempts' directly onto the green 'SUCCESSFUL OPTIMIZATIONS' and beige 'UNSUCCESSFUL OPTIMIZATIONS' branches feeding the 'KNOWLEDGE BASE'.

---

## [20:38 - 21:22] Scene #45: Kernel fusion
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Execution timeline diagram contrasting a typical MoE deployment (five separate kernels with VRAM HBM reads/writes and launch gaps) against Baseten's fused MoE kernel keeping intermediates in registers/shared memory.
> * **On-Screen OCR:** Kernel fusion ; TYPICAL DEPLOYMENT ; ROUTE ; SCATTER ; EXPERT GEMM ; ACTIVATION ; GATHER ; WRITE ; READ ; LAUNCH GAP ; VRAM (HBM) ; BASETEN ; FUSED MOE: ROUTE + SCATTER + EXPERT GEMM + ACTIVATION + GATHER ; INTERMEDIATES STAY IN REGISTERS / SHARED MEMORY ; TIME
> * **Structured Reconstruction:**
>   flowchart TB
>     subgraph Typical["TYPICAL DEPLOYMENT (with VRAM HBM round trips & launch gaps)"]
>       T1["ROUTE"] -->|WRITE / READ HBM| T2["SCATTER"] -->|LAUNCH GAP + HBM| T3["EXPERT GEMM"] --> T4["ACTIVATION"] --> T5["GATHER"]
>     end
>     subgraph Baseten["BASETEN (Single Fused Kernel)"]
>       B1["FUSED MOE: ROUTE + SCATTER + EXPERT GEMM + ACTIVATION + GATHER (Registers / Shared Memory)"]
>     end

**🎙️ Spoken Transcript:**
* **[20:40]** So what actually does help, what are some of the techniques that address that overhead instead of just looking at the performance of an individual kernel? Big one, I think this is a very well known one, is kernel fusion. Um, if we can combine multiple kernels together to avoid a round trip to and from memory, especially on decode, we're going to save quite a bit of time. Um, because we're going to have number one fewer launches, and number two, we're not going to be bottlenecked on our VRAM bandwidth reading weights from memory, reading/storing values to memory. Um, so fused kernels can yield quite a substantial improvement in performance.

💡 **Visual-Speech Alignment:** The diagram shows the eliminated 'WRITE/READ VRAM (HBM)' arrows and 'LAUNCH GAP' in the green Baseten timeline.

---

## [21:22 - 22:06] Scene #46: PDL (Programmatic Dependent Launch)
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** Timeline diagram comparing No PDL, PDL on Blackwell (grid-granular overlap via prelude), and PDL on Vera Rubin (thread-block granular overlap where each Kernel B block starts as soon as its Kernel A block finishes).
> * **On-Screen OCR:** PDL (Programmatic Dependent Launch) ; NO PDL ; cudaTriggerProgrammaticLaunchCompletion() ; KERNEL A ; LAUNCH GAP + SYNC BARRIER ; KERNEL B ; B launches only after A has finished and flushed ; PDL ON BLACKWELL ; PRELUDE ; KERNEL B DEPENDENT WORK ; grid-granular: dependent work waits for all of A ; PDL ON VERA RUBIN ; KERNEL A (8 THREAD BLOCKS) ; ONE ROW PER BLOCK ; thread-block granular: each B block starts when its A block is ready ; TIME
> * **Structured Reconstruction:**
>   flowchart TB
>     subgraph NoPDL["NO PDL"]
>       A1["KERNEL A"] -->|LAUNCH GAP + SYNC BARRIER| B1["KERNEL B (after A finishes & flushes)"]
>     end
>     subgraph Blackwell["PDL ON BLACKWELL (grid-granular)"]
>       A2["KERNEL A"] --- P2["KERNEL B PRELUDE (overlaps end of A)"] --> B2["KERNEL B DEPENDENT WORK (waits for all of A)"]
>     end
>     subgraph Rubin["PDL ON VERA RUBIN (thread-block granular)"]
>       A3["KERNEL A (8 THREAD BLOCKS)"] -->|each B block starts when its A block is ready| B3["KERNEL B (per-block overlap)"]
>     end

**🎙️ Spoken Transcript:**
* **[21:24]** Um, the second thing is the PDL, programmatic dependent launch. So if you have kernel A and kernel B, usually kernel B can't start in the timeline until kernel A is fully finished and flushes its results in memory. So it's kind of blocking kernel B from scheduling. Um, and if we're able to make the overlap between these two kernels grid-granular, the prelude blocks can start, but the dependent part of B waits for every thread block of A to flush its results from global memory. In order to do this [on Vera Rubin], a single consumer block can begin its dependent work as soon as the data it needs has landed, rather than waiting on the whole grid, meaning that we're able to effectively overlap these kernels slightly and eliminate that gap in performance.

💡 **Visual-Speech Alignment:** Speaker walks down the three rows of the diagram: 'NO PDL', 'PDL ON BLACKWELL' (grid-granular prelude), and 'PDL ON VERA RUBIN' (thread-block granular).

---

## [22:06 - 22:42] Scene #47: Host loop minimization
> **[SCREEN INTERPRETATION | Type: `ARCHITECTURE_DIAGRAM`]**
> * **Visual Summary:** CPU/GPU timeline diagram comparing Python Scheduler (one host launch per kernel with gaps) against Reusable CUDA Graphs (1 graph = N kernels, eliminating host loop overhead).
> * **On-Screen OCR:** Host loop minimization ; PYTHON SCHEDULER: ONE LAUNCH PER KERNEL ; CPU HOST LOOP ; GPU ; REUSABLE CUDA GRAPHS ; 1 GRAPH = N KERNELS ; MUCH LESS TIME ; TIME
> * **Structured Reconstruction:**
>   flowchart TB
>     subgraph PythonSched["PYTHON SCHEDULER: ONE LAUNCH PER KERNEL"]
>       CPU1["CPU HOST LOOP (per-kernel launches)"] --> GPU1["GPU (kernels separated by launch gaps)"]
>     end
>     subgraph CudaGraphs["REUSABLE CUDA GRAPHS"]
>       CPU2["CPU HOST LOOP (single launch)"] --> GPU2["GPU (1 GRAPH = N KERNELS, much less time)"]
>     end

**🎙️ Spoken Transcript:**
* **[22:08]** The final thing is host loop minimization. So this is the CPU-side control loop. Um as with many things in inference, we're looking less at the performance of a single component and more about the system as a whole. Um, so, you know, with asynchronous launches, the CPU should run ahead of the GPU and that leaves a backlog of pending work. But if we're able to break this out, instead of scheduling hundreds of kernels one by one, they can be grouped into minimal sets of graphs that reduces the number of launches required, which is going to reduce that host loop bottleneck.

💡 **Visual-Speech Alignment:** The diagram contrasts the repetitive blue CPU launch ticks in 'PYTHON SCHEDULER' with the single green graph launch in 'REUSABLE CUDA GRAPHS'.

---

## [22:42 - 23:14] Scene #48: Example optimizations on image generation models
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Slide describing optimizations applied to Qwen-Image and FLUX.2 served with SGLang on B300 GPUs across three cards.
> * **On-Screen OCR:** Example optimizations on image generation models ; Qwen-Image and FLUX.2 served with SGLang on B300 GPUs. ; PRE-PACKED FP8 SCALES: Moving weight-scale packing to model load time. ; FUSED QKV PROJECTION: Merges the three FP8 projections into one GEMM. ; NORMALIZATION + QUANTIZATION: Eliminating the intermediate BF16 write-and-read round trip.

**🎙️ Spoken Transcript:**
* **[22:44]** So, as an example, we ran this on some image generation models, Qwen-Image and FLUX.2. The reason for image generation models is that LLMs generally have like very, very well optimized kernels as part of vLLM, SGLang, TensorRT-LLM. Image generation is a little bit more of the Wild West, you can usually find some bigger uplifts there. And looked at some fusion and some other kernel optimization techniques here.

💡 **Visual-Speech Alignment:** Speaker introduces the Qwen-Image and FLUX.2 target models and highlights the fusion optimizations listed in the right-hand cards.

---

## [23:14 - 23:26] Scene #49: Per-step denoise time by configuration (median ms/step, lower is better)
> **[SCREEN INTERPRETATION | Type: `BENCHMARK_TABLE`]**
> * **Visual Summary:** Grouped bar chart reporting median ms/step across four model/precision configurations (FLUX.2 FP8, FLUX.2 NVFP4, Qwen-Image FP8, Qwen-Image NVFP4) for Baseline, + Model Level Optimization, and + Kernel Level Optimization.
> * **On-Screen OCR:** Per-step denoise time by configuration (median ms/step, lower is better) ; BASELINE ; + MODEL LEVEL OPTIMIZATION ; + KERNEL LEVEL OPTIMIZATION ; FLUX.2 FP8: 129.9 | 118.2 | 115.2 ; FLUX.2 NVFP4: 84.5 | 74.2 | 72.7 ; QWEN-IMAGE FP8: 246.4 | 154.0 | 141.6 ; QWEN-IMAGE NVFP4: 161.3 | 145.6 | 131.5
> * **Structured Reconstruction:**
>   | Configuration | Baseline (ms/step) | + Model Level Optimization (ms/step) | + Kernel Level Optimization (ms/step) |
>   |---|---|---|---|
>   | FLUX.2 FP8 | 129.9 | 118.2 | 115.2 |
>   | FLUX.2 NVFP4 | 84.5 | 74.2 | 72.7 |
>   | Qwen-Image FP8 | 246.4 | 154.0 | 141.6 |
>   | Qwen-Image NVFP4 | 161.3 | 145.6 | 131.5 |

**🎙️ Spoken Transcript:**
* **[23:15]** What we found is some pretty strong performance improvements from this agentic framework. And these optimizations were both proposed and implemented entirely by our agentic framework.

💡 **Visual-Speech Alignment:** The bar chart shows stepwise latency reductions from both model-level (blue) and kernel-level (green) optimizations across all four configurations.

---

## [23:26 - 24:00] Scene #50: The end goal is agents that make models better and faster and models that make agents better and faster
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Closing thesis statement slide on a pale yellow background.
> * **On-Screen OCR:** The end goal is agents that make models better and faster and models that make agents better and faster

**🎙️ Spoken Transcript:**
* **[23:27]** So the end goal is that agents are making models better and faster and models are making agents better and faster. In order for us to do this, we have to not just point our models at small-scale kernel optimization work, but give them insights into the end-to-end performance of the system, have them identify bottlenecks, and then actually go after those rather than, you know, just pointing it at a single factor like just the speculator, just the KV cache, just the router, just the kernel—you have to look at everything we think together.

💡 **Visual-Speech Alignment:** Speaker reads the closing thesis statement verbatim and ties back all four topics of the talk.

---

## [24:00 - 24:04] Scene #51: Thank you!
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Closing slide with pixel-art blocks, 'Thank you!', and speaker's X/Twitter handle.
> * **On-Screen OCR:** Thank you! ; x.com/philipkiely

**🎙️ Spoken Transcript:**
* **[24:00]** So, thank you so much. Um, I am Philip Kiely on Twitter if you want to chat more about this.

💡 **Visual-Speech Alignment:** Speaker directs the audience to his handle x.com/philipkiely shown on screen.

---

## [24:04 - 24:14] Scene #52: AI Engineer Code Summit
> **[SCREEN INTERPRETATION | Type: `SPEAKER_ONLY`]**
> * **Visual Summary:** Full-screen camera shot of Philip at the podium wrapping up and packing his laptop.
> * **On-Screen OCR:** AI Engineer Code Summit

**🎙️ Spoken Transcript:**
* **[24:05]** I will also be outside hanging out for a little while. Uh, thank you all for your time, um, and have a great time at the rest of the conference.

💡 **Visual-Speech Alignment:** Closing remarks on camera at the podium.

---

## [24:14 - 24:31] Scene #53: AI Engineer Code Summit
> **[SCREEN INTERPRETATION | Type: `SLIDE`]**
> * **Visual Summary:** Closing conference outro card displaying 'AI Engineer Code Summit' and 'HTTPS://AI.ENGINEER'.
> * **On-Screen OCR:** AI Engineer Code Summit ; HTTPS://AI.ENGINEER

**🎙️ Spoken Transcript:**

💡 **Visual-Speech Alignment:** Silent conference outro card.

---
