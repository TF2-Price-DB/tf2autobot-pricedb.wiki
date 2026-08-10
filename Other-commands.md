# Commands

Use your configured Steam command prefix (normally `!`). Commands that change configuration, inventory, or external-store state require an administrator and require admin commands to be enabled.

## Pricelist and bot management

- `!add`, `!addbulk`, `!update`, `!updatebulk`, `!remove`, `!removebulk`, `!get`, `!getAll`, `!find`, `!groups`, and `!ppu` manage and inspect the pricelist.
- `!refreshlist`, `!refreshautokeys`, `!halt`, `!unhalt`, `!haltstatus`, `!restart`, `!stop`, `!version`, `!stats`, and `!inventory` manage or inspect the bot.
- `!updaterepo` is available only when the bot meets the [update requirements](Updating-the-bot).
- `!config`, `!options`, `!backup`, and `!clearArray` update or inspect `options.json`; use them carefully and keep a backup.

## PriceDB Store / crit.tf

Set `PRICEDB_STORE_API_KEY` and enable the PriceDB Store option before using these administrator commands:

- `!crittfgroup` — show the store group, members, and friendly store URL.
- `!crittfinvite <steamID>` — invite a Steam user to the store group.
- `!crittfinvites` — list received group invitations.
- `!crittfaccept <groupId>` — accept a group invitation.

Use `%pricedb_store%` in listing text to display the friendly store URL.

## Mannco.store

Set `MANNCO_STORE_API_KEY` and enable `miscSettings.manncoStore.enable` before using these administrator commands. Prices use USD cents: `76` means `$0.76`.

| Command | Purpose |
| --- | --- |
| `!mcosell sku=<sku>&amount=<quantity>&confirm=true` | Deposit and list matching inventory. |
| `!mcosell assetid=<asset id>&confirm=true` | Deposit and list a specific asset. |
| `!mcobuy sku=<sku>&quantity=<quantity>` | Create or update a buy order. |
| `!mcobuyorders [page=<number>]` / `!mcobuyremove itemid=<id>` | List or remove buy orders. |
| `!mcolistings` / `!mcoupdate assetid=<id>&price=<cents>&confirm=true` | List or reprice sale listings. |
| `!mcowithdraw assetid=<id>` / `!mcostatus` / `!mcoresend tradeid=<id>` | Withdraw, reconcile, or resend a trade. |
| `!mcobalance` / `!mcosales` | Show balance or weekly sales. |

`!mcosell` and `!mcoupdate` require `confirm=true` because an eligible buy order can complete a sale immediately. See the [Mannco.store API documentation](https://docs.mannco.store/) for platform trade details.
