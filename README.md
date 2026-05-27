# ai-ops-architect

A guided AI-ops audit and build orchestrator for non-technical business owners. Invoked as `/ai-ops-architect` inside Claude Code, it asks 8 short intake questions about your business (industry, tools you already use, pains, volumes, tech comfort, budget, north-star outcome), ranks ~50 curated automation patterns against your answers, lets you pick 1-3 you actually want, then delegates the build to the right sibling skill — `/n8n` for workflow builds, `/managed-agents-setup` for managed-agent builds, or both in sequence for hybrid (agent + n8n-workflow-as-tool) builds. Connector setup follows a 4-tier strategy (Claude Desktop passthrough → Rube → direct MCP → manual API key paste) so you only ever paste a key as a last resort. The skill finishes with a one-page handoff doc showing what's running, what it costs, and how to switch it off.

## Dependencies

Required on PATH or installed:

- `gh` — GitHub CLI, authenticated (`gh auth login`)
- `python3`
- `bash`
- `jq`
- The `claude` CLI, logged in (`claude /login`)

Sibling skills the orchestrator delegates to:

- `/n8n` — workflow builds
- `/managed-agents-setup` — managed-agent builds
- `/schedule` — for cadence-based routines

MCP servers:

- Rube MCP — the default Tier 2 connector (one OAuth covers 500+ apps)
- Optional first-party MCPs for richer per-service tooling: GHL / LeadConnector, ManyChat, Meta Ads, Apify

See `references/connector-strategy.md` for the full tier decision logic.

## Install

Full instructions, prerequisites, and uninstall steps live in [INSTALL.md](./INSTALL.md). Short version:

    gh repo clone lukeselr/ai-ops-architect ~/.claude/skills/ai-ops-architect
    chmod +x ~/.claude/skills/ai-ops-architect/scripts/*.sh ~/.claude/skills/ai-ops-architect/scripts/*.py
    bash ~/.claude/skills/ai-ops-architect/scripts/verify.sh

Then inside Claude Code: `/ai-ops-architect`.

## License

UNLICENSED. See `plugin.json` for the formal declaration.
