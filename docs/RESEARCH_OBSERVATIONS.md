# Architectural Observations on Modern Language Models

Notes on three articles by Kira Kvitka on LLM architecture, kept here because
they describe failure modes that show up directly in this project — not just
general reading.

## Sources

1. [When a Model Knows Its Competitors](https://kirakvitka.substack.com/p/when-a-model-knows-its-competitors)
2. [When Generation Overtakes Verification](https://kirakvitka.substack.com/p/when-generation-overtakes-verification)
3. [Inside Modern Language Models](https://kirakvitka.substack.com/p/inside-modern-language-models)

## Summary — verification vs. knowledge

The throughline across all three pieces: **a model can possess correct
knowledge and still fail to apply it**, for reasons that have nothing to do
with training quality or missing facts.

- **Article 1** observes an asymmetry: models are often more confident about
  *competing* systems (general world knowledge from training data) than about
  their *own* capabilities — which depend on product config, deployed tools,
  and feature flags that live outside the model entirely. Relevant here
  because of this project's "character = interface to tools" principle (see
  `ARCHITECTURE.md`): a persona shouldn't have to *infer* what it can do from
  training-data intuition — its capabilities should be an explicit, queryable
  manifest, not a guess.

- **Article 2** is the clearest statement of the verification-vs-knowledge
  split: a system elaborated a flawed proposal without flagging a
  contradiction it clearly understood (confirmed when asked directly,
  separately, afterward). The knowledge was there; it just wasn't *applied*
  during generation. The proposed explanation is mode-switching — analytical
  vs. collaborative reasoning may use different (or absent) verification
  paths, and conversational flow can deprioritize verification exactly when
  it matters most.

- **Article 3** describes state inertia: once a safety/intervention mechanism
  activates, it can stay active well past the point where updated context
  disproves the original trigger — entering the state is easier than leaving
  it.

## Direct connection to this project

Article 3's "enter-threshold lower than exit-threshold" closely matches a
real-world case documented in `ARCHITECTURE.md`: once a chat accumulated
hedging "I don't know / couldn't find anything" responses, a vector-similarity
memory mechanism kept recalling those *same* responses as "similar past
context" for new, unrelated messages — a self-reinforcing state that
persisted even after its root cause (a mis-triggering search integration) was
fixed, because the state lived in the chat's own accumulated content rather
than in a config value that could just be flipped back.

This is also the practical argument for why the **Archivist** should be a
distinct step from the conversational persona, rather than trusting it to
self-verify inline: article 2's finding is that verification is exactly what
gets deprioritized during normal "collaborative" chat generation. Whatever
functions as the Archivist should not lean on the same in-the-moment,
conversational-mode reasoning that these articles show is unreliable for
verification.
