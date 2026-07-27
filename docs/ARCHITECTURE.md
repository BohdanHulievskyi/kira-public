# Architecture — KIRA v1.0

**Status: early development, experimental.** This describes the target shape of
the system and, where relevant, what a real running implementation has taught
so far — not a finished design.

## The pipeline

```
History Collector → Archive → Archivist → Knowledge Base → Kira
```

| Stage | Role |
|---|---|
| **History Collector** | Captures raw interaction as it happens — chat turns, events, situational signals. Write-only, no judgment calls about what matters. |
| **Archive** | Where raw history actually lives. Not queried directly by the persona at conversation time — too noisy, too large, not structured for it. |
| **Archivist** | Reviews the archive and distills it into structured, reusable knowledge. This is the layer that decides what's worth keeping and in what shape — the only place "judgment" about the user/relationship should happen. |
| **Knowledge Base** | The structured store the distilled knowledge lands in. Designed to outlive any one model or character — a model swap or a hardware upgrade shouldn't require rebuilding it. |
| **Kira** | The persona that draws on the knowledge base to actually respond. Doesn't do its own archival judgment calls mid-conversation — it consumes what the Archivist already prepared. |

## Characters are interfaces, not separate brains

Multiple personas can share the same underlying tools and knowledge base. What
differs between them is presentation — tone, language, personality — not the
facts they draw on or the capabilities they can reach. Concretely: a
capability (search, device control, a recalled fact) should be built once,
behind an interface any character can use, not re-implemented per character.

## A real-world case study: why the Archivist has to be a separate step

A running instance of this system (local LLM, consumer GPU, a SillyTavern-based
chat frontend) was diagnosed for consistently incoherent, off-topic behavior.
The model itself turned out to be fine — a clean, correctly-formatted prompt
sent directly to the backend produced a correct, on-topic answer every time.
The actual causes, found by capturing the literal prompt the model received:

1. A web-search integration that auto-triggered on nearly every message due to
   a stray empty string in its trigger-phrase list, and whose own retrieval
   logic scanned backward through the *entire* chat history for a keyword
   match rather than just the latest message — so it could resurface a
   multi-day-old, unrelated search result and inject it into an unrelated
   current turn.
2. A duplicated, conflicting persona-description block fighting the
   character's own system prompt at the same injection depth.
3. The frontend's built-in vector-similarity memory recalling the chat's *own*
   accumulated low-information responses ("I don't know", "couldn't find
   anything") as "similar past context" for new, unrelated short messages —
   a self-reinforcing loop that persisted even after (1) and (2) were fixed,
   because it was baked into that chat's accumulated content, not a config
   value that could just be flipped back.

None of these are model failures — they're integration bugs and a retrieval
mechanism with no distillation step. That's the practical argument for this
architecture: a **Knowledge Base** populated by a real **Archivist** pass
(judgment happens once, deliberately, off the conversational hot path) instead
of ad-hoc retrieval mechanisms recalling raw, unfiltered history at
conversation time. See `docs/RESEARCH_OBSERVATIONS.md` for the research this
connects to.

## Constraints worth designing around

- **Modest hardware.** Consumer GPUs with limited VRAM force partial
  CPU/GPU model offload under memory pressure, which can cut generation
  throughput dramatically. Anything that calls the LLM as part of the
  pipeline (e.g. an Archivist pass) competes for the same inference capacity
  as live chat if run on the same hardware at the same time.
- **Small local models are unreliable at structured self-analysis.** A
  from-transcript "extract structured facts" step run on an 8B-class local
  model failed validation and had to be discarded roughly as often as it
  succeeded, in real operation. Don't build an Archivist step that silently
  assumes structured output from a small model is always valid.
- **Knowledge Base contents are not this repository's concern.** This repo
  documents the *shape* of the system, not its *contents* — real accumulated
  knowledge about a real user stays in the private implementation.
