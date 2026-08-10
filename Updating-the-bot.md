# Updating PriceDB Autobot

Back up your `ecosystem.json` and `files/<STEAM_ACCOUNT_NAME>/` directory before updating.

## In-app update: 5.16.x and newer

`!updaterepo` can update a bot that is running **5.16.x or newer**, was installed from a Git clone, and is managed by PM2. It is not available for older installations or non-cloned deployments.

## Manual update

Manual updating is required to bridge an installation below 5.16.x to a current version, and remains the fallback when `!updaterepo` is unavailable.

Stop the bot, open a terminal in its installation folder, and rebuild it:

```bash
# Linux
rm -rf dist node_modules
git pull --prune
npm ci --no-audit
npm run build
pm2 restart ecosystem.json --update-env
pm2 save
```

```powershell
# Windows Command Prompt
rmdir /s /q dist node_modules
git pull --prune
npm ci --no-audit
npm run build
pm2 restart ecosystem.json --update-env
pm2 save
```

Do not use `git reset --hard` as routine update guidance: it discards local changes. Resolve or back up intentional changes first.

After every update, compare your `ecosystem.json` with the current [`template.ecosystem.json`](https://github.com/TF2-Price-DB/tf2autobot-pricedb/blob/master/template.ecosystem.json), review the current [options reference](Configure-your-options.json-file), and check `pm2 logs` after restarting.
