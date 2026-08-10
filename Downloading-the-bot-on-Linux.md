This page explains both the recommended installer and the manual installation method.

> **Recommended: use the PriceDB installer.** It supports Debian/Ubuntu, Fedora, and Arch-based distributions:
>
> ```bash
> curl -fsSL https://raw.githubusercontent.com/TF2-Price-DB/pdbautobot-installer/main/installer-linux.sh | bash
> ```
>
> The default installation folder is `~/tf2autobot-pricedb`. The script installs required tools when needed, builds the bot, and creates `ecosystem.json`. Next, configure that file, generate your PriceDB options file at [EasyConfig](https://tf2autobot-easy-config.vercel.app/generate?bot=PriceDB), save it as `files/<STEAM_ACCOUNT_NAME>/options.json`, then start with `pm2 start ecosystem.json`.

The manual instructions below are retained for advanced users, recovery work, and installations where the script cannot be used.

For manual Linux installation, use your preferred terminal or SSH client.

# Downloading and installing the compulsory programs
## Git
To install git type `sudo apt install git` into your terminal.

## NodeJS
To install NodeJS type: 
```
curl -sL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
```

## TypeScript
Install TypeScript by typing `sudo npm install typescript@latest -g` into your terminal.

# Downloading the bot
To download the bot from the GitHub repository type
`git clone https://github.com/TF2-Price-DB/tf2autobot-pricedb.git`

Next, navigate to the `tf2autobot` folder by typing
`cd tf2autobot-pricedb`

Then, install the required NPM dependencies by typing
`npm ci --no-audit`

Lastly, compile the codes (to convert from TypeScript to JavaScript codes) by typing
`npm run build`

# Short section
```
sudo apt install git
curl -sL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo npm install typescript@latest -g
git clone https://github.com/TF2-Price-DB/tf2autobot-pricedb.git
cd tf2autobot-pricedb
npm ci --no-audit
npm run build
```
