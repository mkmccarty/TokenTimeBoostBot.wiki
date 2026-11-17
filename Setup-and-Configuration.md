# Setup and Configuration

## Discord Application Setup

1. Create a Discord application at the [Discord Developer Portal](https://discord.com/developers/applications).
2. Copy the **Application ID** and **Bot Token** (Secret) into `.config.json` in the project root.
3. If you wish to restrict the bot to a specific server, add your Guild ID to `DiscordGuildID`.

```json
{
  "DiscordToken": "APP_SECRET",
  "DiscordAppID": "APP_ID",
  "DiscordGuildID": "DISCORD_GUILD_ID"
}
```

## Inviting the Bot

Install your bot into your Discord server using this OAuth2 URL (replace `$(BOT_APP_ID)` with your Application ID):

```text
https://discord.com/api/oauth2/authorize?client_id=$(BOT_APP_ID)&permissions=466004470848&scope=bot%20applications.commands
```

## Guild Configuration

Server administrators can configure per-guild settings using `/admin-set-guild-setting` and view them with `/admin-get-guild-settings`. See [Guildstate Keys](Guildstate-Keys) for available keys.
