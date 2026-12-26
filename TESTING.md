# TwitchConvergence Test Tool

Sends test events to the [TwitchConvergence](https://github.com/Forbidden-Soul/TwitchConvergenceDocs/blob/main/SETUP.md) Minecraft plugin, in place of Twitch. Use it to try out your follows, subs, cheers, raids and other events without needing real viewers. It works with the premium and free versions.

**Use it with a test server.** Test events run the real commands in your channel's settings file. Test followers and subscribers are also added to the channel's saved lists until the plugin next loads them from Twitch.

## Requirements

- Windows 10 or 11, or Windows Server 2016 or newer (64-bit). You don't need to install .NET.
- A Minecraft server running TwitchConvergence, with at least one channel authorized and set to `Enabled: true`. The server can run on any system.

## Use

1. Download `TwitchConvergenceTestTool.exe` and start it. It isn't signed, so Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**.
2. Tell it where the Minecraft server is (see below). It then shows which `Testing Address` to use.
3. In the plugin's `config.yml`, set `Testing Enabled: true` and that `Testing Address`.
4. Run `tc reload` on the Minecraft server. The tool says when a channel connects.
5. Choose what to send from the menu, and look in game and at the server console. The tool says what you should see, but can't check it.

**When you are done, set `Testing Enabled: false` and run `tc reload`.** Until then, the plugin doesn't receive events from Twitch.

### Local or remote

- **Local:** the server is on this computer. Nothing else can connect.
- **Remote:** the server is on another computer. Choose the IP address to listen on, or press Enter for all of them (`0.0.0.0`). If the server is outside your network, also let the tool forward the port on your router with UPnP, or forward TCP port 8080 yourself.

While the port is open to other computers, anyone who finds it can connect and receive the test events. They can't send anything to your Minecraft server. Connections from other computers are shown with their IP address.

The tool also shows your public IP address if it forwards the port, so keep the window off stream.

## Commands

To skip the menu, add a command:

```
TwitchConvergenceTestTool.exe titles
TwitchConvergenceTestTool.exe event resub months=12 streak=hidden
TwitchConvergenceTestTool.exe saved --viewer Sam --viewer-id 12345
```

| Command | What it does |
|---|---|
| `list` | Lists the events and the values they take |
| `event <name> [value=...]` | Sends one event |
| `all` | Sends every event, one at a time |
| `titles` | Sends bursts of events, to test the title queue |
| `edge` | Anonymous viewers, hidden streaks, odd characters, long text, events sent twice, cheer levels, and how polls, predictions and goals can end |
| `saved` | Events for one viewer, to test saved `%PLAYER%` commands |
| `channels` | Events on every connected channel at once |

Commands don't ask how to connect, so they can be used in scripts. They only accept a server on this computer, unless you add `--address 0.0.0.0`, or `--upnp` to also forward the port. `--help` lists all options.

## Problems

- **"Connection refused" on the Minecraft server:** check that the tool is running and that `Testing Address` matches. Only use your public address for a server outside your network, because many routers refuse it from inside.
- **A remote server can't connect:** allow the tool through Windows Firewall, and check that the port is forwarded.
- **The port is already in use:** close the other program, or use `--port` and change `Testing Address`.
- **Nothing connects after restarting the tool:** run `tc reload` again.
- **The forwarded port is still open:** the tool closes it when you quit. If it was killed, most routers close it by themselves within a day. You can also remove it in the router's settings.
- **`%PLAYER%` commands don't run:** they need the Twitch user ID of a player who has linked their account. Set it with `--viewer-id` or in the menu.
- **The wrong channel gets the events:** the plugin doesn't say which channel a connection belongs to, so channels are numbered in the order they connect.

Not affiliated with or endorsed by Mojang, Microsoft or Twitch.
