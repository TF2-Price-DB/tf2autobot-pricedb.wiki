# Commands

Use your configured Steam command prefix (normally `!`). Commands that change configuration, inventory, or external-store state require an administrator and require admin commands to be enabled.

## Pricelist and bot management

- `!add`, `!addbulk`, `!update`, `!updatebulk`, `!remove`, `!removebulk`, `!get`, `!getAll`, `!find`, `!groups`, and `!ppu` manage and inspect the pricelist.
- `!refreshlist`, `!refreshautokeys`, `!halt`, `!unhalt`, `!haltstatus`, `!restart`, `!stop`, `!version`, `!stats`, and `!inventory` manage or inspect the bot.
- `!updaterepo` is available only when the bot meets the [update requirements](Updating-the-bot).
- `!config`, `!options`, `!backup`, and `!clearArray` update or inspect `options.json`; use them carefully and keep a backup.

## everyday.tf

Use `!edy` to open the bot's everyday.tf inventory. The following commands require an administrator:

- `!edylist` shows active auctions. Filter by `assetid=`, `sku=`, or `name=`, or use `page=` to see more results.
- `!edyadd sku=<sku>&hours=2&start.keys=50&end.keys=42` starts an auction. Optional `start.metal` and `end.metal` are in refined. Omit the start price to use the current EveryDay listing price.
- `!edydel sku=<sku>` cancels an auction.

Use `assetid=`, `sku=`, or `name=` to choose an item. SKU and name select the oldest eligible copy for create or cancel. Use `assetid=` to choose a different copy. Use `%everyday_listing%` in listing text to link to the item's everyday.tf page.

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
