# Paul Geller · LanovaCrypto

I run [LanovaCrypto](https://lanovacrypto.com/?utm_source=github&utm_medium=profile&utm_campaign=profile_home), a cryptocurrency intelligence site built around one habit: check a token before you trust it, and say so plainly when the data is missing.

**Start here:**
[Scanner400](https://lanovacrypto.com/scanner/?utm_source=github&utm_medium=profile&utm_campaign=profile_scanner) ·
[Check a coin](https://lanovacrypto.com/check/?utm_source=github&utm_medium=profile&utm_campaign=profile_check) ·
[Developer docs & free API](https://lanovacrypto.com/developers/?utm_source=github&utm_medium=profile&utm_campaign=profile_developers) ·
[Lanova Expert](https://lanovacrypto.com/ai-trading/?utm_source=github&utm_medium=profile&utm_campaign=profile_ai_trading)

## What you can use today (free, no key)

- **[Scanner400 — live 400-coin safety scan](https://lanovacrypto.com/scanner/?utm_source=github&utm_medium=profile&utm_campaign=profile_scanner_main).** Every coin graded **PASS**, **VETOED with named reasons**, or **NO VERDICT YET**. PASS is not safe and not a buy signal; NO VERDICT YET means missing data, never a pass.
- **[Check a coin by contract](https://lanovacrypto.com/check/?utm_source=github&utm_medium=profile&utm_campaign=profile_check_main).** Paste a Solana or EVM contract/mint address (never trust a ticker — tickers collide) and read 14 named checks: PASS / FLAG / NOT CHECKED.
- **[Free crypto safety API & MCP for AI agents](https://lanovacrypto.com/developers/?utm_source=github&utm_medium=profile&utm_campaign=profile_developers_main).** Keyless **240 credits/day**, free key **1,000/day**, paid API monthly only ($39/$149/$299/$499/mo), Pro $10.99/mo with a 7-day free trial. Paid tiers buy volume, never a different verdict.
- **[Lanova Expert — AI trading research](https://lanovacrypto.com/ai-trading/?utm_source=github&utm_medium=profile&utm_campaign=profile_ai_trading_main).** Ask about any coin; verdicts explained on live data. Trades are only ever set up for you to sign — non-custodial, VETOED blocked.
- **Remote MCP server, 8 read-only tools.** Endpoint: `https://lanovacrypto.com/mcp` (Streamable HTTP, no API key, no OAuth on the free tier). It cannot trade, hold custody, or touch wallet keys. Repo, examples, and install configs: [paulgeller39-cell/lanova-mcp-server](https://github.com/paulgeller39-cell/lanova-mcp-server) · [Glama connector](https://glama.ai/mcp/connectors/com.lanovacrypto/lanova) · Official MCP Registry: `com.lanovacrypto/lanova`.

## Connect your agent in 30 seconds

Claude Code:

```bash
claude mcp add --transport http lanovacrypto https://lanovacrypto.com/mcp
```

Cursor (`~/.cursor/mcp.json`) / VS Code (`.vscode/mcp.json`, note `servers`) / Claude Desktop configs, plus curl, Python, and Node snippets: [examples/](https://github.com/paulgeller39-cell/lanova-mcp-server/tree/main/examples).

No MCP client? Plain REST, keyless:

```bash
curl -s https://lanovacrypto.com/api/v1/scan/summary
curl -s https://lanovacrypto.com/api/v1/check/solana/<TOKEN_ADDRESS>
```

## The 8 MCP tools

| Tool | What it returns |
| --- | --- |
| `hot_coins` | Latest scan's hot coins with safety verdicts attached |
| `check_coin` | Safety verdict for a coin by symbol/name (verify the contract — tickers collide) |
| `analyzer_scoreboard` | Published Analyzer accuracy record, losing numbers first |
| `scan_summary` | Latest 400-coin counts: scanned = PASS + VETOED + NO VERDICT YET |
| `check_token` | Token safety check by chain + contract/mint address, 14 named checks |
| `safety_report` | Full safety report with per-check evidence |
| `batch_check` | Batch-check up to 20 tokens in one call |
| `route_check` | Read-only swap-route check with verdict. Nothing signable, no execution |

## Honesty rules

- **PASS is not safe and not a buy signal.** It means the checks LanovaCrypto completed found no veto, at the time shown.
- **NO VERDICT YET / NOT CHECKED = missing data, never a pass.**
- **VETOED is not proof of a rug pull**; it means named checks failed or triggered.
- Analyzer is calibrating: 0 proved predictions, probabilities withheld, wins and losses published.
- Research data only, not financial advice. No profit promises, no paid ranking, no verdict for sale.

If LanovaCrypto helps your agent avoid a bad token, a ⭐ on [lanova-mcp-server](https://github.com/paulgeller39-cell/lanova-mcp-server) and **Watch → Releases** help other builders find it. Questions: [Discussions](https://github.com/paulgeller39-cell/lanova-mcp-server/discussions).
