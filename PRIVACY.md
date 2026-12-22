# TwitchConvergence Privacy Policy

**Effective date:** 2026-12-22

TwitchConvergence is a Minecraft server plugin that connects Twitch channels to a Minecraft server. It uses the Twitch application "Convergence for Minecraft". This policy covers streamers who connect a channel, players who link a Twitch account, and people who follow, subscribe to, chat in or otherwise interact with a connected channel.

## Who holds your data

The plugin runs on Minecraft servers operated by other people. What it stores stays on that server, under the control of **the server's owner**.

**The plugin's developer does not receive, collect or have access to any of it.** The plugin has no analytics or tracking, and the only outside service it contacts is Twitch.

## What is stored on the Minecraft server

| About | What |
|---|---|
| **Connected channels** | Twitch login tokens (access and refresh tokens) and the public Twitch profile: user ID, login, display name, description, account and broadcaster type, image links, view count and creation date. |
| **Followers of a connected channel** | Twitch user ID, login, display name and the date they followed. |
| **Subscribers of a connected channel** | Twitch user ID, login, display name, subscription tier and plan name, whether it was a gift, and who gave it. |
| **Players who link their Twitch account** | Their Minecraft account ID and their Twitch user ID. |

The free version, TwitchConvergenceFree, does not store lists of followers or subscribers.

When a player links an account, the plugin asks for no permissions on their Twitch account. It uses the login once to find out which account it is, then asks Twitch to cancel it.

## What is used but not saved by the plugin

- **Twitch chat and channel events**, such as follows, subscriptions, cheers, raids, channel point redemptions, polls, predictions, goals and hype trains. They are handled as they happen.
- **Minecraft chat**, which can be sent to the connected channel's Twitch chat if the server's owner turns that on.

Chat, names and event details may appear in the Minecraft server's own logs.

## What it is used for

- Giving ranks to followers and subscribers
- Limiting the server to followers or subscribers, if the owner turns that on
- Showing announcements and running the commands the server's owner has set up for channel events
- Passing chat between Twitch and Minecraft, and sending messages to the connected channel's chat

## Who it is shared with

- **Twitch**, to provide these features.
- **People on the Minecraft server**, who may see Twitch names, chat messages and event details in game.
- **Other plugins on the server**, if the owner sets up commands that pass Twitch names or event details to them.

The plugin does not sell data or share it with anyone else.

## How long it is kept, and how to remove it

- **Channel data**, including the follower and subscriber lists, is kept until the server's owner runs `tc revoke`, which deletes it. If a channel's authorization expires or is removed on Twitch, its login tokens are deleted when the plugin finds out, but the lists stay until `tc revoke`.
- **The follower and subscriber lists** are replaced with current ones from Twitch each time the plugin starts or reloads the channel.
- **Player links** are kept until the player runs `/tc unlink`.
- **Streamers** can also remove access at any time in their [Twitch connection settings](https://www.twitch.tv/settings/connections).
- **Server logs and backups** are managed by the server's owner.

To see, correct or delete data about you, contact the owner of the Minecraft server. The developer has no access to it and cannot do this for you.

## Security

Data is sent to Twitch over encrypted connections. The files stored on the Minecraft server are not encrypted, so their safety depends on how the owner protects the server.

## Cookies

The plugin does not use cookies. When you approve access, you do so on Twitch's own website, which is covered by [Twitch's Privacy Notice](https://www.twitch.tv/p/legal/privacy-notice/).

## Changes and contact

Changes to this policy will be published on this page with a new effective date. For questions about the policy or the plugin, contact the developer by opening an issue at <https://github.com/Forbidden-Soul/TwitchConvergenceDocs/issues>. Issues are public, so please don't include personal information or login details.
