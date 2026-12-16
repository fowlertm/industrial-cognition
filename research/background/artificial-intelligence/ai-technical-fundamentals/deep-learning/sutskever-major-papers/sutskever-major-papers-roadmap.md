# Ilya Sutskever's Reading List
## A Conceptual Roadmap

> "If you really learn all of these, you'll know 90% of what matters today."
>
> — Ilya Sutskever (as relayed by John Carmack) :contentReference[oaicite:0]{index=0}

Original reading list:

- https://github.com/dzyim/ilya-sutskever-recommended-reading
- Mirror: https://github.com/AnupBhat30/ilya-sutskever-ai-reading-list :contentReference[oaicite:1]{index=1}

---

# Introduction

There are really **two different ways** to organize this reading list.

1. **Historical order** — how deep learning actually evolved over the past thirty years.
2. **Conceptual dependency order** — the shortest path to understanding modern language models.

These overlap considerably, but they're not identical.

For example:

- You do **not** need AlexNet before Transformers.
- You probably **should** understand sequence-to-sequence models before reading *Attention Is All You Need*.
- The information-theoretic papers are philosophically foundational but not required to understand GPT architecture.

If your goal is understanding today's frontier models, the dependency graph is the more efficient path.

---

# Part I — Historical Timeline

| Year | Paper |
|------|------|
| 1993 | Keeping Neural Networks Simple by Minimizing the Description Length of the Weights |
| 1995 | The First Law of Complexodynamics |
| 1997 | Long Short-Term Memory |
| 2012 | ImageNet Classification with Deep Convolutional Neural Networks (AlexNet) |
| 2013 | Generating Sequences With Recurrent Neural Networks |
| 2014 | Sequence to Sequence Learning with Neural Networks |
| 2014 | Recurrent Neural Network Regularization |
| 2014 | Neural Turing Machines |
| 2014 | Understanding LSTM Networks (Christopher Olah) |
| 2014 | The Unreasonable Effectiveness of Recurrent Neural Networks (Andrej Karpathy) |
| 2014 | Neural Machine Translation by Jointly Learning to Align and Translate |
| 2015 | Pointer Networks |
| 2015 | Order Matters: Sequence to Sequence for Sets |
| 2015 | Batch Normalization |
| 2015 | Deep Residual Learning (ResNet) |
| 2015 | Deep Speech 2 |
| 2016 | WaveNet |
| 2016 | PixelRNN |
| 2016 | Dilated Convolutions |
| 2017 | Attention Is All You Need |
| 2018 | The Annotated Transformer |
| 2018 | Relational Recurrent Neural Networks |
| 2018 | Relational Deep Reinforcement Learning |
| 2019 | GPipe |
| 2020 | Scaling Laws for Neural Language Models |

The historical order tells the story of how modern AI emerged:

CNNs → RNNs → Seq2Seq → Attention → Transformers → Scaling.

---

# Part II — Conceptual Dependency Order

This is the order I would recommend for someone whose goal is:

> Understand GPT, Claude, Gemini, and modern frontier models as quickly as possible.

---

# Phase 1 — Deep Learning Intuition

## Goal

Understand **why neural networks work at all.**

### Papers

1. Keeping Neural Networks Simple by Minimizing the Description Length of the Weights
2. The First Law of Complexodynamics

### Core Ideas

- Compression
- Minimum Description Length (MDL)
- Simplicity
- Generalization
- Representation learning

These papers quietly underpin much of modern deep learning.

One recurring idea you'll encounter throughout the list:

> Intelligence often looks like finding compressed representations of reality.

---

# Phase 2 — Sequence Modeling

## Goal

Understand how neural networks process sequences.

### Papers

3. Long Short-Term Memory
4. Understanding LSTM Networks
5. The Unreasonable Effectiveness of Recurrent Neural Networks
6. Generating Sequences with Recurrent Neural Networks
7. Recurrent Neural Network Regularization

### Core Ideas

- Hidden state
- Memory
- Autoregressive prediction
- Teacher forcing
- Gradient flow

Although GPTs no longer use LSTMs, these concepts remain fundamental.

Transformers largely replace the mechanism—not the problem being solved.

---

# Phase 3 — The Seq2Seq Revolution

## Goal

Learn how neural networks began translating one sequence into another.

### Papers

8. Sequence to Sequence Learning with Neural Networks
9. Neural Machine Translation by Jointly Learning to Align and Translate
10. Pointer Networks
11. Order Matters: Sequence to Sequence for Sets

### Core Ideas

- Encoder-decoder architectures
- Variable-length computation
- Attention
- Learned alignment

This phase is arguably the single biggest conceptual bridge into Transformers.

---

# Phase 4 — The Transformer Revolution

## Goal

Understand modern language models.

### Papers

12. Attention Is All You Need
13. The Annotated Transformer

### Core Ideas

- Self-attention
- Multi-head attention
- Positional encoding
- Parallel computation
- Feed-forward blocks

After these two papers you'll understand roughly 70% of GPT's architecture.

Everything else is refinement.

---

# Phase 5 — Scaling

## Goal

Understand why today's models became dramatically more capable.

### Papers

14. GPipe
15. Scaling Laws for Neural Language Models

### Core Ideas

- Pipeline parallelism
- Compute scaling
- Data scaling
- Emergent capabilities
- Power laws

The key lesson:

> Bigger models trained on more data with more compute predictably become more capable.

This observation arguably launched the modern LLM era.

---

# Phase 6 — Architectural Intuition

## Goal

Develop intuition for successful neural architectures.

### Papers

16. Batch Normalization
17. Deep Residual Learning (ResNet)
18. Dilated Convolutions
19. WaveNet
20. PixelRNN

### Core Ideas

- Optimization
- Stable gradients
- Skip connections
- Long-range receptive fields
- Autoregressive generation

Not all of these appear directly inside LLMs.

But they teach recurring architectural principles.

---

# Phase 7 — Memory and Reasoning

## Goal

Explore ideas that continue appearing in frontier research.

### Papers

21. Neural Turing Machines
22. Relational Recurrent Neural Networks
23. Relational Deep Reinforcement Learning

### Core Ideas

- External memory
- Reasoning
- Structured computation
- Working memory

Many current agent systems revisit these same ideas in new forms.

---

# Phase 8 — Large-Scale Engineering

## Goal

See how industrial AI systems are actually trained.

### Paper

24. Deep Speech 2

### Why It Matters

This paper demonstrates engineering at industrial scale:

- enormous datasets
- distributed training
- production infrastructure
- optimization tricks

It foreshadows many techniques later used for LLM training.

---

# Phase 9 — Historical Context

## Paper

25. ImageNet Classification with Deep Convolutional Neural Networks (AlexNet)

### Why It's Here

AlexNet ignited the deep learning revolution.

Ironically, it isn't required for understanding GPTs.

It is required for understanding *why* deep learning displaced previous AI approaches.

---

# The Overall Story

Viewed conceptually, the reading list forms a remarkably coherent progression.

```text
Compression
        ↓
Representation Learning
        ↓
RNNs
        ↓
LSTMs
        ↓
Sequence Modeling
        ↓
Attention
        ↓
Transformers
        ↓
Scaling Laws
        ↓
Foundation Models
        ↓
Reasoning
```

Rather than 30 disconnected papers, the list is a narrative about increasingly powerful methods for learning representations and modeling sequences.

---

# Suggested "Second Semester"

Sutskever's list effectively ends just before the explosive growth of modern LLMs.

After completing it, I would continue with:

1. Language Models are Few-Shot Learners (GPT-3)
2. Chain of Thought Prompting Elicits Reasoning in Large Language Models
3. Self-Consistency Improves Chain of Thought Reasoning
4. Training Language Models to Follow Instructions with Human Feedback (InstructGPT)
5. Constitutional AI
6. LLaMA
7. FlashAttention
8. QLoRA
9. Direct Preference Optimization (DPO)
10. DeepSeek-R1

Together, these papers explain most of the techniques behind current frontier systems.

---

# Recommended Companion Resources

These are excellent references while working through the papers.

## Original Reading List

- https://github.com/dzyim/ilya-sutskever-recommended-reading

## Community-Expanded Version

- https://github.com/AnupBhat30/ilya-sutskever-ai-reading-list

## Ilya 30u30 Compendium

An open-source companion book that summarizes the entire reading list.

- https://piyushjajoo.github.io/ilya-30u30-book/

## Aman.ai Primer

Excellent annotated summaries and links for nearly every paper.

- https://aman.ai/primers/ai/top-30-papers/

## Video Walkthrough Series

DataMListic has produced a paper-by-paper explanation series.

- https://www.youtube.com/watch?v=GU2K0kiHE1Q

---

# Personal Notes

If I were approaching this today, I would treat the list less like a bibliography and more like a guided intellectual history of deep learning. Each phase answers a different question:

| Phase | Central Question |
|---------|------------------|
| Compression | What is intelligence trying to optimize? |
| RNNs | How can a model remember the past? |
| Seq2Seq | How can a model transform one sequence into another? |
| Attention | How can a model decide what matters right now? |
| Transformers | Can we remove recurrence entirely? |
| Scaling | What happens if we simply make everything much bigger? |
| Memory | Can models reason using structured state? |

Seen this way, the reading list isn't just about papers—it's about following the evolution of the central ideas that culminated in today's foundation models.