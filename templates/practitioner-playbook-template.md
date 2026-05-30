# Media Buying Practitioner Playbook

This is the knowledge base the /ad-strategy skill operates from. It is the difference between Claude doing theoretical marketing and Claude doing what an actual media buyer would do.

**How to fill this:** record calls with a real media-buying agency or consultant. Transcribe them. Extract the rules they apply. Paste the rules below, organized by section. Cite the source (call date or person) where useful.

**Update cadence:** whenever you learn a new rule that contradicts or refines an existing one. This file should evolve.

---

## 1. Account Structure Principles

How to organize campaigns, ad sets, and ads.

### Campaign-level decisions
- **When to use CBO (Campaign Budget Optimization):** [fill in - usually when running 3+ similar ad sets and you want Meta to allocate]
- **When to use ABO (Ad Set Budget Optimization):** [fill in - usually when testing distinct audiences with controlled budgets]
- **Max campaigns running simultaneously:** [fill in - playbook rule]
- **Min/max ad sets per campaign:** [fill in]
- **Min/max ads per ad set:** [fill in - common rule: 3-5 creatives per ad set, max]

### Objective selection rules
- **Lead generation funnels:** [which objective + why]
- **Direct purchase / ecom:** [...]
- **Webinar / VSL signups:** [...]
- **Awareness / top-of-funnel:** [...]
- **Retargeting:** [...]

---

## 2. Targeting Principles

### Broad vs interest-based
- **When to go broad (no interests):** [fill in - usually when you have strong creatives + large budget + good signal]
- **When to use interest stacks:** [fill in - usually for cold testing, small budgets, niche products]
- **Interest stack size:** [fill in - typically 3-5 interests, related but not identical]

### Lookalike audiences
- **When to use 1% LAL:** [...]
- **When to use 3-5% LAL:** [...]
- **Min source audience size:** [...] (Meta requires 100, agency rules typically demand more)
- **Best source audiences in priority order:** [...] (e.g., purchasers > leads > website visitors > video viewers)

### Custom audiences
- **Retargeting windows (7, 14, 30, 90, 180 days):** [when to use each]
- **Engagement audiences (FB/IG):** [...]
- **Video view audiences (25%, 50%, 75%, 95%):** [...]

### Exclusions
- **Always exclude:** [list - existing customers, recent purchasers, etc.]
- **Sometimes exclude:** [list]

### Geography / demographics
- **Country-level vs city-level:** [...]
- **Age bracket rules:** [...]
- **Gender targeting:** [...]

---

## 3. Creative Principles

This is usually where campaigns are won or lost.

### Winning hook formulas
- [Hook formula 1] - e.g., "Pain agitation + solution tease"
- [Hook formula 2] - e.g., "Pattern interrupt question"
- [Hook formula 3] - e.g., "Bold claim + proof"
- [Hook formula 4] - e.g., "Curiosity gap"
- [Hook formula 5] - e.g., "Specific result number"

### Body structure
- **Static ads:** [layout principles, copy length, where the headline goes, etc.]
- **Talking-head videos:** [structure - hook in first 3 sec, body 15-30 sec, CTA last 3-5 sec]
- **AI / no-talking-head videos:** [pacing, music, motion principles]
- **Carousels:** [number of cards, when to use, copy on each card]

### CTA patterns
- **Top-of-funnel:** [LEARN_MORE, WATCH_MORE]
- **Mid-funnel:** [SIGN_UP, SUBSCRIBE]
- **Bottom-of-funnel:** [APPLY_NOW, SHOP_NOW]
- **Webinar:** [SIGN_UP with urgency in copy]

### Creative refresh rules
- **Frequency threshold for refresh:** [typically 2.5x for cold, higher for retargeting]
- **Time threshold for refresh:** [typically 7-14 days]
- **Performance threshold:** [if CTR drops X% from peak, refresh]

---

## 4. Budget Principles

### Test budgets
- **Cold test starting budget per ad set per day:** $[X]
- **Min spend before kill decision:** $[X] (typically 2-3x target CPA)
- **Min spend before scale decision:** $[X]

### Scale rules
- **Vertical scale (increase budget):** [rule - typically 20-30% every 2-3 days, never more or you reset learning]
- **Horizontal scale (duplicate ad set):** [when to do this vs vertical]
- **When to launch a second campaign at scale:** [...]

### Kill rules
- **Hard kill (creative):** [CPL > X after $Y spend, CTR < X%, etc.]
- **Soft kill (audience):** [...]
- **Campaign kill:** [...]

### Bid strategy
- **Default:** LOWEST_COST_WITHOUT_CAP (Meta auto-bids)
- **When to use cost cap:** [...]
- **When to use bid cap:** [...]

---

## 5. Metric Thresholds

### By objective

#### Lead generation
- **Target CPL:** $[X] (industry-specific)
- **Acceptable CPL ceiling:** $[X]
- **Target CTR (link):** > [X]%
- **Target landing page conversion:** > [X]%

#### Sales
- **Target ROAS:** [X.X]x
- **Minimum acceptable ROAS:** [X.X]x
- **Target purchase rate:** [X]%

#### Traffic
- **Target CPC:** < $[X]
- **Target CTR (link):** > [X]%

#### Awareness / video views
- **Target CPM:** < $[X]
- **Target ThruPlay rate:** > [X]%
- **Target hook rate (3s view rate):** > [X]%

### Cross-metric red flags
- High CTR + low conversion: [diagnose to LP or offer]
- Low CTR + good conversion: [diagnose to creative]
- High frequency + dropping CTR: [creative fatigue]

---

## 6. Common Mistakes to Avoid

[Things the agency explicitly warned against. Be specific.]

- [Mistake 1] - why it happens, why it costs money
- [Mistake 2]
- [Mistake 3]
- [Mistake 4]
- [Mistake 5]

Examples to think about:
- Killing a creative too fast (before statistical significance)
- Scaling too aggressively (resets learning phase)
- Testing too many things at once (cannot isolate winning variable)
- Ignoring the landing page when ads underperform
- Building audiences with too much overlap (audience cannibalization)
- Setting objectives that do not match the actual desired action

---

## 7. Reporting Cadence

How often to check, what to look for.

- **Daily:** [...] (typically spend pacing, no major creative decisions)
- **Every 2-3 days:** [...] (kill obvious losers, scale obvious winners)
- **Weekly:** [...] (creative refresh review, audience rotation)
- **Monthly:** [...] (strategic review, unit economics check)

---

## 8. Industry-Specific Notes

[If your business is in a specific vertical, capture the rules that apply specifically to it. Otherwise leave blank.]

### [Vertical 1, e.g., Coaching / High-ticket info]
- Typical CPL ranges: $[X-Y]
- Typical close rate: [X]%
- Sales-call-required mechanic: [...]

### [Vertical 2, e.g., E-commerce]
- Typical AOV-to-CPA ratio: [...]
- Catalog vs prospecting campaign split: [...]

---

## 9. Source Notes

| Source | Date | Topic |
|---|---|---|
| [agency name] call | YYYY-MM-DD | [what was covered] |
| [consultant name] | YYYY-MM-DD | [topic] |
| [recorded workshop] | YYYY-MM-DD | [topic] |

---

## How /ad-strategy uses this file

When you run `/ad-strategy`, the skill reads this playbook and uses every rule above to ground its recommendations. Every "do X" in the output strategy will cite which section of this playbook it came from. That citation is the proof that the strategy is grounded, not invented.

If a section is empty or thin, the resulting strategy will be thin in that area. The skill will explicitly flag it.
