# Run PriceDB Autobot on Windows

> **Recommended:** Run the bot with PM2 so it can be restarted and monitored. From the folder that contains `ecosystem.json`, run `pm2 start ecosystem.json`, then `pm2 save` and `pm2 logs`.

The direct `node dist/app.js` method below is retained for manual testing and troubleshooting.

To run the bot directly, open Command Prompt by typing `cmd` in the Windows search bar.

Once the command prompt is open you will want to `cd` (Change directory) to your tf2autobot folder. In our example installation, we choose to install the bot on the Desktop. 

This means that we will type `cd Desktop\tf2autobot-pricedb` into the command prompt.

To start the bot we will type `node dist/app.js`

Your bot should be online on Steam in a minute. 

If your bot does not come online you should check the output in the command prompt and see if it matches any of the errors described in our [common errors on startup.](https://github.com/TF2-Price-DB/tf2autobot-pricedb/wiki/Common-Errors)

To properly shut down a direct run, press `Ctrl + C` and let it complete all processes before closing the command prompt.

The next thing you should do is set up your pricelist so that your bot can start trading items. Learn how to do it [here.](https://github.com/TF2-Price-DB/tf2autobot-pricedb/wiki/What-is-the-pricelist)
