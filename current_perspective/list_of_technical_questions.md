---
type: question-list
title: "Technical questions from the readings"
created: 2026-11-20
sources: ["[[philosophical-intro-to-language-models-part-1]]", "[[philosophical-intro-to-language-models-part-2]]", "[[philosophy-of-cogsci-in-the-age-of-deep-learning]]", "[[connectionism-and-cognitive-architecture]]", "[[connectionism-constituency-language-of-thought]]"]
updated: 2026-12-12
related: ["[[list_of_thematic_questions]]"]
---

# Technical questions from the readings

These are the narrower questions Trent raised while dictating notes on three papers: Millière & Buckner, *A Philosophical Introduction to Language Models* Parts I and II (P1, P2), and Millière, *Philosophy of Cognitive Science in the Age of Deep Learning* (CogSci). They're more specific than the thematic questions: terms to pin down, mechanisms to understand, things to look up. Each entry gives Trent's question, where it comes up in the papers, and an answer. Trent's words are quoted from the condensed notes in each paper note. Material from outside the three papers is marked **Outside the papers**.

Questions 1–3 come up in all three papers and matter most. Questions 23–32 were added on Nov 27 from the notes on Fodor & Pylyshyn 1988 (F&P), along with a follow-up to question 3. Questions 33–37 were added on Dec 12 from the notes on Smolensky 1988, along with a follow-up to question 24.

---

## Conceptual questions

### 1. What is compositionality, and why is compositional generalization so important?

**Your question:** "This is the second paper where compositional representations have come up, and I still don't know what 'compositional' means." (CogSci notes, Nov 20). Earlier, on SCAN: "If training maps 'jump' to a jump and 'turn left' to a left turn, will 'jump twice' produce two jumps?" (P1 notes, Nov 13)

**Where it comes up:**
- P1 §3.1: the classicists' critique is that ANNs can't account for "the core structure-sensitive features of cognition, such as the productivity and systematicity of language and thought."
- P1 defines compositional generalization as "whether they can systematically recombine previously learned elements to map new inputs made up from these elements to their correct output (Schmidhuber 1990)." SCAN maps commands like "jump twice" to action sequences (JUMP JUMP), with a train/test split "specifically designed to evaluate models' abilities to compositionally generalize."
- CogSci: classicists argued connectionist models "fail to capture core structure-sensitive properties of cognition, like productivity and systematicity, because they lack genuinely compositional representations."

**Answer:**
- **Compositionality** is the principle that the meaning of a complex expression (or thought) is fixed by the meanings of its parts plus the way they're put together. "Brown dog" means what it does because of "brown," "dog," and adjective–noun combination. A *compositional representation* is one built out of parts that each keep their contribution wherever they appear.
- **Two properties it's meant to explain** (Fodor & Pylyshyn 1988, §3; see [[connectionism-and-cognitive-architecture]]):
  - *Productivity:* from finitely many words and rules, you can form and understand indefinitely many new sentences and thoughts.
  - *Systematicity:* the capacities come in clusters. Anyone who can think "John loves Mary" can think "Mary loves John." You never find a mind that can hold one but not the other.
  - *In Fodor & Pylyshyn's own terms,* compositionality is narrower than this: the requirement that a word make "approximately the same semantic contribution to each expression in which it occurs" (p. 42). Systematicity says related thoughts share parts; compositionality says the shared parts mean the same thing in each. They add a fourth property, the systematicity of *inference* (logically similar inferences are done by similar processes, §3.4). They also set productivity aside as "moot" (p. 36) and rest the case on systematicity, which needs a weaker premise.
- **Compositional generalization** is the behavioral test: train a system on parts and some combinations, then test it on new combinations of the same parts. If it learned "jump," "walk," "twice" and "left" separately, does it handle "jump left twice" without having seen it?
- **Why it's so important:**
  - It's how a finite mind copes with unlimited novelty: you understand sentences you've never heard by understanding their parts.
  - It's the crux of the 35-year classicist/connectionist dispute. If networks can't do it, they aren't models of thought. If they can only do it by implementing symbol manipulation, they add nothing (see 2).
  - Benchmarks like SCAN need synthetic data because with web-scale training "it is near-impossible to rule out that the training set contains that exact syntactic pattern" (P1).
- **Connection:** EPI-09 (language and conceptual thought). Rand's hierarchy of concepts is compositional in a loose sense, since higher concepts are formed from lower ones. The open question is whether the *network's* recombination is anything like that (EPI-06).

### 2. What exactly is a "language of thought"?

**Your question:** giving your own definition, a deep network might "implement a language of thought, which I take to be serial computations over discrete, structured, symbolic representations." (CogSci notes, Nov 20)

**Where it comes up:**
- P1 §3.1: "classicists argue that thinking occurs in a language of thought with a compositional syntax and semantics (Fodor 1975). On this view, cognition involves the manipulation of discrete mental symbols combined according to compositional rules."
- P1: networks might generalize "by implementing a language of thought architecture," or "with non-classical constituent structure and composition functions. Behavioral evidence alone is insufficient to arbitrate between these two hypotheses."
- CogSci: "For the language of thought hypothesis to remain substantive, it must commit to specific claims about how representations are composed."

**Answer:**
- The **language of thought hypothesis** (LOTH; Fodor, *The Language of Thought*, 1975) says thinking takes place in an inner, language-like system of mental symbols ("Mentalese"). It isn't English. It's a medium with:
  1. **discrete symbols** that have meanings (a symbol for DOG, one for BROWN),
  2. **a combinatorial syntax and semantics**, so complex thoughts are built from symbols the way sentences are built from words, with the meaning of the whole fixed by the parts (compositionality, see 1), and
  3. **structure-sensitive processes**: thinking is computation that operates on symbols according to their syntactic form (e.g. inferring P from "P and Q", whatever P and Q are).
- **Your definition is close.** The one change: *serial* processing belongs to classical computer architecture generally, and it isn't essential to LOTH. A language-of-thought system could run in parallel. The core is discrete symbols with compositional structure, plus processes sensitive to that structure.
- **Why it matters for LLMs:** this is the "second horn" of the classicist dilemma. If LLMs generalize compositionally, classicists say they must be *implementing* a language of thought. CogSci's reply: what networks do is "fuzzy" (see 10), and calling it a language of thought would stretch LOTH until it says nothing.
- **Connection to your epistemology:** LOTH is a representationalist theory, with thought as manipulation of inner symbols. That's in tension with the Objectivist view of concepts as integrations of units (see 3 and framework item A2). It's an interesting foil for EPI-03 and EPI-09.

### 3. What is a "representation," and is a representation a concept?

**Your question:** "I still need to get clear on what this word 'representation' means." (CogSci notes). "I know they have vectors, but are vectors representations? Are they conceptual?" (P1 notes, Nov 14). "Is a representation a concept? I don't think so, but it might be something kind of like it." (P2 notes, Nov 19)

**Where it comes up:**
- P2 §2.3 gives Harding's (2023) three criteria for a model representing a feature: "(a) the activation pattern should carry information about the feature; (b) the activation pattern should influence the model's behavior in a task-relevant way, and (c) the model should be capable of misrepresenting the feature." The authors add: "Standard probing methods only provide evidence for the first criterion."
- CogSci uses the word in its ordinary ML sense: hidden layers "learn to represent features."

**Answer:**
- **The word is used at three levels of strength:**
  1. **ML usage (weakest):** any internal vector is a "representation" of its input. An embedding is the representation of a word. This says almost nothing.
  2. **Philosophy of cognitive science (Harding's criteria):** a state represents X if it carries information about X, is *used* because of that information, and can get X wrong. Misrepresentation is the key mark, because something that can't be wrong isn't *about* anything (compare the frog/BB-pellet case in FOUND-05).
  3. **Classical representationalism (strongest):** the mind knows the world *by way of* inner stand-ins. On this view perception is awareness of a representation, and thought is manipulating representations (see 2).
- **Your position** (framework, Neuroscience): Objectivism rejects level 3. Perception is direct awareness of entities, and a concept is an integration of units, not an inner picture of them. A level-2 representation *might* be a precondition for a concept, but it isn't one. Interpretability results are level-2 claims at best, and probing alone only reaches criterion (a).
- **Connection:** EPI-01, FOUND-05, framework item A2 ([[pending-review-2026-11-19]]).

- **Follow-up from the F&P notes (Nov 24–26):**
  - **Your notes:** "I don't think perception is representational, and I don't think conception is representational," and "I'm not convinced every representation is a proposition. … If I recognize a dog, is that expressing the proposition 'that is a dog'?"
  - **How F&P use the word:** in sense 2 shading into 3. "The cognitive level is any level where states encode properties of the world," and they say both classicists and connectionists accept it. That puts your framework outside *both* sides of their debate (research Q11 in [[connectionism-and-cognitive-architecture]]).
  - **Is every representation a proposition?** Not for F&P. Concepts (JOHN, DOG) are *atomic* representations, and thoughts are *complex* ones built from them. But on their view (and Fodor's *Modularity of Mind*), recognizing a dog does deliver a proposition-like state, THAT'S A DOG.
  - **Where Objectivism differs:** it separates *perceiving* the dog, which is awareness of an entity and not a proposition, from *judging* "that's a dog," which applies a concept. F&P have no place for the first. That's a clean way to state where you differ, and it bears on EPI-10.
  - **F&P's footnote 25 (p. 39):** the structure of a representation isn't the structure of its content. So you can hold that thoughts are structured in *what* they're about without holding that mental vehicles have syntactic parts.

### 4. What is "classical constituent structure," and can you see it in a network?

**Your question:** "Can we look at abstract descriptions of patterns observed in the aggregate behavior of lower-level mechanisms and tell whether they meet the requirements of classical constituent structure, especially when we don't know what causal role they play in processing?" (P1 notes, Nov 13)

**Where it comes up:**
- P1 §3.1, on Smolensky's view: the network's symbols are not "constituents that participate in processing at the algorithmic level, which operates on lower-level activation values instead. This raises the question whether the abstracted descriptions of stable patterns observed in the aggregate behavior of ANNs' lower-level mechanisms can fulfill the requirements of classical constituent structure, especially when their direct causal efficacy in processing is not transparent."

**Answer:**
- **Classical constituent structure** (Fodor & Pylyshyn) means the parts of a complex representation are *literally present* in it. Whenever the thought JOHN LOVES MARY is tokened, the symbol JOHN is tokened too, as a physical part, and processing acts on that part directly ("concatenative" composition).
- **Connectionist alternative** (**outside the papers**: Smolensky's tensor-product representations; van Gelder's "functional compositionality"): the whole is a single distributed vector from which the parts are *recoverable* by some operation, though no piece of the vector *is* JOHN.
- **Your question is the right one.** If the parts exist only in our description of the vector, and the network never operates on them as units, then the structure may be in the analysis and not in the system. That's why the authors turn to causal intervention in Part II: you show a constituent is real by intervening on it and seeing processing change in the predicted way (see 13 and 15).

### 5. Content-specific vs. non-content-specific computation

**Your question:** "while classical systems draw a sharp distinction between content-specific and non-content-specific computations, it's not clear deep networks maintain the same line." (CogSci notes). You also noted: "I should read this paper, it's come up a couple of times: Shea, 2023."

**Where it comes up:**
- CogSci: "ANNs are generally taken to perform only content-specific computations, by contrast with classical architectures. However, there is compelling evidence that modern DNNs can also perform non-content-specific computations, as argued by Shea (2023). For example, episodic deep reinforcement learning models … calculate their similarity to the current state using the same similarity algorithm, regardless of what the specific contents of those memories are."
- P2 §2.5.1: induction heads are "an instance of what Shea (2023) called non-content-specific computations … computations that apply the same procedure or algorithm irrespective of the specific content represented at input and output."
- P2 §4: "Are LLMs more than approximate lookup tables? … do they merely memorize and regurgitate common patterns … through content-specific transitions?"

**Answer:**
- A **content-specific** computation is a learned mapping that depends on *what* the input is about: "if the input is a cat picture, output 'cat'." A pile of such mappings is close to a lookup table.
- A **non-content-specific** computation applies one procedure *whatever* the content: "copy whatever token followed the last occurrence of this token" (the induction head), or "compare this memory to that state." It works on things it has never seen, because it doesn't care what they are.
- Classical programs are full of these (a sort routine sorts anything). The old assumption was that networks have only the first kind, and these papers argue that's false. This is the technical core of "LLMs are not lookup tables" (framework, Intelligence).
- **Reading:** Nicholas Shea, "Moving beyond content-specific computation in artificial neural networks," *Mind & Language* (2023). **Outside the papers;** check the exact title when you look it up.
- **Connection:** EPI-04. Is a non-content-specific procedure learned from data a form of induction, or only of generalization?

### 6. Why do the authors make so much of the "linguistic community"?

**Your question:** "They also make a big deal of linguistic community, and I want to follow up on that." (P1 notes, Nov 14)

**Where it comes up:**
- P1 §3.3: LLMs "may nonetheless achieve genuine linguistic reference in virtue of being trained on corpora that situate them within human linguistic communities. Indeed, if reference can be determined by a word's history of use within a linguistic community, then LLMs may inherit referential abilities."
- P1: "The conditions for belonging to a linguistic community on an externalist view of reference should not be trivialized. Putnam, for example, takes the ability to have certain semantic intentions as a prerequisite, like the intention to refer to the same kind of stuff that other language users refer to with the term."

**Answer:**
- This comes from **semantic externalism** (Putnam, Kripke, Burge; **outside the papers** in detail). Externalism holds that what a word refers to isn't fixed by what's in the speaker's head but by facts outside it: the causal history of the word's use, and the community's experts. Putnam's "division of linguistic labor": you can refer to elms even if you can't tell an elm from a beech, because you belong to a community in which some people can.
- The authors' argument: if *membership in the community* is what secures reference, LLMs trained on that community's text may inherit reference without perception. That's why the community matters so much to them.
- Their own caveat is the key point. Putnam requires an *intention* to refer to "the same stuff" others mean, and it's unclear an LLM can have one.
- **Your Nov 17 position** (framework, Epistemology and method) addresses this directly. Even granting inherited *reference*, a concept requires reducibility to perceptual concretes for the holder. Deferring to a community gives a word plus a pointer, a floating abstraction, not the concept. The linguistic community is how externalists get reference *without* reduction, and that's the move you reject.

### 7. Form vs. meaning, and the Objectivist form/object distinction

**Your question:** "I don't know if there's anything here, but it strikes me there might be a connection to the form–object distinction drawn in epistemology, and in Objectivist epistemology in particular." (P1 notes, Nov 14)

**Where it comes up:**
- P1 §3.3 (Bender & Koller): linguists "distinguish form from meaning, defined as the relation between linguistic expressions and the communicative intentions they serve to express. Since, on their view, meaning cannot be learned from linguistic form alone, it follows that language models are constitutively unable to grasp the meaning of language."

**Answer:**
- **Bender & Koller's "form"** is the observable shape of language: strings of characters or tokens. Meaning is what the strings are used to convey.
- **The Objectivist form/object distinction** is about perception. The *object* is the entity perceived. The *form* is the way it appears given the perceiver's sense organs (color is the form in which we perceive certain surface properties). The form is real and is a form *of the object*, not a veil in front of it.
- **The connection is real but runs in an unexpected direction.** For Objectivism, form is how the perceiver *reaches* the object, so form doesn't cut you off from reality. For Bender & Koller, linguistic form cuts the model off from meaning, because the form was never connected to the world *for the model*. Put in your terms: a human has words as forms of concepts that reduce to percepts, and an LLM has the forms without the chain. That's a sharper statement of the floating-abstraction objection, and might be worth a paragraph in the framework someday. It's left in the notes for now, per the Nov 16 review.

---

## Technical questions

### 8. What are inductive biases?

**Your question:** "'tweaks to the vanilla transformer architecture to provide more effective inductive biases.' What are inductive biases?" (P1 notes, Nov 13)

**Where it comes up:**
- P1 §3.1: progress on SCAN, COGS and CFQ "was enabled by various strategies, including tweaks to the vanilla Transformer architecture to provide more effective inductive biases (Csordás et al. 2022, Ontanon et al. 2022) and data augmentation."
- CogSci gives the clearest examples: "convolutional neural networks used in computer vision have convolutional filters tuned to detect specific features in images regardless of their position, while Transformers used in LLMs have self-attention layers that track specific dependencies between lexical items."

**Answer:**
- An **inductive bias** is whatever a learning system brings to the data that makes it prefer some generalizations over others. Finitely many examples are always consistent with infinitely many rules, so a learner needs some built-in leaning to pick one. Without any bias, no generalization is possible (**outside the papers:** Mitchell 1980; the "no free lunch" theorems).
- In networks, biases come from architecture (convolution assumes that what matters in an image doesn't depend on where it is), training procedure, regularization, and initialization.
- "More effective inductive biases" for SCAN means architectural changes that make the network more likely to learn rule-like, recombinable solutions than memorized ones (e.g. changes to how positions are encoded, or to weight sharing across layers).
- **Connection:** EPI-04. The inductive bias is roughly the learner's analog of a prior. It's worth asking how it compares to what Objectivism says makes human induction valid: concepts formed from perceptual data, and causal connections grasped.

### 9. Which "parameters" let networks succeed at compositional generalization?

**Your question:** the paper says that "when parameters are selected appropriately, deep networks can do very well on compositional generalization data sets without being given compositional rules. I don't know what parameters they're talking about." (CogSci notes)

**Where it comes up:**
- CogSci §3: "This line of research has shown that various parameters can have a significant impact on compositional generalization in DNNs, including their architectural features and training regime (Csordás et al., 2021; Ontanon et al., 2022; Qiu et al., 2022; Kazemnejad et al., 2023). When these parameters are selected appropriately, DNNs can achieve good performance … For example, Lake and Baroni (2023) show that a standard Transformer-based neural network trained with meta-learning can achieve human-like systematic generalization."

**Answer:**
- Here "parameters" doesn't mean the network's learned weights, the usual technical meaning. It means **design choices**: the sentence right before names "architectural features and training regime." These are what ML calls *hyperparameters* plus architecture decisions: how word positions are encoded, how many layers there are, whether layers share weights, how early training stops, and what training curriculum is used.
- **The main example** is Lake & Baroni 2023 (*Nature*), "meta-learning for compositionality." Instead of training on one task, the network is trained on a stream of many small artificial tasks, each with its own compositional "interpretation grammar." It learns *how to learn* compositional mappings, then matches human accuracy and even humans' error patterns on new ones, with no explicit rules built in.
- So this is the same point as 8, applied to a specific result: generalization depends on the inductive biases chosen.

### 10. Variable binding

**Your question:** "There's a discussion of variable binding that I can't really follow; there isn't enough detail for me to reconstruct the argument." (CogSci notes)

**Where it comes up:**
- CogSci: "one core feature of language of thought architectures is the ability to perform variable binding over discrete symbolic representations, where 'roles' (variables) and 'fillers' (values) are represented independently. Mechanistic interpretability research … does suggest they can acquire a mechanism for variable binding … However, this mechanism implements a 'fuzzy' form of variable binding making use of vector subspaces that are not always functionally equivalent to discrete memory slots … role-filler independence in these networks is not absolute, but comes in degrees."
- P2 §2.5.1 gives the actual mechanism: an induction head "stores information about the token that precedes another token in a dedicated subspace of the residual stream … such that a distinct attention head in a later layer may retrieve it … somewhat analogous to the indirect addressing mechanism that enables variable binding in classical systems."

**Answer:** here's the argument reconstructed step by step.
1. **What variable binding is.** In "John loves Mary," there are *roles* (lover, beloved) and *fillers* (John, Mary). To think the thought you have to bind each filler to the right role. Swapping the bindings gives "Mary loves John," a different thought with the same parts. In programming terms, `x = 5` binds the variable `x` to the value 5.
2. **Why it's essential to LOTH.** Systematicity (see 1) *is* the ability to rebind: same roles, same fillers, new assignment. Classical systems do it with discrete memory slots. The role is a slot, the filler is the slot's contents, and the two are fully independent, so any filler can go in any role.
3. **What networks do.** Interpretability shows transformers learn something like it. An induction head writes "the token before this one was B" into a particular subspace (a set of directions) of the residual stream, and a later head reads it back. The subspace works like a slot.
4. **Why it's "fuzzy."** A subspace isn't a clean slot. Information in it can overlap and interfere with other information, so how well a filler stays independent of its role is a matter of degree, not all-or-nothing.
5. **The conclusion.** Networks have *real* compositional structure, not mere pattern-matching, but *non-classical* structure. Calling it a language of thought would water LOTH down until it means nothing. This is how the paper escapes the classicist dilemma: neither horn applies.

### 11. Iterative nullspace projection (INLP)

**Your question:** you noted that the authors say "intervention methods like iterative nullspace projection don't give us what we need to understand a nondeterministic system like a language model the way we understand classical computer programs." (P2 notes, Nov 15)

**Where it comes up:**
- P2 §2.4: INLP (Ravfogel et al. 2020) "can determine whether some particular information is causally involved in a neural network's predictions by identifying and removing that information from distributed neural representations, and then assessing the consequence on model behavior."
- The procedure: "the first step is to train [a] linear probe on internal neural representations to predict values of the concept of interest … The nullspace of a probe is the subspace consisting of all activations for which the probe makes the same constant prediction. Projecting representations onto these nullspaces removes information that linearly correlates with concept values while preserving unrelated information. After projecting onto the first probe's nullspace, a second probe is trained … This process is repeated iteratively."
- The example: whether BERT uses relative-clause boundaries to get subject–verb agreement right.

**Answer:**
- **The geometry.** An activation is a point in a high-dimensional space. A *linear probe* for, say, grammatical number is a direction in that space: project the activation onto it, and positive means plural, negative means singular. The probe's **nullspace** is everything perpendicular to that direction. Those are all the ways the activation can vary without the probe's verdict changing.
- **Projecting onto the nullspace** flattens the activation along the probe's direction. The number information the probe used is gone, and everything else is untouched.
- **Iterative:** the information is usually spread over several directions, so a fresh probe can often still find it. Train a new probe, remove its direction, and repeat until no linear probe can recover the concept.
- **The test:** run the network on the scrubbed activations. If performance on the task drops, the network was *using* that information. That satisfies Harding's criterion (b) (see 3), not just (a).
- **The limitation you noted.** This shows *that* some information is used, not *how*. It tells you an ingredient matters, not the recipe. Understanding a classical program means knowing the algorithm step by step, and that's what circuit analysis and causal abstraction aim at (see 15). Also, INLP removes only *linearly* decodable information, so a network could still use the same information encoded non-linearly. P2 makes this point about the linear representation hypothesis.

### 12. What are "motifs," and what are "conditions"?

**Your question:** "we have to find particular elements, which the authors call motifs and circuits. 'Motif' isn't a term I'm familiar with. … intervening on them has system-wide effects, across many different inputs and conditions. I'm not sure what they mean by 'conditions' here." (P2 notes, Nov 15)

**Where it comes up:**
- P2 §2.5: algorithmic explanations involve "identifying structural elements like motifs and circuits that are reusable, such that manipulating them produces systematic effects across many inputs and conditions."

**Answer:**
- **Motif** (**outside the papers:** the term comes from systems biology, Alon's "network motifs," and was carried into interpretability by Olah et al., "Zoom In," 2020) means a small pattern of connections that recurs throughout a network because it does a generic job. Examples: a pair of units in which one inhibits the other, or a "detect, then copy" pattern. A **circuit** is a specific assembly of components that carries out one identifiable computation, like the induction-head circuit. Roughly, motifs are recurring building-block *types*, and circuits are particular *machines* built from them.
- **"Conditions"** is just ordinary English here: different contexts or situations, such as different kinds of prompt or tasks. You seem to have read "effects … changing many inputs and conditions," but the sentence says the effects show up *across* many inputs and conditions. The point is reusability: if you've found a real general mechanism, tampering with it should break behavior systematically, wherever the mechanism is used, not just on one example. That's what separates a mechanism from a memorized input–output pair (see 5).

### 13. How do effects "percolate through" a mechanism?

**Your question:** on how effects "percolate through" a network's organization, and on intervention: "I don't really understand how this works." (P2 notes, Nov 14)

**Where it comes up:**
- P2 §2.2: "mechanistic explanations aim to reveal the causal structure underlying a phenomenon of interest by describing the organized entities and activities that are responsible for producing or maintaining that phenomenon (Machamer et al. 2000). More precisely, a mechanistic explanation identifies the component parts of a mechanism, characterized by their properties and capacities, the causal interactions between these component parts, and the organization of the parts and activities such that they give rise to the phenomenon."
- Then intervention as the way to find out what causes what.

**Answer:**
- **Three things together:** the parts (each with its own capacities), the interactions between them, and their *organization*. The same parts wired differently do something different. "Percolating through" is just causation passing along the organization: A acts on B, which acts on C, until the output.
- **How you find out (interventionism; Woodward, *Making Things Happen*, 2003, outside the papers):** X is a cause of Y if *intervening* on X, setting it by hand while leaving everything else alone, changes Y. You trace the path through the mechanism by intervening at one point and watching where the change shows up downstream.
- **In a network, that's activation patching** (P2 §2.4):
  1. Run the network on an input ("The capital of France is…").
  2. Run it on a contrasting input.
  3. Swap one component's activation from one run into the other, and see whether the output flips.

  If swapping that single component flips "Paris" to "Rome," the relevant causal path runs through it. Do this component by component and you map the route the effect takes.
- **Your Salmieri link** (whole-to-part causation, MIND-02) is a different, harder question: whether the organized *whole* acts back on its parts. Mechanistic explanation in this paper is bottom-up.

### 14. Othello-GPT: why do shallow models have the representation but not use it?

**Your question:** "They found that deeper models had a full representation of the board state, whereas in shallow models there might be a representation that isn't used causally. I'm not really following all of that, if I'm being honest." (P2 notes, Nov 16)

**Where it comes up:**
- P2 §2.5.3:
  - Li et al. (2023) trained a GPT model only on sequences of legal Othello moves, found the board state decodable from its activations, and showed that editing those activations changed its move predictions: "confirming the causal role of these latent board state representations."
  - Nanda et al. (2023) showed the board is encoded *linearly*, once you probe for "mine/theirs/empty" relative to the current player rather than "black/white/empty."
  - "The internal representation appears fully developed and utilized in middle layers of deeper models, while shallow models fail to use the representation causally."

**Answer:**
- **The setup.** The model never sees a board. It sees only move sequences like "C4, E3, F6…" and learns to predict the next legal move. The question is whether it builds a board internally anyway (FOUND-03.1: a world model from sequence prediction alone).
- **What "decodable but not used" means.** Harding's (a) vs. (b) again (see 3). A probe can read the board off a shallow model's activations, so the information is *there*. But editing it doesn't change the model's predictions, so the model isn't *relying* on it. The information may be a byproduct of features the model does use, such as which moves were recent.
- **Why depth matters (a plausible reading, not stated in P2).** Building a board takes several layers (track each move, work out which pieces flip), and *using* it to choose a move takes more. A deep model has room for both: build the board in the middle layers, read it off in later ones. A shallow model may compute partial board information but not have enough layers left to route its prediction through it, so it gets by on shortcuts. P2 notes that networks "tend to learn shortcuts … until they hit a bottleneck."
- **Why it matters for you:** a world model in the full sense needs the representation to be *used*. So "the LLM has a world model" can't be established by probing alone (EPI-01, FOUND-03.1).

### 15. Causal abstraction: the main idea, partitions, and the translation function

**Your question:** "I'm not familiar with this term, but the authors cite Geiger et al. 2021." And: "I don't recall the exact mathematical definition of a partition; I think it's an exhaustive, disjoint grouping or something like that." (P2 notes, Nov 18)

**Where it comes up:**
- P2 §2.6: "an alignment between a low-level model L and high-level model H is a partition of the low-level variables into sets, with each set aligned to a high-level variable. A translation function maps low-level variable values to high-level values (Geiger et al. 2023). The alignment is causally consistent if, for any low-level intervention that has a corresponding high-level intervention under the translation function, intervening on both models produces equivalent results after translation. If an alignment is causally consistent, then H is said to be a constructive causal abstraction of L."

**Answer:**
- **The main idea.** You have a huge, unreadable low-level system (the network, with millions of neurons) and a small readable *hypothesis* about what it does (the high-level model, e.g. "first compute whether the subject is plural, then use that to choose the verb form"). Causal abstraction is a precise test of whether the hypothesis is *true of the network*, not just consistent with its outputs. The test: intervene at both levels and see whether they agree. If changing the high-level variable "subject is plural" from yes to no corresponds to some change in a specific group of neurons, and making that change in the network has the effect the hypothesis predicts, the hypothesis captures the network's real causal structure.
- **Partition: your memory is right.** A partition of a set divides it into non-empty groups that are *disjoint* (no element is in two groups) and *exhaustive* (every element is in some group). Here the set is all the low-level variables (neurons or activation dimensions), and each group is assigned to one high-level variable. **Outside the papers:** in Geiger et al.'s formal version, one group is reserved for neurons that correspond to *no* high-level variable, so the partition can be exhaustive without claiming every neuron matters.
- **Translation function.** Once you know *which* neurons go with "subject is plural," you need a rule for *reading* that variable's value off their activations: a function from a pattern of activations in the group to "yes" or "no." That's what the translation function is.
- **Causally consistent** means: for every intervention you could make on the network that translates into an intervention on the hypothesis, both produce the same result after translation. If that holds, the hypothesis is a *causal abstraction* of the network: the network really is running that algorithm, at that level of description.
- **The philosophy-of-science tie-in you noticed:** this is a formal version of multiple realizability and of levels of explanation. The same high-level algorithm can be realized by different low-level systems. It bears on MIND-01.1, and on whether "the brain does self-attention at the algorithmic level" could ever be tested (NEURO-01.1).

### 16. What is recurrence (and recurrent processing theory)?

**Your question:** "I don't know what recurrence is." (P2 notes, Nov 19)

**Where it comes up:**
- P2 §3.2, among theories of consciousness: "recurrent processing theory, which proposes that recurrence within neural networks distinguishes conscious from unconscious processing (Lamme 2006)."
- P1 §1 uses the term in the architecture history: "recurrent neural networks (RNNs) and their variants, such as long short-term memory (LSTM) … incorporate a memory-like mechanism, allowing them to remember and process sequences of inputs over time."

**Answer:**
- **Recurrence** means feedback: signals flow *back* to earlier stages, not only forward. In a *feedforward* system, information goes input → layer 1 → layer 2 → output and never returns. In a *recurrent* system, later stages feed back into earlier ones, or a unit's output feeds into its own next input, so activity can loop and persist.
- **In AI:** an RNN processes a sequence one item at a time, feeding its own internal state back in at each step. That loop is its memory. Transformers dropped this loop: within one forward pass they're purely feedforward. Each generated token is fed back in as input for the next, but whether that loop through the output counts as recurrence in the relevant sense is debated (**outside the papers:** Butlin et al. 2023 discuss it).
- **In the brain, and RPT (Lamme; outside the papers):** when you see something, a fast *feedforward sweep* runs from primary visual cortex up to higher areas. On its own it can drive behavior without awareness. Consciousness arises, on RPT, when higher areas send signals *back* to earlier ones and the activity reverberates. RPT's evidence: when feedback is disrupted (by masking or transcranial magnetic stimulation), people still respond to stimuli but report not seeing them.
- **Why it matters:** on RPT a transformer's single forward pass lacks the property that matters. It's one of Butlin et al.'s indicator properties, and one of the clearest architectural differences between LLMs and brains (CON-05, NEURO-01).

### 17. Why does global workspace theory need a bottleneck?

**Your question:** "I'm not sure what role the bottleneck actually plays. Why does it matter that there's a bottleneck?" (P2 notes, Nov 19)

**Where it comes up:**
- P2 §3.2: "the global workspace theory of consciousness requires the existence of modules operating in parallel, feeding into and taking inputs from a global workspace with limited capacity to create an information bottleneck. It is tempting to view the residual stream of Transformer-based LLMs as loosely analogous to a global workspace that 'broadcasts' information to dedicated attention modules. However, the bottleneck requirement is arguably not satisfied: the residual stream has the same dimensionality from input to output, and attention heads work with much lower-dimensional spaces."

**Answer:**
- **GWT's picture** (Baars; Dehaene): the brain has many specialized processors running in parallel and unconsciously (vision, language, memory, motor planning). There is also a central "stage" with room for very little at a time. Whatever wins the competition for that stage is *broadcast* to all the specialists at once, and that broadcast is what it is to be conscious of it.
- **The bottleneck does the explanatory work:**
  1. **Selection.** Because there's room for little, contents must *compete*, and something has to win. That's attention, and it explains why consciousness is selective while most processing isn't.
  2. **Unity and seriality.** One coherent content at a time on the stage explains why experience is unified and runs one thing after another, even though the brain works in parallel.
  3. **Global availability.** Winning means becoming available to *every* system at once, so you can report it, remember it, reason about it and act on it. That's the functional difference between seeing something consciously and processing it unconsciously.

  Without a bottleneck there is no competition and no special "winning" status, just everything going everywhere, and the theory loses its line between conscious and unconscious.
- **Why the residual stream fails the test:** it's the *widest* part of a transformer, not the narrowest. The attention heads, the "specialists," read from it through *smaller* spaces, which is the reverse of GWT's arrangement.

### 18. Did multimodal gains come from modular architectures or from better transformers?

**Your question:** "That might transfer to image labeling and image generation, which does seem to have happened, though I'm not sure if that's because of modular architectures or just because transformers got so much better." (P2 notes, Nov 18)

**Where it comes up:**
- P2 §3.1, "LLMs and modular architectures": two routes. Either modify the transformer to take several modalities, or bolt the LLM to other components. The example: "In the Taming Transformers architecture for image generation (Esser et al. 2021), the authors created a modular architecture in which raw images were first transformed into abstract feature maps by a deep convolutional neural network; those abstracted feature maps were then passed to a Transformer for encoding, and finally passed to a generative deep neural network," combining CNNs' local features with transformers' "long-distance compositional dependencies."
- P2 also discusses CLIP's text encoder conditioning diffusion models.

**Answer (outside the papers, and partly a judgment call):** both, in sequence.
- Hybrid, modular systems (CNN plus transformer, as in Taming Transformers; a separate text encoder steering a diffusion model, as in DALL·E 2 and Stable Diffusion) produced the gains of roughly 2020–2023.
- The longer trend has been toward *less* modularity. Vision Transformers (2020) showed a plain transformer could replace the CNN if given enough data. Frontier systems since have moved toward single transformers trained natively on mixed text, image and audio tokens.
- So the honest summary: modular designs were how the field got there, and scale and generality are what it has relied on since. That's another instance of the "bitter lesson" pattern (Sutton 2019), where general methods plus compute beat hand-built structure.
- **Why it matters for you:** if the remaining progress comes from unified systems trained end to end on perception and action, that's exactly the EPI-08 test case.

---

## Things to look up or read

### 19. RASP: compiling programs into transformer weights

**Your note:** "That is ridiculous. I did not know that. I really need to follow up on it." (P2 notes, Nov 18)

**Where it comes up:**
- P2 footnote 5: "it is even possible to program a Transformer from scratch using a specialized programming language like RASP (Restricted Access Sequence Processing Language) … These RASP programs can then be compiled into the weights of a Transformer network that implements the specified computation (Weiss et al. 2021). More recently, methods have been developed to train Transformers whose weights are constrained to implement human-interpretable RASP-like programs … (Friedman et al. 2023)."

**What to read:**
- Weiss, Goldberg & Yahav, "Thinking Like Transformers" (ICML 2021), the original RASP paper.
- Lindner et al., "Tracr: Compiled Transformers as a Laboratory for Interpretability" (DeepMind, 2023), the actual compiler from RASP to weights (**outside the papers**).
- Friedman, Wettig & Chen, "Learning Transformer Programs" (2023).

**Why it matters:**
- A compiled transformer is one whose algorithm you know *for certain*, which makes it a test bench for interpretability methods: does your method recover the program you put in?
- It also shows that transformer weights can literally *be* a program. That strengthens "not a lookup table," and it's relevant to whether "the network implements algorithm X" (see 15) is ever literally true of trained networks.

### 20. Shea 2023 on non-content-specific computation

See question 5. The reference is Shea, "Moving beyond content-specific computation in artificial neural networks," *Mind & Language*, 2023. Both P2 and CogSci rely on it, and it's the philosophical backing for "LLMs are not lookup tables."

### 21. The false-belief test

**Your note:** "I don't remember exactly how it goes, but it's something like this. A person watches you put something in a drawer and then leaves; you take the thing out; then you ask, 'When the person comes back, will they think the thing is in the drawer?'" (P2 notes, Nov 14)

**Where it comes up:**
- P2 §2.1 and CogSci §2: Kosinski (2023) found GPT-3 performed "comparably to nine-year-old children" on classic verbal false-belief tasks. But Ullman (2023) showed that "introducing minor conceptual variations on these test items, while preserving the requirement for false belief inference, significantly degrades LLM performance."

**Answer (outside the papers):** your memory is essentially right.
- **The classic version** is Wimmer & Perner 1983. The best-known form is the Sally–Anne test (Baron-Cohen, Leslie & Frith 1985). Sally puts a marble in her basket and leaves. Anne moves it to her box. Sally comes back: where will she *look* for the marble?
- Answering "the basket" requires representing Sally's belief as different from what you know to be true. Most children pass at around age four. Younger children say "the box."
- **Ullman's variations** keep the logic but change details: the container is transparent, or Sally is told about the move. A system that really tracks beliefs should handle these, and one that has matched the familiar story pattern fails. That's the construct-validity point in both papers.

### 22. The main neuroscientific theories of consciousness

**Your question:** "What are the main neuroscientific theories?" (of consciousness) (P2 notes, Nov 19)

**Where it comes up:**
- P2 §3.2 (via Butlin et al. 2023) names three: recurrent processing theory, global workspace theory, and "higher-order theories, which hold that consciousness depends on higher-order representation of lower-level activity." Butlin et al. derive "indicator properties" from each and check AI systems against them.

**Short map (beyond the three, outside the papers):**
- **Global workspace theory** (Baars, Dehaene): consciousness is global broadcast from a limited-capacity workspace (see 17).
- **Recurrent processing theory** (Lamme): consciousness is feedback, reverberating activity in sensory cortex (see 16).
- **Higher-order theories** (Rosenthal, Lau, Brown): a state is conscious when the brain represents *that it is in* that state, roughly a thought about the perception.
- **Integrated information theory** (Tononi, Koch): consciousness *is* integrated information (Φ), a property of a system's physical causal structure. On IIT, a standard computer would have almost none, whatever software it runs, which is relevant to CON-01.3.
- **Predictive processing / the "beast machine" view** (Clark, Seth): the brain is a prediction machine, and conscious experience is rooted in predictive control of the living body. This is the closest scientific match to your vitality hypothesis (Seth's *Being You* is already on your list).
- **Attention schema theory** (Graziano): awareness is the brain's simplified model of its own attention.
- **Self-model and strange-loop theories** (Metzinger, Hofstadter): consciousness and the self arise from a system modeling itself (see the Hofstadter tension in the machine-consciousness `_context.md`).

**Connection:** CON-05 asks what each theory *means* by consciousness and whether its definition builds in its conclusion. This list is the starting map.

---

## Added from Fodor & Pylyshyn (Nov 27)

From the dictated notes (Nov 24–27) on [[connectionism-and-cognitive-architecture]] (F&P). Page numbers are journal pages.

### 23. Localist vs. distributed coding, value units, receptive fields, coarse coding

**Your note:** "These are called value units. I'm not really familiar with any of this." Also, on the footnote contrasting localist and distributed networks: "They say nothing really turns on this, but they haven't explained why yet." (Nov 24)

**Where it comes up:** F&P's introduction and its footnote on encoding strategies; §2.1.3 (p. 19); §4 on damage resistance (p. 56, fn. 32).

**Answer:**
- **Localist coding:** one unit stands for one thing (the proverbial "grandmother cell"). **Distributed coding:** a thing is a pattern of activity over many units, and each unit takes part in many patterns.
- **Receptive field** is a neuroscience term: the range of stimuli a neuron responds to, for example one patch of the visual field or one band of line orientations (Hubel & Wiesel). A **value unit** (Feldman & Ballard 1982, in F&P's references) is an artificial unit with a narrow receptive field in "parameter space": it fires only for, say, orientations between 30° and 40°.
- **Coarse coding** (Hinton, McClelland & Rumelhart 1986, "Distributed representations," also in the references): use many units with *broad, overlapping* fields instead. A value is pinned down by *which combination* is active, the way three overlapping circles locate a point. You get finer precision from fewer units, and losing a unit blurs the code rather than deleting an item.
- **Why "nothing turns on it" for F&P:** however a node is spread over units, at the representational level it's still one node with no parts. Distribution is a relation *between* levels, constituency a relation *within* one (p. 19). And only *neural* distribution buys damage resistance, which a classical machine can have too (fn. 32).
- **Today** (*outside the paper*): LLM features are distributed and, it turns out, in "superposition": more features than dimensions, overlapping much as coarse coding does (Elhage et al. 2022). Sparse autoencoders are an attempt to recover localist-style features from them.
- **Connection:** general Q5; #4 here.

### 24. Smolensky's "subsymbolic" or "subconceptual" level

**Your note:** "I'm not sure what to make of this. I think concepts are essential to human cognition. … It wouldn't be right to say cognition happens at a subsymbolic level, though it might be implemented that way." (Nov 24). Later, on his claim that only the subconceptual level is precise: "This does not seem right to me."

**Where it comes up:** F&P's "Levels of explanation" and §2.1.4 (pp. 20–21), quoting Smolensky: "precise formal descriptions of the intuitive processor are generally tractable not at the conceptual level, but only at the subconceptual level." §3.3 (p. 45) on his context-dependent "coffee" vectors.

**Answer:**
- The source is Smolensky, "On the proper treatment of connectionism" (*Behavioral and Brain Sciences*, 1988). He distinguishes three levels:
  - the **conceptual** level: consciously accessible concepts and rules, the level of the symbolic paradigm;
  - the **subconceptual** level: activations of units, each standing for a fine-grained feature (a "subsymbol" or microfeature);
  - the **neural** level.
- His central claim is that intuitive cognition is *exactly* describable only at the subconceptual level. Conceptual-level rules are approximations, the way Newtonian mechanics approximates quantum mechanics (his analogy; *outside the paper*).
- **Why F&P say it isn't eliminativism:** subsymbols still have semantics, since each unit "means" a microfeature. So the dispute is about grain, and about whether the coarse-grained level has real causal laws of its own.
- **Where you stand:** your instinct (cognition emerges from lower-level processing and is implemented by it, but isn't happening down there) is F&P's levels picture, not Smolensky's. His challenge to you: if concept-level generalizations are only approximately true, are concepts real causes, or convenient summaries? Your framework says real. That's MIND-01.1 and research Q17.
- **Follow-up (Dec 12):** read in [[connectionism-constituency-language-of-thought]]. Smolensky's answer to "real causes or convenient summaries?" is that concept-level constituents are *explanatorily relevant but not causally efficacious* (§3.2). See #33.

### 25. Constituency vs. causal connection: what makes a relation "structural"?

**Your notes:** "I don't know what it means for constituency to be the paradigmatic relationship. And isn't a causal connection also a structural relation?" And: "It's not really clear to me how the classical machine captures a part–whole relationship either, honestly." (Nov 24)

**Where it comes up:** §2 (pp. 12–14) and §2.1 with Figure 2 (pp. 15–18); §4 (p. 57) on functional vs. spatial adjacency.

**Answer:**
- **"Paradigmatic"** means constituency is the central example of a structural relation between representations, not the only one. Others are "occurs to the left of" or "is the first argument of."
- **Is causal connection structural?** In the everyday sense, yes: a wiring diagram is a structure. F&P mean something narrower: a relation between *representations* that is itself semantically significant and that processes can act on. Constituency is that kind of relation. The representation of A is *part of* the representation of A&B, and the whole's content is computed from the part's.
- **How a classical machine does it:** on the tape, the token "A&B" is literally the three tokens "A", "&" and "B" in a row. Writing the whole *is* writing the part, so a rule like "from X&Y, write X" works by copying the A that is physically there. In the network, the A&B node contains no A. It's connected to the A node by a wire, and swapping the labels changes nothing.
- **The test:** in a classical system, tokening the whole entails tokening the parts. Van Gelder (1990) called this "concatenative" composition (*outside the paper*).
- **What "physically there" requires:** *functional* adjacency, not spatial (p. 57). In a computer, a symbol's parts can be scattered across memory and linked by pointers; what matters is that the machine treats them as parts.
- **Connection:** #4 here; general Qs 3 and 4; research Q15. Transformer attention, which moves content around by matching it, is the nearest modern thing to a pointer (#10).

### 26. Semantic (primitive vs. defined) vs. syntactic (atomic vs. complex)

**Your note:** "It's critical not to confuse the semantic distinction between primitive and defined expressions with the syntactic distinction between atomic and complex symbols. I don't really follow how that's true." Earlier: "It may be part of the definition, but it's not the cup. I'm not sure about that." (Nov 24)

**Where it comes up:** §2.1.4 (pp. 21–22): "Real constituency does have to do with parts and wholes … By contrast, the definition relation can hold in a language where *all* the symbols are syntactically atomic."

**Answer:**
- **Two independent questions about a symbol:**
  - *Syntactic:* is the symbol built from smaller symbols? "Bachelor" is atomic; "unmarried man" is complex.
  - *Semantic:* is its meaning built from, or definable by, other meanings? BACHELOR is defined (unmarried adult male); RED may be primitive.
- **They come apart both ways:**
  - "Bachelor" is syntactically atomic but semantically defined. A language with *only* atomic symbols could still have definitions holding among their meanings.
  - "Kicked the bucket" is syntactically complex but semantically unanalyzed, since its meaning (died) isn't built from its parts (p. 42).
- **Why it matters to F&P:** microfeatures are a claim on the *semantic* axis (CUP's content is defined by +has-a-handle and so on). Systematicity needs structure on the *syntactic* axis: shared parts that processes can act on. So "distributed over microfeatures" gives the network semantic analysis without constituents, and therefore no explanation of systematicity.
- **In Rand's terms:** a definition (genus and differentia) is on the semantic axis, and the word is syntactically atomic. Your "integration over units which may have handles" is a claim about *content*, so F&P would agree with you that it isn't constituency. The open question is whether *mental* concepts or judgments have syntactic parts at all, which ITOE doesn't address (EPI-10).
- **Connection:** general Q6; research Q12; EPI-03.

### 27. Relaxation, energy minimization, Boltzmann machines and the Necker cube (diachronic vs. synchronic)

**Your notes:** "The authors walk through an example I'm not very familiar with, the bistability of the Necker cube." (Nov 24). On a system whose behavior is caused "by a mechanism like energy minimization." And, on diachronic and synchronic: "I don't really know what these terms mean." (Nov 26)

**Where it comes up:** "Levels of explanation" (Necker cube); §2 (energy minimization as a mechanism that isn't structure-sensitive); §2.2.1–2.2.2 (pp. 30–32).

**Answer:**
- **Diachronic** means across time: how the network changes during training, as its weights adjust (learning). **Synchronic** means at a time: what the trained network does with an input while its weights are fixed (F&P's "reasoning").
- **Relaxation, or settling:** in a recurrent network, units update repeatedly until the whole pattern stops changing. It can be pictured as rolling downhill on an "energy" landscape, where a state's energy measures how badly it violates the constraints the connections encode. The resting point is the pattern most consistent with the input, F&P's "most highly associated" output. This is "constraint satisfaction," and Hopfield networks (1982) are the classic case (*outside the paper*).
- **A Boltzmann machine** (Hinton & Sejnowski; *outside the paper*) adds randomness, a "temperature," so the network can escape poor resting points. Its learning rule adjusts weights until the statistics of the network's own states match the training data's. That's why F&P say such machines model "the statistical properties of its input" (pp. 30–31).
- **The Necker cube** is a line drawing of a cube that flips between two 3D readings. In *PDP* vol. 2, ch. 14 (Rumelhart, Smolensky, McClelland & Hinton; *outside the paper*), each unit stands for a hypothesis about one corner ("this vertex is front-lower-left"). The network has two stable low-energy states, one per reading, and flips between them. F&P's point is that the units *mean* something, so connectionists are representationalists.
- **Relevance now:** a transformer's forward pass doesn't settle like this; it runs once, layer by layer. Settling belongs to the recurrent family (#16).
- **Connection:** general Q9; #16 here.

### 28. Proof theory, and how syntax can track meaning

**Your notes:** "There are much more complicated examples, many drawn from the branch of logic called proof theory. This is probably worth getting into." And on Rover: "'Rover bites' is of a certain syntactic type, and 'something bites' can be expressed with an existential operator." Then: "If we can draw on proof theory to build models of thought, maybe we can draw on other kinds of mathematics to model the inductive mechanics underlying concept formation. I wonder what other connections like that are out there." (Nov 26)

**Where it comes up:** §2.2 (pp. 28–30), the two "main ideas" behind classical accounts of mental processes.

**Answer:**
- **The Rover formulas:** "Rover bites" is B(r) and "something bites" is ∃x B(x). The rule (existential generalization) says: from any formula with a name in it, you may infer the same formula with the name replaced by a variable bound by ∃. The rule looks only at the shape of the formula, yet it never takes you from a truth to a falsehood.
- **Proof theory vs. model theory:** proof theory studies proofs as formal objects, rules that act on the shapes of formulas (syntax). Model theory studies truth and meaning (semantics). They're linked by two results:
  - **Soundness:** whatever can be derived is entailed.
  - **Completeness** (Gödel 1930, for first-order logic): whatever is entailed can be derived.
  Together they're the existence proof for F&P's "syntactically driven machine whose state transitions satisfy semantical criteria of coherence." That's the classical bet: thinking is something like proving.
- **The open part:** F&P admit that for *non-demonstrative* inference (induction, common-sense reasoning) this is a hope, not a result. The "frame problem" is the best-known trouble (*outside the paper*).
- **Your lead on Rand and mathematics** (*outside the paper*):
  - **Rand's own link:** the principle that omitted measurements "must exist in *some* quantity, but may exist in *any* quantity" is "the equivalent of the basic principle of algebra" (ITOE ch. 2).
  - **The closest mathematical model of concepts to measurement-omission** is Peter Gärdenfors's *conceptual spaces* (*Conceptual Spaces*, 2000). A concept is a region along "quality dimensions" (hue, size, shape), and a natural concept is a convex region, a range of measurements on shared dimensions. It's worth a look for EPI-03.
  - **Formal concept analysis** (Wille) is another mathematical treatment, more set-theoretic. In ML, embedding geometry is the obvious descendant.
- **Connection:** general Q9; EPI-03, EPI-04.

### 29. What does it mean to "idealize to productive capacities"? (competence vs. performance)

**Your notes:** "I'm not sure what it means to idealize to productive capacities. Are we really talking about an idealized model of cognition? It seems to me that language and thought are both obviously productive in the philosophically relevant sense." And: "I'm not sure that understanding or generating language is computational in a philosophically relevant sense." (Nov 26)

**Where it comes up:** §3.1 (pp. 33–36).

**Answer:**
- This is Chomsky's **competence/performance** distinction (*Aspects of the Theory of Syntax*, 1965).
  - *Competence* is the knowledge, such as the grammar, described as if memory, time and attention were unlimited.
  - *Performance* is actual use, limited by those resources.
- **Idealizing** means describing the competence without the limits, like a physicist's frictionless plane, and then explaining real failures by adding the limits back. F&P's own example: knowing addition supports unboundedly many sums, though no one can do them all (p. 34). Their standard for whether the idealization is legitimate is "simply and solely whether it produces successful science" (p. 35).
- **Why connectionists resist it:** in a network the knowledge and the resources are the same thing, the weights. You can't add memory without changing the program, unlike adding tape to a Turing machine (pp. 34–35).
- **Today** (*outside the paper*): a transformer has a fixed context and fixed depth, so it's strictly finite. A chain-of-thought scratchpad, though, works like F&P's "pencil and paper": memory that grows while the weights stay fixed. Theoretical work shows it substantially extends what transformers can compute (e.g., Merrill & Sabharwal on chain of thought). That's a partial vindication of the distinction.
- **On your doubt:** the distinction doesn't require that language use be computational. It only requires that knowing something can be separated from the resources used to apply it. An Objectivist can grant it: you have the concept of number, and you can't count to 10^100.
- **Connection:** general Q9; CON-01.3, MIND-01.1.

### 30. Syncategorematic terms

**Your note:** "So 'good' is syncategorematic, a term I'd never heard before." (Nov 26)

**Where it comes up:** §3.3 (pp. 42–43), citing Ziff (1960).

**Answer:**
- The term comes from medieval logic. **Categorematic** terms have meaning on their own ("dog," "red"). **Syncategorematic** terms contribute meaning only in combination ("all," "not," "and," "if").
- F&P extend it to "good," which works like a function with a slot: a good *X* is an *X* that answers to the relevant interest in *X*s. So "good" means the same thing in "good book," "good rest" and "good fight"; what varies is what fills the slot. That's their reply to the claim that context changes word meaning: it's compositional, just with a variable. Hence "a good flurg is a flurg that answers to the relevant interest in flurgs," without knowing what a flurg is.
- **Objectivist parallel** (*outside the paper*): Rand holds that "value" presupposes an answer to "of value to whom and for what" ("The Objectivist Ethics"). That's the same slot structure, filled by a valuer and a goal.
- **Connection:** EPI-06 (context-dependence vs. stable meaning); research Q12.

### 31. Is perception a kind of inference?

**Your note:** "They cite learning, and maybe even perception. I doubt I'd agree about perception. We have to be careful with the idea that perception involves inference. … I'm not well-read enough in theories of perception to say for sure. At least as I think of epistemology, knowledge begins at the perceptual level." (Nov 26)

**Where it comes up:** §2.2 (p. 30): proof-theoretic methods might model any process "that plausibly could involve an inference," including perception.

**Answer (outside the paper):** there are two traditions.
- **Perception as inference:**
  - Helmholtz's "unconscious inference" (1867), Gregory, and Rock's *The Logic of Perception* (1983);
  - Marr's computational vision (1982);
  - Fodor's own *The Modularity of Mind* (1983), where perceptual input systems are inference-like;
  - today, predictive processing (Clark, Hohwy, Seth), where perception is the brain's best hypothesis about the causes of its input.
- **Direct perception:**
  - Gibson's ecological approach (*The Ecological Approach to Visual Perception*, 1979): the information is in the light, and perceiving is picking it up, not inferring.
  - In philosophy, direct realism. The Objectivist version is **David Kelley, *The Evidence of the Senses* (1986)**, which argues against the inference model and engages Gibson directly. It's the key reading for your position.
- **The distinction that matters:** Kelley grants that the brain does complex *processing*. He denies that the processing is *inference*, because the perceiver has no premises they're aware of, and the result is awareness of the object, not a conclusion about it. That lets you accept the neuroscience while keeping "knowledge begins at the perceptual level."
- **Why it matters here:** predictive processing is the theory of consciousness closest to your vitality hypothesis (#22), and it's inferential. The Kelley/Seth tension is worth tracking.
- **Connection:** EPI-08; the framework's Neuroscience bullet; #3.

### 32. "Local interactions" and non-spiking neural mechanisms

**Your note:** "Here they note that a lot happens in the brain besides neurons firing. There are local interactions, and I'm not sure what those are, and there are chemical processes. They cite a couple more studies here that are probably worth getting into." (Nov 27)

**Where it comes up:** §4, footnote 31 (p. 55), citing Rakic (1975), "Local circuit neurons," and Black (1986), "Molecular memory mechanisms."

**Answer:**
- **Local circuit neurons** (Rakic): neurons with short axons, or none, that act only within a small region. They often communicate dendrite to dendrite with graded signals rather than all-or-none spikes. F&P's point: if much of the brain's work is done this way, "one firing = one instruction step" is the wrong unit, and the hundred-step argument "excludes nothing."
- **Since then** (*outside the paper*):
  - dendrites turn out to compute: a single cortical neuron can behave like a small multi-layer network (Poirazi, Brannon & Mel 2003; Beniaguev, Segev & London 2021);
  - neuromodulators and glia also shape processing.
- **Why it matters to you:** it supports the framework's 20-watt point (the mechanisms differ) and cautions against treating an artificial "neuron" as a model of a real one. NEURO-01, NEURO-01.1; research Q18.
- **Priority:** low, given `priorities.md`. Read these only if NEURO comes up.

---

## Added from Smolensky (Dec 12)

From the dictated notes (Dec 1–7) on [[connectionism-constituency-language-of-thought]]. Page numbers are the 1988 technical report's printed pages.

### 33. Explanatory relevance vs. causal efficacy

**Your note:** "Ultimately he concludes that explaining systematicity by reference to constituent structure doesn't require the constituents to be causally efficacious. I'm not really sure what he means by that. They're surely causally efficacious." (Dec 7)

**Where it comes up:** §3.2 (pp. 18–21), especially: "The equations that drive the atom do not work by first figuring out what the component particles are, and then working on each of them separately … We can *analyze* the system by breaking up the vector for the whole into the vectors for the parts … but nature doesn't do that." Hedged in fn. 14.

**Answer:**
- **Two claims that Smolensky separates:**
  - *Explanatory relevance*: decomposing a state into constituent vectors helps us explain and predict the system's behavior.
  - *Causal efficacy*, in his sense: there is a precise, complete account of the processing stated at the level of the constituents. A Lisp program is the model case. Its symbols are what the machine steps through, and "there is nonetheless a complete and precise algorithmic (temporal) story to tell about the states of the machine described at the level of symbols" (p. 20).
- **His claim:** in a distributed network, only the first holds. The dynamics are defined over unit activations, and no law at the level of constituents tracks them exactly. So constituents explain systematicity "even though the constituents are not causally efficacious" (p. 21).
- **Your objection has force.** The constituent vectors are *parts* of the state that does the causing. In a linear system each part's contribution is independent (see #35), so it seems odd to deny that they cause anything. Smolensky himself isn't sure the notion is clean (fn. 14). Part of the disagreement is about the word: he means "there is a law at their level," and you mean "they make a difference."
- **Why it matters to you:** this is the causal exclusion problem in miniature. If all the precise causal work happens at the lower level, the higher level looks epiphenomenal. That's the view your framework rejects for the mind. Two ways out to look at (*outside the paper*):
  - *difference-making* (interventionist) accounts of causation, on which a higher-level variable is a cause if intervening on it changes the outcome (Woodward, *Making Things Happen*, 2003; the same idea behind causal abstraction, #15);
  - Dretske's distinction between *triggering* and *structuring* causes (*Explaining Behavior*, 1988).
- **Connection:** MIND-02; MIND-06; research Q16; #24.

### 34. Tensor product representations: a worked example

**Your note:** "… and finding their product. So you multiply them, I guess." And: "basically, you take one activity value from each vector and multiply them." (Dec 6)

**Where it comes up:** §2.3 (pp. 11–15), with fn. 6 on the outer product.

**Answer:**
- **The problem.** Represent *John loves Mary*. Fillers: John, Mary. Roles: lover, beloved. Give each a vector:
  - John = (1, 0), Mary = (0, 1);
  - lover = (1, 0), beloved = (0, 1).
- **Why adding isn't enough.** John + lover + Mary + beloved = (2, 2), and *Mary loves John* gives exactly the same sum. Addition loses track of who fills which role. That's the variable-binding problem (#10), and it's F&P's "John loves Sally and Bill hates Mary" problem too.
- **Binding by tensor product.** Multiply *every* value of the filler by *every* value of the role. Two 2-value vectors give a 2 × 2 grid of 4 values, which can be laid out as one vector:
  - John ⊗ lover = (1, 0, 0, 0)
  - Mary ⊗ beloved = (0, 0, 0, 1)
  - *John loves Mary* = the sum = (1, 0, 0, 1)
  - *Mary loves John* = Mary ⊗ lover + John ⊗ beloved = (0, 0, 1, 0) + (0, 1, 0, 0) = (0, 1, 1, 0)

  The two thoughts now get different vectors, built from the same parts.
- **Unbinding.** To ask "who is the lover?", multiply the grid by the lover vector, which reads off the filler in that row and column. For (1, 0, 0, 1) it returns (1, 0) = John. This works exactly when the role vectors are orthogonal. When they aren't, you get some Mary mixed in: Smolensky's "corruptions, confusions and errors."
- **Distributed in practice.** These toy vectors are one-hot, so the example is effectively localist. The same arithmetic works with dense, many-valued vectors for John, Mary and the roles, which is what makes the representation distributed. The cost is that the size multiplies (n × m values), and deeper structures (roles within roles) multiply it again. Hence (10b) on unbounded depth.
- **Connection:** #10; research Q13 (does binding answer the "in construction" problem?).

### 35. Normal modes: why decompose a state vector?

**Your note:** paraphrasing §3.2 on normal modes (Dec 7), with no question asked. It's included because the argument about causal efficacy turns on it.

**Where it comes up:** §3.2 (p. 19) and fn. 12.

**Answer:**
- **The standard example** (*outside the paper*): two pendulums joined by a spring. Their motion can look chaotic, but every motion is a mix of two simple patterns: both swinging together, and both swinging opposite. Each pattern oscillates at its own fixed frequency. Those patterns are the **normal modes**.
- **Why decompose.** Write the starting state as "this much of mode 1 plus this much of mode 2" (Smolensky's coefficients cᵢ). Each mode then evolves on its own, and the state at any later time is just the sum. Hard problem, easy pieces.
- **What it shows about constituents.** In a *linear* system, the modes are fixed by the system's own dynamics, and they really do evolve independently. So this decomposition isn't arbitrary: it's the one the system "cares about." Smolensky stresses the other side, that many decompositions are possible and you pick one for explanatory convenience (p. 19). In nonlinear systems, which most interesting networks are, modes interact and the clean story breaks down. That's part of why he hedges.
- **Connection:** #33; research Q15 (in the model or in the explanation?).

### 36. Superposition, then and now

**Your note:** "I think this is germane to the discussion of individual units activating in the representations of multiple concepts, or multiple vectors, I should say." (Dec 6)

**Where it comes up:** §2.2.2 (p. 10), §2.3 (pp. 12–15); Part II and CogSci on interpretability; #23.

**Answer:**
- **Smolensky's superposition** is plain vector addition: the vector for a whole is the sum of the vectors for its parts. Because the parts share units, each unit takes part in representing many things.
- **Interpretability's superposition** (*outside the paper*; Elhage et al. 2022, *Toy Models of Superposition*) is the same mathematics, discovered in trained networks. Networks represent *more features than they have dimensions* by giving each feature a direction that is nearly, but not exactly, orthogonal to the rest. The cost is interference, which is why individual neurons look "polysemantic." Sparse autoencoders (Bricken et al. 2023; Cunningham et al. 2023) try to pull the features back apart.
- **The tradeoff is Smolensky's.** His (10c) (memories intruding on each other) and his limit condition (12a) (role and filler vectors must become orthogonal) are the same tradeoff: more things packed in, more interference.
- **Why it matters to you:** if features overlap and their decomposition isn't unique, the question "does the model have the concept X?" may have no single answer at the level of directions. That pushes the search for concepts to patterns of organization, as your framework already suspects. EPI-01; research Q15.

### 37. Content-addressable memory, attractors and Hopfield networks

**Your note:** "That gets you content-addressed rather than location-addressed memory, which does seem right for human memory." (Dec 7)

**Where it comes up:** §3.1 (p. 17) and Figure 5; (11b) on p. 14.

**Answer:**
- **Location-addressed memory** (a computer's RAM): you retrieve an item by its address, and the address says nothing about the content. **Content-addressed memory**: you retrieve an item by giving part of it, as a smell brings back a whole scene.
- **Attractors.** In a Hopfield network (Hopfield 1982, *outside the paper*), the weights are set so that each stored memory is a low point in an "energy" landscape. Start the network from a partial or noisy pattern and it settles into the nearest stored memory. Storing a memory means reshaping the landscape, which is Smolensky's "modification of the dynamics of the system so that its attractors are located where the memories are supposed to be." This is also the settling or relaxation process of #27.
- **The link to transformers.** Ramsauer et al. 2020, "Hopfield Networks is All You Need," showed that a modern form of the Hopfield network, with much larger capacity, has an update rule that is mathematically the attention operation of transformers. So attention can be read as content-addressed retrieval: a query pulls out the stored items that match it.
- **Connection:** NEURO-01.1 (transformer–brain comparisons); #27.
