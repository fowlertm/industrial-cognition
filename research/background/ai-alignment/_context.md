---
domain: ai-alignment
display_name: "AI Alignment and Risk"
type: intellectual-thread
status: active
stage: exploratory
created: 2026-10-20
source_interview: "[[interview-ai-alignment-2026-10-20]]"
related_threads:
  - ai-philosophy
  - philosophy-of-mind
  - machine-consciousness
related_vault_paths:
  - "Industrial Cognition (project)/research/background/artificial-intelligence/ai-philosophy/_context.md"
  - "Industrial Cognition (project)/research/background/philosophy-of-mind/_context.md"
  - "Industrial Cognition (project)/research/background/machine-consciousness/_context.md"
---

# AI Alignment and Risk

Builds on `ai-philosophy/_context.md` (the four-concepts project, and the point that the threat model "changes dramatically" depending on whether real agency can emerge from gradient descent) and on `philosophy-of-mind/_context.md` (the ladder of goal-directedness from cell to volition). This file covers how that concept work bears on the AI-risk arguments.

## Role and Goal

Secondary to the four-concepts project. **Trent is not trying to be an alignment researcher**, and has no alignment-specific ambitions. Success means the investigation of intelligence, agency, consciousness and vitality ends up **bearing on alignment research**:
- clarifying whether **orthogonality**, **instrumental convergence** and **mesa-optimization risk** are possible, and in what form
- sharpening the questions alignment researchers ask
- or even just finding places where the arguments need to be shored up

## Where the Real Danger Starts

AI risk is worth taking seriously. Many of the risk arguments start to apply **when a system is teleological and acts open-endedly in pursuit of its own ends**. That is the point where orthogonality becomes a real concern.

**Sliding between senses of "goal" is a source of profound philosophical confusion.** Treating any endpoint a system has, such as minimizing a loss function, as the same thing as a plant's phototropism is a mistake, and one Trent wants to dig into.

## Three Senses of "Goal" (Working Split, to Be Refined)

1. **Teleological:** ends that are self-generated and serve the system's own existence. The bacterium; the plant's phototropism.
2. **Assigned:** an endpoint set from outside by a designer or training process. The thermostat's set point, the chess engine's evaluation, the loss function.
3. **Learned internal:** whatever objectives, if any, training actually builds into the system. The mesa-optimization worry is about these.

Trent's initial view: a helpful fine-tuned LLM has a goal in a general sense, but that goal is next-token prediction, not satisfying the user's request, and the chess engine is similar. Neither has a goal in the biological or teleological sense. He isn't fully confident of this. The interviewer pushed back that next-token prediction is the *training objective* (type 2) and need not be what the trained system has. That gap is the mesa-optimization worry ("reward is not the optimization target"). Trent accepted the three-way split as a sensible starting point.

**The central question:** could a learned internal (type 3) objective ever become teleological (type 1)? If it did, "we have a big problem." Whether it could do so without the system being alive is the point where this thread meets the vitality hypothesis.

## How Worried, and Why the Worry Moved

No number. The worry has gone up and down:
- **High** when Trent first read alignment research.
- **Lower** as he worked through Objectivist epistemology and got clearer on the questions.
- **High again** with GPT-3.5, which seemed like a move toward strongly agentic systems.
- **Unsure now**, after a couple of years with these systems, it's not clear we are on that path.

**The remaining open question:** we don't yet have systems trained on huge amounts of **open-ended world data**, and it's a real question what learned internal objectives such training would produce.

The concept work is what has kept the worry tied to evidence rather than hype.

## The Core Arguments (Current Assessment)

| Argument | Trent's current view |
|---|---|
| **Orthogonality** (intelligence and goals vary independently) | At least plausible. If agency can only be a property of living things, orthogonality is probably weaker than its strongest form. Still to be seen. |
| **Instrumental convergence** (almost any goal leads to seeking power and self-preservation) | At least plausible. Unclear how well it will survive a deeper application of Objectivist epistemology. |
| **Deceptive alignment** (a system acts aligned in training to avoid being modified) | Not clear any non-teleological system could have what it requires (see below). Unsure whether an LLM behaving *as if* it fakes alignment is actually doing so. |

## Deceptive Alignment

The argument needs the system to **want** an objective of its own, **know** it's being trained, **model** its trainers, and **choose** to hide its objective. Trent doubts a non-teleological system could have any of these:
- **Want:** unclear what it means at all without teleology.
- **Know:** trickier, but knowledge seems to belong to living things. To be clarified.
- **Model:** same as know.
- **Choose:** even more clearly requires teleology.

**Consequence (raised by the interviewer):** if all four need teleology, deceptive alignment isn't a separate risk. It's the type 3 → type 1 question again, plus the premise that the system models its trainers. Either the system is a real agent, or "deception" is a metaphor.

**Counter to answer:** alignment researchers will say the metaphor doesn't matter, since as-if deception does the same damage. Trent needs to say why the distinction matters anyway. One candidate: it matters for **prediction**, because a real agent would generalize its deception to new situations and a pattern-matcher wouldn't.

## Detecting Teleological Learned Objectives

- **Behavior alone probably isn't enough.** Compare pain vs. nociception in `machine-consciousness/_context.md`.
- **Main hope: mechanistic interpretability** that finds a stable objective represented inside the model.
- **Behavioral evidence still counts for something:** a capable model working hard to stop itself being changed, or pursuing an objective without being prompted, is "at least some evidence of teleology at a deeper level."

**Challenge (raised by the interviewer):** a thermostat represents its set point without being teleological. So interpretability finding a represented objective may only reveal a type-3 goal. What would make an objective *the system's own*? The behavioral signs (resisting change, pursuing ends nobody prompted) may be what separates type 3 from type 1. That would make them more central than "some evidence."

## Reading Background

- **Read:** Bostrom, *Superintelligence*; Yudkowsky; Stuart Russell, *Human Compatible*; some Paul Christiano; probably Hubinger et al., "Risks from Learned Optimization" (2019), but a while ago.
- **Worth revisiting:** the mesa-optimization paper, and Alex Turner's "reward is not the optimization target."
- **To read (suggested in interview):** Anthropic's alignment-faking experiments (Greenblatt et al., 2024).

## Key Tensions and Open Problems

1. **Senses of "goal."** Which sense does each risk argument use, and does it slide between them? Is the three-way split right, or does it need refining?
2. **Type 3 → type 1.** Can a learned internal objective ever become teleological, and does that require the system to be alive?
3. **Orthogonality and the vitality hypothesis.** If agency is only a property of living things, what's left of orthogonality?
4. **Instrumental convergence under Objectivist epistemology.** Does it survive once "goal," "value" and "agent" are properly defined?
5. **Open-ended world data.** What learned internal objectives might come out of training on it?
6. **Deceptive alignment.** Do wanting, knowing, modeling and choosing all require teleology? If so, is deceptive alignment just the type 3 → type 1 question, and why does real vs. as-if deception matter?
7. **Represented vs. owned objectives.** If interpretability finds an objective represented in a model, what would make it the system's own rather than a thermostat-like set point?

## How to Use This Context

- **Ask which "goal" a source means.** Flag any argument that moves between teleological, assigned and learned-internal goals without saying so, especially one that treats loss-minimization as if it were phototropism.
- **Separate the training objective from what the system has.** Don't accept "the model just predicts the next token" or "the model wants X" without asking which is meant.
- **Tie risk claims to evidence.** When a source argues systems are becoming agentic, ask what it would take to show that.
- **Connect back to the four concepts.** The value Trent brings is the concept work. Frame alignment material around what it assumes about agency and vitality, not around policy or technical fixes.
- **Ask whether "deception" is meant literally or as a metaphor**, and whether the argument needs it to be literal.
- **Treat interpretability claims about "goals" carefully.** A represented objective isn't automatically a teleological one.
- Watch for anything on mesa-optimization, goal misgeneralization, alignment faking, models resisting modification, and training on open-ended world data.
- Watch for autotelic agents (systems built to generate their own goals) and language agents with stored goals and sub-goals (Generative Agents, Voyager): the clearest current cases for the type 2 → type 1 question.
