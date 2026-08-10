# Docker and Azure Container Instances

> **Unsupported:** PriceDB Autobot does not currently publish or support a tested Docker image. Do not use old `tf2autobot/tf2autobot` image instructions: they run upstream TF2Autobot, not PriceDB Autobot.

Use the [Windows installer](Downloading-the-bot-on-Windows) or [Linux installer](Downloading-the-bot-on-Linux) for supported installations.

If you choose to containerize the bot yourself, build from the `TF2-Price-DB/tf2autobot-pricedb` source, persist `files/<STEAM_ACCOUNT_NAME>/`, provide current environment variables from `template.env` or `template.ecosystem.json`, and test upgrades outside production first. PriceDB cannot provide deployment support for custom container images.
