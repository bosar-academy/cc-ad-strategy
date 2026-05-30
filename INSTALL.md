# Part 1: What You're Getting

A Claude Code skill that turns competitor research + your business context into a real, executable Meta ad strategy brief - the kind a media buyer would write, not a generic AI marketing essay.

I walk through this skill in the Meta Ads + Claude Code video here: https://youtu.be/_TODO_VIDEO_URL_

This is the skill that sits between research (`/competitor-discovery` + `/funnel-spy`) and execution (`/meta-ads`). It takes everything you know about your business + everything you learned about competitors and produces a campaign brief with explicit budgets, target metrics, kill thresholds, scale thresholds, creative angle list, and a YAML handoff block that `/meta-ads` can launch directly.

## What It Does

You give it a campaign theme or goal. It:

1. **Reads your business context** (your CLAUDE.md + context files, built by `/business-context-setup`)
2. **Reads your competitor research** (from `/competitor-discovery`)
3. **Reads your funnel teardowns** (from `/funnel-spy`)
4. **Applies the media-buying playbook** (a generic starter ships with the skill - you can replace it with your own real practitioner notes for sharper strategy)
5. **Produces a full strategy doc** with:
   - Executive summary
   - Unit economics
   - North Star KPIs (3-5 metrics with explicit numeric thresholds)
   - Campaign plan (one block per campaign, with audience, budget, duration, why)
   - Creative production plan (exact list of statics + UGC videos + AI videos with hooks and angles)
   - Tracking requirements
   - Success criteria (kill + scale thresholds)
   - **YAML handoff block** ready for `/meta-ads` to consume

Every recommendation cites which input it came from (competitor X is doing this, playbook section Y says to do that, your unit economics say CPL ceiling is Z). No hallucinated "trust me" strategy.

## Iron Rules Baked In

- **No playbook, no strategy.** If `~/.claude/context/media-buying-playbook.md` is missing, the skill installs the starter playbook for you so first run never errors.
- **Budgets in BOTH dollars AND cents.** Dollars for human review, cents in YAML for `/meta-ads`.
- **Targets BEFORE launch.** Every campaign has explicit kill + scale thresholds. No vague "good performance" language.
- **Naming convention is mandatory.** `[OBJECTIVE]_[AUDIENCE]_[DATE]` for campaigns. The dashboard parses these later.
- **Honest about confidence.** Recommendations from inference (not data) are tagged `(low confidence - test small)`.

## Why The Playbook Matters

Out of the box, Claude will write generic marketing-textbook strategy. That's not what you want. You want what an actual media buyer would do.

**The fix:** the skill is gated on a "media buying playbook" file that captures real practitioner rules - how to structure CBO vs ABO, when to use lookalikes, what frequency triggers refresh, what CPL is acceptable for your industry.

The starter playbook (shipped with this skill) covers all 9 sections with widely-known industry baselines, sourced from Meta's own docs + Alex Hormozy's hook framework + standard media-buying patterns. This makes the skill run on first install.

For sharp strategy, **overwrite it with your own:** record calls with a media buyer you trust, transcribe them, paste the rules in. The skill produces sharper output when grounded in your real practitioner data.

## What You Need

- **Claude Code** - https://claude.ai/code
- (Recommended) **`/business-context-setup`** installed first - the skill reads your CLAUDE.md + context files
- (Recommended) **`/competitor-discovery`** + **`/funnel-spy`** outputs - the skill reads from `~/competitor-research/`

The skill works without any of those (it'll ask you to paste context inline), but it's much sharper with them.

---

# Part 2: Copy-Paste This Into Claude Code

```
I want you to install the ad-strategy Claude Code skill from https://github.com/bosar-academy/cc-ad-strategy and walk me through setup.

Step 1 - Install the skill:

Run:
  git clone https://github.com/bosar-academy/cc-ad-strategy ~/.claude/skills/ad-strategy

Confirm the folder exists at ~/.claude/skills/ad-strategy/ with SKILL.md inside.

Step 2 - Install the starter playbook:

Run:
  mkdir -p ~/.claude/context
  cp ~/.claude/skills/ad-strategy/templates/starter-playbook.md ~/.claude/context/media-buying-playbook.md

This installs a generic baseline playbook so /ad-strategy runs on first install. The starter is widely-known industry rules (Meta's own docs, Alex Hormozy hooks, standard media-buying patterns).

Confirm the file exists:
  ls -la ~/.claude/context/media-buying-playbook.md

Step 3 - Ask me about my real playbook (optional):

Ask me: "Do you have real media-buying call transcripts, agency consulting notes, or a private playbook you'd like to use instead of the generic starter? (paste path / paste text / skip)"

If I provide content, append it to ~/.claude/context/media-buying-playbook.md under a new section labeled "## My Practitioner Notes" so it overrides the generic rules.

If I skip, remind me I can replace ~/.claude/context/media-buying-playbook.md anytime with my own notes - the skill produces sharper strategy when grounded in real practitioner data.

Step 4 - Smoke test:

Run /ad-strategy against a stubbed brief to confirm the skill activates and produces output. Use this brief:

"Theme: cold lead generation campaign for a hypothetical AI coaching offer. Objective: leads (webinar registration). Budget: $50/day for 14 days. Geo: US. ICP: business owners 30-55. Skip competitor research and funnel teardown for the smoke test - just produce the strategy doc using the starter playbook + this brief."

Expected output:
- A strategy.md written under ./marketing/strategies/<today>-ai-coaching-smoke-test/
- Full doc with all 8 sections filled (exec summary, unit econ, KPIs, campaign plan, creative plan, tracking, success criteria, YAML handoff)
- Chat summary under 400 words

Open the strategy.md and confirm it has all 8 sections. If it errored on missing playbook, the install failed - re-check Step 2.

Step 5 - Confirm I'm ready:

Tell me the skill is installed and remind me of the trigger phrases:
- "/ad-strategy <campaign theme or goal>"
- "build the ad strategy for X"
- "create campaign strategy for X"
- "plan the next campaign"

Also remind me:
- /ad-strategy works best AFTER /competitor-discovery and /funnel-spy have produced research it can ground recommendations in
- The output YAML handoff block is what /meta-ads consumes to launch the actual campaign
- For sharper strategy, replace ~/.claude/context/media-buying-playbook.md with my own real practitioner notes

That's it - the skill is ready.
```
