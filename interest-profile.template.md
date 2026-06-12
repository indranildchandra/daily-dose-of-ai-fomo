# Interest profile (format contract)

This file documents the shape of `interest-profile.local.md`. You do not write or hand-edit that file. The board generates and maintains it from the Claude Code `/insights` exports you upload, merging each new upload into the existing profile with a decaying weight per theme. To evolve the profile, upload a fresh `/insights` export. To keep a copy, download the generated file.

The profile is the ranking rubric. The board scores every discovered item against it, weighting relevance at 0.8 and recency at 0.2. Each theme carries a weight from 0 to 1 and a last-seen date. Weights rise when a theme appears in a new upload and decay when it does not. The focus bands below are derived from weight thresholds.

## focus

Themes to surface first, each with its current weight, derived band, and last-seen date.

- agentic systems and MCP | weight 0.92 | high | last seen 2026-06-10
- retrieval and RAG | weight 0.78 | high | last seen 2026-06-10
- LLMOps and evaluation | weight 0.55 | medium | last seen 2026-06-03
- model releases and benchmarks | weight 0.41 | medium | last seen 2026-05-28
- consumer AI gadgets | weight 0.18 | low | last seen 2026-05-12

## suppress

Themes to push down or drop. Sticky: a muted theme stays muted even when it goes quiet.

- leaderboard horse-race posts
- crypto-adjacent AI hype
- funding-round-only news with no technical substance

## entities

Specific orgs, people, and projects to track by name.

- placeholder-org
- placeholder-project
- placeholder-person

## stack

Your tools, so tooling news about them ranks up.

- placeholder-language
- placeholder-framework
- placeholder-data-stack
- placeholder-infra

## horizon

An altitude hint for the ranking model.

- production-grade depth over demos

## provenance

A record of how this profile was built, written by the artifact on each generation.

- generated: 2026-06-10
- fed_by: 2026-05-12, 2026-05-28, 2026-06-03, 2026-06-10
- last_change: rose agentic systems and MCP, retrieval and RAG; decayed consumer AI gadgets; dropped none; added none
