# Use Onchain Intelligence to screen for trending and newly listed tokens today and give a brief factual summary of the top few by activity, with token, chain and the activity metric shown. No trading advice or price predictions.

**Done**

2026-12-28 03:10 UTC, spent $0.03

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0266; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0266.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3870

```json
{
  "read": "markets.scout",
  "subject": "base, solana",
  "status": "complete",
  "summary": "Market scout for base, solana: token screener, perp markets.",
  "cards": [
    {
      "title": "Token screener",
      "summary": "Token screener: Token address EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v; Token symbol USDC; Token age days 2,267.",
      "metrics": [
        {
          "label": "Token address",
          "value": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"
        },
        {
          "label": "Token symbol",
          "value": "USDC"
        },
        {
          "label": "Token age days",
          "value": "2,267"
        },
        {
          "label": "Token age hours",
          "value": "54,394"
        },
        {
          "label": "Token deployment date",
          "value": "2020-10-13T17:37:53Z"
        },
        {
          "label": "Market cap USD",
          "value": "$69,564,456,317"
        },
        {
          "label": "Liquidity",
          "value": "$299,968,875"
        },
        {
          "label": "Price USD",
          "value": "$1.00"
        }
      ],
      "observations": [
        "USDC on solana $69,564,456,317",
        "USDC on base $69,112,958,454",
        "WETH on base $443,459,884",
        "USDT on solana $169,694,893,545",
        "ATC on base $432,783,937,232",
        "USDB on base $9,968,130,885"
      ],
      "attributionRequired": true
    },
    {
      "title": "Perp markets",
      "summary": "Perp markets: Volume $2,125,110,442; Buy volume $1,043,217,624; Sell volume $1,081,892,817.",
      "metrics": [
        {
          "label": "Volume",
          "value": "$2,125,110,442"
        },
        {
          "label": "Buy volume",
          "value": "$1,043,217,624"
        },
        {
          "label": "Sell volume",
          "value": "$1,081,892,817"
        },
        {
          "label": "Trader count",
          "value": "19395"
        },
        {
          "label": "Token symbol",
          "value": "BTC"
        },
        {
          "label": "Mark price",
          "value": "$48,491"
        },
        {
          "label": "Previous price USD",
          "value": "$49,326"
        },
        {
          "label": "Window end price USD",
          "value": "$49,252"
        }
      ],
      "observations": [
        "BTC",
        "ETH",
        "ZEC",
        "HYPE",
        "xyz:XYZ100",
        "SOL"
      ],
      "attributionRequired": true
    }
  ],
  "riskFlags": [],
  "attribution": {
    "required": true,
    "text": "Powered by Nansen API"
  },
  "generatedAt": "2026-12-28T03:10:37.741Z"
}
```
