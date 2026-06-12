# Daily Dose of AI FOMO

A minimal AI-news billboard that researches free sources daily, clusters the noise, and ranks it by your own attention. Built and operated entirely with Claude Code's slash command palette, it quietly counts your FOMO.

Status: design stage. This repository currently holds the design and spec. The artifact build follows.

## The idea

FOMO is not a beginner emotion. It scales with how much you actually build. Instead of doom-scrolling five tabs every morning, this is a billboard that does the scanning for you: it researches the open web each day from free sources, clusters what it finds into logical topics, and ranks it by what matters to you. Each topic shows only its top items, and everything beyond that is compacted away with the count left visible on screen. The cure that quietly tells you how much you are still missing.

## How it works

- Discovery is a goal-bounded deep-research sweep across free sources, run until the result is relevant rather than just broad.
- Items are clustered into up to 10 stable topics plus an always-present Other bucket, with a separate Trending lane for what is hot off the chart today.
- Ranking is relevance heavy, 0.8 relevance against your interest profile and 0.2 recency, so the board protects your wheelhouse instead of chasing whatever is loudest.
- The interest profile is inferred from a Claude Code `/insights` export you upload, and it evolves with decay as you upload again, so the board tracks your attention over time.
- The interface is a Flighty-inspired board. Every topic group is visible on one screen, and tapping a group opens its links as large tappable rows that redirect to the source.
- A manual refresh runs one full discover, cluster, rank, persist cycle. State persists between refreshes, so only genuinely new items are flagged.
- Per-topic compaction triggers at 100 accumulated items and prunes back to the top 10, with a lifetime-growing compacted counter on each topic.

## Built and run with Claude Code

The build and the daily operation both use the standard Claude Code slash command palette: deep-research paired with goal for discovery, init, verify, loop, and debug through the build loop, simplify, code-review, and security-review to ship, and usage and insights for cost and tuning. None of these are custom and none are a paid add-on. They ship with Claude Code and are included in the plan. You spend tokens, not commands.

## Honest constraints

- Free sources only: web search, GitHub trending, Reddit public JSON, Hacker News, and arXiv.
- X is via web search only, never a firehose, since the X API is paywalled.
- The board runs when you open it, not on a cron. The daily cadence is operated from Claude Code, not faked inside the artifact.
- Every refresh costs tokens, since it fires search, clustering, and ranking.

## Privacy

The interest profile is personal and reveals what you actually work on, so it is never committed. You feed the board by uploading your Claude Code `/insights` export into it. The artifact infers the profile, merges it with what it already knows using a decaying weight per theme, and generates `interest-profile.local.md`, which you can download to keep. Upload a fresh export whenever you want the profile to re-learn, and it evolves rather than resetting. `interest-profile.template.md` documents the format only. The generated profile, the raw `/insights` exports, local board state, and any telemetry exports are all gitignored.

## Layout

- `README.md`: this file.
- `DESIGN.md`: the full design and spec.
- `interest-profile.template.md`: the interest-profile format with generic placeholders.
- `.gitignore`: keeps the real profile, local state, and telemetry out of the repo.
- `LICENSE`: MIT.

## Design doc

The complete design, including the data model, clustering and compaction rules, the Flighty-inspired UI, the full mapping of all 24 slash commands, and the quality signals, lives in DESIGN.md

## License

MIT. See LICENSE.
