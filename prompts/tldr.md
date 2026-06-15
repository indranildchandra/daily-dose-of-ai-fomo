# TL;DR Prompt

Used by `generateTldr()` in the app shell. Sent once after every successful discovery refresh. No search tool. `max_tokens: 16000`.

The `{ITEMS}` placeholder is a bullet list of up to 24 items drawn from the top 3 items of each topic (sorted by score), formatted as `- [Category Label] Item title`.

---

```text
Here are the only AI news items on the board today, grouped by category:
{ITEMS}

Write a TL;DR a busy senior AI engineer can scan in under 60 seconds.
Summarise ONLY the items listed above. Do not mention any model, product, paper,
company, or event that is not in that list. If the list is short, keep the summary short.
Four to six short, plain sentences at most, one paragraph, no bullet list, no preamble,
no hype, no em dashes.
Output only the summary text.
```

---

## Example input

```text
- [Frontier Models & Releases] New open-weight 120B model tops agentic eval suites
- [Agents & Orchestration] Orchestration framework adds durable multi-agent state
- [Agents & Orchestration] Postmortem on running agents in production for a year
- [Dev Tools & Coding] Coding agent CLI gains repo-wide refactors
- [RAG & Memory] Choosing long-context attention for retrieval-heavy apps
- [Infrastructure & Inference] Inference router cuts tail latency with speculative batching
```

## Post-processing

After the model returns text, the app shell applies:

- Replace all em dashes (`\u2014`) with `, `
- Collapse whitespace
- Trim

The result is stored in `state.meta.tldr = { text, date }` and displayed with a one-shot typewriter animation on first render.

If the board has fewer than 2 items total, the TL;DR call is skipped entirely rather than fabricated.
