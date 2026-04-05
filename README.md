# App Store Product Researcher

An agent skill that researches App Store niches using real data — competitor analysis, actual user reviews, revenue/download estimates — and delivers a validated app idea with a go/no-go score.

Built on the [Agent Skills open standard](https://agentskills.io) — works with Claude Code, OpenAI Codex, Cursor, Gemini CLI, GitHub Copilot, and [30+ other AI coding agents](https://agentskills.io).

Built for indie developers and product strategists who want to validate an app idea in minutes, not weeks.

## What It Does

Give it a niche (e.g., "Quit Vaping", "Digital Detox", "Intermittent Fasting") and it runs a 5-step research pipeline:

1. **Find Top Competitors** — Searches the iTunes API with multiple keyword angles, fetches real monthly revenue and download estimates from Sensor Tower, and tags apps as Direct vs. Adjacent competitors
2. **Pull Real User Reviews** — Fetches the 50 most recent reviews for the top 3 apps via the iTunes RSS feed. Computes a recent sentiment score and compares it to the overall App Store rating to detect declining apps
3. **Identify the Gap** — Analyzes review data to find the single biggest unmet need, what all top apps consistently get wrong, what would make users switch, and what emotional pain goes unsolved
4. **Generate a Winning App Idea** — Produces a concrete concept with 3 name options, 3-5 core features mapped to real complaints, onboarding flow, monetization strategy, and a viral video concept
5. **Validation Score** — Rates the idea out of 10 across pain severity, market size, competition gap, monetization potential, and build difficulty. Gives a brutally honest build/skip verdict

## Compatible Agents

This skill follows the Agent Skills standard (`SKILL.md` + bundled scripts). It works with any agent that supports:

- Shell execution (for the bundled `scripts/`)
- Web search (for competitor discovery)
- Structured reasoning (for gap analysis and idea generation)

| Agent | How to Use |
|-------|-----------|
| **Claude Code** | Install as plugin or place in project directory. Invoke with `/app-store-product-researcher "niche"` |
| **OpenAI Codex** | Place in your repo. Codex reads SKILL.md and executes the bundled scripts via its sandbox |
| **Cursor** | Add to project. Reference SKILL.md in your prompt or let Cursor auto-discover it |
| **Gemini CLI** | Place in project. Gemini reads SKILL.md as context for task execution |
| **GitHub Copilot** | Add to workspace. Copilot can follow the SKILL.md workflow |
| **Any Agent Skills-compatible agent** | Place in project root. The agent reads SKILL.md and has access to `scripts/` |

## Prompting Guide

The skill triggers automatically in Claude Code when your prompt matches its description. For other agents, or when you want explicit control, use natural language.

### Quick prompts

```
Research the "Quit Vaping" niche on the App Store and tell me if it's worth building an app for.
```

```
Find the top 5 competitors in the "habit tracker" App Store niche, pull their reviews,
and identify the biggest gap.
```

```
I want to build an iOS app for anxiety relief. Analyze the competition,
show me what users complain about, and give me a validated app idea.
```

### Detailed prompts (for best results)

```
Use the app-store-product-researcher skill to analyze the "Digital Detox" niche.
Run all 5 steps:
1. Search for competitors using multiple keyword angles (digital detox, screen time,
   phone addiction, app blocker)
2. Fetch Sensor Tower revenue/download estimates for the top 10
3. Pull the last 50 reviews for the top 3 apps and check if recent sentiment
   diverges from their overall rating
4. Identify the biggest unmet need based on real review complaints
5. Give me a concrete app idea with a validation score out of 10

Use the bundled scripts in scripts/ for all API calls.
Be brutally honest — I'd rather skip a bad niche than waste a week.
```

### Comparative research

```
Run the app store researcher on these 3 niches and compare them:
"Quit Vaping", "Digital Detox", "Habit Tracker".
Which one has the best competition gap and monetization potential?
```

### Focusing on specific steps

```
Just run Step 1 and Step 2 of the app store researcher for "intermittent fasting".
I only need the competitor landscape and review analysis, not the app idea.
```

```
I already know the competitors. Run fetch_reviews.sh for these App IDs:
1497465230, 1644737181, 1541027222
Then analyze the reviews and identify the gap.
```

### Tips for any agent

- **Name the niche explicitly** — "Research the 'Quit Vaping' niche" works better than "find me an app idea"
- **Reference the scripts** — Mentioning "use the bundled scripts" or "run fetch_app_stats.sh" helps agents find the right tools
- **Ask for honesty** — Including "be brutally honest" or "tell me if this niche is saturated" activates the skill's fail-fast guidance
- **Scope the output** — If you only need Steps 1-2, say so. The skill supports partial runs.

## Data Sources

| Source | Script | Auth Required | Data |
|--------|--------|---------------|------|
| [iTunes Search API](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/) | `search_apps.sh` | None | App metadata, ratings, pricing, descriptions |
| [iTunes RSS Reviews](https://rss.marketingtools.apple.com/) | `fetch_reviews.sh` | None | 50 most recent reviews per page (up to 10 pages) |
| [Sensor Tower](https://sensortower.com/) | `fetch_app_stats.sh` | None | Monthly download and revenue estimates, publisher data |

All three APIs are free and require no authentication. Sensor Tower estimates are model-based approximations, not exact figures.

## Project Structure

```
app-store-product-researcher/
  SKILL.md                      # Skill definition — workflow + analysis framework
  scripts/
    search_apps.sh              # Search iTunes for apps by keyword
    fetch_reviews.sh            # Fetch reviews for an app by ID
    fetch_app_stats.sh          # Fetch revenue/download estimates from Sensor Tower
```

## Requirements

- **curl** — for API requests (pre-installed on macOS/Linux)
- **python3** — for URL encoding in search script (pre-installed on macOS)
- **An AI coding agent** — to run the full skill workflow (needs shell access + web search + reasoning)

The scripts can also be used standalone without any agent.

## Usage

### As an Agent Skill

**Claude Code** — install as a plugin or place in your project directory:

```
/app-store-product-researcher "Quit Vaping"
```

**Other agents** — place this repo in your project and prompt naturally:

```
Use the app store product researcher skill to analyze the "Quit Vaping" niche.
Run the scripts in scripts/ for data collection.
```

### Standalone Scripts

You can use the data scripts independently:

**Search for apps by keyword:**

```bash
bash scripts/search_apps.sh "habit tracker" us 25
```

Returns JSON with `trackId`, `trackName`, `averageUserRating`, `userRatingCount`, `price`, `description`, and more.

**Fetch revenue and download estimates:**

```bash
# Single app
bash scripts/fetch_app_stats.sh "1479615245"

# Batch query (comma-separated IDs)
bash scripts/fetch_app_stats.sh "1479615245,577767592,672904239"
```

Returns JSON with `humanized_worldwide_last_month_revenue` and `humanized_worldwide_last_month_downloads` per app, plus ratings, publisher info, and categories.

**Fetch user reviews:**

```bash
# Most recent 50 reviews
bash scripts/fetch_reviews.sh 1479615245

# Specific country and page
bash scripts/fetch_reviews.sh 1479615245 us 2
```

Returns JSON with up to 50 reviews including star rating, title, body, and author. Pages 1-10 available (up to 500 reviews total).

## Example Output

Here's what a typical research run produces (abbreviated):

### Step 1 — Competitors

| App | Type | Mo. Downloads | Mo. Revenue | Rating |
|-----|------|---------------|-------------|--------|
| Opal | Direct | 300k | $700k | 4.79 |
| BePresent | Direct | 200k | $300k | 4.84 |
| ScreenZen | Direct | 100k | $30k | 4.85 |

**Realistic Revenue Ceiling:** $100-300k/month for niche-specific apps.

### Step 2 — Recent Sentiment Check

| App | Overall Rating | Recent 50 Avg | Signal |
|-----|---------------|---------------|--------|
| Opal | 4.79 | 3.42 | Declining |
| BePresent | 4.84 | 3.02 | Severe decline |
| ScreenZen | 4.85 | 4.88 | Thriving |

### Step 5 — Validation Score

| Dimension | Score |
|-----------|-------|
| Pain severity | 9/10 |
| Market size | 8/10 |
| Competition gap | 5/10 |
| Monetization potential | 7/10 |
| Build difficulty | 6/10 |
| **Overall** | **7.0/10** |

## Enhancing with Multi-Agent Support

The current skill runs sequentially — one agent performs all 5 steps. This works but is slow (each API call blocks the next). The [Agent Skills standard](https://claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills) supports multi-agent patterns that could significantly improve speed and depth.

### Current Architecture (Sequential)

```
Main Agent
  ├── Step 1: Search + Sensor Tower  (blocking)
  ├── Step 2: Fetch reviews x3       (blocking, sequential)
  ├── Step 3: Analyze gaps            (blocking)
  ├── Step 4: Generate idea           (blocking)
  └── Step 5: Score                   (blocking)
```

### Enhanced Architecture: Parallel Data Collection

The biggest bottleneck is Step 1 and Step 2 — multiple API calls that don't depend on each other. With `context: fork`, each data collection task runs in an isolated subagent:

```
Main Agent (coordinator)
  ├── Spawn Agent A: "Search iTunes for 'quit vaping' variations, return top 10 app IDs"
  ├── Spawn Agent B: "Search iTunes for 'nicotine addiction' variations, return top 10 app IDs"
  ├── Spawn Agent C: "Web search for 'best quit vaping apps 2025', return app names"
  │
  ├── [Collect results, deduplicate, batch-query Sensor Tower]
  │
  ├── Spawn Agent D: "Fetch + analyze reviews for App ID 1479615245"
  ├── Spawn Agent E: "Fetch + analyze reviews for App ID 577767592"
  ├── Spawn Agent F: "Fetch + analyze reviews for App ID 672904239"
  │
  ├── [Synthesize all review analyses into gap identification]
  │
  └── Steps 3-5: Main agent synthesizes (needs full context)
```

This would cut wall-clock time roughly in half by parallelizing the 3 search queries and 3 review analyses.

### Enhanced Architecture: Multi-Niche Comparison

For users evaluating multiple niches, each niche can run as an independent agent:

```
Coordinator Agent
  ├── Spawn Agent: "Run full 5-step analysis on 'Quit Vaping'"
  ├── Spawn Agent: "Run full 5-step analysis on 'Digital Detox'"
  ├── Spawn Agent: "Run full 5-step analysis on 'Habit Tracker'"
  │
  └── [Compare all 3 results, rank by validation score, recommend best niche]
```

Each agent runs the complete pipeline in isolation (clean context, no cross-contamination), then the coordinator synthesizes.

### Implementation Path

To add multi-agent support in Claude Code, add `context: fork` to SKILL.md frontmatter and create specialized subagent definitions:

```yaml
# .claude/agents/app-review-analyzer.md
---
name: app-review-analyzer
description: Fetches and analyzes App Store reviews for a single app
tools: Bash, Read
---
Fetch reviews using: bash scripts/fetch_reviews.sh $APP_ID
Analyze the reviews and return a structured summary...
```

Then the main SKILL.md orchestrates:

```markdown
For each of the top 3 apps, spawn an app-review-analyzer agent
in the background to analyze reviews in parallel.
```

**Key constraints:**
- Subagents cannot spawn other subagents (no nesting)
- Each subagent starts with a clean context (no conversation history)
- Background agents run concurrently but return results to main context
- Scripts in `scripts/` are available to all subagents via `${CLAUDE_SKILL_DIR}`

### When Multi-Agent Helps vs. Hurts

| Scenario | Recommendation |
|----------|---------------|
| Single niche, quick answer | Sequential (current) — simpler, less overhead |
| Single niche, maximum depth | Parallel data collection — 3 review agents + 3 search agents |
| Comparing 2-3 niches | Parallel niche agents — each runs the full pipeline independently |
| Batch analysis of 10+ niches | Agent team with coordinator — sustained parallelism |
| Quick check on one app | Standalone scripts — no agent needed |

## Key Design Decisions

These were refined through smoke testing across 5 niches:

- **3+ search variations per niche** — Single-keyword searches miss 30-50% of competitors. The skill searches with obvious, adjacent, and solution-oriented terms.
- **Direct vs. Adjacent competitor tagging** — Adjacent giants (e.g., Calm in "white noise" at $4M/month) inflate perceived market size. Niche-specific apps typically earn 5-20x less. The skill separates these to set realistic revenue expectations.
- **Recent sentiment vs. overall rating** — An app with a 4.7 overall rating but a 2.1 average on its last 50 reviews is a declining app. This check consistently revealed the strongest opportunity signals during testing.
- **Sensor Tower for revenue data** — The public Sensor Tower API provides monthly download and revenue estimates without authentication, supporting batch queries of multiple app IDs.
- **Bundled scripts for deterministic work** — API calls are handled by shell scripts rather than being reinvented each run, following the [Agent Skills best practices](https://claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills).

## Tested Niches

The skill has been validated across these niches during development:

| Niche | Competitors Found | Key Insight |
|-------|------------------|-------------|
| Quit Vaping | 10+ | Pricing outrage is the #1 complaint — apps charge nearly as much as the addiction costs |
| Anxiety Relief | 30+ | Market dominated by adjacent meditation giants; niche-specific anxiety apps are underserved |
| Intermittent Fasting | 28+ | Yazio earns $5M/month but has 2.1 recent sentiment — massive decline masked by overall rating |
| White Noise / Sleep | 29+ | Revenue gap is extreme: Calm at $4M vs. niche white noise apps at < $5k |
| Digital Detox | 29+ | Top 2 paid apps (Opal, BePresent) both in trust collapse; free ScreenZen has near-perfect reviews |

## Limitations

- **Revenue/download estimates are approximations.** Sensor Tower uses ML models, not actual sales data. Values are rounded into coarse buckets (e.g., multiple apps may show "100k"). Treat as directional, not precise.
- **Reviews are recent, not comprehensive.** The iTunes RSS feed returns the 50 most recent reviews. For popular apps, this may only cover a few days. For smaller apps, it may span months.
- **US-focused by default.** Scripts default to the US App Store. Pass a country code (e.g., `gb`, `de`, `jp`) as the second argument for other markets.
- **iOS only.** The iTunes APIs and Sensor Tower endpoint used here are for iOS apps. Google Play would require different data sources.
- **Non-English reviews may appear.** The iTunes RSS feed sometimes returns reviews from other locales even when requesting a specific country. The skill flags this when detected.

## License

MIT
