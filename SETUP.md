# TwitchConvergence 2.1 — Setup Guide

TwitchConvergence turns events from one or more Twitch channels into things that happen on your Minecraft server: commands, on-screen titles, ranks, and chat between Twitch and Minecraft.

Contents:
1. [What's new](#whats-new)
2. [First-time setup](#first-time-setup)
3. [Upgrading](#upgrading)
4. [Connecting more channels](#connecting-more-channels)
5. [Where the settings live](#where-the-settings-live)
6. [Players linking their Twitch accounts](#players-linking-their-twitch-accounts)
7. [Ranks](#ranks)
8. [Followers Only / Subscribers Only](#followers-only--subscribers-only)
9. [Commands and permissions](#commands-and-permissions)
10. [Placeholders](#placeholders)
11. [Changing the messages or language](#changing-the-messages-or-language)
12. [Privacy](#privacy)
13. [Troubleshooting](#troubleshooting)

---

## What's new

**In 2.1:**

- **No Twitch application to register.** The plugin comes with its own, so you can install it and run `tc authorize` straight away. If you're upgrading, every channel has to be authorized once more: see [Upgrading](#upgrading).
- **Large channels no longer hold up the server.** Followers and subscribers load in the background, and the plugin waits when it gets close to Twitch's rate limit.
- **Your own words, or your own language.** Everything the plugin says to players is in `messages.yml`. See [Changing the messages or language](#changing-the-messages-or-language).
- **Titles and console messages name the channel** they are about, which helps when several are connected.
- **`%TIER%` is now `1`, `2` or `3`** instead of `1000`, `2000` or `3000`.
- **A privacy notice** is shown before anyone approves access on Twitch.

**In 2.0:**

- **No more client secret or callback URL.** Authorization uses Twitch's device code login: the plugin gives you a link and a short code, you enter the code on Twitch, and you're done. No ports to open.
- **Multiple Twitch channels.** Connect as many channels as you like. Each has its own settings file with its own commands, chat settings and ranks.
- **Players link with a code too.** `/tc link` gives the player a link and a code to enter on Twitch. The old `!verify` chat command is gone.
- **New commands:** `tc accounts`, plus `tc reload`, `tc revoke` and `tc msg` can each target one channel.
- **A new `tc.authorize` permission** lets someone connect channels without having the other admin commands.

---

## First-time setup

### 1. Install

1. Put the TwitchConvergence jar in your server's `plugins` folder. Install **Vault** and a permissions plugin too if you want ranks.
2. Start the server.

### 2. Connect your Twitch channel

1. In a browser, **log in to Twitch as the channel you want to connect**.
2. Run `tc authorize`, in game or from the console.
3. The plugin replies with a link (twitch.tv/activate) and a code. Open the link, enter the code if asked, and approve.
   - The code expires after about 30 minutes. Run `tc authorize` again for a new one.
   - If you run it in game, your Minecraft account is also linked to that Twitch account. From the console, nobody is linked.
4. The plugin creates the channel's settings file at `plugins/TwitchConvergence/accounts/<Twitch user ID>/config.yml` and tells you where it is.

### 3. Review the channel's settings and turn it on

New channel files start with `Enabled: false`, so the example commands don't run until you've looked at them.

1. Open the channel's `config.yml`. The first line names the channel it belongs to.
2. Change or remove the example commands as you like. See [Placeholders](#placeholders).
3. Set `Enabled: true`.
4. Run `tc reload <channel>`, for example `tc reload mychannel`, or just `tc reload`.

You'll get a message confirming the connection, for example:

```
TwitchConvergence reload of MyChannel complete:
MyChannel: subscribed to all 20 Twitch events.
```

---

## Upgrading

### From 2.0 or 1.x to 2.1

**Every connected channel must be authorized again, once.** Twitch logins only work with the application that issued them, and 2.1 uses its own application instead of yours. For each channel, log in to Twitch as that channel and run `tc authorize`. Settings and player links are kept.

> **If you use Followers Only or Subscribers Only:** these checks are off while no channel is authorized, so anyone can join. Turn on your server's whitelist, or upgrade while the server is closed to players, until you have authorized a channel.

Afterwards you can delete the `Client ID` line from `config.yml`. You can also delete your old application at <https://dev.twitch.tv/console/apps> if nothing else uses it.

**Check any command that uses `%TIER%`.** It is now `1`, `2` or `3`, where it used to be `1000`, `2000` or `3000`. A command that used the number as an amount, for example `eco give %PLAYER% %TIER%`, needs changing.

A new `messages.yml` is created with the plugin's messages. If you don't change it, some titles read a little differently than before, because they now name the channel.

### From 1.x

Most of this happens automatically the first time the new version starts:

- Your saved Twitch authorization moves into `accounts/<Twitch user ID>/data`.
- The event settings in your old `config.yml` are copied, with your values and comments, into `accounts/<Twitch user ID>/config.yml`. This file starts as **`Enabled: true`**, so everything keeps working as before.
- Player links are kept.

Afterwards:

1. **Authorize your channel again**, as described above.
2. **Clean up `config.yml` (optional).** The event settings left in `config.yml` are no longer read. Everything except the following can be deleted: `Testing Enabled`, `Testing Address`, `Followers Only`, `Subscribers Only`, `Access Channels` and `Access Requirement`. The old `Client ID`, `Client Secret`, `Callback URL` and `Callback Port` aren't used anymore either.
3. **Tell players about `/tc link`.** Existing links still work. Players who used `!verify` before now use `/tc link`.

From now on, edit event settings in the channel's own file, not in `config.yml`.

---

## Connecting more channels

1. In your browser, log out of Twitch and **log in as the additional channel**. The code you enter connects whichever Twitch account you're logged in as.
2. Run `tc authorize` and approve the code.
3. The new channel gets its own `accounts/<Twitch user ID>/config.yml` with `Enabled: false`.
4. Edit it, set `Enabled: true`, and run `tc reload <channel>`.

Use `tc accounts` to see every channel, its status, and where its settings file is.

Every channel runs on its own: its own connection to Twitch, its own commands, startup message and chat settings. If two channels both have Minecraft chat mirroring turned on, Minecraft chat goes to both.

**Reconnecting a channel.** Twitch can end a channel's authorization, for example if the channel's password changes or the app is disconnected in the channel's Twitch settings. If a channel shows *authorization expired* in `tc accounts`, log in to Twitch as that channel and run `tc authorize` again. Its settings are kept.

**Several servers.** Twitch allows one channel to be connected on up to 3 servers running this plugin at the same time.

**Removing a channel.** Run `tc revoke <channel>`. This disconnects the channel and deletes its saved authorization. Its settings file is kept, in case you connect it again later. Delete its folder in `accounts/` if you don't want it.

---

## Where the settings live

| File | What's in it |
|---|---|
| `plugins/TwitchConvergence/config.yml` | Settings for the whole server: testing, `Followers Only`, `Subscribers Only`, `Access Channels`, `Access Requirement`. |
| `plugins/TwitchConvergence/accounts/<Twitch user ID>/config.yml` | One channel's settings: `Enabled`, `Startup Message`, chat mirroring and prefixes, which events to subscribe to, titles, commands, channel point rewards, hype train levels, follower and subscriber ranks. |
| `plugins/TwitchConvergence/messages.yml` | The text shown to players and in reply to commands, shared by all channels. |

The first line of each channel file names the channel, its Twitch link and its user ID. `tc accounts` lists the files too.

After editing:
- a channel file: `tc reload <channel>` reloads just that channel;
- `config.yml` or `messages.yml`: `tc reload` reloads everything.

If a setting is missing from a channel file, the plugin's built-in default is used.

---

## Players linking their Twitch accounts

Linking ties a player's Minecraft account to their Twitch account. This lets the plugin give them ranks, run `%PLAYER%` commands for them, and let them in when the server is in Followers Only or Subscribers Only mode.

1. The player runs `/tc link`.
2. They get a link and a code. They open the link, log in to *their own* Twitch account, enter the code if asked, and approve.
3. They get a message once it's linked, even if they've logged off by then: it shows up next time they join.

Notes:
- Linking only identifies the player's Twitch account. The plugin asks for no permissions on their account and discards the login right away.
- If a Twitch account is linked to another Minecraft account, it moves to the new one, and both players are told. This helps players who have lost access to an old Minecraft account.
- `/tc unlink` removes the link and the ranks that came from it.
- One link covers all connected channels.

---

## Ranks

Ranks need **Vault** and a permissions plugin. They're set in each channel's file:

```yaml
Follower Rank: "follower"
Remove Follower Rank: true
Subscriber Rank: "subscriber"
Remove Subscriber Rank: true
```

Leave a rank blank (`""`) to give no rank for that channel.

**Ranks with several channels:**
- A linked player gets the follower rank of **every** channel they follow, and the subscriber rank of every channel they subscribe to.
- **Same rank name in several channels:** every channel file uses `follower` and `subscriber` by default, so the rank is shared. A player keeps it as long as they follow *any* of those channels.
- **Different rank names per channel** (for example `alice_follower` and `bob_follower`): a player gets one rank per channel.
- **When a rank is removed:** only when the player hasn't earned it from any channel, and only if every channel that uses that rank name has `Remove ... Rank: true`.
- **Expired channels:** a channel whose authorization expired doesn't give ranks, and ranks it uses aren't removed, until it is reconnected.

Ranks are updated when the plugin starts or reloads, when a player joins, links or unlinks, and when someone follows, subscribes, or their subscription ends.

---

## Followers Only / Subscribers Only

In `config.yml`:

```yaml
Followers Only: false
Subscribers Only: false
# Which channels count. Empty means every connected channel.
Access Channels: []
# "any": following/subscribing to one of them is enough. "all": they need every one.
Access Requirement: any
```

Examples:
- Players must follow at least one of your channels: `Followers Only: true`, `Access Channels: []`, `Access Requirement: any`.
- Players must subscribe to two specific channels: `Subscribers Only: true`, `Access Channels: ["channel_one", "channel_two"]`, `Access Requirement: all`.

Channel names in `Access Channels` are the Twitch login or display name. Names that aren't connected are ignored. If none of them are connected, every connected channel is used.

**Joining an unlinked player.** Players who haven't linked can't join to run `/tc link`. Instead, their kick message contains the link and code. They enter it on Twitch, then rejoin. The streamers themselves (any connected channel's account) can always join.

---

## Commands and permissions

| Command | Permission | What it does |
|---|---|---|
| `tc` | any of the below | Lists the commands you can use. |
| `tc authorize` | `tc.authorize` | Gives a link and code to connect a Twitch channel, or reconnect an expired one. In game, it also links your Minecraft account to that channel's Twitch account. |
| `tc accounts` | `tc.admin` | Lists connected channels, their status, follower and subscriber counts, and settings files. |
| `tc reload [channel]` | `tc.admin` | Reloads everything, or with a channel name, only that channel's settings and connection. |
| `tc revoke [channel]` | `tc.admin` | Disconnects a channel and removes its authorization. The channel name can be left out when only one is connected. |
| `tc msg [channel\|all] <message>` | `tc.admin` | Sends a message to a channel's Twitch chat, or to all of them. The channel name can be left out when only one is connected. |
| `tc stop` | `tc.admin` | Stops the plugin until `tc reload`. |
| `tc link` | `tc.link` | Links your Minecraft account to your Twitch account. |
| `tc unlink` | `tc.link` | Unlinks it. |

Channel names can be the Twitch login, display name or user ID. Tab completion suggests them.

| Permission | Default | Notes |
|---|---|---|
| `tc.admin` | op | Includes `tc.link` and `tc.authorize`. |
| `tc.authorize` | op | Give this alone to a streamer so they can connect their own channel without other admin commands. |
| `tc.link` | everyone | |

---

## Placeholders

Each event's comment in the channel file lists which placeholders it supports. The common ones:

| Placeholder | Meaning |
|---|---|
| `%BROADCASTER%` | The channel's display name. |
| `%TWITCHUSER%` | The Twitch user who triggered the event (follower, subscriber, raider...). |
| `%PLAYER%` | The Minecraft name of the player linked to that Twitch user. |
| `%CHATTER%` | The person chatting (chat prefixes only). |
| `%TIER%`, `%TOTAL%`, `%MONTHS%`, `%STREAK%`, `%MESSAGE%`, `%VIEWERS%`, `%COST%`, `%REWARD%`, `%TITLE%`, `%AMOUNT%`, `%TYPE%`, `%DESCRIPTION%`, `%LEVEL%`, `%GOAL%`, `%PROGRESS%` | Event details; see each event's comment. |

`%TIER%` is `1`, `2` or `3`.

**About `%PLAYER%`:**
- A command using it only runs if the Twitch user has linked a Minecraft account.
- If that player is offline, their last known name is used. Plugin commands that accept offline players (economy, permissions) still work. Vanilla commands like `give` just report that the player isn't online.
- If the linked player has never joined the server, the command is skipped.

---

## Changing the messages or language

`plugins/TwitchConvergence/messages.yml` has the text the plugin shows: command replies, linking instructions, kick messages, the reminder when joining, and the on-screen titles for events. Edit it, save it as **UTF-8**, and run `tc reload`.

```yaml
Follow:
  Title: "%TWITCHUSER%"
  Subtitle: "&ahas followed %BROADCASTER%!"
```

- Keep the quotes around each message. Use `&` for color codes and `\n` for a new line.
- The comment above a message lists the placeholders it can use.
- Set a message to `""` to turn it off. Messages marked *REQUIRED*, such as kick messages, login codes and privacy notices, can't be turned off.
- If you translate a privacy notice, keep its meaning: it tells people what they are agreeing to.
- If a message is missing, the English one is used. After an update, the console lists any new messages your file doesn't have. To get a fresh copy, rename your file and run `tc reload`.

Some text is set elsewhere: the startup message, chat prefixes and event commands are in each channel's file. Background messages in the console are always in English.

---

## Privacy

The [privacy policy](https://github.com/Forbidden-Soul/TwitchConvergenceDocs/blob/main/PRIVACY.md) explains what the plugin stores and why. In short: everything is stored on your Minecraft server and nothing is sent to the plugin's developer.

**As the server owner, you are responsible for that data.** Protect the `plugins/TwitchConvergence` folder and its backups: they contain Twitch login tokens, which are not encrypted. If someone asks you to remove their data, `tc revoke <channel>` deletes a channel's, and `/tc unlink` removes a player's link.

---

## Troubleshooting

| Problem | What to do |
|---|---|
| `tc authorize` says "Twitch refused the request for a code" | Try again later. If it keeps happening, check for an update to the plugin. |
| The console says `messages.yml` could not be read | There is a typo in the file, often a missing quote mark. The console says which line it is near. Until it's fixed, the previous messages are used. |
| Letters in your messages look wrong | Save `messages.yml` with the encoding set to UTF-8, then run `tc reload`. |
| Ranks or Followers Only are out of date just after a start | Large channels can take a few minutes to load. The console says when it has finished. |
| "Could not retrieve the followers" or "subscribers" | The previously saved list is used. For subscribers, this is normal if the channel isn't an Affiliate or Partner. |
| The wrong channel got connected | You were logged in to a different Twitch account in the browser. Run `tc revoke <channel>`, log in as the right channel, and run `tc authorize` again. |
| "events are turned off" | Set `Enabled: true` in that channel's file and run `tc reload <channel>`. |
| "only X of Y Twitch event subscriptions succeeded" | The console lists which ones failed and why. Some events need the channel to be an Affiliate or Partner (for example subscriptions, bits and channel points). |
| A channel shows *authorization expired* | Log in to Twitch as that channel and run `tc authorize`. |
| Ranks aren't given | Check that Vault and a permissions plugin are installed, that the rank exists in the permissions plugin, and that the player has linked with `/tc link`. |
| A `%PLAYER%` command did nothing | The Twitch user hasn't linked a Minecraft account, or the player has never joined. Vanilla commands also need the player to be online. |
