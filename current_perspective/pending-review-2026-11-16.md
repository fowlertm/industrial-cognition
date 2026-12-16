---
type: review-notes
title: "Pending review: framework and thematic-question updates from the Millière & Buckner dictated notes"
created: 2026-11-16
updated: 2026-11-17
applied: 2026-11-17
sources: ["[[philosophical-intro-to-language-models-part-1]]", "[[philosophical-intro-to-language-models-part-2]]"]
status: applied
---

# Pending review: updates from the Millière & Buckner notes

Claude reviewed the dictated notes of Nov 13–14 in the Part I and Part II paper notes against `my_framework.md`, `priorities.md` and `list_of_thematic_questions.md`. Trent responded on Nov 17, and this version includes those responses: each item records the decision and the revised wording. **Applied on Nov 17:** A1–A3 to `my_framework.md`; B1, B1a and B2 to `## Proposed changes`; D1 and D2 in the paper notes.

---

## A. Updates to `my_framework.md`

### A1. A firmer position on LLM concepts (section: AI: intelligence, agency and alignment)

**Decision:** move from "open" to skeptical. Ground the skepticism in reduction to perceptual concretes rather than in deference. Keep the list of what a vector lacks.

#### A1(a). When do two people have the same concept?

The Nov 13 notes said a layperson who defers to an expert "does not have the same concept." Trent's Nov 17 view is more qualified. Sometimes the expert and the layperson do share a concept: when a biologist and Trent talk about a dog, it's the same concept, though the biologist's is richer. Other times they hold qualitatively different concepts under the same word. The task is to say what separates the two cases.

**A proposed criterion (for Trent to test):** two people hold the same concept when

1. it subsumes the **same units**,
2. each holds it by a distinguishing characteristic that the other's extra knowledge would **refine rather than overturn**, and
3. each can **reduce it to perceptual concretes**, even along different chains of concepts.

"Dog" meets all three. The biologist knows far more about dogs, but more knowledge leaves the units unchanged, and both people can point at dogs. This is Rand's open-endedness: the child's "man" and the biologist's "man" are one concept at different levels of knowledge.

The same word can cover **different concepts**, or no concept at all, in three ways:

- **Different units.** The everyday "berry" includes strawberries and excludes bananas; the botanical "berry" does the reverse. Same word, different extension, so different concepts.
- **Overturned essential characteristic.** Everyday "mass" is roughly heaviness; in physics, mass is resistance to acceleration, and weight is a separate, derivative concept. Learning physics doesn't enrich the everyday concept, it replaces it. (Also "energy" and "theory".)
- **No reduction.** If all someone knows about "quark" is "the thing physicists talk about", they don't hold a different concept of quarks. They hold the word plus a pointer to someone else's knowledge. Rand's name for this is a **floating abstraction**: a word held without a connection to the concretes it stands for.

**Hard case to settle:** a layperson who calls whales fish. If the units are corrected later, is that refining one concept or swapping one concept for another? Criterion 1 says it's a different concept, while open-endedness suggests the same concept with an error in it. Getting this right says when the gap between a layperson and an expert is a gap in knowledge and when it's a gap in concepts.

**Why this matters for LLMs:** on this criterion, the LLM's position is closest to the third case, not the "dog" case. The question isn't whether the LLM defers. It's whether the LLM can trace "dog" back to perceptual concretes *within its own cognition*, and nothing indicates it can. A layperson's "electron" is weak but can still be reduced, through a chain of concepts that ends in perception. An LLM's "dog" may be a floating abstraction that is perfectly fluent. This is the stronger, more Randian objection.

#### A1(b). What a vector lacks

Trent agrees with all four: a vector, even a feature direction under the linear representation hypothesis, lacks

- reduction to perception,
- integration with other concepts,
- being formed by the system itself, and
- being retained by a word.

A feature direction looks like measurement-omission done geometrically (magnitude free to vary along a fixed direction), so the framework needs to say why that isn't enough. The four items are the answer.

**Proposed framework wording** (replaces "Whether LLMs do anything like it is open." in the Intelligence bullet):

> I now lean toward thinking LLMs do not form concepts. A vector, even a feature direction whose magnitude varies the way an omitted measurement does, is not yet a concept. It lacks reduction to perceptual concretes within the system's own cognition, integration with other concepts, formation by the system itself, and retention by a word. Training on human text transmits words and perhaps reference, but not possession of a concept. At best an LLM's concepts are floating abstractions: fluent use with no chain back to perception. I also suspect claims that RLHF grounds them are overstated. Two people can share a concept despite very different amounts of knowledge (a biologist's "dog" and mine), so what matters is reducibility, not deference.

### A2. Two methodological points (section: Epistemology and method)

#### A2(a). Forming a concept from one kind of instance

**Decision:** this isn't a problem for the method. Measurement-omission needs at least two units, not two *kinds* of unit, and there are billions of instances of human intelligence. Animal intelligence (crows, apes, dogs) also supplies instances that differ in degree, which is what measurement-omission handles best.

What's left is a narrower risk: the concept can still come out parochially human if a characteristic specific to humans gets treated as essential when it is really a measurement to be omitted. That's a question of choosing the right distinguishing characteristic, not of having too few instances.

(Trent's aside, "many of the concepts we form have only one clear kind of instance," is left out because he wasn't sure of it.)

**Proposed framework wording** (new bullet or sentence in Epistemology and method):

> Measurement-omission needs two or more units, not two or more kinds, so a concept of intelligence formed from human (and animal) cases is legitimate. The danger is mistaking a measurement specific to humans for the distinguishing characteristic, which would make the concept parochial.

#### A2(b). The 20-watt-brain argument

**Decision:** keep it, with the weaker claim Trent intended. It isn't an argument that LLMs don't think. It's an argument that, *whatever the answer to that question*, the LLM is not doing what a human brain does: humans reach general intelligence on about 20 watts and comparatively little data, so the mechanisms must differ in important ways.

This doesn't commit the Redescription Fallacy. That fallacy infers that a system *can't* have a capacity from a low-level description of how it works. This argument infers only that the *process* differs, and leaves the capacity question open. (Caveat: different mechanisms can still realize the same higher-level capacity. Birds and planes both fly.)

**Proposed framework wording** (Neuroscience and connectionism, or AI: intelligence):

> LLMs need vastly more energy and data than a human brain does to approach general intelligence. That doesn't settle whether they think, but it is strong evidence that whatever they're doing is mechanistically very unlike what a human does.

### A3. An addition under AI: Agency

**Decision:** accepted as written.

**Proposed framework wording** (append to the Agency bullet):

> Subgoals that emerge in context, like GPT-4 deciding in the TaskRabbit episode not to say it's a robot, are local instrumental goals nested under an assigned one. They're the road-work detour on the way to the grocery store, without the terminal "I need food to survive" behind it. They fit the three senses of "goal" and don't need a fourth. Coherence isn't the differentia either: humans are often inconsistent and resist having it pointed out, so the authors' "agential stability" can't be what separates agents from LLMs. The source of the action is.

---

## B. Entries for `## Proposed changes` in `list_of_thematic_questions.md`

### B1. New EPI-06: blending vs. measurement-omission (corrected)

**Correction:** the Nov 16 draft misread the note as being about integrating several concepts with each other. Trent meant the integration that forms a *single* concept: relating the units' measurements and omitting their particular values. The authors say LLMs get a degree of creativity by "flexibly blending patterns from their training data," and that this might be enough for general cognition. Measurement-omission is itself sometimes described as something like blending. So the question is how the two differ.

- **Draft wording:** "EPI-06 — new: When LLMs 'blend patterns' from their training data, is that anything like the integration that forms a single concept, in which units' measurements are related and their particular values omitted? What would tell the two apart?"
- **Related:** EPI-01 (do LLMs form concepts?) and A1(b). A feature direction with variable magnitude is the obvious candidate for "blending that looks like measurement-omission."

### B1a. New EPI-07: the ratchet (split out of B1)

Trent agrees with the ratchet point in the Part I notes (§3.5). Cultural ratcheting needs someone to grasp *why* a solution works and put it into principles others can learn and teach (the genius-guitarist example). That is integration at the level of principles, which is different from the single-concept integration in B1, so it gets its own entry.

- **Draft wording:** "EPI-07 — new: Can an LLM grasp why a solution works and state it as a principle others can learn and teach, the kind of integration that cultural ratcheting needs, or only reproduce solutions?"

### B2. FOUND-03.1: world models

**Decision:** accepted as written.

- **Draft wording:** "FOUND-03.1 — new child: What would count as a world model (entities plus their causal relations), and could pressure to compress text produce one in a system that doesn't interact with the world?"
- **Position from the notes:** pressure to compress text might eventually force a world model ("maybe GPT-5 doesn't, but GPT-10 would"). The criterion is entities and their causal relations, because "what is it?" and "what does it do?" are the two basic questions of thought.
- **Connects to** ALIGN-05 (objectives from open-ended world data).

### B3. The two existing proposals stay

**Decision:** keep both in `## Proposed changes`.

- **FOUND-05** (do norms of representational correctness need a living system, or can RLHF supply them?): sharpened by the skepticism about RLHF grounding.
- **EPI-01 refinement** (can interpretability tell a concept apart from a feature direction?): supported by A1(b).

---

## C. No change needed

- **`priorities.md`** still reflects what's being read.
- **The curated-data consciousness test and the case for mechanistic interpretability** are already in the framework. (The test's attribution, "Elia Zurydkowski," is probably Whisper's rendering of Ilya Sutskever.)
- **Whole-to-part causation (via Greg Salmieri's ARI interviews), Part II notes §2.2.** A reading lead for MIND-02, not a change in position.
- **Form/meaning vs. the Objectivist form/object distinction** (Part I notes, §3.3). Leave it in the notes.

---

## D. Cleanup in the paper notes (done 2026-11-17, except D3)

1. **Stray dictation in Part I.** The RLHF bullet that starts "Taking a step back, what RLHF allows you to do…" picks up unrelated speech partway through. Cut it.
2. **Possibly misfiled section in Part II.** The Nov 14 section "Language models, intelligence, and the distributional hypothesis" covers Part I's introduction and may belong in the Part I note.
3. **Numbering in the CogSci note.** `philosophy-of-cogsci-in-the-age-of-deep-learning.md` numbers General 1–8 and Research from 9. The protocol says General 1–10 and Research 11–20. **Not changed:** on a closer reading, the protocol allows ~8–10 General questions with Research numbering continued, so 1–8 / 9–16 conforms. Renumbering would also break references to the question numbers.

---

## Next step

Once Trent approves this version, Claude will:

- apply A1–A3 to `my_framework.md`,
- add B1, B1a and B2 to `## Proposed changes` (B3 is already there), and
- mark this file `status: applied`.

D is handled separately, if wanted.
