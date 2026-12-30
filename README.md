# Chapter Picker

A mod for Slay the Spire 2 (game version 0.115.0 or newer).

- Pick exactly which timeline chapters to unlock or lock, and see how each one is normally unlocked
- Hover your draw pile in a fight to see the chance of drawing each card next turn
- Plan a route on the map and see the elites, shops and campfires on it; in co-op, see each other's routes
- See next to each enemy how much damage your hand can do this turn, and whether it kills. Potions and end-of-turn damage (orbs, poison, powers, relics) have their own colours
- Keep several saved runs, make copies of a run, restore backups, and move progress between computers
- In co-op, watch a teammate's game screen live while you play, see their hand and what you can kill together, and point at things on their screen
- Stops the game from losing modded saves at startup

## Install

1. Close the game.
2. Download [ChapterPicker.zip](https://github.com/mortenvent-oss/chapter-picker/raw/main/ChapterPicker.zip) and unzip it into the `mods` folder next to the game's exe. You should end up with `mods/ChapterPicker/ChapterPicker.dll`.
3. If you have an older `SafeSaves` folder in `mods`, delete it. It is built in now.
4. Start the game and press F8 on the main menu. You can change the key under Settings. F8 also works during a run, with saved runs, watching teammates and settings only.

## Watching a teammate

In a co-op run, press Watch next to a teammate's portrait, or open the menu and go to Watch. Shift+F8 shows and hides the windows. You can change that key under Settings.

- **Screen** shows their whole game live, with their mouse, in a window or full screen. No sound. They are asked first. You and your teammate need version 1.14 or newer, the host 1.12 or newer. It goes through the game's own co-op connection.
- **Cards** shows their hand, energy, potions, orbs and damage. Your own game already keeps track of all this in co-op, so nothing is streamed and it works even if they don't have the mod.
- **Pointing:** click a card, enemy, potion or a spot in the picture, and a ring with your name shows up there on their screen. You and your teammate need version 1.13 or newer, the host 1.12 or newer.

Whoever is being watched sees a bar with the watcher's name and a Stop button, as long as they and the host have the mod. Under Settings, "Who can watch your game" can be set to ask first (the default), always allow teammates, or nobody. "Ask me first" covers the picture of your screen. Teammates can open your cards without asking unless you pick Nobody. That choice only reaches them if the host has the mod too.

## Draw odds and the map

In a fight, hover your draw pile to see a short list of how likely each card is to come up in your next draw. Turn it off under Settings.

On the act map, choose **Plan route**. Click a room, then another to extend or change the path. Skip ahead to connect rooms automatically. **Undo** reverses the last selection. **Set route** keeps the path and shares it with teammates in co-op. Choose **Edit route** to change it, **Cancel** to discard edits, or **Clear** to remove it. Setting a route leaves you in charge of moving on the map.

## Teammate control in v1.17.0

**Update and allow** gives every co-op host permission to play your cards, select enemy targets and end your turns in every run you join as a guest. This includes strangers and future runs after restarting. The choice stays on until you revoke it. **Update** alone keeps your existing permissions. Screen sharing is separate.

- **Updating from v1.16.2** — Both players install the regular update. On the completion screen, the guest can choose **Update and allow** or **Close**. Closing keeps the current settings.
- **Later updates** — The updater now offers **Update** and **Update and allow** together before installation. The second choice saves permission only after a successful install.
- **Any time on the main menu** — Open **F8 → Settings → Teammate control**. **Allow all hosts** grants the same access. You can instead choose **Allow for one run** or, on Steam, **Remember next host** to allow only the next Steam host you join across future runs. Existing single-host permissions stay limited unless you choose the broader option.
- **Turn off access** — Click **Stop** or press **F9** during the run, or choose **Revoke access** in Settings. Stop also clears future access. Already submitted moves still count. Leaving a run normally keeps persistent permission.

When active, the guest sees **HOST CONTROL ON** with the host's name and retains their controls. The host chooses **Play for**, selects a card and picks an enemy if needed. **End teammate turn** ends only the guest's turn. The guest handles ally targeting, potions, follow-up choices, rewards and the map.

Permissions are stored on this device. Steam permissions are saved per guest account. With Steam off, all-host access applies to the local game user data folder, including other people sharing that folder. There is no separate updater.

Tested on game v0.115.0 with two local game copies. Live Steam multiplayer remains unverified.

## Updates

When a newer version is out, an "Update ready" button appears under "Pick unlocks (F8)" on the main menu. Nothing is installed until you press it. From version 1.8 the new version takes over right away, without restarting the game. While the main menu is open the mod now and then reads `latest.json` from this page on GitHub, and sends nothing about you or your game.
