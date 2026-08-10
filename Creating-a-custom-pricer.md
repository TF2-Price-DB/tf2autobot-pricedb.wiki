# Creating a custom pricer

A custom pricer is an HTTP and Socket.IO service that supplies prices to PriceDB Autobot instead of the default pricer. The bot calls your service for single-item prices, its complete pricelist, and price-check requests; it can also receive live price updates over Socket.IO.

This guide describes the interface used by the current bot. Start with the HTTP endpoints; Socket.IO is optional but recommended for live updates.

## Configure the bot

In `ecosystem.json`, set your service base URL and, if required, an API token:

```json
"CUSTOM_PRICER_URL": "https://pricer.example.com",
"CUSTOM_PRICER_API_TOKEN": "replace-with-a-secret-token"
```

Restart with `pm2 restart ecosystem.json --update-env`. The bot sends the token on HTTP requests as:

```text
Authorization: Token replace-with-a-secret-token
```

Leave both variables empty to use the default PriceDB pricer. Do not point `CUSTOM_PRICER_URL` at `https://pricedb.io` or `https://pricedb.io/api`.

## HTTP interface

The base URL must not include an endpoint suffix. The bot appends these paths and query parameters:

| Method | Path | Query/body | Purpose |
| --- | --- | --- | --- |
| `GET` | `/items/:sku` | `src=bptf` | Get one item price. |
| `GET` | `/items` | `src=bptf` | Get all prices used for autopricing. |
| `POST` | `/items/:sku` | `source=bptf` | Request a price check. |

`sku` is URL-encoded by the HTTP client. Treat it as a TF2 SKU string, for example `5021;6`.

### Price response

Return JSON. A successful single-price response should include the SKU, source, Unix timestamp, and at least one of `buy` or `sell`:

```json
{
  "success": true,
  "sku": "5021;6",
  "name": "Mann Co. Supply Crate Key",
  "currency": "metal",
  "source": "my-pricer",
  "time": 1760000000,
  "buy": { "keys": 0, "metal": 560.11 },
  "sell": { "keys": 0, "metal": 561.11 },
  "buyUsd": 176,
  "sellUsd": 178
}
```

`buy` and `sell` are optional individually. When present, both use `{ "keys": number, "metal": number }`. `buyUsd` and `sellUsd` are optional integer USD cents and are used by Mannco.store workflows.

For `GET /items`, return:

```json
{
  "success": true,
  "currency": "metal",
  "items": [
    {
      "sku": "5021;6",
      "name": "Mann Co. Supply Crate Key",
      "source": "my-pricer",
      "time": 1760000000,
      "buy": { "keys": 0, "metal": 560.11 },
      "sell": { "keys": 0, "metal": 561.11 },
      "buyUsd": 176,
      "sellUsd": 178
    }
  ]
}
```

For a price-check request, acknowledge it immediately; pricing can happen asynchronously:

```json
{ "success": true, "sku": "5021;6", "name": "Mann Co. Supply Crate Key" }
```

For an item that cannot be priced, return a non-success response and useful `message`, or an HTTP error. Do not fabricate a zero price.

## Minimal Node.js example

This example shows the HTTP shape only. Replace the demonstration price lookup with your own database, rules, or market-data pipeline.

```js
import express from 'express';

const app = express();
app.use(express.json());

const prices = new Map([
  ['5021;6', {
    name: 'Mann Co. Supply Crate Key',
    buy: { keys: 0, metal: 560.11 },
    sell: { keys: 0, metal: 561.11 }
  }]
]);

function item(sku, value) {
  return {
    sku,
    name: value.name,
    source: 'example-pricer',
    time: Math.floor(Date.now() / 1000),
    buy: value.buy,
    sell: value.sell
  };
}

app.get('/items/:sku', (req, res) => {
  const value = prices.get(req.params.sku);
  if (!value) return res.status(404).json({ success: false, message: 'No price for this SKU' });
  res.json({ success: true, currency: 'metal', ...item(req.params.sku, value) });
});

app.get('/items', (_req, res) => {
  const items = [...prices].map(([sku, value]) => item(sku, value));
  res.json({ success: true, currency: 'metal', items });
});

app.post('/items/:sku', (req, res) => {
  // Queue a refresh here; return without waiting for market data.
  res.json({ success: true, sku: req.params.sku, name: prices.get(req.params.sku)?.name });
});

app.listen(3000);
```

Protect this service in production. At minimum, validate the `Authorization` header, use HTTPS for non-local deployments, rate-limit requests, and avoid logging API tokens.

## Optional Socket.IO updates

The bot connects to the same `CUSTOM_PRICER_URL` using Socket.IO and sends the configured token as `auth.token`. To push a changed price without waiting for the next poll, emit a `price` event with the same single-item response shape:

```js
io.emit('price', {
  success: true,
  sku: '5021;6',
  source: 'example-pricer',
  time: Math.floor(Date.now() / 1000),
  buy: { keys: 0, metal: 560.11 },
  sell: { keys: 0, metal: 561.11 }
});
```

### `enabled`: enable or disable an existing autopriced entry

Emit `enabled` when your pricer needs to toggle an item that already exists in the bot's priced pricelist:

```js
io.emit('enabled', {
  sku: '5021;6',
  enabled: false
});
```

The payload must contain a string `sku` and a boolean `enabled`. The bot ignores malformed events and events for SKUs that are not already in its priced pricelist. It does not create a new entry, change its price, intent, stock limits, or any other listing setting. When the state changes, the bot persists the updated pricelist according to its configured rewrite interval.

Use this event for conditions owned by the pricer, such as temporarily withdrawing an item with insufficient market confidence. Before emitting it, make sure your service has already supplied a normal price for that SKU and that the bot's own `enabled` setting has not been deliberately managed by an administrator.

### Service-status events

These events are optional and are used for connection visibility rather than pricing:

| Event | Payload | Bot behaviour | When to emit |
| --- | --- | --- | --- |
| `authenticated` | no payload required | Logs that the socket service authenticated the bot. | After validating `auth.token` during the Socket.IO connection handshake. |
| `ratelimit` | `{ "limit": 100, "remaining": 42, "reset": 1760000000 }` | Logs the service quota state at debug level. | When the service applies or reports a request quota. |
| `blocked` | `{ "expire": 1760000000 }` | Logs a warning that the socket is blocked until the supplied expiry value. | When the service deliberately blocks a client, for example after repeated authentication or quota failures. |

The bot itself connects with `auth: { token: CUSTOM_PRICER_API_TOKEN }`. Your Socket.IO server should validate that token before emitting `authenticated` or accepting the connection. The bot will log connection errors and reconnect after a server-initiated disconnect; return a meaningful error/reason from your service so operators can diagnose authentication and availability problems.

These status events do not pause pricing, change the pricelist, or automatically retry failed HTTP requests. Your custom-pricer service remains responsible for authorisation, rate limiting, retry/backoff, and deciding when to emit fresh `price` or `enabled` data.

## Test checklist

1. Start the custom pricer and request `GET /items/5021%3B6?src=bptf` with your HTTP client.
2. Configure `CUSTOM_PRICER_URL` and restart the bot with `--update-env`.
3. Check the bot logs for a successful connection and use `!check sku=5021;6`.
4. Add an autopriced test item, then verify its buy/sell values came from `source: "my-pricer"`.
5. Emit a Socket.IO `price` event and verify that the bot applies the update.

If the service is unavailable or returns incomplete data, manually price the affected item or disable autoprice until the service is healthy.
