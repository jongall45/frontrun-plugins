# Frontrun plugins for Claude Code

Deal flow before the round. [Frontrun](https://www.frontrun.vc) tracks the follow graphs
of 1,000+ venture investors on X and flags startups months before their round is
announced — pre-round deal-sourcing signal for venture capital and early-stage investors.

## Install

```bash
/plugin marketplace add jongall45/frontrun-plugins
/plugin install frontrun@frontrun
```

The plugin ships:
- the **Frontrun MCP server** (33 tools: trending startups, investor convergence
  signals, semantic thesis search, company + founder intelligence, tracking, webhooks)
- the **frontrun-deal-flow skill** — teaches the agent to source, qualify, and
  diligence startups from live investor follow-graph signal

First tool use hits the sign-in wall: run `npx frontrun-mcp-server --login`
(API + MCP access is included with Frontrun Pro, $99/mo — 10,000 monthly credits).

Receipts: @techdollarhq flagged at 13 followers, $3M pre-seed 123 days later ·
@orthogonal_sh flagged 184 days before its $4.3M round led by Pantera · @rialto_xyz
flagged at 18 followers, 26 days before its Robinhood partner announcement.

Also available: [OpenAPI spec](https://www.frontrun.vc/openapi.json) ·
[docs](https://www.frontrun.vc/docs) · [skills repo](https://github.com/jongall45/frontrun-skills) ·
npm [`frontrun-mcp-server`](https://www.npmjs.com/package/frontrun-mcp-server)

MIT
