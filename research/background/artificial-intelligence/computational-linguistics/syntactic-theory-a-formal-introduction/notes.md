# Syntactic Theory: A Formal Introduction — Notes

## Reflexive vs. Non-Reflexive Pronouns

**Reflexive pronouns** refer back to another noun phrase in the same clause — they require a local antecedent:
- *Kim hurt **herself**.*
- *The cat groomed **itself**.*
- *We convinced **ourselves**.*

**Non-reflexive (personal) pronouns** refer to an entity established elsewhere — they typically *cannot* refer to the subject of their own clause:
- *Kim hurt **her**.* (where "her" is someone other than Kim)
- *They invited **him**.*
- *Sandy said **she** would leave.*

### Why this is tricky linguistically

1. **Complementary distribution isn't clean.** The naive rule "reflexives must be bound locally, pronouns must be free locally" (Binding Principles A and B from GB theory) breaks down in many cases. Possessives, picture-NPs, and certain PPs create gray zones: *Kim saw a picture of **her/herself*** — both are acceptable, which the simple principles don't predict.

2. **What counts as "local"?** Defining the binding domain is surprisingly hard. Different constructions create different domains, and languages vary widely in how far back a reflexive can reach (e.g., long-distance reflexives in Mandarin, Icelandic, Japanese).

3. **Lexical vs. syntactic.** HPSG (the framework in Sag/Wasow/Bender) treats this largely through argument structure and feature constraints rather than configurational c-command, which shifts where the complexity lives — into the lexicon and type hierarchy rather than movement rules.

4. **Cross-linguistic variation.** English has morphologically distinct reflexives (*herself*), but many languages use the same form for both, or have complex systems of logophoric pronouns, making it hard to write universal rules.

## "Lexical" — What It Means

**Lexical** means "pertaining to the lexicon" — the mental dictionary where individual words are stored along with their properties.

- **Lexical category**: The part-of-speech classification of individual words — N, V, Adj, P, D, etc. Contrasts with **phrasal categories** (NP, VP, PP, S), which describe constituents built from words.

- **Lexical ambiguity**: A single word form has multiple distinct entries in the lexicon. E.g., *bank* (financial institution vs. riverbank) — same string, different lexical entries with different meanings and potentially different syntactic behaviors. Distinct from **structural ambiguity**, where the words are unambiguous but the sentence has multiple parse trees (e.g., *I saw the man with the telescope*).

- **Lexicalist architecture (HPSG)**: The framework is lexicalist — it pushes grammatical information (valence, agreement, binding constraints) into the lexicon rather than into syntactic transformations or movement rules. When the book says "lexical," it often emphasizes that the relevant information lives on the word itself, not in a syntactic rule.

## Core Grammatical Categories (Flashcard-Ready)

### Lexical Categories (Open Class — can coin new ones)

- **Noun (N)** — Names an entity: person, place, thing, or concept. *Dog, justice, Tokyo, electron.*
- **Verb (V)** — Denotes an action, state, or occurrence. *Run, believe, exist, shatter.*
- **Adjective (Adj)** — Modifies a noun, expressing a property. *Tall, red, furious, computational.*
- **Adverb (Adv)** — Modifies a verb, adjective, or another adverb; expresses manner, degree, or time. *Quickly, very, yesterday, unfortunately.*
- **Preposition (P)** — Relates a noun phrase to another element; expresses spatial, temporal, or abstract relationships. *In, on, before, despite, of.*

### Functional Categories (Closed Class — fixed inventory)

- **Determiner (D)** — Specifies reference or quantity of a noun. *The, a, this, every, some.*
- **Conjunction (Conj)** — Connects words, phrases, or clauses. *And, or, but, because, although.*
- **Complementizer (Comp)** — Introduces a subordinate clause. *That* (in "I think that she left"), *whether, if.*
- **Auxiliary (Aux)** — Marks tense, aspect, mood, or voice on a verb. *Has, will, can, might, be* (passive), *do* (support).
- **Pronoun (Pro)** — Stands in for a noun phrase. *He, them, who, itself.* (Sometimes subtype of D or N depending on framework.)

**Open vs. closed**: You can invent a new noun tomorrow (*doomscrolling*), but you can't coin a new preposition or determiner — those inventories are essentially fixed.
