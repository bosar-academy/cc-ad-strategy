---
name: ad-strategy
description: Build a complete ad strategy brief for Meta campaigns. Use when the user says "/ad-strategy", "build the ad strategy", "create campaign strategy", "plan the next campaign", or after /competitor-discovery and /funnel-spy have produced research. Synthesizes competitor research, funnel teardowns, business context, and a media-buying practitioner playbook into a full campaign brief that the /meta-ads skill can execute against.
argument-hint: [campaign-theme-or-goal]
---

# Ad Strategy

Build Meta ad campaigns by feeding Claude four inputs and getting a full strategy brief out the other end. The brief is what `/meta-ads` consumes downstream to launch the actual campaigns.

**This skill writes a strategy. It does not launch anything.** Launching is `/meta-ads`.

## The four inputs

1. **Business context** - the offer, ICP, pricing, brand voice, examples. Loaded from project context files (CLAUDE.md, memory/*.md, voice/*.md).
2. **Competitor research** - output from `/competitor-discovery` (ranked competitors with creative hooks).
3. **Funnel teardowns** - output from `/funnel-spy` (7-section teardown, especially MODEL/DIFFERENTIATE/AVOID).
4. **Media-buying playbook** - real practitioner knowledge. Without this, the skill refuses to run. See "Practitioner playbook" section below.

If any input is missing, ask the user where to find it OR explain how to add it. Do not invent.

## Iron rules

- **No playbook, no strategy.** If `~/.claude/context/media-buying-playbook.md` (or project-level override) is absent, stop and tell the user to create one from the template at `~/.claude/skills/ad-strategy/templates/practitioner-playbook-template.md`. Generic LLM strategy without practitioner grounding is exactly what this skill exists to prevent.
- **Budgets in BOTH dollars and cents.** Dollars for human review. Cents in the YAML handoff block (so `/meta-ads` can pass them straight to the CLI). Triple-check the conversion.
- **Targets BEFORE launch.** Every campaign and ad set must have explicit kill thresholds (CPL ceiling, ROAS floor) and scale thresholds. No vague "good performance" language.
- **Naming convention is mandatory.** Every campaign, ad set, and creative gets a structured name. The dashboard parses these later. See naming section.
- **Honest about confidence.** When a creative angle or audience comes from an inference rather than data, tag it `(low confidence - test small)`.
- **Output is a doc, not a campaign.** Save the strategy file, summarize the key decisions, and tell the user the next step is `/meta-ads` with the handoff block.

## Step-by-step workflow

### Step 1 - Gather inputs

Walk through each of the 4 inputs. For each, either:
- Confirm the path/file exists and read it, or
- Ask the user where it is, or
- Tell the user it is missing and what to do.

Standard locations to check first:
- Business context: current working directory's `CLAUDE.md`, `memory/*.md`, `voice/*.md`
- Competitor research: `~/competitor-research/<niche>/<latest-date>/`
- Funnel teardowns: `~/competitor-research/<brand-slug>/<latest-date>/funnel-teardown.md`
- Practitioner playbook: `~/.claude/context/media-buying-playbook.md` (override allowed via project-level `.ad-strategy/playbook.md`)

### Step 2 - Confirm the campaign goal

Ask the user (if not given as argument):
- What is the primary objective? (Sales? Leads? Traffic? Awareness?)
- What is the total budget cap and over what window?
- Is there a specific offer/promotion this is driving toward?
- Any audiences they definitely want in or out?

Do not skip this. Vague briefs produce vague strategies.

### Step 3 - Synthesize the strategy

Use the output template at `~/.claude/skills/ad-strategy/templates/strategy-output-template.md` as the skeleton.

For each section, ground every recommendation in one of the four inputs:
- "Run interest-stack of X, Y, Z" → cite the competitor or playbook source
- "Hook angle: pain agitation around X" → cite the funnel teardown finding
- "Daily budget $30 to start" → cite the playbook test-budget rule
- "Kill if CPL > $25" → cite the unit economics from business context

If you cannot ground a recommendation, do not include it. Or include it with `(low confidence - test small)`.

### Step 4 - Write the strategy doc

Output path (default): `./marketing/strategies/[YYYY-MM-DD]-[campaign-theme-slug]/strategy.md`

If `./marketing/strategies/` does not exist, create it. Or ask the user where to put it.

The file structure (see template for full detail):
1. Executive summary (3 sentences)
2. Unit economics
3. North Star KPIs (3-5 metrics with explicit numeric thresholds)
4. Campaign plan (one block per campaign)
5. Creative production plan (exact list of statics + videos + scripts needed)
6. Tracking requirements
7. Success criteria (kill + scale thresholds)
8. **Handoff block** (YAML, ready for `/meta-ads` to consume)

### Step 5 - Summarize to the user

Chat output should be under 400 words. Cover:
- One-line summary of the strategy
- Number of campaigns and total budget
- Top 3 creative angles selected and why
- Top 3 risks/assumptions to validate
- The file path
- The next step: "When ready, run `/meta-ads` and point it at this strategy file."

## Naming convention

Aligns with `/meta-ads` so the dashboard can parse downstream.

**Campaign:** `[OBJECTIVE]_[PRIMARY-AUDIENCE]_[YYYY-MM-DD]`
Examples:
- `LEADS_BIZ-OWNERS-US_2026-05-25`
- `TRAFFIC_LOOKALIKE-1PCT_2026-05-26`
- `SALES_RETARGETING-30D_2026-05-27`

**Ad set:** `[CAMPAIGN-SHORT]_[AUDIENCE-SLICE]_[ANGLE-SLUG]`
Examples:
- `LEADS-BIZOWN-0525_INT-STACK-A_PAIN-AGITATION`
- `LEADS-BIZOWN-0525_LOOKALIKE-1PCT_BENEFIT-LED`

**Creative:** `[CAMPAIGN-SHORT]_[FORMAT]_[ANGLE]_[VARIANT]`
- Format codes: `STAT` (static), `VID-UGC` (talking head), `VID-AI` (Higgsfield), `CAR` (carousel)
- Examples:
  - `LEADS-BIZOWN-0525_STAT_PAIN-AGI_V01`
  - `LEADS-BIZOWN-0525_VID-AI_BENEFIT_V02`

Keep slugs short but readable. Avoid abbreviations that need a decoder.

## Practitioner playbook

This is the most important input. It is what separates this skill from generic AI strategy advice.

The playbook lives at `~/.claude/context/media-buying-playbook.md` by default. A project-level override goes at `<project>/.ad-strategy/playbook.md`.

If absent, generate from `~/.claude/skills/ad-strategy/templates/practitioner-playbook-template.md`. The template has all the sections a real media-buying agency playbook should cover:
- Account structure principles (CBO vs ABO, campaign count, ad set count)
- Targeting principles (broad vs interest stacks, lookalike usage, exclusions)
- Creative principles (winning hook formulas, body structure, CTA patterns)
- Budget principles (test budgets, scale rules, kill thresholds)
- Metric thresholds by objective and industry
- Common mistakes to avoid
- Naming conventions
- Reporting cadence

The recommended way to fill this: record calls with a real media-buying agency or consultant you trust, transcribe them, and paste the rules into the template. AI-generated strategy without practitioner grounding is theoretical and lossy. A starter version of this playbook is shipped at `templates/starter-playbook.md` so the skill runs on first install - but for real strategy work, replace it with your own.

## Output handoff block (YAML)

The strategy doc ends with a YAML block that `/meta-ads` can read directly:

```yaml
# READY FOR /meta-ads HANDOFF
strategy_id: 2026-05-25-leads-q2
campaigns:
  - name: LEADS_BIZ-OWNERS-US_2026-05-25
    objective: OUTCOME_LEADS
    daily_budget_cents: 5000  # $50/day
    duration_days: 14
    optimization_goal: OFFSITE_CONVERSIONS
    promoted_object:
      custom_conversion_id: "YOUR_CUSTOM_CONVERSION_ID"
    ad_sets:
      - name: LEADS-BIZOWN-0525_INT-STACK-A_PAIN-AGITATION
        targeting:
          geo_locations: {countries: [US]}
          age_min: 30
          age_max: 55
          interests:
            - {name: "Entrepreneurship"}
            - {name: "Small business"}
          publisher_platforms: [facebook, instagram]
        creatives:
          - name: LEADS-BIZOWN-0525_STAT_PAIN-AGI_V01
            format: static
            asset_path: ./assets/statics/pain-agi-v01.png
            primary_text: "..."
            headline: "..."
            cta: LEARN_MORE
            link_url: "https://..."
kill_thresholds:
  - metric: CPL
    ceiling_dollars: 25
    after_spend_dollars: 200
scale_thresholds:
  - metric: ROAS
    floor: 2.5
    action: duplicate_and_increase_budget_50pct
```

If interest IDs are needed, the strategy notes "to be resolved" and `/meta-ads` runs `targeting.py search` at launch time. Do not invent interest IDs.

## When to use vs not use this skill

**Use it for:**
- Building a new campaign brief from scratch
- After `/competitor-discovery` + `/funnel-spy` have produced fresh research
- When the user wants a structured plan before launching anything
- When iterating on a previous strategy (read old strategy, build a v2)

**Don't use it for:**
- Launching campaigns - that's `/meta-ads`
- Quick "run a $20 test" briefs - go straight to `/meta-ads`
- Asset generation - that's `/nano-banana` (statics) or Higgsfield MCP (video)
- Funnel/landing-page building - that's a different prompt entirely

## Quick reference

| Operation | What to do |
|---|---|
| Run with theme | Ask for objective, budget, window. Gather 4 inputs. Synthesize. Output. |
| Missing playbook | Stop. Generate template. Tell the user to fill it. |
| Missing competitor research | Run `/competitor-discovery` first, or ask the user to point at existing research. |
| Missing funnel teardown | Run `/funnel-spy` on top competitor first, or skip with note. |
| Updating an old strategy | Read previous strategy file. Build v2. Note what changed and why. |
| Handoff to /meta-ads | "Run `/meta-ads` with this file: `[path]`. The YAML block at the bottom is the handoff." |

## Common gotchas

- **Generic strategy output.** If the output reads like a marketing textbook, the playbook input was thin. Push back on the user to deepen the playbook.
- **Interest IDs hallucinated.** Never invent Meta interest IDs. The strategy names them, `/meta-ads` resolves them at launch via `targeting.py search`.
- **Budget cents mismatch.** Double-check every `daily_budget_cents` against the dollar amount above it.
- **No kill threshold.** Every campaign MUST have a clear kill threshold. "Use judgment" is not a threshold.
- **Forgot the playbook citation.** When grounding a recommendation, name which playbook section it came from. This forces honesty.
