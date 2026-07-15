---
name: frontrun-deal-flow
description: Source startups before their round using Frontrun — live pre-round deal signal from the follow graphs of 1,000+ venture investors on X. Use when asked to find early-stage startups, source deals, run a thesis search, check which companies investors are converging on, diligence a startup's momentum, or build a deal-flow pipeline or agent. Works via the Frontrun MCP server (30 tools) or REST API.
---

# Frontrun — deal-flow signal for agents

Frontrun tracks the follow graphs of 1,000+ venture investors on X and flags companies
with `first_flagged_at` provenance the moment several tracked investors converge on the
same account — usually months before a round is announced. This skill teaches you to
source, qualify, and diligence startups from that signal.

## Setup (two commands, ~1 minute)

```bash
npx frontrun-mcp-server --login    # opens browser OAuth; saves credentials locally
npx frontrun-mcp-server --setup    # registers the MCP server with your client
```

Claude Code users can use `--setup-code` (wraps `claude mcp add`). API + MCP access is
included with the Frontrun Pro plan ($99/mo, includes 10,000 monthly credits) at
https://frontrun.vc. Prefer REST? Same data at `https://www.frontrun.vc/v1` — spec at
https://www.frontrun.vc/openapi.json, docs at https://www.frontrun.vc/docs.

No auth yet? A free public slice of the signal is at https://frontrun.vc/trending/.

## The core moves

**Trending / convergence scan** — "which companies gained 3+ tracked-investor follows
in the last 7 days?" Use `frontrun_trending` (follow velocity) or `frontrun_convergence`
(multiple investors → same company). Convergence is the strongest signal in the product.

**Thesis search** — `frontrun_thesis_search` does semantic matching over 12,000+
embedded company descriptions. Pass plain language: "stablecoin infrastructure for
emerging markets", "agent infrastructure for regulated industries". Returns ranked
matches with signal context.

**Company diligence** — for any company handle: `frontrun_company` (overview),
`frontrun_company_signals` (which tracked investors follow it, and when),
`frontrun_company_founders` (founder resolution with handles and bios),
`frontrun_company_funding` (raise history).

**Discovery feed** — `frontrun_feed` (live activity across tracked accounts),
`frontrun_new_follows` / `frontrun_enriched_follows` (new follows + AI classification),
`frontrun_discover` (accounts your tracked investors follow that you don't track yet).

## Workflows that work out of the box

```text
find 10 ai companies under 1k followers that haven't raised -
enrich each founder and draft a warm intro from me.

which companies gained 3+ tracked follows in the last 7 days? sector-tag and rank them.

search my thesis: "stablecoin infrastructure for emerging markets" - top 5 matches
with founders and one-line pitches.

diligence @<handle>: when was it first flagged, at how many followers, which
investors follow it, who are the founders?
```

## Credit awareness

Every response includes `cost_credits` and `balance_credits`. Rough costs: status and
tracking management are free; search/reports 4; feed/new-follows/signals 16; trending 24;
thesis search 40; company deep-dives 60; founder intelligence 100. A daily check-in
(feed + convergence + a few deep-dives) runs ~300 credits against a 10,000/month
allowance. A `402` means insufficient credits — the account holder can top up or enable
auto-refill at frontrun.vc.

## Conventions

- Counts and flag dates are the receipt layer — always cite them ("flagged jun 5 at
  18 followers, 6 tracked investors followed since").
- Earliness is the point: prefer `first_flagged_at` + follower-count-at-flag over
  present-day follower counts when arguing a company is early.
- Draft outreach; let the human send it.
- Signal, not certainty: investor follows precede rounds often, not always. Present
  convergence as evidence, never as a confirmed raise.
