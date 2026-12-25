# CyprusGO Discord Bot

A small Discord bot that counts how many people the CyprusGO download link sends to the App Store and to Google Play, and posts a summary to the channel every hour. Its messages are in Turkish.

## How it works

1. A webhook posts a message to a Discord channel each time someone is sent to a store.
2. On start, the bot reads the channel history and counts those messages. After that it counts new ones as they arrive.
3. Every hour it posts the totals and the iOS / Android split.

Only webhook messages are counted: ones with 🍎 and "App Store", or 🤖 and "Play Store" or "Google Play". There is no database, because the channel history is the record.

## Run it

You need Python 3 and a [Discord bot](https://discord.com/developers/applications) with the **Message Content** intent turned on. In the channel, it needs permission to read the message history and send messages.

```bash
git clone https://github.com/yenicibaha/cyprus_go_dc_bot.git
cd cyprus_go_dc_bot
pip install -r requirements.txt
export DISCORD_BOT_TOKEN=<your bot token>
export DISCORD_CHANNEL_ID=<channel ID>
python discord-bot.py
```

The `Procfile` runs it as a worker on Heroku-style hosts.

## Built with

Python, discord.py
