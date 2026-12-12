# Skill Go-To-Market

**Turn a methodology into a SKILL.md someone pays for — including how to actually receive the money from mainland China.**

An agent skill for Claude Code, Cursor, OpenClaw, Codex, and anything that reads `SKILL.md`. A five-step playbook: package it, give it away on GitHub, list it where buyers are, get paid, then verify what actually happened.

<p>
  <img alt="license" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="steps" src="https://img.shields.io/badge/steps-5-blue">
  <img alt="markets" src="https://img.shields.io/badge/marketplaces-4_compared-lightgrey">
  <img alt="payout" src="https://img.shields.io/badge/mainland_payout-covered-brightgreen">
</p>

```bash
npx skills add zengyu199009/skill-go-to-market
```

A playbook, not a program — plain markdown, nothing to install, no API key.

---

## The part nobody else writes

Most "sell your AI skill" guides stop at "list it on a marketplace." They are written by people whose payout was never the hard part.

If you are building from mainland China, the payout *is* the hard part. The marketplace comparison in this skill is scored on two axes, not one:

| Marketplace | Revenue share | Mainland payout | Verdict |
|---|---|---|---|
| Agensi | 70% | USDC (Solana) — needs a live test | Best content marketplace; best creator docs |
| SkillExchange | 85% | Stripe Connect — does not work from mainland | Highest share, but payout is the blocker. Do not start here. |
| MCP Market | 80% | Stripe — does not work from mainland | No seller-side API either. Skip. |
| PromptBase | 80–100% | USDC — same rail as Agensi | Worth listing alongside |

The highest revenue share is on the platform you cannot get paid from. That single line saves weeks of listing effort in the wrong place.

## The five steps

1. **Package** — freeze a methodology into a `SKILL.md` with the right directory layout, the frontmatter rules that break silently when wrong, and three packaging shapes depending on how much you are giving away.
2. **Give it away** — a free Lite repo on GitHub as the funnel, a paid pack behind it. Includes what the free repo must contain for the paid one to make sense.
3. **List it** — marketplaces scored by share *and* payout feasibility, plus the pre-listing self-check (no dangerous commands, no hardcoded keys, no data exfiltration, minimal permissions, and why *Read Files* must be on if your moat is in `references/`).
4. **Get paid** — the mainland payout routes, what actually works, and the withdrawal rules that matter.
5. **Verify and iterate** — how to check that a listing is really live rather than trusting a "submitted" screen, plus the release checklist that separates must-fix from nice-to-have.

Each step names the pitfalls that were actually hit, not the theoretical ones.

## What this is not

- Not a "make money with AI" course. There is no income claim anywhere in this skill.
- Not a listing service or an agent that submits on your behalf.
- Not advice on what to sell — that is the *Opportunity Validation* skill's job, a different repo.

## Free vs paid

This repo is the five-step playbook, complete.

| | **Free (this repo)** | **Paid pack ($19)** |
|---|---|---|
| The five-step playbook | ✅ | ✅ |
| Marketplace and payout comparison | ✅ | ✅ Current as of the last quarterly update |
| Pre-listing self-check | ✅ | ✅ |
| Worked example report | ✅ | ✅ |
| Copy-paste listing copy templates | — | ✅ |
| Price | Free, MIT | $19 one-time |

**[Paid pack →](https://skills.alqedge.com/products/skill-go-to-market/)**

## Common questions

**Is this only for people selling AI skills?**
The packaging and payout steps are specific to SKILL.md products. The "free repo as a funnel, paid pack behind it" structure applies to any small digital product — but the marketplace tables are skill-marketplace specific.

**Do I need a company or a Stripe account?**
No company needed for the USDC route. The Stripe-based marketplaces are the ones that fail from mainland China, and the playbook says so up front instead of letting you find out at payout time.

**Why is the highest-share marketplace not the recommendation?**
Because 85% of nothing is nothing. Share only matters after the money can reach you.

**How current is the marketplace data?**
The tables were compiled from live checks and are updated quarterly. Revenue shares and payout rails change — verify the specific platform before you commit a week of work to it.

## If this saves you one wrong marketplace

Listing somewhere you cannot get paid from costs you weeks. Reading the payout column costs five minutes.

**[⭐ Star this repo](https://github.com/zengyu199009/skill-go-to-market)** · [Paid pack](https://skills.alqedge.com/products/skill-go-to-market/) · [More skills](https://skills.alqedge.com/)

MIT licensed. Built by one person, [@zengyu199009](https://github.com/zengyu199009), who sells AI skills for a living and wrote down what broke.
