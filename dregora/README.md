# Dregora AI Chat

Install `dregoraaichat-1.0.0.jar` into the RLCraft Dregora 1.12.2 profile's
`mods` directory and launch Minecraft normally. The mod checks this directory's
`latest.json` in the background on startup. It verifies the SHA-256 and Forge
mod metadata, replaces the installed JAR after Minecraft exits, and relaunches
with the same Java arguments. An active world or server session is left alone.
Create `config/dregoraaichat/disable-auto-update` in the profile to disable it.

Messages starting with `!` remain ordinary player chat. Server AI replies
render Markdown in the native Minecraft chat window.
