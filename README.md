# App Store Product Researcher

A Claude Code skill that researches App Store niches using real data — competitor analysis, actual user reviews, revenue/download estimates — and delivers a validated app idea with a go/no-go score.

Built for indie developers and product strategists who want to validate an app idea in minutes, not weeks.

## What It Does

Give it a niche (e.g., "Quit Vaping", "Digital Detox", "Intermittent Fasting") and it runs a 5-step research pipeline:

1. **Find Top Competitors** — Searches the iTunes API with multiple keyword angles, fetches real monthly revenue and download estimates from Sensor Tower, and tags apps as Direct vs. Adjacent competitors
2. **Pull Real User Reviews** — Fetches the 50 most recent reviews for the top 3 apps via the iTunes RSS feed. Computes a recent sentiment score and compares it to the overall App Store rating to detect declining apps
3. **Identify the Gap** — Analyzes review data to find the single biggest unmet need, what all top apps consistently get wrong, what would make users switch, and what emotional pain goes unsolved
4. **Generate a Winning App Idea** — Produces a concrete concept with 3 name options, 3-5 core features mapped to real complaints, onboarding flow, monetization strategy, and a viral video concept
5. **Validation Score** — Rates the idea out of 10 across pain severity, market size, competition gap, monetization potential, and build difficulty. Gives a brutally honest build/skip verdict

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
- **Claude Code** — to run the full skill workflow (uses WebSearch + Bash + analysis)

The scripts can also be used standalone without Claude Code.

## Usage

### As a Claude Code Skill

Install as a plugin or place in your project directory, then invoke:

```
/app-store-product-researcher "Quit Vaping"
```

Claude will run all 5 steps automatically — searching for competitors, fetching reviews, analyzing gaps, and generating a validated app concept.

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

## Key Design Decisions

These were refined through smoke testing across 5 niches:

- **3+ search variations per niche** — Single-keyword searches miss 30-50% of competitors. The skill searches with obvious, adjacent, and solution-oriented terms.
- **Direct vs. Adjacent competitor tagging** — Adjacent giants (e.g., Calm in "white noise" at $4M/month) inflate perceived market size. Niche-specific apps typically earn 5-20x less. The skill separates these to set realistic revenue expectations.
- **Recent sentiment vs. overall rating** — An app with a 4.7 overall rating but a 2.1 average on its last 50 reviews is a declining app. This check consistently revealed the strongest opportunity signals during testing.
- **Sensor Tower for revenue data** — The public Sensor Tower API provides monthly download and revenue estimates without authentication, supporting batch queries of multiple app IDs.
- **Bundled scripts for deterministic work** — API calls are handled by shell scripts rather than being reinvented each run, following the [Claude Code skill best practices](https://claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills).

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
