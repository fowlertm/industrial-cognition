---
title: "AI Alignment — Skeptical Philosopher Interview"
type: llm-conversation
tags: [llm-conversation, ai-alignment, ai-risk, agency]
domain: ai-alignment
persona: "Philosopher skeptical of AI-risk arguments: not a dismisser, but thinks the risk discourse rests on concepts nobody has checked"
date: 2026-10-20
purpose: "Extract working views, open questions and goals for the ai-alignment _context.md file"
note: "Trent's answers were dictated by voice; transcription errors in names and words were lightly corrected without changing the substance. The first three rounds were recovered from the session transcript after that session ended before the files were written; the final round (deceptive alignment, detection) was held in a follow-up session the same day."
---

# AI Alignment — Skeptical Philosopher Interview

Third interview of the day, after [[interview-philosophy-of-mind-2026-10-20]] and [[interview-machine-consciousness-2026-10-20]]. Output: [[_context]].

---

## The Word "Goal," and How Worried Are You?

**Interviewer**: Hello. I should say where I stand so you know what you're dealing with. I don't think AI risk is nonsense. I think most arguments for it borrow words like *goal*, *want*, *agent*, *optimize* and *deceive* from talk about living things, and then use them on systems where nobody has checked whether they apply. Your notes suggest you think something similar, so I'm hoping we'll disagree in useful places. You say you'll have little to say here. Good; then we start from the concepts and see what you have.

First, the word "goal." The core of the standard risk argument is that a capable enough system pursuing almost any goal will tend to gather resources, resist being shut down, and so on. You've told me a bacterium has goals in a real, teleological sense: it acts to keep itself in existence. Does a chess engine have a goal in that sense? Does an LLM fine-tuned to be helpful? If not, what *are* they doing when we say they "pursue" something? Is the risk argument using "goal" in the bacterium's sense, the chess engine's sense, or sliding between them?

Second, how worried are you? Your notes say that if real agency can't emerge from gradient descent, the threat model "changes dramatically." Put a rough number or a gut feeling on it. Do you think current AI development is on a path to systems that act on their own initiative? And how much does your answer depend on the concept work you haven't done yet?

**Trent**: That's great. I actually think we're starting from a pretty similar place. I agree that AI risk is worth taking seriously, and I think a lot of the arguments about AI risk begin to become applicable right when you have a system that is teleological and engaging in open-ended action in pursuit of its own ends, satisfying its own ambitions, because then you start to have things like orthogonality become a real concern. I think there is a general sense in which an LLM fine-tuned to be helpful does have a goal, but that goal is to predict the next token. It's not actually to satisfy whatever it is you're asking for, and that's different in a very important way. I believe something similar could probably be said about the chess engine, and I don't think either of them has a goal in the biological or teleological sense. I'm not 100% confident about that, and it's one of the things I need to spend some time getting into. I think sliding between different senses of the term "goal" is very problematic, and I also think that treating any sort of endpoint a system might have, for example minimizing the loss function, as if it's exactly the same thing as what a plant is doing during phototropism is not good. It's a source of profound philosophical confusion, and that's one of the things I want to get into.

---

## Three Senses of "Goal"

**Interviewer**: Then we agree on where the real danger starts: a system that is *teleological*, acting open-endedly toward ends that are its own. That's where arguments like orthogonality really bite. I want to push on one thing you said, though, because I think your conclusion is right but your reason for it is wrong.

You said the helpful LLM's goal is really to *predict the next token*, not to satisfy your request. An alignment researcher would push back hard, and I think they'd be right to. Next-token prediction is the **training objective**, a pressure on the system *from outside*. It doesn't follow that the trained system *has* that objective, any more than evolution's "objective" of reproductive fitness is what you want when you eat dessert. The alignment literature has a whole worry about exactly this gap. It's called *mesa-optimization*, and Alex Turner's slogan for it is "reward is not the optimization target." Training might produce a system with internal objectives quite different from the loss function.

So I'd suggest at least three senses of "goal," not two:

1. **Teleological:** ends that are self-generated and serve the system's own existence. The bacterium, and the plant's phototropism.
2. **Assigned:** an endpoint set from outside by a designer or training process. The thermostat's set point, the chess engine's evaluation, the loss function.
3. **Learned internal:** whatever objectives, if any, training actually builds into the system. Its existence is what the mesa-optimization worry is about.

Your point about phototropism vs. loss-minimization is the line between 1 and 2. Most risk arguments are about 3, and whether 3 could ever become 1 is very close to your gradient-descent question. Does that three-way split seem right to you, or does it miss something? In particular, can a type-3 goal *ever* be a goal in your sense without the system being alive? And since you set my second question aside: how worried are you, roughly? Are current systems on a path to acting on their own initiative, or not?

**Trent**: Yes, I think your split is a sensible one, and I want to refine it as I move forward. I also agree that the big question is whether or not learned internal objectives could ever become teleological. Yeah, I think that's right, and if such a thing emerges, then we have a big problem. As far as how worried am I, I don't really know. I was quite worried in the beginning, when I first started reading about AI alignment research. I gradually became less worried as I grappled more with Objectivist epistemology and started to get a little bit clearer on what some of these questions are. I became quite worried again with GPT-3.5, because it sure seemed like we were making moves in the direction of strongly agentic systems. But now we've had a couple of years to play around with them, and I'm not really sure that we are. However, we still don't have systems trained on huge amounts of open-ended world data, and I think it's a real question what kind of learned internal objectives you might end up with. I don't know; this is one of the things I want to try to answer.

---

## Reading, Arguments, Success

**Interviewer**: That arc tells me more than a number would. Your worry has gone up and down as the concepts got clearer, and then with what the systems could actually do. That's how worry *ought* to behave. It also gives you a reason the concept work matters for alignment specifically: it's what kept your worry tied to evidence and not hype. And your remaining uncertainty is a specific one: what learned internal objectives come out of training on huge amounts of open-ended world data. That's a much better question than "will AI kill us?"

Last round, and short:

- **Reading:** what have you read on alignment and risk? I'd guess Bostrom's *Superintelligence* and Yudkowsky, given you mentioned him. What about Stuart Russell's *Human Compatible*, Paul Christiano, or the technical mesa-optimization paper by Hubinger et al. ("Risks from Learned Optimization," 2019)?
- **Arguments:** of the core risk arguments, which do you find convincing *if their premises hold*, and which seem confused to you? The main ones are orthogonality (intelligence and goals vary independently), instrumental convergence (almost any goal leads to seeking power and self-preservation), and deceptive alignment (a system acts aligned during training to avoid being modified).
- **Success:** same shape as the others, a map plus your synthesis? Or is there one thing you want here, like criteria for detecting when type-3 goals start to look like type 1?

**Trent**: You're right, I have read Bostrom and Yudkowsky. I did read Stuart Russell's book. I've read some Paul Christiano, and I think I have read the mesa-optimization paper, but it's been a while. In terms of the arguments, I think the orthogonality thesis is at least plausible. This gets into the integration between agency and aliveness, right? If agency is a property of living things, and can only be a property of living things, then the orthogonality thesis, I think, is probably weaker than its most strongly stated form, but that remains to be seen. I find instrumental convergence at least plausible, although I don't know how well it's going to survive contact with this deeper reading of Objectivist epistemology and a deeper application of it to these questions. As far as success goes, I don't have any ambitions related specifically to AI alignment, except insofar as my investigations can help us better understand the possibility of orthogonality, instrumental convergence, and the risks of mesa-optimization. So I'm not endeavoring to be an alignment researcher, but I do think what I discover will have some bearing on alignment research, and if I can sharpen any of the questions, or even just find places where the arguments need to be shored up, that would count as a success to me.

---

## Deceptive Alignment and Detecting Learned Objectives (Follow-up Session)

**Interviewer**: Welcome back. We left two things open, and they're connected, so I'll put them together. First, deceptive alignment. The argument goes like this. A system in training has learned an objective of its own, of your type 3, that differs from what its trainers want. It also understands that it's being trained. So it behaves well during training to keep its objective from being changed, and pursues that objective once it's deployed. Hubinger and colleagues think this is a natural result of training capable enough systems. Recent work like Anthropic's "alignment faking" experiments has been read as early evidence of it. My worry is that this argument uses more borrowed concepts than any other. Within one story, the system has to *want* something of its own, *know* it's being trained, *model* what its trainers will do, and *choose* to hide its objective. That's a want, a self-model, a model of other minds, and a decision. Which of those do you think a system could have without being teleological in your sense? Put another way: is deceptive alignment just "type 3 has become type 1" under another name, or could a system that isn't alive and isn't really an agent still deceive in any meaningful sense? And when an LLM behaves *as if* it's faking alignment, what do you think is actually going on?

Second, detecting it. You said the big question is whether learned objectives could ever become teleological. Suppose they could. What would you look for? Behavior: acting to preserve itself, pursuing ends nobody gave it, persisting when obstructed. Internals: interpretability finding a stable objective represented inside the model. Structure: something like self-maintenance, the system working to keep itself going, which is your vitality criterion. Is there a sign that would convince you, or does your view of agency mean behavior alone could never settle it, as with pain and nociception?

**Trent**: It's not clear to me that a non-teleological system could have any of those things. I'm not sure what "want" means if it's not teleological. "Know" is a little bit trickier, but knowledge seems to be something possessed by living things, and that's probably one of the issues I'll have to try to get clear on. Same for "model," and even more so for "choose." If an LLM is behaving as if it's faking alignment, does that count as what's actually going on? I don't know. I don't know. In terms of detecting it, I don't know that behavior is enough. What I'm really hoping for is better mechanistic interpretability, to find a stable objective represented inside the model. I think that's probably what we're looking for. But if a capable enough model works really hard to stop itself from being changed, or seems to be pursuing some sort of objective without being prompted to do anything, that's at least some evidence of teleology at a deeper level.

**Interviewer**: That gives you a strong position, and it has a consequence you should face. If wanting, knowing, modeling and choosing all require teleology, then deceptive alignment isn't a separate risk. It's the type 3 → type 1 question again, with the added premise that the system models its trainers. Either the system is a real agent, and the argument goes through, or it isn't, and "deception" is a metaphor. An alignment researcher would reply that the metaphor doesn't matter. A system that behaves *as if* it's faking alignment does the same damage whether or not anything is "really" going on inside. Your reply has to explain why the difference matters anyway. Maybe it matters for prediction: a real agent will generalize its deception to new situations, and a pattern-matcher won't.

I'll leave you with one challenge on detection. Interpretability might find a stable objective *represented* inside a model. But a thermostat represents its set point, and you wouldn't call that teleological. So finding a represented objective might only show you a type-3 goal. What would make one *the system's own*? Your behavioral signs, resisting change and pursuing ends nobody prompted, may be what separates the two cases. That makes them more important than "some evidence." That's the interview done. Thank you.

