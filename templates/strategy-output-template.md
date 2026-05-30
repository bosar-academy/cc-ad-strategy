# Ad Strategy: [CAMPAIGN THEME]

**Date:** [YYYY-MM-DD]
**Strategy ID:** [YYYY-MM-DD-slug]
**Author:** Claude Code via /ad-strategy
**Status:** Draft for review → ready for /meta-ads handoff
**Inputs used:**
- Business context: [path or summary]
- Competitor research: [path]
- Funnel teardowns: [list of brand-slugs]
- Practitioner playbook: [path]

---

## Executive Summary

[3 sentences. What this campaign aims to achieve. The one big bet. The expected outcome at the metric level.]

---

## Unit Economics

| Metric | Value | Source |
|---|---|---|
| Average order value (AOV) | $[X] | [business context source] |
| Customer lifetime value (LTV) | $[X] | [source] |
| Gross margin | [X]% | [source] |
| Target CAC | $[X] | [playbook rule] |
| Break-even CPL | $[X] | (LTV × margin) / expected close rate |
| Target ROAS | [X.X]x | [playbook rule] |

**Reasoning:** [2-3 sentences explaining how target CAC and ROAS were derived from the unit economics.]

---

## North Star KPIs

The dashboard evaluates against these. If we hit these, the campaign is succeeding.

1. **[KPI 1]** - target: [number], minimum acceptable: [number]
2. **[KPI 2]** - target: [number], minimum acceptable: [number]
3. **[KPI 3]** - target: [number], minimum acceptable: [number]

---

## Campaign Plan

### Campaign 1: [Name in naming convention]

**Objective:** [OUTCOME_LEADS / OUTCOME_SALES / OUTCOME_TRAFFIC etc.]
**Daily budget:** $[X] ([X*100] cents)
**Duration:** [N] days
**Total budget:** $[X]
**Why this campaign:** [1-2 sentences citing competitor finding or playbook rule]

#### Ad Set 1.1: [Name]
- **Audience hypothesis:** [who and why]
- **Targeting:** [country, age, gender, interest stack OR lookalike OR retargeting]
- **Source for this audience:** [competitor X is targeting this, or playbook section Y]
- **Daily budget:** $[X] ([X*100] cents)

#### Ad Set 1.2: [Name]
[...same structure...]

### Campaign 2: [Name]
[...same structure...]

---

## Creative Production Plan

Total assets needed: [N] statics, [N] talking-head video scripts, [N] AI video ads.

### Statics (use /nano-banana)
| Name | Angle | Hook | Format | Source |
|---|---|---|---|---|
| [campaign-short]_STAT_PAIN-AGI_V01 | Pain agitation | "Tired of [X]?" | 1080x1080 | Funnel-spy: competitor A hook |
| [campaign-short]_STAT_BENEFIT_V01 | Benefit-led | "Get [X] in [Y] days" | 1080x1080 | Playbook: high-CTR formula |
| ... | | | | |

### Talking-head video scripts (user records)
| Name | Hook | Body angle | CTA | Source |
|---|---|---|---|---|
| [campaign-short]_VID-UGC_PROOF_V01 | "[hook]" | Case study, 30s | "Apply at [URL]" | Funnel-spy: competitor B mechanic |
| ... | | | | |

### AI video ads (use Higgsfield MCP)
| Name | Concept | Hook | Style | Source |
|---|---|---|---|---|
| [campaign-short]_VID-AI_LIFESTYLE_V01 | [concept] | "[hook]" | Cinematic / editorial / UGC | Playbook: top-performing video pattern |
| ... | | | | |

---

## Tracking Requirements

Before launch, confirm:
- [ ] Meta Pixel firing on landing page: [LP URL]
- [ ] Standard event: `Lead` (or `Purchase` for sales)
- [ ] Custom conversion configured: `[name]` → ID `[to be filled]`
- [ ] UTMs applied to all destination links: `utm_source=meta&utm_campaign=[CAMPAIGN-NAME]&utm_content=[CREATIVE-NAME]`
- [ ] Conversion event registered in Events Manager (for iOS 14+ support)

---

## Success Criteria

### Kill thresholds (auto-flag in dashboard)
| Metric | Ceiling | After spend | Action |
|---|---|---|---|
| CPL | $[X] | $[Y] | Kill creative |
| CTR (link) | < [X]% | $[Y] | Kill or refresh creative |
| ROAS | < [X.X] | $[Y] | Kill ad set |

### Scale thresholds (auto-flag in dashboard)
| Metric | Floor | After spend | Action |
|---|---|---|---|
| ROAS | > [X.X] | $[Y] | Duplicate creative + 50% budget |
| CPL | < $[X] | $[Y] | Increase daily budget 30% |
| CTR (link) | > [X]% | $[Y] | Generate 5 variations of this creative |

### Refresh triggers
- Frequency > 2.5 → refresh creative angle
- 7 days at flat performance → diagnose via /meta-ads insights

---

## Risks and Assumptions

What we are betting on. If any of these is wrong, the campaign may underperform.

1. **[Assumption 1]** - mitigation: [what to do if wrong]
2. **[Assumption 2]** - mitigation: [...]
3. **[Assumption 3]** - mitigation: [...]

---

## Open Questions for the User

[Anything that needs his decision before /meta-ads launch.]

1. [Question 1]
2. [Question 2]

---

# READY FOR /meta-ads HANDOFF

```yaml
strategy_id: [YYYY-MM-DD-slug]
campaigns:
  - name: [CAMPAIGN-NAME]
    objective: OUTCOME_[X]
    daily_budget_cents: [X]
    duration_days: [N]
    optimization_goal: [GOAL]
    promoted_object:
      [field]: "[value]"
    ad_sets:
      - name: [AD-SET-NAME]
        targeting:
          geo_locations: {countries: [...]}
          age_min: [N]
          age_max: [N]
          interests:
            - {name: "[name]"}  # /meta-ads resolves ID via targeting.py search
          publisher_platforms: [facebook, instagram]
          facebook_positions: [feed, reels, story]
          instagram_positions: [stream, reels, story, explore]
          targeting_automation:
            advantage_audience: 0
        creatives:
          - name: [CREATIVE-NAME]
            format: static  # or video-ugc, video-ai, carousel
            asset_path: ./assets/statics/[file].png
            primary_text: |
              [primary text exactly as it should appear]
            headline: "[headline]"
            description: "[description]"
            cta: LEARN_MORE  # or SIGN_UP, SHOP_NOW, APPLY_NOW, etc.
            link_url: "[URL with UTMs]"
kill_thresholds:
  - metric: CPL
    ceiling_dollars: [X]
    after_spend_dollars: [Y]
scale_thresholds:
  - metric: ROAS
    floor: [X.X]
    after_spend_dollars: [Y]
    action: duplicate_and_increase_budget_50pct
tracking:
  pixel_id: "[ID]"
  custom_conversion_id: "[ID]"
  required_utms: ["source", "campaign", "content"]
```

**Next step:** `/meta-ads launch --strategy [path-to-this-file]`
