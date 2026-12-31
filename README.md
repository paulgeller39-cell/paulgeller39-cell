# Paul Geller · LanovaCrypto

I run [LanovaCrypto](https://lanovacrypto.com), a cryptocurrency intelligence site. The public tools are built around one habit: check a token before you trust it, and say so plainly when the data is missing.

## What you can use today

- **Free Solana and EVM token safety scanner.** Paste a contract on [lanovacrypto.com](https://lanovacrypto.com) or use the [rug checker](https://lanovacrypto.com/rug-checker/). Verdicts are **PASS**, **VETOED**, or **NO VERDICT YET**. Missing data is labeled NO VERDICT YET, never treated as a pass. PASS is not a safety guarantee.
- **Remote MCP server, 8 read-only tools.** Endpoint: [`https://lanovacrypto.com/mcp`](https://lanovacrypto.com/mcp). Streamable HTTP. No API key and no OAuth on the free tier. It does not trade, hold custody, or handle wallet keys.
- **Glama connector.** [Lanova Crypto Analyzer](https://glama.ai/mcp/connectors/com.lanovacrypto/lanova). Glama's tool-definition quality score lists an overall tier of **A** (scored 2026-12-27).

## The 8 MCP tools

| Tool | What it returns |
| --- | --- |
| `hot_coins` | Latest merged scanner ranking, with freshness |
| `check_coin` | One coin from the latest scan, by contract address or ticker |
| `analyzer_scoreboard` | Published analyzer accuracy record, losing numbers first |
| `scan_summary` | Latest scan counts: scanned = PASS + VETOED + NO VERDICT YET |
| `check_token` | Stored verdict for one token, with per-check rows |
| `safety_report` | Published safety report summary, or NOT CHECKED |
| `batch_check` | Up to 20 tokens in one call |
| `route_check` | Read-only LI.FI route comparison. Nothing signable, no execution |

## Links

- Scanner400 (live 400-coin scan): [lanovacrypto.com/scanner/](https://lanovacrypto.com/scanner/?utm_source=github&utm_medium=profile&utm_campaign=profile_scanner)
- Lanova Expert (AI trading research): [lanovacrypto.com/ai-trading/](https://lanovacrypto.com/ai-trading/?utm_source=github&utm_medium=profile&utm_campaign=profile_ai_trading)
- Free crypto API: [lanovacrypto.com/free-crypto-api/](https://lanovacrypto.com/free-crypto-api/?utm_source=github&utm_medium=profile&utm_campaign=profile_free_api)
- Developer docs and install notes: [lanovacrypto.com/developers/](https://lanovacrypto.com/developers/?utm_source=github&utm_medium=profile&utm_campaign=profile_developers)
- MCP server repository: [github.com/paulgeller39-cell/lanova-mcp-server](https://github.com/paulgeller39-cell/lanova-mcp-server)
- Site: [lanovacrypto.com](https://lanovacrypto.com)

Research data, not financial advice. The analyzer is still calibrating, and LanovaCrypto does not promise profits.
