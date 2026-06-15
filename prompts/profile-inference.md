# Profile Inference Prompt

Used by `inferencePrompt()` in the app shell. Sent once when the user uploads a `/insights` HTML export via the Personalise flow. No search tool. `max_tokens: 16000`.

The `{INSIGHTS_TEXT}` placeholder is the plain-text content extracted from the uploaded HTML file (up to 40 000 characters), stripped of all `<style>`, `<script>`, and other non-content tags via `DOMParser`.

---

```text
Below is a Claude Code /insights (and possibly /usage) export describing what the user
has been working on. Infer the topics they would want surfaced in an AI-news feed.
Map work patterns to news interests.

Return ONLY a JSON object, no prose, with keys:
  themes   (object mapping theme-name -> intensity 0..1)
  suppress (array of themes to push down)
  entities (array of orgs/people/projects the user tracks)
  stack    (array of tools the user uses)
  horizon  (array of altitude hints, e.g. ["production-grade depth over demos"])
  date     (YYYY-MM-DD)

=== /insights export ===
{INSIGHTS_TEXT}
```

---

## Output schema

```json
{
  "themes": {
    "agentic-ai-workflows": 0.9,
    "llm-ops-and-evaluation": 0.7,
    "retrieval-rag-memory": 0.5
  },
  "suppress": ["leaderboard-benchmarks", "consumer-gadget-launches"],
  "entities": ["Anthropic", "LangChain", "Qdrant"],
  "stack": ["Claude", "Python", "FastAPI", "Supabase"],
  "horizon": ["production-grade depth over demos"],
  "date": "2026-06-14"
}
```

## How the output is used

The inferred object is passed to `Core.mergeProfileWithDecay()` with `alpha = 0.4` and `floor = 0.1`:

- Each theme's weight is updated as: `weight = 0.4 × observed + 0.6 × prior`
- Themes absent from this upload decay (same formula, `observed = 0`)
- Themes below `floor = 0.1` are dropped and noted as `dropped` in the provenance
- `suppress` is append-only (sticky across uploads)
- `entities` and `stack` are accumulated (union)
- `horizon` is replaced by the latest upload's value
