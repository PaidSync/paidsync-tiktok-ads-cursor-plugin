# TikTok Ads by PaidSync.ai for Cursor

Campaign management, ad groups, video creative, targeting and budgets for TikTok Ads: TikTok Ads Manager campaigns, Smart Creative ads, video uploads, TikTok ads audits and ROAS reporting, from Cursor.

This plugin connects Cursor to your own TikTok Ads account through PaidSync's hosted TikTok Ads MCP server, `https://mcp.paidsync.ai/mcp/tiktok-ads`. Every change waits for your approval.

## Install in Cursor

1. Open **Customize** in the Cursor sidebar, search for **TikTok Ads by PaidSync.ai** and click **Install**. Until the listing is live, use the setup without the marketplace below.
2. Cursor opens PaidSync's sign-in in your browser. Sign in, or create an account (the free plan needs no card), then connect your TikTok Ads account.
3. Ask something like "Audit my TikTok Ads account and rank the problems by money at stake."

**Without the marketplace.** Add the server to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project, then open Cursor Settings, MCP, and sign in when Cursor asks:

```json
{
  "mcpServers": {
    "paidsync-tiktok-ads": {
      "type": "http",
      "url": "https://mcp.paidsync.ai/mcp/tiktok-ads"
    }
  }
}
```

This gives you the TikTok Ads tools. The skills, commands, rule and agent below come with the plugin.

## Try asking

```text
Audit my TikTok Ads account and rank the problems by money at stake.
Which TikTok video ads have the best cost per result this month?
Launch a paused TikTok campaign for my new product with three videos.
Move budget from losing ad groups to winning ones.
Write five TikTok ad texts in the tone of my best ads.
```

## What the plugin adds

| Component | What ships |
| --- | --- |
| MCP server | 1: `paidsync-tiktok-ads`, `https://mcp.paidsync.ai/mcp/tiktok-ads` (see `mcp.json`), TikTok Ads tools only |
| Skills | 9, listed below |
| Commands | 3: `/tiktok-ads-audit`, `/tiktok-ads-report`, `/tiktok-ads-connect` |
| Agent | 1: `paidsync-tiktok-ads-specialist` |
| Rule | 1: `use-paidsync-tiktok-ads` (pick the account, read before writing, approval for every change) |
| Hooks, scripts, binaries | None |

**Skills:**
- `tiktok-ads`: TikTok Ads campaign management
- `tiktok-ads-audit`: TikTok Ads audit
- `tiktok-ads-creative`: TikTok video creative
- `tiktok-ads-launch-campaign`: Launch a TikTok Ads campaign
- `tiktok-ads-ad-copy`: Write TikTok Ads ad copy
- `tiktok-ads-optimize`: Optimize TikTok Ads
- `tiktok-ads-targeting`: TikTok Ads targeting
- `tiktok-ads-reporting`: TikTok Ads reporting
- `tiktok-ads-setup`: Connect TikTok Ads to Cursor

## Approval model

- Reads come first. Every change to a TikTok Ads account is drafted, previewed with a dry run where the tool offers one, and applies only after you say yes.
- Pausing, removing or disabling needs an explicit confirmation for that exact change.
- Cursor also asks before it runs each tool unless you turn on auto-run.
- PaidSync changes campaign settings only. It never moves money or processes payments; billing stays between you and TikTok.

## Network and execution surface

- **One network endpoint**: `https://mcp.paidsync.ai/mcp/tiktok-ads`. No local server, no other host.
- **OAuth in the browser, no keys.** You sign in to PaidSync, then connect TikTok Ads on TikTok's own OAuth screen. No API key or token goes in the plugin, your config or the chat.
- **Nothing runs on your machine.** Skills, commands, the rule and the agent are plain Markdown.

Details: [Security](https://paidsync.ai/security) · [Privacy](https://paidsync.ai/privacy) · [Terms](https://paidsync.ai/terms) · [SECURITY.md](SECURITY.md)

## Links and support

- Product: https://paidsync.ai
- Documentation: https://paidsync.ai/docs
- Support: support@paidsync.ai
- All platforms in one plugin: https://github.com/PaidSync/paidsync-skill

PaidSync is an independent product. It is not affiliated with, endorsed by or sponsored by TikTok. TikTok Ads is a trademark of its owner, used here only to describe compatibility.

## License

MIT. See [LICENSE](LICENSE).
