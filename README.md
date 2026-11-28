# zinc

A free external for Roblox: player ESP, aim assist, movement tools and a Lua runtime, in a clean HUD-style menu.

## Download

Get **`zinc-loader.exe`** from the [latest release](https://github.com/nivodev17/zinc/releases/latest).

You only download the loader once. Each time you run it, it:

1. checks this repo for the newest zinc build,
2. downloads it and **verifies its SHA-256** against the release manifest (a file that doesn't match is thrown away),
3. waits for Roblox, then starts zinc.

## Using it

1. Open Roblox and join a game.
2. Run `zinc-loader.exe`.
3. Press **INS** in game to open or close the menu.

Settings reset when zinc closes. Save a config in **Settings → Configs** to keep them.

## Good to know

- **Roblox updates weekly**, and each update breaks zinc until a new build is out. New builds are posted here and
  the loader picks them up automatically.
- **You can get banned.** zinc reads Roblox's memory, which Roblox can detect. Use an alt account.
- **Windows SmartScreen** may warn on first run because the files aren't code-signed. zinc has no login, no
  payments, and never asks for your Roblox password or cookie.
- zinc is free. If someone is selling it, it isn't from here.

## Credits

zinc is built on **Fragment** by Aori, used with permission.
