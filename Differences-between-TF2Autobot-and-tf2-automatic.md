# PriceDB Autobot migration notes

PriceDB Autobot is maintained as a PriceDB-focused TF2 trading-bot distribution. It uses pricedb.io as its default pricing source and adds everyday.tf listings and auctions, Easy Copy Paste (ECP), protected partial-price-update behavior, and optional Mannco.store workflows.

For a new installation, use the [recommended installer](Downloading-the-bot-on-Windows) and generate a PriceDB options file with [EasyConfig](https://tf2autobot-easy-config.vercel.app/generate?bot=PriceDB).

When migrating an existing installation, back up `ecosystem.json` and `files/<STEAM_ACCOUNT_NAME>/`, update the bot using the [manual update path](Updating-the-bot), compare environment variables with the current template, and review your options before restarting.
