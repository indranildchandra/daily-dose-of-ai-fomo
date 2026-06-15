# Daily Dose of AI FOMO

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> **Open to everyone. No login, no setup, no deployment.**
> Just open the artifact and hit Refresh — it runs entirely in your browser.
>
> **[Try it now &rarr; Claude Artifact](https://claude.ai/public/artifacts/9c500a1a-503b-45bc-a791-71f01ea9036a)**

A personalised AI-news board that researches free sources daily, clusters the noise into 12 topic categories, and ranks everything against your own interest profile. Anyone with the link can use it.

[![Board overview](demo/demo-trending-overview.png)](https://claude.ai/public/artifacts/9c500a1a-503b-45bc-a791-71f01ea9036a)

## Demo

The full walkthrough is at [`demo/daily-dose-of-ai-fomo-demo.mov`](demo/daily-dose-of-ai-fomo-demo.mov).

## The idea

FOMO is not a beginner emotion. It scales with how much you actually build. Instead of doom-scrolling five tabs every morning, this is a board that scans for you: it researches the open web from free sources, clusters what it finds into logical topics, and ranks it by what matters to you — inferred from your Claude Code `/insights` export. One dashboard, tuned to your current workstream, instead of ten newsletters covering topics that stopped being relevant last sprint.

## How it works

- **Discovery** runs sequentially across three category groups (4 topics each), with 800ms between calls to avoid rate-limit bursts. Each group gets a web-search-enabled Claude call that sweeps the open web, GitHub trending, Reddit (r/LocalLLaMA, r/MachineLearning), Hacker News, and arXiv. Each call is retried once on failure; partial results are kept even if a group fails.
- **12 topic categories:** Frontier Models & Releases, Agents & Orchestration, Dev Tools & Coding, RAG & Memory, Open Source & Local, Research & Papers, Infrastructure & Inference, Evaluation & Observability, Multimodal, Policy/Safety/Governance, Products/Funding/Business, and Other.
- **Ranking** is 0.8 relevance + 0.2 recency, with recency on a 36-hour half-life decay so recent noise does not bury important items.
- **Trending strips** surface the highest-velocity items for Web and GitHub separately.
- **TL;DR** is generated after each refresh — four to six plain sentences a busy engineer can scan in under 60 seconds.
- **Compaction** keeps the top 20 items live per category. Overflow moves into a collapsible archive folder and is never deleted.
- **Persistence** uses the artifact's `window.storage` API so board state survives page reloads. Schema versioning means category renames do not lose existing items.

The TL;DR and trending strips are the first thing you see — built for scanning, not reading:

![TL;DR and trending strips](demo/demo-todays-summary.png)

Tap any category card to open its full timeline with read/unread tracking:

![Category detail view](demo/demo-detailed-board-view.png)

## Personalisation

Hit **Personalise** and upload your Claude Code `/insights` HTML export. The artifact strips the HTML to plain text, passes it to Claude, and infers a profile of themes, technologies, entities, and areas to suppress. This profile is merged into whatever the board already knows using EMA decay (α = 0.4, floor = 0.1), so repeated uploads evolve the profile rather than resetting it. The profile shapes relevance scores on the next refresh and is stored locally in the artifact — it is never sent anywhere else.

![Interest profile modal](demo/demo-what-i-track-example.png)

```text
┌─────────────────────────────────────────────────────────────────┐
│  Claude Code (your terminal)                                    │
│                                                                 │
│  1. Open a Claude Code session in any project directory         │
│     $ claude                                                    │
│                                                                 │
│  2. Run /insights to generate your session profile              │
│     > /insights                                                 │
│       Claude analyses your recent sessions and produces         │
│       a report of what you have been working on.                │
│                                                                 │
│  3. Export the output as an HTML file                           │
│       Save / Export → insights-export.html                      │
│                                                                 │
└────────────────────────┬────────────────────────────────────────┘
                         │  insights-export.html
                         ▼
┌──────────────────────────────────────────────────────────────────────┐
│  Daily Dose of AI FOMO artifact (claude.ai)                          │
│                                                                      │
│  4. Click  [ Personalise ]                                           │
│       > Upload insights-export.html                                  │
│           Claude infers your interest themes, stack, and entities    │
│           and merges them into your stored profile (EMA decay).      │
│           A diff modal shows what rose, decayed, dropped, or was     │
│           added compared to the previous profile.                    │
│                                                                      │
│  5. Click  [ Refresh ]                                               │
│       Discovery runs against your profile — relevance is now         │
│       scored against what you actually work on, not a generic        │
│       senior-engineer persona.                                       │
│       TL;DR and trending strips update to match.                     │
│                                                                      │
│  6. Repeat whenever your focus shifts                                │
│       Each upload evolves the profile rather than resetting it.      │
└──────────────────────────────────────────────────────────────────────┘
```

## Prompts

The three model prompts used by the artifact are documented in [`prompts/`](prompts/):

| File | Used for |
| ------ | ---------- |
| [`prompts/discovery.md`](prompts/discovery.md) | News discovery — sent 3× sequentially with web search enabled |
| [`prompts/profile-inference.md`](prompts/profile-inference.md) | Inferring your interest profile from a `/insights` export |
| [`prompts/tldr.md`](prompts/tldr.md) | Generating the TL;DR after each refresh |

## Architecture

Everything lives in `daily-dose-of-ai-fomo.html` — roughly 1,100 lines of vanilla JS and CSS, no external dependencies beyond Google Fonts.

- **`Core` module** is pure and browser-free: scoring, deduplication, URL canonicalization and djb2 hashing for dedup, profile merging with EMA decay, topic routing with alias resolution and fuzzy token overlap, and schema migration. Isolatable for headless tests.
- **App shell** handles model calls, state, rendering, and persistence against the artifact runtime.
- `safeUrl()` strips any non-http(s) URL at ingestion so model-sourced links can never reach the DOM as `javascript:` or `data:` hrefs.
- Self-hosted mode is supported: set `window.DDF_CONFIG = { apiKey: '...' }` before load and it bills your Anthropic API account instead of the Claude subscription.

## License

[MIT](LICENSE).
