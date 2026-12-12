# SkyFactory 5 AI Chat 1.0.0

For SkyFactory 5.0.8 on Minecraft 1.20.1, Forge 47.4.0 and Java 17.

[Download the mod](https://github.com/Dodothereal/ATM10-AI-Chat-Releases/releases/download/sf5-v1.0.0/sf5aichat-1.0.0.jar) and check the [SHA-256 checksum](https://github.com/Dodothereal/ATM10-AI-Chat-Releases/releases/download/sf5-v1.0.0/sf5aichat-1.0.0.jar.sha256). Place one copy of `sf5aichat-1.0.0.jar` in the profile's `mods` directory.

## Playing

Client installation is optional. Players without the mod see plain chat replies. With the mod installed, system replies marked `[SF5 AI]` support headings, emphasis, code, lists and clickable web links.

On an authenticated dedicated server, the mod writes only allowlisted player messages to `local/sf5aichat/events.jsonl` for a separate bridge process. Start a message with `!` to keep it out of the bridge. It still appears in ordinary Minecraft chat. Replies go to everyone online while an allowlisted player is present.

## Client updates

The client checks the [SkyFactory 5 feed](https://raw.githubusercontent.com/Dodothereal/ATM10-AI-Chat-Releases/main/skyfactory5/latest.json) on startup. It checks the file size, SHA-256, mod identity, version and game dependencies before scheduling a replacement. A helper installs the new file after Minecraft exits. At an idle title screen the client can restart automatically. An active game continues until you exit normally.

To disable automatic updates, create the file `config/sf5aichat/disable-auto-update` in the profile or set the JVM option `-Dsf5aichat.disableAutoUpdate=true`. Dedicated servers are updated manually.
