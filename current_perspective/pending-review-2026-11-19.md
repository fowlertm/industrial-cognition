---
type: review-notes
title: "Pending review: framework, thematic-question and context updates from the Part II dictated notes"
created: 2026-11-19
applied: 2026-11-20
sources: ["[[philosophical-intro-to-language-models-part-2]]"]
related: ["[[pending-review-2026-11-16]]"]
status: applied
---

# Pending review: updates from the Part II notes (Nov 14–19)

Claude reviewed the dictated notes of Nov 14–19 in the Part II note against `my_framework.md`, `priorities.md`, `list_of_thematic_questions.md` and the three thread `_context.md` files. **Applied on Nov 20, with Trent's amended wording:** A1–A8 to `my_framework.md`; B directly to `list_of_thematic_questions.md` (CON-01.3, NEURO-01.1, EPI-08, EPI-09); C1 to `priorities.md`; C2–C4 to the three `_context.md` files. The note itself now has inline `*(Claude: …)*` annotations and updated frontmatter tags (see section E).

Most of the notes paraphrase the paper. These are the parts that go beyond the framework, most important first. Two of them you asked for explicitly in the notes ("I want this in the documents"): computational functionalism (A1) and the transformer–brain comparisons (A4).

---

## A. Suggested updates to `my_framework.md`

### A1. Name computational functionalism (Philosophy of Mind → Leaning) — *you asked for this*

**What the notes say:** computational functionalism is "the claim that what makes a physical system conscious is not the physical makeup of its component parts, but whether it performs a set of consciousness-generating computations." It is the premise behind any claim that a silicon network could be conscious. You add that a brain has "a bevy of different complex dynamics" (the paper's example: global electrical patterns that modulate neural signaling), and that an artificial neuron "just isn't doing the same thing that a biological one is."

**Why it matters:** the framework says "broadly functionalist" and "substrate independence is probably true," but also that something may be missing from substrate independence. Naming the specific premise helps here. You can be a functionalist about mind (mental states are defined by what they do) without being a *computational* functionalist (what they do is a computation, realizable in any substrate). The vitality suspicion fits in the gap: the relevant functions might be metabolic or self-maintaining ones, which aren't computations in the relevant sense.

**Possible wording** (replaces the first two Leaning bullets):

> - **Broadly functionalist, but not committed to *computational* functionalism**, the view that a system is conscious if and only if it performs certain computations, whatever its physical makeup. That premise is what any case for machine consciousness rests on, and I'm not sure it's true. A brain has dynamics beyond its computations, like global electrical patterns modulating neural signaling, that may constrain how conscious states arise. The relevant "functions" may be those of a living, self-maintaining system, which aren't obviously computations.
> - **Substrate independence is probably true** in the sense that carbon isn't special, but if the relevant functions are vital rather than computational, it doesn't follow that a computer running the right program would be conscious.

### A2. Representations vs. concepts (Neuroscience and connectionism, or AI: Intelligence)

**What the notes say:** "it's also worth asking whether or not it's appropriate to speak of a target concept being represented. That's not what happens in human cognition, at least not according to the epistemological framework that I've adopted." And later: "Is a representation a concept? I don't think so, but it might be something kind of like it."

**Why it matters:** this is a second, deeper objection beyond the Nov 17 "vector is not a concept" position. Objectivism isn't representationalist. Perception is direct awareness of entities, not awareness of inner pictures, and a concept is an integration of units, not an inner stand-in for them. Interpretability uses "representation" in a much thinner sense (Harding's three criteria: carries information, is used, can misrepresent). The framework should say how the two vocabularies relate, or interpretability findings will keep being read as "the model has concept X."

**Possible wording:**

> I'm wary of the representational vocabulary. On my view, perception is direct awareness of entities and a concept is an integration of units, not an inner stand-in for them. When interpretability says a model "represents" a feature, it means something thinner: a state that carries information about the feature, is used, and could be wrong (Harding). A representation in that sense _might_ be a precondition for a concept (I'm not sure yet), but it's not itself a concept.

### A3. LLMs are not lookup tables (AI: Intelligence)

**What the notes say:** "One thing that we can be sure of, though, is that LLMs are not giant lookup tables" (after grokking), and in §4: "I don't think they're lookup tables."

**Why it matters:** the framework is now skeptical about concepts, but it should say what it *grants*, so the skepticism isn't read as the Blockhead view. This also separates two claims that get run together: "not a lookup table" and "forms concepts."

**Possible wording** (add before the Nov 17 concept sentence):

> LLMs are not lookup tables. Induction heads, grokking and Othello-GPT show them learning general algorithms and, in toy domains, something like a world model. That rules out the Blockhead null hypothesis, but it doesn't show concept formation, which needs more than generality (see below).

### A4. Transformers and the brain (Neuroscience and connectionism) — *you asked for this*

**What the notes say:** transformers bear almost no designed resemblance to the brain (query–key–value came from database theory), yet some transformers predict human brain activity during language processing well, and some argue that hippocampal place- and grid-cell coding is mathematically equivalent to self-attention. "I'm not really sure how I feel about that, but there is a connection here to computational neuroscience … so that should definitely go into the documents."

**A tension to record:** this sits awkwardly with the Nov 17 framework line that LLMs are "mechanistically very unlike what a human does." Both can hold if they're about different levels: a transformer might match the brain at the algorithmic level (Marr) while differing hugely in implementation and efficiency. The framework should say which level the 20-watt claim is about.

**Possible wording** (new bullet, and a tweak to the 20-watt bullet):

> - **Open:** transformers weren't modeled on the brain, yet some predict human brain activity during language processing, and hippocampal place- and grid-cell coding may be mathematically equivalent to self-attention. I don't know what to make of this yet. It may mean the brain does something like self-attention at the algorithmic level, even though the implementation is very different.
> - *(tweak to the 20-watt bullet)* "… strong evidence that whatever they're doing is very unlike what a human does **at the level of implementation and learning**, even if some algorithms turn out to be shared."

### A5. Embodied, end-to-end systems are the test case for the reduction objection (AI: Intelligence)

**What the notes say:** for a language model given a robot body, "probably not" enough for grounding, "but if you trained it end to end to generate actions and to observe the effects of those actions, that might not be the case." And with images, video and joint torques, "it becomes a lot less clear that they're simply incapable of inducing normative principles about how the world operates."

**Why it matters:** the Nov 17 objection is that an LLM can't trace its words back to perceptual concretes. An end-to-end embodied system has something like perceptual input, so the objection doesn't automatically carry over. The framework should name the case and say what the remaining question is. On Rand's view, perception is *awareness* of entities, so the question becomes whether sensor data processed by such a system is perception or just causal input. That connects back to consciousness and life.

**Possible wording** (append to the concept sentence):

> Multimodal, embodied systems trained end to end on their own actions and the results are the test case for this objection, since they have something like perceptual input. The question then becomes whether processing sensor data is perception (awareness of entities) or only causal input, which ties concept formation back to consciousness and, perhaps, life.

### A6. Language as cognitive scaffolding (Epistemology and method)

**What the notes say:** "if it's true, as I think it is, that language is not only an important communicative tool but also an important source of internal scaffolding, it actually changes the kinds of thoughts we can have." This came up in the context of the Vygotskian inner-speech hypothesis and language as the "universal API" between modules.

**Why it matters:** this is a position, and it's not in the framework. It's also very Randian: for Rand, a word is what turns a concept into a retainable mental entity, so conceptual thought depends on language. That gives the LLM case an odd shape: systems built entirely out of the scaffolding, without the perceptual base it was built on.

**Possible wording:**

> Language isn't only a tool for communication but scaffolding for thought: it changes which thoughts we can have. This fits Rand, for whom a word is what makes a concept a retainable mental entity. LLMs are then a strange case, built entirely from the scaffolding without the perceptual base underneath it.

### A7. A tension with the Nov 17 coherence point (AI: Agency)

**What the notes say (Part II, §4):** the authors argue that only sentences produced by an agent with a stable viewpoint have determinate meaning, and LLMs lack this "agential stability." You agree: "you can verify this in part by just getting a model to recant something."

**The tension:** on Nov 17 the framework added "Coherence isn't the differentia either: humans are often inconsistent … so 'agential stability' can't be what separates agents from LLMs." Now the notes endorse agential stability as what gives meaning.

**Possible resolution:** separate two things that "stability" can mean. *Consistency of beliefs* fails in humans all the time, so it can't be the differentia. *A stable viewpoint*, an enduring self whose words they are, humans have even when they're inconsistent. An inconsistent person still recants, or refuses to, as *someone*. That links agential stability to your view that the self is real (MIND-03). Possible wording, replacing the coherence sentence:

> Coherence isn't the differentia: humans are often inconsistent and resist having it pointed out. But a stable *viewpoint* may be. An inconsistent person is still one self whose words they are, and that may be part of what gives their sentences determinate meaning. LLMs recant on request because there is no one there to hold a position. The source of the action matters, and so does whose action it is.

### A8. Smaller additions

- **Behaviorism and "alien intelligence"** (Epistemology and method). You agree with the authors that calling LLMs an "alien intelligence" is a return to behaviorism. Possible line: "I reject behaviorism about intelligence: how a system produces its behavior is part of what intelligence is. Calling LLMs an 'alien intelligence' applies the concept on behavior alone and skips the question of whether it applies."
- **Method: discount anecdote** (Epistemology and method). From §3.3: "There are those like me who are serious about getting to the truth … who have called for disregarding anything based on anecdotes." Possible line: "Prefer reproducible results (open weights, known training data) to anecdotes and company claims, while remembering that open models may not show what frontier models can do."
- **Autotelic agents** (AI: Agency). Your note: "autotelic … which of course is a property of living things." Possible line: "Autotelic agents, built to generate their own goals, are the test case for 'the source of the action.' A goal-generating module installed by designers is plausibly an assigned goal one level up."

---

## B. Suggested entries for `## Proposed changes` in `list_of_thematic_questions.md`

- **CON-01.3 — new child of CON-01:** "Is computational functionalism true? Does consciousness depend only on performing certain computations, or also on non-computational dynamics of a living brain, such as metabolism or global electrical fields?" Prompted by §3.2 and your request to get computational functionalism into the documents. Related: MIND-01.1, CON-02. *(CON-01 is already split into .1 and .2, so this adds a third child.)*
- **NEURO-01.1 — new child of NEURO-01:** "What do transformers' successes at predicting brain activity during language processing, and the claimed equivalence of place/grid-cell coding to self-attention, show about the brain, and at which level of analysis?" Prompted by §2.7.
- **EPI-08 — new:** "Could an embodied, multimodal system trained end to end on its own actions and their effects ground its words in perceptual concretes? Would its sensor processing be perception (awareness of entities) or only causal input?" Prompted by §3.1.2 on agent systems and grounding. Related: EPI-01, FOUND-05, CON-01. (See A5.)
- **EPI-09 — new:** "What role does language play in conceptual thought (Rand: words retain concepts; Vygotsky: inner speech scaffolds reasoning), and what follows for systems built from language alone?" Prompted by §3.1.2 on inner monologue and language as a universal API. (See A6.)

Considered and not proposed:

- **Autotelic agents.** Already covered by ALIGN-07 (whether an objective is the system's own) and research question 16.
- **Agential stability.** Better handled in the framework (A7) and under MIND-03.

---

## C. Other meta documents

### C1. `priorities.md`

- **Out-of-date ID ranges (housekeeping).** The "Thematic questions:" lines predate Nov 17. "EPI-01 to EPI-05" should be "EPI-01 to EPI-07" and "FOUND-01 to FOUND-04" should be "FOUND-01 to FOUND-05 (incl. FOUND-03.1)". If B is accepted, they'd change again (EPI-09; CON-01.3; NEURO-01.1).
- **Consciousness theories.** Add self-model / strange-loop theories (Hofstadter, Metzinger) and recurrent processing theory to "global workspace, IIT, higher-order theories." The notes call strange-loop theory one "I've interacted with a fair bit over the years," and RPT came up as one you need to learn.
- **Neuroscience and connectionism.** Add "computational-neuroscience comparisons between transformers and the brain (brain-predictivity of language models; self-attention and hippocampal coding)."

### C2. `research/background/machine-consciousness/_context.md`

- **Where the line falls.** The table could add birds, whales, cows and non-human primates as conscious, all from the Nov 19 notes. The new reasoning is worth recording too: if consciousness comes from neural activity, "it doesn't just turn on for human beings": a cow "has a nervous system … none the same." That's an argument from shared neural architecture and evolutionary continuity, which is exactly what LLMs lack.
- **The paper's counter-consensus.** The paper reports a "rather broad consensus" extending consciousness to fish and perhaps to mollusks and arthropods (Barron & Klein). That cuts against your "insects probably not"; see research question 20.
- **Reading list.** Add Butlin et al. 2023 (indicator properties), Hofstadter (*I Am a Strange Loop*), and an introduction to recurrent processing theory (Lamme).
- **One tension to watch.** Hofstadter describes the "I" as a kind of hallucination produced by a strange loop. If you lean on strange-loop theories for consciousness, check that they don't bring in a view of the self you reject (MIND-03).

### C3. `research/background/philosophy-of-mind/_context.md`

- Add computational functionalism by name to the functionalism discussion, with the distinction in A1.

### C4. `research/background/ai-alignment/_context.md`

- Under what to watch: "autotelic agents (systems built to generate their own goals) and language agents with stored goals and sub-goals (Generative Agents, Voyager): the clearest current cases for the type 2 → type 1 question."

---

## D. No change needed

- **Benchmarks, construct validity, ToM variations, Goodhart.** Paraphrase. Your IQ-test example of construct validity is a good one, but it doesn't need to go anywhere.
- **Mechanistic explanation, interventionism, probing/attribution/intervention, INLP, activation patching, causal abstraction.** Paraphrase. The framework already makes interpretability the main hope.
- **Whole-to-part causation (Salmieri).** Already logged in the Nov 16 review as a reading lead for MIND-02.
- **RASP** (compiling programs into transformer weights). A reading lead for ARCH-01, not a position. See the annotation in the note.

---

## E. Done in the paper notes (Nov 19)

- **Annotations.** Inline `*(Claude: …)*` annotations throughout the Part II notes, linking to thematic questions, framework positions and vault notes. They also explain the places you flagged as unclear: recurrence, the global-workspace bottleneck, motifs, partitions, iterative nullspace projection, and the shallow vs. deep Othello result.
- **Frontmatter.** Part II's `thematic_questions` and `tags` now include the IDs the notes bear on. Part I's frontmatter got the Nov 17 IDs (EPI-06, EPI-07, FOUND-03.1, FOUND-05).
- **Dictation fixes, flagged rather than rewritten:**
  1. "Throble fabulation." at the start of the §3.3 bullet is a Whisper artifact; I deleted it.
  2. "ReAct": the cycle is thought → action → observation (Reason + Act), not "action-action observation". Annotated.
  3. "Successor agent systems come in three flavors": probably "LLM-based agent systems". Annotated.
  4. Two garbled sentences are left as they are, with a note: the start of the agent-systems section ("a rather lengthy discussion of. I'm not sure.") and the stochastic-parrots sentence in §4.

---

## Suggested next step

Decide on A1, A2 and A7 first. A1 and A2 shape how the framework talks about consciousness and about interpretability results, and A7 revises something added on Nov 17. Then Claude can apply A–C and the proposed questions in one pass.
