# Daily Dose of AI FOMO — Design Document

A design document for a clean public-billboard Claude artifact that gives you a daily, ranked dose of AI FOMO, built and operated entirely with Claude Code's slash command palette, and tuned to your own attention.

---

## 1. Premise

A single self-contained Claude artifact that behaves like a departures board for the AI world. Each refresh, Claude inside the artifact researches the open web from free sources, clusters what it finds into 12 fixed topic categories, ranks every item against your own interest profile, and renders a clean board. A Trending section surfaces the highest-velocity items broken out by Web and GitHub. Each topic shows its top 20 live items; everything beyond that is compacted into a collapsible archive and never deleted.

The artifact is the billboard. It runs entirely in your browser inside claude.ai. No backend, no scheduler, no deployment.

---

## 2. Why it exists

FOMO is not a beginner emotion. It scales with how much you actually build. The person who ships AI systems for a living is the same person sitting on 40 unread tabs and a newsletter backlog untouched for weeks.

So instead of doom-scrolling five tabs every morning, you open a board that scans for you: it researches the open web from free sources, clusters what it finds into logical topics, and ranks it by what matters to you — inferred from your Claude Code `/insights` export. One dashboard, tuned to your current workstream, instead of ten newsletters covering topics that stopped being relevant last sprint.

The self-referential layer that makes the whole thing memorable: the board ranks AI news by the AI work already burying you. The relief it offers is computed from the exhaustion it reads off your own sessions. And capping each topic at 20 live items while visibly counting everything in the archive means you are permanently aware of how much you are choosing not to read. The cure manufactures the disease. The compacted counter on every topic card is the FOMO engine, and it stays on screen.

---

## 3. Architecture

Two clean halves with a hard boundary between them.

### Core module

`Core` is a pure, browser-free IIFE that contains all logic with no side effects. It can be extracted and tested headlessly without touching the DOM. It owns:

- Scoring (relevance × recency)
- Deduplication (URL canonicalization + djb2 hashing)
- Compaction (top 20 live, rest archived)
- Profile merging (EMA decay)
- Topic routing (exact match → alias → label match → token overlap → "other")
- Schema migration (re-buckets stored items into the current taxonomy)

### App shell

The app shell wires `Core` to the artifact runtime. It owns:

- Model calls via `fetch` to the Anthropic Messages API
- State management (`state` object: topics, trending, profile, meta, view)
- Rendering (overview, detail, trending strips, TL;DR, modals, toasts)
- Persistence (`window.storage` reads/writes)
- User interactions (refresh, cancel, personalise, mute, open/read tracking)

### Authentication

The artifact supplies no API key. The Claude runtime injects auth and the call draws on the user's Claude subscription. This means the artifact only works while hosted inside claude.ai. A self-hosted path exists: set `window.DDF_CONFIG = { apiKey: '...' }` before load and the app shell switches on the direct-browser-access headers and bills your Anthropic API account instead.

---

## 4. The per-refresh pipeline

```
[ Refresh button ]
        |
        v
1. DISCOVER  — sequential model calls with web_search across 3 category groups (800ms between each)
        |
        v
2. INTEGRATE — canonicalise URLs, route to topics, dedupe, preserve opened/first_seen_at
        |
        v
3. SCORE     — relevance × 0.8 + recency × 0.2 (36h half-life decay)
        |
        v
4. COMPACT   — top 20 live per topic; overflow moves to collapsible archive (never deleted)
        |
        v
5. TREND     — derive trending ids: high-velocity items first, backfilled by score; split Web vs GitHub
        |
        v
6. SUMMARISE — second model call (no search): TL;DR in ≤6 plain sentences
        |
        v
7. PERSIST   — window.storage: board:meta, topic:<id>, trending:today, profile:interest
        |
        v
8. RENDER    — TL;DR → trending strips → overview grid (or detail timeline)
```

---

## 5. Discovery

Discovery is the most token-intensive step. It runs three parallel model calls, each covering a group of four topic categories, using the `web_search_20250305` tool (max_uses: 5 per call).

### Grouping and sequencing

The 11 non-"other" categories are split into three groups of ~4. Groups are processed **sequentially** — one at a time — with an 800 ms sleep between each to avoid rate-limit bursts. This replaced an earlier parallel `Promise.allSettled` approach that triggered throttling under load.

Each group call gets one retry with exponential backoff (700 ms × attempt + random jitter). If a group fails after retry, its failure is counted and the loop continues to the next group. If all three groups fail, the refresh throws. If only some fail, a degraded banner is shown and the partial results from successful groups are kept.

### Sources

- General web and news
- GitHub trending (explicitly prompted for GitHub so the GitHub strip stays populated)
- Reddit (r/LocalLLaMA, r/MachineLearning, r/singularity)
- Hacker News
- arXiv

X/Twitter is explicitly excluded. If something from X surfaces through web search results, it arrives as a web-sourced item.

### Discovery prompt

Each call receives the category labels for its group and the current interest profile (or a default persona for a senior AI/data engineer when no profile is set). The prompt instructs the model to:

- Search free public sources only
- Return only URLs it has personally retrieved in the session — never constructed, guessed, or hallucinated
- Return a JSON array of up to 24 objects: `title`, `url`, `source`, `topic`, `relevance`, `velocity`, `time_hint`
- Use "Other" only if no category fits
- Not pad quiet categories with low-signal items

### URL safety

All URLs from the model pass through `safeUrl()` before touching the DOM or being stored. Any URL that is not `http://` or `https://` is blanked. This prevents model-sourced `javascript:` or `data:` URIs from reaching the DOM as hrefs.

---

## 6. Topic taxonomy (12 fixed categories)

The taxonomy is fixed. There is no dynamic topic creation or promotion. The 12 seed topics are:

| ID | Label |
|----|-------|
| `frontier-models` | Frontier Models & Releases |
| `agents-orchestration` | Agents & Orchestration |
| `dev-tools-coding` | Dev Tools & Coding |
| `retrieval-rag-memory` | RAG & Memory |
| `open-source-local` | Open Source & Local |
| `research-papers` | Research & Papers |
| `infra-inference` | Infrastructure & Inference |
| `eval-observability` | Evaluation & Observability |
| `multimodal` | Multimodal |
| `policy-safety-governance` | Policy, Safety & Governance |
| `products-funding-business` | Products, Funding & Business |
| `other` | Other |

### Topic routing

`Core.routeTopic()` resolves any string the model returns (or any previously stored topic id) to a current seed id. Resolution order:

1. Exact seed id match
2. `TOPIC_ALIASES` map (covers ids from prior taxonomies: `models`, `agents`, `research`, `infra`, `tooling`, `rag`, `eval`, `local`, etc.)
3. Exact label match (normalised: lowercase, `&` → `and`, non-alphanumeric collapsed to space)
4. Exact id-slug match
5. Token overlap with labels and id slugs — best overlap ≥ 1 token wins
6. Falls through to `other`

### Schema migration

`Core.SCHEMA_VERSION` is bumped whenever the taxonomy changes. On load, if the stored schema version differs or any stored topic id is not in the current seed list, `Core.migrateTopics()` re-routes every item (live and compacted) through the current `routeTopic()` and re-compacts. Nothing is lost.

---

## 7. Scoring and ranking

Each item gets a single combined score at integration time and is recomputed on every refresh.

```
score = 0.8 × relevance + 0.2 × recency
```

- **Relevance** (0–1): supplied by the discovery model call, scored against the interest profile (or the default persona if no profile is set).
- **Recency** (0–1): exponential decay — `0.5 ^ (ageHours / 36)`. A 36-hour half-life. Items lose half their recency weight every 36 hours.
- **Velocity** (0–1): also supplied by the model. Used only for trending selection, not for topic ranking.

The 0.8/0.2 split is deliberate: the board is a personal relevance instrument first, a news ticker second. A slightly old item that lands squarely in your wheelhouse outranks a brand-new item about something you do not follow. Trending handles time-sensitivity separately.

---

## 8. Trending

Two horizontal scrollable strips: **Trending Today on Web** and **Trending Today on GitHub**. Each strip is built from the same pool of items via `computeTrendingIds()`.

### Selection

For each lane (Web = non-GitHub sources; GitHub = source === `github`):

1. Items with `velocity ≥ 0.6` (the `TREND_VELOCITY` threshold), sorted by velocity descending — these are the genuinely hot items.
2. Backfilled with remaining items sorted by score — so the strip is never empty even when the model returns low or absent velocity values.
3. Up to 30 ids per lane.

Trending ids are stored as a flat list; the strips resolve them back to items at render time. On load, if stored trending ids no longer resolve to any item, `computeTrendingIds()` is rerun from the current board so the strips populate instead of disappearing.

---

## 9. Compaction

Each topic maintains two arrays: `items` (live, displayed) and `compacted` (archive, accessible via a collapsible folder).

On every refresh, after scoring and sorting:

- Top `CAP` (20) items by score go to `items`
- Everything beyond 20 is merged into `compacted` — deduplicated and sorted by score
- `compacted_total` is the count of archived items; it is shown on every topic card

Items in the compacted archive are **never deleted**. The folder is collapsible and has a "Purge" action with a two-step confirmation that permanently deletes the archive for that topic. The visible archive count is the FOMO engine: it keeps climbing as the board accumulates history.

---

## 10. TL;DR

After every successful refresh, a second model call (no search tool, `max_tokens: 16000`) generates a TL;DR. The prompt draws from the top 3 items of each topic (up to 24 items total), sorted by score. It asks for:

- 4–6 short plain sentences in a single paragraph
- Only items from the provided list — no hallucinated models, products, or events
- No preamble, no bullet list, no em dashes, no hype

Em dashes in the output are replaced with commas in post-processing. The result is stored in `state.meta.tldr` and shown with a one-shot typewriter animation on the first render after a fresh refresh (respects `prefers-reduced-motion`).

If the board has fewer than 2 items, TL;DR is skipped entirely rather than fabricated.

---

## 11. Personalisation

### Upload flow

1. User clicks **Personalise** and uploads a Claude Code `/insights` HTML export
2. The artifact checks the file is actually HTML (by extension, MIME type, or byte sniffing)
3. `htmlToText()` strips all `<style>`, `<script>`, `<link>`, `<meta>`, `<svg>` tags via `DOMParser` and extracts readable text
4. The text (up to 40 000 chars) is sent to Claude (no search) with the inference prompt
5. Claude returns a JSON object with: `themes` (name → intensity 0–1), `suppress` (array), `entities` (array), `stack` (array), `horizon` (array), `date`
6. The result is merged into the existing stored profile using EMA decay

### EMA decay merge

```
weight_new = α × observed + (1 − α) × weight_prior
```

- Default `α = 0.4` — a new upload shifts the profile 40% toward the new signal
- Themes absent from the new upload decay: same formula with `observed = 0`
- Themes whose weight falls below `floor = 0.1` are dropped from the active profile and recorded in the change log as `dropped`
- The `suppress` list is sticky and append-only (never shrinks on decay)
- `entities` and `stack` are accumulated (union); `horizon` is replaced by the latest upload's value

### Provenance

Every merge records: `generated` date, `fed_by` (dates of all uploads that shaped the profile), `last_change` (themes that rose, decayed, dropped, or were added in the latest merge). This makes the profile's evolution inspectable without requiring a diff tool.

### Profile influence on discovery and ranking

When a profile is present:
- The discovery prompt receives the full profile text (focus themes with weights and bands, suppress list, entities, stack, horizon) so relevance enters at discovery time, not only at scoring time
- The ranking model scores `relevance` against the profile rather than against the default senior-engineer persona

### Clearing personalisation

The **Clear** action in the profile modal deletes the stored `profile:interest` key, resets `fed_by` and `exports` to zero, and triggers a re-render. The board reverts to default-persona ranking immediately.

---

## 12. Persistence

State is stored in `window.storage` (the artifact-local key-value API). All calls are wrapped in try/catch; reads that fail return null, writes that fail are silently dropped.

The `shared` flag is always passed as `false` (private to this user). Omitting it can cause "Invalid response format" errors.

### Storage keys

| Key | Contents |
|-----|----------|
| `board:meta` | `{ schema, meta, topic_index }` — schema version, meta object (last_opened_at, last_refresh_at, token_estimate, fed_by, exports, muted, tldr, profileResult), ordered list of topic ids |
| `topic:<id>` | Full topic record: `{ id, label, items[], compacted[], compacted_total }` |
| `trending:today` | `{ date, items[] }` — the current list of trending item ids |
| `profile:interest` | `{ themes, suppress, entities, stack, horizon, provenance }` |

Topics are stored one key per topic, not as one giant blob, so each refresh writes a handful of small keys rather than one large one.

### What is derived vs persisted

- **Persisted**: item records (with `first_seen_at`, `opened`, `sources`), `compacted_total`, trending ids, board meta, interest profile
- **Recomputed every refresh**: `score`, `relevance`, `velocity`, the NEW set, HOT status
- **Discarded after use**: raw `/insights` upload text — only the merged profile is kept

---

## 13. Item status model

Every item carries three independent signals:

- **Freshness** — `NEW` if `first_seen_at` is after `meta.last_opened_at`; `SEEN` otherwise. Computed from timestamps, never stored.
- **Heat** — `HOT` if `velocity ≥ 0.6`. Recomputed every refresh from the model's velocity score. Drives the trending strips and the orange status bar on topic cards and timeline rows.
- **Read** — `opened: boolean`. Set to `true` on row click (opens the URL in a new tab). Persisted. Displayed as a dimmed timeline row with a "Read ✓" indicator.

Display priority for the color bar: HOT (orange) > NEW (green) > SEEN (gray). A topic card takes the strongest status of its live items.

---

## 14. UI

### Visual language

Light-mode only. Background `#F1F3F6`, white card surfaces, `#101319` text. Two accent colours: `#2563EB` (blue, used for links, badges, and the TL;DR border) and `#E8730C` (orange, used for HOT status, trending labels, and the muted-categories chip). No dark mode, no external JS libraries, Google Fonts only (Hanken Grotesk + Space Mono).

### Overview screen

Header → TL;DR card → Trending Today on Web strip → Trending Today on GitHub strip → category grid.

The category grid uses `auto-fill` with `minmax(296px, 1fr)`. Each topic card ("boarding pass") shows:

- A 4px colored top bar (orange HOT, green NEW, gray SEEN)
- Gate code (`MOD`, `AGT`, `DEV`, etc.) + topic label
- Item count as a large bold number
- Up to 3 peek headlines with status dots
- A dashed tear line with notches (Flighty boarding-pass aesthetic)
- "X compacted · Open →" footer stub

Clicking anywhere on the card opens the detail view for that topic.

### Detail screen

Header with back button → topic title + gate code + item count → timeline.

The timeline is a left-bordered vertical rail. Each item row shows:

- A colored dot on the rail (HOT orange, NEW green, SEEN gray; hollow + ring when opened)
- Title (dimmed and medium-weight when opened)
- Source chip (`MOD`, `HN`, `GH`, `RDT`, `ARXIV`, `WEB`) + relative timestamp
- "Open →" / "Read ✓" CTA

Clicking a row marks it opened and opens the URL in a new tab. Opened state persists across reloads.

Below the live items, a collapsible **folder** shows compacted archive items in the same timeline style, with a "Purge archive" action (two-step confirmation).

### Mute categories

The **Personalise** button area shows a muted-category chip when any categories are muted. A modal lists muted categories with an unmute button per row. Muted category ids are stored in `meta.muted`. Muted categories are hidden from the overview grid and excluded from the TL;DR pool.

### Modals

- **Profile modal**: opened by the Personalise button. Shows current theme weights as horizontal bars with HIGH/MEDIUM/LOW bands, the provenance footer (fed by N exports, last change summary), and upload/clear actions. After a successful upload, shows a diff of what rose, decayed, dropped, and was added.
- **Muted categories modal**: list of muted category ids with unmute buttons.

### Refresh state

The Refresh button transitions to a `pill--busy` state showing "Researching 0/3" → "Researching 1/3" → "Researching 2/3" → "Researching 3/3" → "Summarising" during the pipeline. Clicking the busy button cancels the in-flight refresh cooperatively (the proxied fetch cannot be hard-aborted via AbortSignal, so results are discarded and the UI resets immediately).

### Banners

Three banner variants rendered in `#bannerSlot`:
- **Sample** (blue): shown when the board is displaying pre-loaded demo data
- **Degraded** (red): shown when one or more discovery groups failed
- **Quiet** (gray): shown when discovery returned zero items

### Responsive

- ≤560px: single-column grid, `h1` scales to 22px, detail meta block wraps to full width
- Respects `prefers-reduced-motion`: all transitions and animations (including the TL;DR typewriter and the HOT pulse) are disabled

---

## 15. Data sources (free only)

| Source | How accessed |
|--------|-------------|
| General web | `web_search_20250305` tool inside the artifact model call |
| GitHub trending | Same — explicitly prompted to search GitHub trending |
| Reddit | Same — r/LocalLLaMA, r/MachineLearning, r/singularity |
| Hacker News | Same |
| arXiv | Same |

X/Twitter is excluded. Any X content that surfaces does so via web search and is tagged as a `web` source.

---

## 16. Security

- **Console suppressed**: all `console.log/warn/error/info/debug` methods are nooped at startup. The artifact is a production UI — no debug output leaks to the browser console.
- **URL safety**: `safeUrl()` validates every URL before it enters storage or the DOM. Only `http://` and `https://` pass. `javascript:`, `data:`, and all other schemes are blanked.
- **Untrusted content**: all text from the model (titles, time hints) is escaped through `esc()` before insertion into innerHTML.
- **No eval**: nothing fetched or returned from a model call is passed to `eval()`, `Function()`, or `innerHTML` without escaping.
- **No committed secrets**: the artifact runs keyless inside claude.ai. The self-hosted API key path is for local/external use only and is explicitly documented to never be committed.

---

## 17. Token cost

Every refresh fires three parallel search-enabled model calls (discovery) plus one non-search call (TL;DR). Each discovery call caps at `max_tokens: 24000`; the TL;DR call caps at `max_tokens: 16000`. Total token consumption per refresh depends on search result volume and is tracked in `state.meta.token_estimate` (a running sum of `input_tokens + output_tokens` from every `data.usage` response). The running estimate is available in state but not currently surfaced in the UI.

---

## 18. Empty-day and degraded behavior

- **Quiet day** (zero items returned): existing topic backlog is shown with no NEW tags. A quiet banner is displayed. TL;DR is suppressed if fewer than 2 items remain.
- **Partial failure** (some groups fail): items from successful groups are integrated normally. A degraded banner states how many groups failed.
- **Total failure** (all groups fail): the error is thrown, caught at the top level, and a degraded banner shows the error message. The previous board state is preserved.

---

## 19. Privacy

- The interest profile is personal and reveals what you work on. It is stored only in the artifact's `window.storage` and is never committed to the repo.
- Raw `/insights` exports are processed in memory and discarded immediately after inference. Only the merged profile is retained.
- `demo/interest-profile-example-*.md` and `demo/sample-insights-*.html` in the repo are synthetic examples only.
- `.gitignore` covers `interest-profile.local.*`, `state/`, `cache/`, `*.heapsnapshot`, `*-insights.*`, `*-usage.*`, and `.env`.

---

## 20. Known constraints

- **Runs on open, not on a timer.** The artifact has no scheduler. Daily cadence requires opening the artifact and hitting Refresh.
- **Snippet-level clustering.** The model sees titles and time hints from search results, not full article text. Clustering works on that signal.
- **X via search only.** No firehose.
- **Every refresh costs tokens.** Three search calls plus one TL;DR call per refresh.
- **window.storage is artifact-local.** Clearing browser storage or moving to a different artifact instance resets the board. The profile evolution history resets with it.
- **Cooperative cancel only.** The in-flight fetch cannot be hard-aborted. Cancelling discards results and resets the UI, but the model call continues server-side until it completes or times out.

---

## 21. Future path

- Automate daily refresh via a Claude Code agent that opens the artifact and triggers a refresh on a schedule.
- Surface `token_estimate` in the UI with a running cost readout.
- Add a per-item "not relevant" signal that writes a suppression hint back to the interest profile on the next upload.
- Weekly digest mode: summarise the week's compacted-away items across all topics — the FOMO counter finally delivering on its implied promise.
- Export board state to JSON for backup or cross-device continuity.
