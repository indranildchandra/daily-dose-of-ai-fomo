# Daily Dose of AI FOMO

A design document for a clean public-billboard Claude artifact that gives you a daily, ranked dose of AI FOMO, built and operated entirely with Claude Code's slash command palette, and tuned to your own attention.

---

## 1. Premise

A single self-contained Claude artifact that behaves like a public departures board for the AI world. Each refresh, Claude inside the artifact researches the open web from free sources, clusters what it finds into at most 10 logical topics, ranks every item mostly by how relevant it is to you, and renders a minimal board. A separate Trending lane shows what is hot off the chart today. Each topic shows only its top 10. Everything beyond that is compacted away, and the count of what was hidden stays visible on screen.

The artifact is the billboard. Claude Code's slash commands are the toolkit that builds it and, later, the operator that runs the daily refresh.

---

## 2. Why we are building it (the storyline)

The opening tension: FOMO is not a beginner emotion. It scales with how much you actually build. The person who ships AI systems for a living is the same person sitting on 40 unread tabs and a Reddit backlog he has not touched in weeks. That is the relatable truth, and almost nobody admits it.

So instead of doom-scrolling five tabs every morning, you build a billboard that does the scanning, clusters the noise, and ranks it for you. Simple idea, everyone understands it instantly.

The depth, which is what makes this yours and not a toy, is that the billboard is built and run by the exact Claude Code features most people have FOMO about not using. There are three self-referential layers, all true and all load-bearing:

- You use `/deep-research` to build a tool whose entire daily job is deep research. The same verb at two altitudes.
- The artifact runs its own compaction on its state, the same context-hygiene discipline that `/compact` teaches, applied to your reading list instead of a token window.
- The ranking is driven by `/insights`, the command that reports what you keep grinding on. So the billboard surfaces AI news ranked by the AI work already burying you. The relief it offers is computed from the exhaustion it reads off your own sessions.

The snake eats its tail three times. That is the texture that signals real usage rather than a docs read-through.

### The joke, made mechanical

The billboard exists to reduce FOMO. But capping each topic at its top 10 and visibly counting everything it hides means you are now permanently aware of how much you are choosing not to read. The cure manufactures the disease. This is not a side effect to hide. It is the centerpiece of the UI. The per-topic counter that reads "plus 37 more, compacted away" is the FOMO engine, and the bit only works if it is on screen.

---

## 3. Goals and non-goals

### Goals

- Showcase all 24 slash commands from the Claude Code web palette, hung on one build that is emotionally memorable rather than a feature list nobody retains.
- Produce a genuinely useful daily AI digest for personal use, ranked by a real interest profile.
- Stay entirely on free, non-paywalled, non-token-gated sources.
- Be honest in every framing, so the result reads as proof of work to a senior engineer, not demo magic.

### Non-goals

- Not a scheduler. An artifact runs when you open it, not on a cron. Daily cadence is explained, and demonstrated conceptually through Claude Code, not faked inside the artifact.
- Not a Twitter or X firehose. X sits behind a paid API now, so it is out, except as whatever surfaces through general web search.
- Not a multi-user product. This is a personal board. No accounts, no auth, no backend service.
- Not a research-grade ranker. The scoring is deliberately simple and tunable, not a learned model.

---

## 4. What we are showcasing

The build exercises all 24 slash commands from the Claude Code web palette, hung on one project that is emotionally memorable rather than a feature list nobody retains. The build is the mnemonic that makes the commands stick.

Why one build beats a feature checklist:

- It only holds together if the commands have actually been run on a real project. The specifics, the compaction threshold, the security pass on rendered web content, the token burn per refresh, are the proof of work.
- It demonstrates Claude Code's depth and real command fluency through a working thing rather than a list, because the project genuinely needs all of them.
- The palette is the production-discipline layer most people skip when they treat Claude Code like a chat box. This build puts that layer to use instead of describing it.
- The self-referential irony, a FOMO tool built and operated by the agent features people have FOMO about, is what makes the whole thing memorable rather than generic.

---

## 5. System architecture

Two clean halves, with a deliberate boundary between them.

- The artifact is the billboard. It renders, clusters, ranks, persists, and compacts. It uses Claude inside the artifact (the Anthropic API call available to artifacts) with the web search tool enabled for discovery.
- Claude Code's slash commands are the operator. They build the artifact, and later they run the daily refresh routine from outside the artifact using `/loop` or `/schedule`, with the artifact rendering whatever the latest run produced.

### Per-refresh pipeline

```
[ Manual Refresh button ]
          |
          v
 1. DISCOVER  --> goal-bounded deep research across web + GitHub trending + Reddit + HN + arXiv
          |
          v
 2. DEDUPE    --> collapse the same story across sources by URL and title similarity
          |
          v
 3. CLUSTER   --> group items into logical topics (models, tooling, research, infra, policy, etc.)
          |
          v
 4. SCORE     --> per item: relevance against interest profile + recency decay
          |
          v
 5. TREND     --> today's high-velocity items go to a separate Trending lane
          |
          v
 6. CAP       --> max 10 topics; per topic, if accumulated >= 100, prune to top 10
          |
          v
 7. RENDER    --> Trending lane + up to 10 topic lanes, top 10 each, NEW tags, counter
          |
          v
 8. PERSIST   --> window.storage, so the next refresh knows what is genuinely new
```

### Discovery is goal-bounded deep research

Discovery is not a single shallow pass. It is a `/deep-research` style sweep across the free sources, wrapped in a `/goal` style stopping condition so it runs until the result is relevant, then stops. This is the difference between a broad dump that you still have to rank into shape and a discovery step that already knows what it is looking for.

- The `/deep-research` half does the breadth: parallel search and fetch across web, GitHub trending, Reddit, Hacker News, and arXiv, cross-checked and deduped.
- The `/goal` half does the convergence: keep researching until each active topic has at least K candidate items scoring above the relevance threshold against your interest profile, or until the source and iteration budget is spent. Whichever comes first.
- The effect: relevance enters the system at discovery time, not only at ranking time. The daily dose is relevant by construction, and the later scoring step is a refinement rather than a rescue.
- The honest trade-off, Relevance versus Cost and Latency: a goal-bounded research loop fired every refresh costs more tokens and more wall-clock than a single pass. So the loop carries a hard iteration cap and a source budget. The goal can stop it early when relevance is satisfied, but the cap stops it regardless, so a quiet news day cannot turn into a runaway burn. `/usage` is the meter that keeps this honest.
- At build and scoping time, the same `/goal` plus `/deep-research` pairing is used once, cheaply, to validate which free sources actually carry signal and what the right relevance threshold and K are. At runtime, the validated loop runs bounded.

---

## 6. Data sources (free only)

Every source below is free and does not require a paid API key or token budget beyond the artifact's own model usage.

- Web search via the search tool inside the artifact. Covers news, blogs, vendor release notes, and general AI discourse.
- GitHub trending. Public trending pages and search results for repositories gaining stars, scoped to AI and ML topics and languages.
- Reddit public JSON. Append `.json` to public listing URLs for subreddits such as r/LocalLLaMA, r/MachineLearning, r/singularity, and similar. No auth, read-only, rate-limited but free.
- Hacker News. The free Algolia search API and the Firebase API are genuinely open. Good for surfacing what builders are actually discussing.
- arXiv listings. The public listing and API for recent AI and ML papers, for the research-heavy days.

Explicitly out of scope:

- X and Twitter. Behind a paid API now. We never claim a firehose. If something from X appears, it is because web search surfaced it, and we frame it exactly that way. This honesty is a credibility point, not a weakness.
- Any paywalled news, any source needing a logged-in session, any commercial data provider.

Source constraints to design around:

- Reddit and GitHub will rate-limit aggressive polling. One pass per refresh, polite intervals, cached results in `window.storage`.
- Web search results are snippets, not full pages, so clustering works on titles and snippets, not full article text. Good enough for a billboard.

---

## 7. Ranking model

Each item gets a single combined score.

```
score = (relevance_weight * relevance) + (recency_weight * recency)
```

- Relevance is a 0 to 1 judgment of how closely the item matches your interest profile. This is produced by the Claude-in-the-artifact call, which reads the profile and scores each item against it.
- Recency is a simple time decay on the item's publish or discovery timestamp, normalized to 0 to 1. Newer is higher.
- Default weights: relevance 0.8 and recency 0.2. The board protects the signal you actually care about rather than chasing whatever is loudest today. Day-of time-sensitivity is handled separately by the Trending lane, see section 8, which is why recency carries little weight inside the topic ranking. Weights are tunable in one place.

Design intent: a slightly old item that lands squarely in your wheelhouse should outrank a brand-new item about something you do not follow. The board is a personal relevance instrument first and a news ticker second. Relevance now enters at two points: the goal-bounded discovery sweep already steers toward your profile, see section 5, and this scoring step refines the ordering of what survived.

---

## 8. Topics, the Trending lane, and compaction

This is where the structure lives, and where the joke becomes a mechanism.

### Topic structure, max 10 topics

- The board holds at most 10 topics, not counting the Trending lane.
- If clustering produces more than 10 topics, the least significant ones, by aggregate relevance and item volume, fold into a single "Other" topic, which counts as one of the 10.
- Topics are stable across days. An item discovered today is scored against the existing topics and slotted into the best fit, or into "Other" if nothing fits.

### The Trending lane

- A separate lane, sitting outside the 10-topic cap, that shows what is hot off the chart today.
- Membership is driven by velocity and recency, not by your interest profile. An item lands in Trending when it is breaking today and showing cross-source momentum, for example appearing on GitHub trending, on the Hacker News front page, or with heavy same-day Reddit activity.
- Trending is a day-of view. On the day an item breaks, it lives in Trending. On a later refresh, that same hyperlink graduates into whichever of the 10 topics it best fits, and drops out of Trending.
- This keeps the topic lanes calm and relevance-ranked while still giving you a fast pulse of what just dropped. Recency lives here, which is why the topic ranking can weight recency low.
- The Trending lane has its own small display cap, suggested at 10 items, ordered by today's velocity.

### Persistence

- State is stored across refreshes using the artifact `window.storage` key-value API. Browser storage such as localStorage is not available in Claude.ai artifacts, so `window.storage` is the persistence layer.
- The board remembers what it showed before, so a fresh discovery can be marked NEW, and a previously seen item is not re-flagged.
- Suggested key design: one key per topic holding that topic's item list and metadata, plus a small index key listing the topics. This keeps each write small and avoids one giant blob.

### The compaction rule (updated)

- Each topic displays a maximum of 10 items.
- Compaction trigger: when a topic accumulates 100 or more items across refreshes, compaction fires.
- On trigger: re-score every item in that topic by relevance plus recency, keep the top 10, drop the rest.
- The accumulate-to-100 then prune-to-10 gap is deliberate. It prevents thrashing on every refresh and lets a topic build a deep backlog up to 100 before a single clean prune back to 10. The wider the gap, the larger the compacted-away count when it fires, which only sharpens the joke.

### The visible counter

- Dropped items do not vanish silently. Each topic card carries a line such as "plus 15 more, compacted away."
- That counter is the FOMO engine. You built a tool to reduce FOMO and it spends all day telling you exactly how much you are missing. If the counter is hidden, the bit dies. It stays on screen.
- Optional refinement: the counter can be a lifetime total of compacted items for that topic, which only ever grows, so the number of things you are not reading keeps climbing as the board gets more useful. Maximum irony, minimal extra code.

---

## 9. Data model, item lifecycle, and storage

The doc so far describes behavior. This section pins the actual records, the status lifecycle, and the `window.storage` layout, so a builder is not guessing.

### The item record

One discovered link, deduped to a single record across sources.

- `id`: stable hash of the canonical URL, so the same story found on two sources collapses to one record.
- `url`: the canonical link, the target a row tap opens.
- `title`: headline as displayed.
- `source`: one of web, reddit, github, hn, arxiv.
- `origin`: optional source detail, the subreddit, the repo owner, the author.
- `published_at`: source publish time if available, else null.
- `first_seen_at`: when this board first discovered the item. Drives the NEW signal and the recency fallback when `published_at` is null.
- `last_seen_at`: the most recent refresh that still surfaced it.
- `relevance`: 0 to 1 against the interest profile, recomputed each refresh.
- `velocity`: 0 to 1 cross-source momentum for the day, drives Trending.
- `score`: combined topic-ranking score, relevance times 0.8 plus recency times 0.2.
- `topic_id`: the assigned topic, or `other`.
- `in_trending`: whether the item is currently in the Trending lane, a day-of flag.
- `opened`: whether you have clicked through to the source. Persists.

### The status lifecycle, and the SEEN ambiguity resolved

The earlier NEW, HOT, SEEN labels quietly mixed two different axes. They are separated here.

- Freshness axis, the lifecycle: `NEW` then `SEEN`. NEW means the item was surfaced since the last time you opened the board. SEEN means you have since loaded a board render that contained it, so it is no longer new to you. SEEN is about whether your eyes have passed over it, not about its age. The NEW set is computed by comparing each item's `first_seen_at` to `board:meta.last_opened_at`.
- Heat, a separate derived flag, not a lifecycle stage: `HOT` is simply velocity at or above the trend threshold today, equivalently `in_trending`. It is recomputed every refresh and decays on its own.
- Read, a separate user action: `opened` is the boolean for click-through. It is independent of NEW and SEEN. An item can be SEEN but not opened, or NEW and already opened.

Transitions:

- On discovery: create with the freshness status NEW, `first_seen_at` now, `opened` false. Compute velocity, set `in_trending` and HOT if it clears the trend threshold.
- NEW goes to SEEN when you next open the board. The board marks everything currently NEW as seen on that view, after computing the NEW diff for display.
- HOT clears when velocity decays. The item leaves Trending and graduates into its topic, per section 8.
- `opened` flips to true on a row tap and stays true, which lets the UI dim what you have already read.

For the Flighty status dot, the displayed color is the strongest current signal in priority order: HOT amber, else NEW green, else SEEN gray. Opened items carry a subtle dim on top of whatever dot they show.

### The topic record

- `id`: stable slug, for example `models`, `agents-tooling`, `other`.
- `label`: the human name shown on the tile.
- `created_at`, `last_active_at`.
- `items`: the topic's records, the displayed top 10 plus the accumulating backlog up to the compaction trigger.
- `compacted_total`: lifetime count of items pruned away, the number the tile footer shows. Only ever climbs.
- `origin`: seed or promoted, see section 10.

### The board meta record

- `last_opened_at`, `last_refresh_at`.
- `schema_version`, so a format change can migrate stored state rather than break it.
- `topic_index`: the ordered list of topic ids currently on the board.
- `token_estimate`: rolling estimate behind the header readout that ties to `/usage`.

### Storage layout, window.storage

Keys use colons, with no whitespace, slashes, or quotes, per the storage constraints. Group data that updates together into one key to avoid many small writes.

- `board:meta` holds the board meta record.
- `topic:<id>` holds one topic record with its items inline. One key per topic, not one key per item, so a refresh writes a handful of keys, not hundreds.
- `trending:today` holds the date and the ordered item ids currently in the Trending lane.
- `profile:interest` holds the evolving interest profile, see section 13: a set of themes each with a weight from 0 to 1 and a `last_seen` date, plus the sticky `suppress` list, `entities`, `stack`, `horizon`, and a provenance block recording the uploads that fed it and the last change. This is the merge base that each new `/insights` upload updates with decay. For a public repo the real profile is never committed, see section 19.

Persisted versus derived:

- Persisted: item records inside their topic keys, topic metadata, `compacted_total`, the trending references, board meta, the `opened` flags, and the evolving interest profile under `profile:interest`.
- Discarded after use, never persisted: the raw `/insights` upload. Once the artifact has inferred and merged it into the profile, the raw export is dropped. Only the derived profile is kept, so the stored footprint is the weighted themes, not a pile of raw session exports.
- Derived every refresh, never trusted from storage: `relevance`, `velocity`, `score`, the NEW set, the HOT flag, and `in_trending`.

Operational notes: every storage call is wrapped in try and catch, writes are last-write-wins, and each value stays under the per-key size limit, which is why backlogs are capped and old items are compacted rather than hoarded.

---

## 10. Clustering and topic stability

Section 8 sets the rule that there are at most 10 topic tiles including Other. This section defines how items reach a topic, how topics are named, and how Other earns a promotion, which section 22 previously left open.

### Seed taxonomy

Ship a small fixed seed set of topics plus an always-present Other bucket. A reasonable seed: Models, Agents and Tooling, Research, Infrastructure, Policy and Safety, Products and Funding. Fixed seeds give day-to-day stability and stop the board from reshuffling its own structure every refresh. Other is always one of the at-most-10 tiles whenever it is non-empty, so in practice up to nine stable named topics plus Other.

### Assignment

- Each new item is scored for fit against the current topic set by the in-artifact model, matching the item title and snippet against each topic's label and short description.
- Assign to the best-fit topic above a fit threshold. Below the threshold, the item goes to Other.
- Assignment is sticky. Once an item has a `topic_id`, it keeps it across refreshes. Items do not hop topics day to day. Re-assignment happens only when a topic is promoted, merged, or renamed.

### Naming

- Seed topics carry fixed human labels.
- A promoted topic, born out of Other, gets a label the model proposes from the common theme of its cluster, which is then frozen so it stays stable.

### Other promotion and the cap

- Other is watched for a dense, persistent sub-cluster: at least 8 mutually similar items that have persisted across at least 3 days. Those numbers are tunable.
- When such a sub-cluster forms, it is promoted to a new named topic, as long as the total tile count stays at or under 10.
- If the board is already at 10 tiles, promotion requires demoting the weakest existing topic, the one with the lowest recent activity and relevance, back into Other. The cap always holds.
- This keeps the board responsive to genuinely new themes without letting topic count grow without bound, and it keeps Other from quietly becoming a junk drawer that hides a real, emerging topic.

### A guard worth keeping

If Other ever holds more than a set share of all items, suggested 20 percent, that is the signal the taxonomy is stale and a promotion is overdue. This doubles as a quality check, see section 15.

---

## 11. Refresh and scheduling

Handled honestly, because the honesty is on brand.

- Manual Refresh button. This is the real control for now. One click runs one full discover, dedupe, cluster, score, cap, render, persist cycle.
- An "Auto: daily via Claude Code" affordance that is explanatory, not wired. When clicked, it explains that an artifact runs when opened, not on a timer, and that the daily cadence is driven from Claude Code with `/schedule` or `/loop` running the research routine while the artifact renders the latest result. We demonstrate the concept without faking a scheduler inside the artifact.

This split is the cleaner story anyway: the artifact is the billboard, and the daily cadence lives where cadence actually belongs, in the agent operator outside the artifact.

---

## 12. UI and UX, a Flighty-inspired board

### Design north star

The reference is Flighty, the flight tracker. It works because it borrows time-honored airport conventions and aims to feel boringly obvious, putting the one thing you need front and center. We borrow four things from it specifically:

- A dark, premium base with translucent panels, the Liquid Glass direction, so the board feels like a calm instrument rather than a web page.
- Glanceable, color-coded status. In Flighty a flight reads green, amber, or red at a glance. Here every item and every group carries a status color, so you read the board's temperature without reading a word.
- A clean overview-to-detail movement. Flighty lists your flights, and a tap opens one into its Detailed Timeline. We use the exact same movement: all topic groups on one screen, tap one to open its full set of links.
- Large, touchable targets and smooth transitions, never flips or noise.

### The interaction model, the part you asked for

Two screens, one movement between them, no overlapping cards anywhere.

1. Overview. Every topic group is visible on a single screen at once. A flat, non-overlapping grid of group tiles, no stacked deck to dig through. You see all ten groups and the Trending strip together, and you read the whole day's shape in one look.
2. Open a group. Tap any group tile and the board moves into that group's detail view, a Flighty-style timeline where every one of its links is a large, easily tappable row. Tapping a row opens that article in a new tab and takes you straight to the source. One back control returns you to the full overview.

This is master to detail, the flight-list to flight-timeline pattern, not an overlay. Opening a group never covers the others with a floating card. You are either looking at all groups, or inside one group with all its links laid out and clickable. An accordion that expands a tile in place is a viable fallback, but master to detail is recommended because it keeps each view uncluttered and the link rows large.

### The overview screen

- Header: the title DAILY DOSE OF FOMO, today's date, a single REFRESH button, the explanatory AUTO affordance, and a small live token readout tied to `/usage`.
- Trending strip: a pinned, translucent, Live-Activity-style band under the header. Today's hot-off-the-chart items as one glanceable row, color-coded hot, velocity-ordered, never ranked by your profile.
- Group grid: up to 10 topic tiles, all visible at once, no overlap. Each tile shows the topic label, a status chip reading the group's temperature today, the item count as a big Flighty-style number, a two-line peek of the top headlines, and the quiet "plus N compacted" footer.

### The group detail screen, the Detailed Timeline

- Opened by tapping a group tile. The whole board transitions into this view.
- A vertical timeline rail, Flighty's Detailed Timeline motif, with each item as a stop on the line, ordered by relevance.
- Each stop is a large touchable row: a status dot, the title as the dominant element, a source chip (HN, RDT, GH, arXiv, Web), the relative time, and a thin relevance indicator. The entire row is the tap target, and it redirects to the original article in a new tab.
- The "plus N compacted" line sits at the foot of the rail.
- A clear back control returns to the overview.

### Status color system, borrowed from Flighty's glanceable statuses

Three states, read at a glance, no legend needed:

- NEW, first seen this run: a fresh mint or green, Flighty's on-time and boarding feel.
- HOT, trending or high-velocity today: a warm amber, Flighty's delay-alert color, the one that pulls the eye.
- SEEN or older: a muted gray, Flighty's landed-and-done state, present but quiet.

A group tile takes the color of its strongest current state, so a group with fresh hot items glows and a stale one recedes.

### Visual language

- Base: near-black or deep charcoal, translucent panels over it, soft depth rather than hard borders.
- Type: a clean system-style sans, San Francisco in spirit, strong hierarchy, big bold numbers for counts, quiet small text for source and time. Two to three colors plus neutrals, no more.
- Density: calm and airy on the overview, denser but still large-target on the detail timeline. Boringly obvious beats clever.

### Motion

- Smooth transitions between overview and detail, a gentle push and lift, never a split-flap or flip.
- A quiet one-time pulse on a tile when it gains a NEW item on refresh.
- No infinite scroll, no autoplay, no notification noise.

### Responsive behavior

- Wide screen: Trending strip across the top, the group grid as multiple columns, all groups visible without scrolling.
- Narrow screen: Trending strip across the top, the group grid as a one or two column set of tiles that still fits the visible groups, and the detail timeline opens as a full-width screen.

### Wireframes

Overview, all groups on one screen:

```
+------------------------------------------------------------------+
|  DAILY DOSE OF FOMO        Thu 11 Jun 2026   tokens 12k  [REFRESH]|
|                            auto: daily via Claude Code   (i)      |
+------------------------------------------------------------------+
|  ::: TRENDING TODAY :::   70B model drops . agent v3 . chip war   |
+--------------------+--------------------+------------------------+
|  MODELS        (24) |  AGENTS & TOOLS (18) |  RESEARCH        (12)|
|  o NEW              |  o HOT               |  o                   |
|  peek headline .... |  peek headline ....  |  peek headline ....  |
|  peek headline .... |  peek headline ....  |  peek headline ....  |
|  plus 37 compacted  |  plus 12 compacted   |  plus 4 compacted    |
+--------------------+--------------------+------------------------+
|  INFRA          (9) |  POLICY         (7)  |  ... up to 10 groups |
|  o                  |  o NEW               |  then "Other" bucket |
+--------------------+--------------------+------------------------+
        tap any group to open its links
```

Group detail, after tapping MODELS:

```
+------------------------------------------------------------------+
|  < back        MODELS                       24 items . plus 37    |
+------------------------------------------------------------------+
|  o NEW | Title of the article ...........  HN     2h  |   open >  |
|  o HOT | Title of the article ...........  GH     1h  |   open >  |
|  o     | Title of the article ...........  Web    5h  |   open >  |
|  o     | Title of the article ...........  arXiv  6h  |   open >  |
|  ... top 10, each row taps straight through to the source ...    |
|  plus 37 compacted                                               |
+------------------------------------------------------------------+
   every row is a large tap target that opens the link in a new tab
```

### The one-glance test

The overview has to look striking in one frame, a calm dark Flighty-grade board where every group is visible and the "plus N compacted" counters quietly undercut the calm. If one glance does not read as clean, premium, and slightly unsettling, redesign.

### Accessibility and polish

- High contrast, legible at a glance, and status never encoded by color alone, the NEW and HOT labels carry text too.
- A loading state during a refresh, since goal-bounded discovery plus clustering takes a few seconds.
- Graceful empty and error states. A failed source degrades the board, it does not break it.

---

## 13. The interest profile, derived from /insights

This is the keystone, and the one place to be precise so the design does not over-claim.

- `/insights` is an in-session Claude Code report on your session patterns and friction points. It is not a live feed an artifact can query.
- The clean architecture: you run `/insights`, read what you keep grinding on, and distill that into a short interest profile, a few lines describing your current obsessions, the topics you want surfaced first, and the ones you want suppressed.
- That profile is baked into the artifact's ranking prompt. The billboard ranks every item against it.
- Refresh cadence for the profile: you update it whenever your focus shifts, by re-running `/insights` and re-distilling. The board ranks against your measured attention, just not by magic auto-sync.

Stated plainly: the tool ranks the noise by your own measured obsession. True, specific, and not a demo claim.

### The profile format

The profile is a short structured document the ranking call consumes verbatim as its relevance rubric. Markdown or JSON, kept small. Suggested fields:

- `focus`: the themes to surface first, weighted, for example agentic systems and MCP high, retrieval and RAG high, LLMOps and evaluation medium, consumer gadget news low.
- `suppress`: themes to push down or drop, for example leaderboard horse-race posts, crypto-adjacent hype.
- `entities`: specific orgs, people, and projects you track.
- `stack`: your tools, so tooling news about them ranks up.
- `horizon`: an altitude hint, production-grade depth over demos.
- `last_updated`: the date, with a reminder to re-run `/insights` and re-distill when your focus shifts.

The real profile is personal and stays out of the repo. A placeholder template ships in its place, see section 19.

### How the profile reaches the artifact

The board is a Claude artifact, hosted inside Claude, not a separate deployment. That sets a hard boundary worth being precise about: the artifact cannot run `/insights`, cannot read your Claude Code session data, and cannot silently read a local file. An upload, however, is a legal move inside an artifact. So the profile crosses the boundary as an uploaded file, and the artifact owns everything after that.

The flow:

- Produce: run `/insights` in Claude Code and save or export its output. This happens on the Claude Code surface.
- Upload: drop that `/insights` export into the board as an attachment.
- Infer and merge: the in-artifact Claude call reads the upload, infers the themes and their intensity, and merges them into the profile already held in storage, using the decay rule below. The user never hand-writes or hand-edits the profile.
- Generate: the artifact writes `interest-profile.local.md`, the merged result, including a provenance footer. It is stored under `profile:interest` in `window.storage`, see section 9, and offered to the user as a download to keep or archive.
- Evolve: upload a fresh `/insights` export whenever you want the profile to re-learn. Each upload merges into the existing profile rather than replacing it, so the board tracks your attention over time.

The profile is always artifact-authored. There is no manual paste path and no hand-edit step, which is the deliberate simplification: one input, the `/insights` upload, and one owner, the artifact.

### Merge with decay

A new upload does not overwrite the profile. It updates a profile that carries history, so long-running interests persist and genuinely abandoned ones fade rather than vanish on a single quiet month.

- Each theme carries a weight from 0 to 1 and a `last_seen` date.
- On upload, the inferred intensity of each theme present in the new `/insights` is folded in as an exponential moving average: `weight = alpha * observed + (1 - alpha) * weight_prior`. A higher alpha makes the profile more responsive to the latest upload, a lower alpha makes it more stable. Default alpha around 0.4, tunable.
- A theme absent from the new upload is not touched-to-zero. The same EMA with `observed = 0` applies a geometric decay, so it slides down gradually.
- A theme whose weight falls below a floor, suggested 0.1, drops out of the active profile. It is noted in the provenance as dropped rather than silently deleted.
- A theme not seen before enters at its observed intensity.
- The focus bands, high, medium, low, are derived from weight thresholds rather than stored separately. The `suppress` list is sticky, since a thing you chose to mute should not un-mute just because it went quiet.

The merge base is always the profile in `window.storage`. Because there is no hand-edit, there is nothing to reconcile beyond the previous machine-written profile and the new upload. The downloaded file is a record and a backup, not an input. The simplicity cost, stated plainly: if you clear the artifact's storage, the evolution history resets and the next upload starts fresh. The download is your hedge against that.

### The provenance footer

Every generated `interest-profile.local.md` ends with a short provenance block so the evolving profile stays legible:

- `generated`: the date this version was written.
- `fed_by`: the dates of the `/insights` uploads that have shaped it, so you can see how many inputs are behind it.
- `last_change`: a one-glance diff of what moved on the most recent upload, themes that rose, themes that decayed, themes dropped below the floor, and new themes added.

This makes the evolution inspectable. You can read, in the file itself, why the board is ranking the way it is today, rather than trusting an opaque re-weighting.

---

## 14. Slash command mapping (all 24)

Every command in the Claude Code web palette, mapped to a real moment in building or operating this billboard. None of these are custom. All are standard Claude Code, included in the Max plan. You spend tokens, not commands.

### Bootstrap and trust boundaries

- `/init`: write the CLAUDE.md that pins the billboard's contract, the free source list, the clustering rules, the relevance plus recency formula, the max-10-topics rule, the separate Trending lane, the accumulate-to-100 then prune-to-10 rule, and the board aesthetic. Every session grounded.
- `update-config` (`/config`): set model, output style, and theme for the workspace.
- `session-start-hook` (SessionStart hook): on each fresh session, auto-load the current interest profile and the last run's stored state, so the agent resumes the board instead of rediscovering it.
- `/permissions` then `/fewer-permission-prompts`: allow web fetch and output writes, then scan the transcript and auto-generate an allowlist so you stop approving every fetch while iterating.

### Research and scoping

- `/deep-research`: the command you build with is the behavior you ship. You use it to research the discovery surface itself, which free sources carry signal and how clustering should behave, and the artifact then runs that same deep-research behavior every day.
- `/deep-research` paired with `/goal`: this pairing is the discovery engine, not just a build step. `/deep-research` runs the breadth sweep across the free sources, and `/goal` bounds it with a relevance stopping condition, so discovery converges on relevant items and the daily dose is relevant by construction. See section 5. At scoping time the same pairing is used once to validate which sources carry signal and what the relevance threshold and K should be. The build target reads like "five free sources, a separate Trending lane, up to 10 topics each capped at 10 by relevance, discovery that stops when each topic clears its relevance bar or the budget is spent, persists across refreshes," and `/goal` runs the build until that holds.

### Build loop

- `/context`: watch the window fill as source samples, the ranking prompt, and the UI scaffold load.
- `/compact`: free the window mid-build between research and implementation. The same move the artifact makes on its own state. Command and feature, one idea.
- `/run`: launch the artifact preview to drive a refresh and watch the board render.
- `/verify`: build, run, and observe real behavior. Does a manual refresh actually pull fresh items, cluster correctly, and apply the cap. Not just green tests.
- `/run-skill-generator`: write the project skill so `/run` and `/verify` know how to launch the preview, with the exact entrypoint and flags.
- `/batch`: decompose a large change across worktrees, all the source adapters plus the ranking module at once, with parallel subagents and PRs.
- `/loop`: during the build, re-run a smoke test of discover-and-cluster on a fixed query every few minutes to catch regressions. It is also the exact command you would use to automate the daily refresh in Claude Code, so it does double duty in the story.
- `/debug`: mid-session debug logging when clustering buckets unrelated items together or the cap keeps the wrong 10.
- `/heapdump`: if Claude Code itself gets memory-heavy over a long build day, snapshot the CLI heap. Note that this profiles the CLI's own memory, not the artifact's.
- `claude-api` (`/claude-api`): the lightest-touch command in this build, and honest about it. The artifact's in-artifact model call hardcodes a model string, and model IDs retire on a schedule, two were sunset on June 15, 2026. `/claude-api migrate` scans for deprecated IDs and updates them, so the billboard's call does not silently break the day an ID is retired. Not load-bearing during the build, just the one true reason it earns a place.

### Quality and ship

- `/simplify`: cleanup-only pass on the ranking and render code once it works but is ugly. No bug hunt.
- `/code-review`: bug plus cleanup review of the clustering and ranking diff before merge.
- `/review`: review the actual PR locally.
- `/security-review`: read-only security pass. You fetch arbitrary web content and render titles and snippets, so you sanitize against injected markup. This is the real surface, not theater.

### Cost, insight, handoff

- `/usage`: watch token burn. Every refresh fires search plus clustering plus ranking through the API, so the board has a real per-run cost and `/usage` keeps you honest.
- `/insights`: the keystone. It reports what you keep grinding on, you distill that into the interest profile, and that profile becomes the billboard's relevance signal.
- `/reload-skills`: re-scan skill directories mid-session after you edit the launch-recipe skill on disk, no restart.
- `/team-onboarding`: generate an onboarding guide from your 30-day usage history, so a teammate can run or extend the board without a live walkthrough.

---

## 15. Quality signals and success metrics

The build has eval discipline through `/verify` and `/loop`. This section adds the product-level question those do not answer: is the daily dose actually landing. The original brief carried success metrics, and this one keeps lightweight analogues rather than dropping them.

- Relevance hit rate: of the items shown in the topic lanes, not Trending, what share you actually open. The single best proxy for whether the board earns its place. Tracked from the `opened` flag. Set a personal baseline after the first week rather than guessing a target now.
- NEW accuracy: a sanity check that items flagged NEW were genuinely first-seen and not re-flagged because URL canonicalization missed a duplicate. Measured as the dedupe collision rate, how often one story appears under two ids. Lower is better.
- Trending precision: of the items promoted to Trending, how many were still worth surfacing the next day, meaning they graduated into a topic and got opened, versus how many were day-of noise. This guards against velocity chasing junk.
- Topic distinctness and Other share: are the topics mutually distinct, with low cross-topic duplication, and is Other staying under its share threshold. A ballooning Other means the taxonomy needs a promotion, see section 10.
- Cost per useful item: tokens per refresh, from `/usage`, divided by the items you actually opened. The honest efficiency number, because it ties cost directly to value rather than to volume.
- Profile health, is the evolution helping or drifting: compare the relevance hit rate in the period after a profile update against the period before. If the hit rate climbs, the decay and merge are tracking you. If decay keeps dropping themes whose items you still open, alpha or the floor is too aggressive and the profile is forgetting faster than you are. The provenance footer's last-change diff is where you read this.

A lightweight feedback hook, optional but cheap: a per-item not-relevant action that writes a negative signal into the interest profile on its next refresh. It is the simplest way to close the loop between what the board shows and what you actually want.

These are observed during the build with `/verify` and `/loop`, and in operation through `/usage` and `/insights`. Keep them lightweight. This is a personal board, not a benchmarked system, and over-instrumenting it would be its own kind of cognitive overload.

---

## 16. Empty-day and low-yield behavior

A quiet news day is a valid outcome, not an error, and the board should treat it as product rather than as a failure state.

- Discovery: the goal-bounded loop can spend its source and iteration budget without clearing the per-topic relevance bar. That is a legitimate stop, see section 5. The loop halts at the cap and reports a thin day rather than padding.
- Topic lanes: each topic shows its existing persisted top 10 with no NEW tags. Nothing is invented to fill space, and low-relevance filler is never added just to look busy.
- Trending: the lane only shows items that genuinely clear the velocity bar. If none do, it says Quiet today rather than forcing stale items into a lane meant for what is breaking now.
- Honesty over filler: the board never manufactures urgency on a slow day. A quiet day is shown as quiet, which is its own small relief, undercut, as ever, by the compacted counters still sitting there telling you how much you have already chosen to skip.
- Low-yield, a few new items but not many: surface what cleared the bar, mark it NEW, and leave the rest of each topic as the persisted top 10. Do not dilute the relevant few with marginal extras.
- Quiet versus broken: a genuinely quiet day must be distinguishable from a degraded one. A source that rate-limits or fails is shown as a degraded-source notice, see section 18, and is never conflated with the world being slow. Empty because calm and empty because a source throttled us are different states, and the board says which.

---

## 17. Token cost considerations

Because the persona cares about cost as a first-class trade-off:

- Every refresh costs tokens. It fires the goal-bounded deep-research sweep, then a clustering pass, then a ranking pass through the in-artifact model call.
- The goal-bounded loop is the second cost lever after breadth. Iterating until relevance is satisfied is what makes the dose relevant, but an open loop on a busy day is a runaway risk. The hard iteration cap and source budget bound it, and the goal stops it early when the relevance bar is cleared. Tune the cap against your daily token tolerance.
- Discovery breadth is the main cost lever. More sources and more items per source means more tokens per refresh.
- Mitigations: cache aggressively in `window.storage`, only re-score items that are new or whose topic crossed the compaction trigger, and keep snippets short going into the clustering and ranking prompts.
- `/usage` is the honest meter. If a daily refresh is cheap, automate it freely. If it is heavy, the manual button and a deliberate cadence keep the burn in check.

---

## 18. Security considerations

- You are fetching arbitrary web content and rendering titles and snippets into a UI. Treat all fetched text as untrusted. Sanitize against injected markup and script before rendering.
- Never execute or eval anything that arrives from a source.
- Respect source rate limits and terms. Polite polling, cached results, no aggressive scraping.
- `/security-review` is the gate. Run it on the diff that touches fetch and render, not as a formality but because untrusted-input rendering is the genuine surface here.

---

## 19. Repository layout and privacy

This repository currently holds the design, with the artifact build to follow. Two privacy landmines matter the moment it goes public.

### Privacy landmines

- The interest profile is generated by the artifact from your uploaded `/insights` exports and reveals what you actually work on. The downloaded `interest-profile.local.md` must never be committed, and neither should the raw `/insights` exports you upload. Ship only the format template and keep the generated profile out of the repo.
- The stored board state, any exported `window.storage` dumps, and cached source results reveal your reading and can carry personal signal. Keep all local state and caches out of the repo.
- Any `/insights` or `/usage` exports used to build the profile stay local. They are not artifacts to share.

### Suggested layout

- `README.md`: a design-stage notice up top, the premise, how it works, and current status.
- `docs/daily-dose-of-ai-fomo-design.md`: this document.
- `interest-profile.template.md`: the format contract for the artifact-generated profile, documenting the shape of `interest-profile.local.md`. It is reference only, not a file you copy and edit. The artifact authors the real profile.
- `.gitignore`: covering the items below.
- `LICENSE`.
- The artifact source, added later.

### .gitignore essentials

- `interest-profile.local.*`, the real profile.
- `state/`, `cache/`, and any exported board state.
- `*.heapsnapshot`, from `/heapdump`.
- `*-insights.*`, `*-usage.*`, any exported telemetry.
- `.env` and anything holding secrets, even though the build uses only free, keyless sources.

### Source etiquette

The sources are public and free. Respect their rate limits and terms, cache politely, and do not commit scraped data back into the repo. A quiet, well-behaved client is also a more reliable one.

---

## 20. Honest constraints to state, not hide

These are stated openly throughout the design, because owning them is the credibility move.

- Runs on open, not on a timer. Daily cadence is operated from Claude Code, not from inside the artifact.
- Free sources only. No paywalled or token-gated data.
- X via search only. No firehose.
- Every refresh costs tokens, since it fires search plus clustering plus ranking.
- Snippet-level clustering. The board reasons over titles and snippets, not full article text.

---

## 21. Future path

- Automate the daily refresh with Claude Code `/schedule` or `/loop` running the research routine, with the artifact rendering the latest stored result.
- Use `/goal` to run the routine until a freshness condition is met, for example until at least N genuinely new items are found across topics.
- Use `/background` or a cloud routine for the heavier discovery passes, with the awareness that programmatic and cloud runs draw from the separate Agent SDK credit pool rather than interactive plan limits.
- Add a weekly digest mode that summarizes the week's compacted-away items, turning the FOMO counter into an actual catch-up tool. The cure, finally delivering.

---

## 22. Open decisions and current defaults

- Compaction: accumulate to 100 per topic, prune to top 10. Confirmed.
- Topics: maximum 10, not counting Trending, with overflow folded into "Other." Confirmed.
- Trending lane: separate, velocity-driven, day-of view, items graduate into a topic on later refreshes. Confirmed.
- Discovery: goal-bounded deep research, `/deep-research` for breadth, `/goal` for the relevance stopping condition, used at scoping and at runtime. Confirmed.
- Discovery loop bounds: relevance threshold, K candidate items per topic, hard iteration cap, source budget. Open, to be tuned during scoping against daily token tolerance.
- Ranking weights: relevance 0.8, recency 0.2. Confirmed, tunable.
- Compacted counter: per-topic, lifetime-growing total. Confirmed.
- Topic taxonomy: a small fixed seed set plus an always-present "Other" bucket, with promotion of dense persistent sub-clusters and demotion to hold the 10-tile cap. Confirmed. See section 10.
- Item status model: NEW to SEEN on the freshness axis, HOT as a separate derived heat flag, `opened` tracked separately for click-through. Confirmed. See section 9.
- Clustering thresholds: promote an Other sub-cluster at 8 or more similar items persisting across 3 or more days, demote the weakest topic if already at 10 tiles. Confirmed, tunable.
- Primary quality signal: relevance hit rate, the share of topic-lane items you open. Confirmed. See section 15.
- Other-share guard: a promotion is overdue once Other exceeds 20 percent of all items. Confirmed, tunable.
- Sources to ship in version 1: web search, GitHub trending, Reddit JSON, Hacker News, arXiv. Confirmed as the free set.

---

## Appendix A: the three self-referential layers, in one place

- Build with `/deep-research` a tool whose job is deep research.
- Apply `/compact` discipline as the artifact's own state compaction.
- Rank with `/insights`, so the board surfaces news ranked by the work already burying you.
