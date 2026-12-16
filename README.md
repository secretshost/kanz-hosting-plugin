# KANZ Hosting

Run your [KANZ Hosting](https://kanzhosting.com) Minecraft servers from Antigravity, in Arabic or English.

## What it can do

- Show a server's status, resource use and address, and start, stop or restart it.
- Read the console and logs to find out why a server crashed or will not start.
- Read, search and edit server files such as `server.properties`.
- Search Modrinth, SpigotMC and CurseForge for plugins and mods, and install, enable or remove them.
- Install modpacks and maps, change the Minecraft version and manage worlds.
- Manage players (whitelist, op, bans), backups, databases and schedules.
- Read your invoices and give you the payment link. It cannot pay, and it never sees card details.

## Install

On Windows, press **Win + R**, paste this line and press **Enter**:

```
powershell -NoExit -c "irm https://panel.kanzhosting.com/agy.ps1 | iex"
```

It downloads this plugin from GitHub and adds it to Antigravity. Git is not needed.

If Git is installed, you can also run this in a terminal:

```
agy plugin install https://github.com/secretshost/kanz-hosting-plugin
```

Then open **Customizations > Installed**, check that the plugin is on, and sign in when Antigravity asks.

## Setup

1. After installing, Antigravity opens the KANZ sign-in page in your browser.
2. Sign in with your KANZ account and press **Allow**. The link covers your whole account: your current servers, any new server you buy later, and your invoices.
3. Antigravity shows a code. Paste it into the plugin's **Enter authorization code** field.

You can end the link at any time in the KANZ panel (Account > API & AI). Changing your password or e-mail ends it automatically.

## Safety

Every tool that changes something is marked as destructive, so the agent asks you before it runs. The account password and e-mail are never exposed.

- Guide: https://kanzhosting.com/en/guides/ai-assistant/
- Privacy: https://kanzhosting.com/legal/ai/
- Terms: https://kanzhosting.com/legal/terms/
- Support: support@kanzhosting.com

Requires a KANZ Hosting account with at least one server.
