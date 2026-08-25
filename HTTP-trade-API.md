# HTTP trade API

Available in PriceDB Autobot 6.0.1. This optional API is for health checks and authenticated trade-offer management; it is not a replacement for the TF2Bot GUI management interface.

## Enable it safely

Set these environment variables, then restart the bot with its environment reloaded:

```text
ENABLE_HTTP_API=true
HTTP_API_PORT=3001
API_KEY=<a long unique secret>
```

Keep `API_KEY` private. Every route under `/api/trade` requires `Authorization: Bearer <API_KEY>` and returns `503` until a key is configured. Do not expose the port directly to the public internet: use a firewall or authenticated reverse proxy, restrict callers to the application that needs it, and never put the key in a URL, repository, or client-side code.

The unauthenticated endpoints are `GET /health` (returns `OK`) and `GET /uptime` (returns `{ "uptime": <seconds> }`).

The examples below assume `API_URL=http://127.0.0.1:3001` and an `API_KEY` environment variable in your shell.

## Send an offer

`POST /api/trade` sends an offer. The older `POST /api/trade/send` route remains supported with the same behavior.

```bash
curl -X POST "$API_URL/api/trade" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "tradeUrl": "https://steamcommunity.com/tradeoffer/new/?partner=123456&token=example",
    "give": {
      "keys": 1,
      "metal": 9,
      "items": [{ "sku": "5021;6", "amount": 1 }]
    },
    "receive": {
      "items": [{ "assetid": "1234567890123456789", "appid": 440, "contextid": "2" }]
    },
    "message": "Optional trade message"
  }'
```

`tradeUrl` must be a Steam trade-offer URL containing both `partner` and `token`. Specify at least one of `give` or `receive`:

- `give.keys` is the number of Mann Co. Supply Crate Keys to send.
- `give.metal` is scrap-metal units (9 scrap = 1 refined).
- `give.items` takes SKU and optional `amount`; items must be in the bot inventory.
- `receive.items` takes the partner inventory asset ID. `appid` defaults to `440` and `contextid` to `2`; `assetId`/`id`, `appId`, and `contextId` are accepted aliases.

API trades bypass pricelist restrictions, but still cannot use items already in another active trade. A successful request returns `success`, `offerId`, and `tradeUrl`. If Steam reports `pending`, the bot attempts its normal mobile confirmation flow.

## Inspect or manage an offer

All routes in this table require the bearer token.

| Method and route | Purpose |
| --- | --- |
| `GET /api/trade/:offerId` | Get offer state, partner, item counts, timestamps, API-trade flag, and cancellation reason where available. |
| `GET /api/trade/:offerId/status` | Alias of the status route. |
| `GET /api/trade/status/:offerId` | Legacy status-route alias. |
| `PATCH /api/trade/:offerId/accept` | Accept an active offer; attempts mobile confirmation if pending. |
| `PATCH /api/trade/:offerId/decline` | Decline an active incoming offer. |
| `PATCH /api/trade/:offerId/cancel` | Cancel an active outgoing offer, including one awaiting confirmation. |

For example:

```bash
curl -H "Authorization: Bearer $API_KEY" "$API_URL/api/trade/1234567890"
curl -X PATCH -H "Authorization: Bearer $API_KEY" "$API_URL/api/trade/1234567890/cancel"
```

The API rejects invalid state changes, such as declining an outgoing offer or cancelling an incoming offer, with `400`. Missing offers return `404`; missing or malformed authorization returns `401`, and an incorrect key returns `403`.
