# KIRA

**KIRA v1.0** — a modular system for collecting and structuring information
about a user and the interaction itself, so that accumulated knowledge outlives
any single model, character, or piece of hardware, instead of being trapped in
one chat's context window.

This repo is the **public documentation** of the project — architecture,
research notes, and a development log. It intentionally does not include the
private implementation (real config, personal data, chat history) — see
`docs/ARCHITECTURE.md` for why that separation matters.

## Architecture, in short

```
History Collector → Archive → Archivist → Knowledge Base → Kira
```

- **History Collector** — captures raw interaction as it happens.
- **Archive** — where that raw history is kept.
- **Archivist** — distills the archive into structured, reusable knowledge
  (not raw transcripts).
- **Knowledge Base** — the structured store the distilled knowledge lands in,
  designed to persist across model swaps and hardware upgrades.
- **Kira** (and other planned personas) — the interface that draws on the
  knowledge base to actually interact. A character is a presentation layer on
  top of shared capability, not a separate brain per persona.

Full write-up, including how this maps onto a real running implementation and
its current failure modes: [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md).

The memory/knowledge layer above is being pulled out into its own portable
core, decoupled from Kira and any single client — see
[`docs/ARCHIVIST_CONCEPT.md`](./docs/ARCHIVIST_CONCEPT.md) for what that means
and why.

## Research & Observations

Архітектурні спостереження над сучасними LLM: https://substack.com/@kirakvitka

Публікуємо дослідження про те як AI-системи насправді працюють під навантаженням.

See [`docs/RESEARCH_OBSERVATIONS.md`](./docs/RESEARCH_OBSERVATIONS.md) for a
summary of specific articles and how they connect to this project:

1. [When a Model Knows Its Competitors](https://kirakvitka.substack.com/p/when-a-model-knows-its-competitors)
2. [When Generation Overtakes Verification](https://kirakvitka.substack.com/p/when-generation-overtakes-verification)
3. [Inside Modern Language Models](https://kirakvitka.substack.com/p/inside-modern-language-models)

## Status

**Early-stage research project.** This is one person experimenting on
consumer-grade hardware, not a finished product — see
[`NOTES.md`](./NOTES.md) and [`DEVELOPMENT_LOG.md`](./DEVELOPMENT_LOG.md) for
the running development log.

## License

MIT — see [`LICENSE`](./LICENSE).
