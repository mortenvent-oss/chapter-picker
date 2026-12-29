# Chapter Picker

A mod for Slay the Spire 2 (game version 0.115.0 or newer).

- Pick exactly which timeline chapters to unlock or lock, and see how each one is normally unlocked
- See next to each enemy how much damage your hand can do this turn, and whether it kills. Potions and end-of-turn damage (orbs, poison, powers, relics) have their own colours
- Keep several saved runs, make copies of a run, restore backups, and move progress between computers
- In co-op, watch a teammate's game in a small window while you play
- Stops the game from losing modded saves at startup

## Install

1. Close the game.
2. Download [ChapterPicker.zip](https://github.com/mortenvent-oss/chapter-picker/raw/main/ChapterPicker.zip) and unzip it into the `mods` folder next to the game's exe. You should end up with `mods/ChapterPicker/ChapterPicker.dll`.
3. If you have an older `SafeSaves` folder in `mods`, delete it. It is built in now.
4. Start the game and press F8 on the main menu. You can change the key under Settings. F8 also works during a run, with saved runs, watching teammates and settings only.

## Watching a teammate

In a co-op run, open the menu, go to Watch and pick a teammate. You, your teammate and the host all need version 1.12 or newer.

They are asked first, and see a bar with your name and a Stop button for as long as you watch. Under Settings, "Who can watch your game" can be set to ask first (the default), always allow teammates, or nobody. Only the game's own picture is sent, never the rest of the screen and no sound. It goes through the game's own co-op connection, so the host's game passes it along.

## Updates

When a newer version is out, an "Update ready" button appears under "Pick unlocks (F8)" on the main menu. Nothing is installed until you press it. From version 1.8 the new version takes over right away, without restarting the game. While the main menu is open the mod now and then reads `latest.json` from this page, and sends nothing about you or your game.
