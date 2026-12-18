# Hatbox Ad Spy

See every ad your competitor is paying for on Facebook and Instagram, which ones have run the longest (their winners), and the angles behind them.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/ads
```

Type it with the slash: `setup tryhatbox ads` (no slash) doesn't work. The web address works too:
`set up hatbox - tryhatbox.com/ads`.
It asks for your email, connects Ad Spy and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/ads](https://tryhatbox.com/ads).
Claude Code plugin: `/plugin marketplace add tryhatbox/ads`, then `/plugin install hatbox-ads@hatbox-ads`, then say
`set up hatbox ad spy`.

## What you can ask

- "Show me the ads Ridge Wallet is paying for on Facebook and Instagram right now, and which ones have run the longest. Those are their winners."
- "What angles keep Liquid Death's ads running for months? Write me 5 hooks that beat them."
- "Who's advertising mushroom coffee on Facebook right now, and what offers are they pushing?"

## How it works

Ad Spy is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 1-4 credits for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:ads:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/ads) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
