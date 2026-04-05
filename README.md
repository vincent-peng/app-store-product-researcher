# App Store Product Researcher

An [Agent Skills](https://agentskills.io)-compatible skill that validates App Store niche ideas using real data — competitor revenue/downloads, actual user reviews, gap analysis — and delivers a go/no-go verdict.

Works with Claude Code, OpenAI Codex, Cursor, Gemini CLI, GitHub Copilot, and [30+ AI coding agents](https://agentskills.io).

## How It Works

Give it a niche and it runs a 5-step pipeline:

1. **Competitors** — Multi-keyword iTunes search + Sensor Tower revenue/download estimates. Tags apps as Direct vs. Adjacent.
2. **Reviews** — Pulls 50 recent reviews per app via iTunes RSS. Compares recent sentiment to overall rating to detect declining apps.
3. **Gap Analysis** — Finds the biggest unmet need, consistent failures, switching triggers, and unsolved emotional pain.
4. **App Idea** — 3 name options, core features mapped to real complaints, onboarding, monetization, and a viral video concept.
5. **Validation Score** — Rates pain severity, market size, competition gap, monetization potential, and build difficulty. Brutally honest build/skip verdict.

## Quick Start

**Claude Code:**
```
/app-store-product-researcher "Quit Vaping"
```

**Any other agent** — place this repo in your project and prompt:
```
Research the "Quit Vaping" niche on the App Store. Use the scripts in scripts/
for data collection. Be brutally honest — tell me if this niche is saturated.
```

## Scripts

All APIs are free, no auth required. Scripts work standalone or via agents.

| Script | Source | Usage |
|--------|--------|-------|
| `search_apps.sh` | iTunes Search API | `bash scripts/search_apps.sh "habit tracker" [country] [limit]` |
| `fetch_app_stats.sh` | Sensor Tower | `bash scripts/fetch_app_stats.sh "ID1,ID2,ID3"` |
| `fetch_reviews.sh` | iTunes RSS | `bash scripts/fetch_reviews.sh APP_ID [country] [page]` |

`fetch_app_stats.sh` returns monthly download/revenue estimates. Supports batch queries (comma-separated IDs). Values are Sensor Tower model estimates rounded into coarse buckets.

<details>
<summary><strong>Prompting tips</strong></summary>

- **Name the niche explicitly** — "Research the 'Quit Vaping' niche" beats "find me an app idea"
- **Reference the scripts** — "use the bundled scripts" or "run fetch_app_stats.sh" helps agents find tools
- **Ask for honesty** — "be brutally honest" or "tell me if saturated" activates fail-fast guidance
- **Scope the output** — "Just run Steps 1-2" works. The skill supports partial runs
- **Compare niches** — "Run the researcher on 'Quit Vaping', 'Digital Detox', 'Habit Tracker' and compare"
- **Use specific IDs** — "Run fetch_reviews.sh for 1497465230, 1644737181 and analyze the gap"

</details>

## Example Output

From a "Digital Detox" research run (abbreviated):

| App | Type | Mo. Downloads | Mo. Revenue | Overall | Recent Avg | Signal |
|-----|------|---------------|-------------|---------|------------|--------|
| Opal | Direct | 300k | $700k | 4.79 | 3.42 | Declining |
| BePresent | Direct | 200k | $300k | 4.84 | 3.02 | Severe decline |
| ScreenZen | Direct | 100k | $30k | 4.85 | 4.88 | Thriving |

**Validation:** Pain 9 / Market 8 / Gap 5 / Monetization 7 / Build 6 = **7.0/10** — "Build if you have a strong differentiation story. ScreenZen already owns the honest-free position."

## Multi-Agent Support

The skill supports parallel execution for faster and deeper analysis:

```
Coordinator
  ├── 3 Search Agents (parallel)     ← different keyword angles
  ├── Batch Sensor Tower query
  ├── 3 Review Agents (parallel)     ← one per competitor
  └── Synthesize → Gap → Idea → Score
```

**Tested results:** 3 parallel search agents completed in ~22s (vs ~60s sequential). 3 parallel review agents in ~105s (vs ~190s). Overall **~2x speedup** with better depth (one agent proactively fetched 150 reviews instead of 50).

<details>
<summary><strong>Implementation details</strong></summary>

Create subagent definitions in `.claude/agents/`:

```yaml
# .claude/agents/app-review-analyzer.md
---
name: app-review-analyzer
tools: Bash, Read
---
Fetch reviews using: bash scripts/fetch_reviews.sh $APP_ID
Analyze and return a structured summary...
```

**Constraints:** Subagents can't nest. Each starts with clean context. Scripts available via `${CLAUDE_SKILL_DIR}`.

| Scenario | Approach |
|----------|----------|
| Single niche, quick | Sequential — less overhead |
| Single niche, deep | Parallel search + review agents |
| Comparing niches | One agent per niche, coordinator ranks |
| One app check | Standalone scripts, no agent needed |

</details>

## Design Decisions

Refined through testing across 6 niches (Quit Vaping, Anxiety Relief, Intermittent Fasting, White Noise, Digital Detox, Pet Training):

- **3+ search variations** — Single keywords miss 30-50% of competitors
- **Direct vs. Adjacent tagging** — Adjacent giants inflate market size 5-20x. Niche apps earn far less than Calm ($4M) or MyFitnessPal ($12M)
- **Recent sentiment check** — The single most valuable signal. Yazio: 4.7 overall but 2.1 recent. Every niche had at least one leader in decline.
- **Bundled scripts** — Deterministic API work in shell, not reinvented per run

## Limitations

- Revenue/download estimates are **approximations** (Sensor Tower ML models, coarse buckets)
- Reviews are the **most recent** 50 — may cover days for popular apps, months for small ones
- **US App Store** by default. Pass country code (`gb`, `de`, `jp`) as second arg
- **iOS only**. Google Play needs different data sources
- iTunes RSS may return **non-English reviews** even for US feed

## License

MIT
