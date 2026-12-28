# Research how the Bitcoin and Ethereum spot ETF flow picture has moved over the past two weeks, using Answer Engine with cited sources. Report daily net flows for BTC and ETH ETFs where sources give them, note any gaps where a figure was not reported, and do not add price commentary or trading advice.

**Done**

2026-12-28 00:01 UTC, spent $0.00

Thought with claude-haiku-5-5, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0028; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0028.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3870

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"Daily US spot ETF flow figures are available for some trading days in the requested window, but not every calendar day is covered in the sources returned. The figures below are the reported **net flows in US dollars** for US spot Bitcoin ETFs and US spot Ethereum ETFs, with missing days explicitly marked.\\n\\n## 2026-12-13 to 2026-12-27\\n\\n| Date | BTC net flow | ETH net flow | Notes |\\n|---|---:|---:|---|\\n| 2026-12-13 | No figure reported | No figure reported | No source returned a flow figure for this calendar day. |\\n| 2026-12-14 | -$293.2M | No figure reported | BTC figure reported; no ETH figure reported. [1] |\\n| 2026-12-15 | -$250.8M | No figure reported | BTC figure reported; no ETH figure reported. [1] |\\n| 2026-12-16 | -$281.6M | No figure reported | BTC figure reported; no ETH figure reported. [2] |\\n| 2026-12-17 | -$89.4M | +$49.2M | Both figures reported. BTC from Corgano; ETH from CryptoSlate. [2][3] |\\n| 2026-12-18 | +$12.6M | No figure reported | BTC figure reported; no ETH figure reported. [1] |\\n| 2026-12-19 | No figure reported | No figure reported | No source returned a flow figure for this calendar day. |\\n| 2026-12-20 | No figure reported | No figure reported | No source returned a flow figure for this calendar day. |\\n| 2026-12-21 | -$216.6M | +$26.62M | BTC figure reported; ETH figure reported in Incrypted. [1][4] |\\n| 2026-12-22 | -$77.3M | No figure reported | BTC figure reported; no ETH figure reported. [1] |\\n| 2026-12-23 | +$19.8M | No figure reported | BTC figure reported; no ETH figure reported. [1] |\\n| 2026-12-24 | +$281.7M | +$36.4M | Both figures reported. [1][5][6][7][8] |\\n| 2026-12-25 | No figure reported | No figure reported | No source returned a flow figure for this calendar day. |\\n| 2026-12-26 | No figure reported | No figure reported | No source returned a flow figure for this calendar day. |\\n| 2026-12-27 | No figure reported | No figure reported | No source returned a flow figure for this calendar day. |\\n\\n## What the sources cover\\n- For Bitcoin ETFs, the clearest daily series in the results was a December 2026 table listing trading-day net flows, including 12/14, 12/15, 12/16, 12/17, 12/18, 12/21, 12/22, 12/23, and 12/24. [1][2]\\n- For Ethereum ETFs, the results only surfaced specific daily figures for 12/17, 12/21, and 12/24 in the returned sources. [3][4][5][6][7]\\n\\n## Gaps\\n- No sourced figure was returned here for 12/13, 12/19, 12/20, 12/25, 12/26, or 12/27 for either BTC or ETH.\\n- Some days have BTC figures but no ETH figure in the returned sources, so the table leaves those ETH entries as “No figure reported.”\",\"sources\":[{\"content\":\"| | | | | | | \",\"metadata\":{\"title\":\"Spot Bitcoin ETF Flows Today: Daily Net Inflows and Outflows | MaxBit\",\"url\":\"https://maxbit.cc/bitcoin-etf-flows\",\"source\":\"web\",\"read\":false}},{\"content\":\"| | \",\"metadata\":{\"title\":\"Bitcoin ETF Flows Today (24 Dec 2026): Daily Inflows & Outflows by Fund — Corgano\",\"url\":\"https://bitcoinprice.corgano.c",
  "outputs": []
}
```
