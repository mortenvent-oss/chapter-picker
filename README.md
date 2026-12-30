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

## Teammate control in v1.16.2

Both players can update from the main menu. The guest chooses who can play their cards, target enemies and end their turns. Control starts off. Screen sharing has its own settings.

To allow the same friend across runs, choose **Remember next host** on the update completion screen or under **F8 → Settings → Teammate control** on the main menu. Then **join that friend's run first**. The first Steam host you join as a guest gets access for that run and future runs they host, including after a restart. Choose this only for someone you trust.

- **Allow for one run** grants access for the next guest run only. Existing one-run choices never become permanent.
- **Cancel permission** cancels a pending choice before you join. Quitting the game also clears an unused choice.
- **Forget host** in main-menu Settings removes a remembered host. To change hosts, forget the current one and choose again.
- **Stop** or **F9** during a run immediately ends control and forgets the host. Already submitted moves still count. Leaving a run normally keeps a remembered host.

When active, the guest sees **HOST CONTROL ON** with the host's name and retains their own controls. The host chooses **Play for**, then selects a card and an enemy if needed. **End teammate turn** ends only the guest's turn. The guest handles ally targeting, potions, follow-up choices, rewards and the map.

Remembered access is local to this device. Chapter Picker stores the two Steam account IDs in its user data folder. It remembers one host per guest account and ignores display names. Connections without a stable Steam identity support one run only.

Tested on game v0.115.0 with two local game copies and simulated account identities. Live Steam multiplayer remains unverified.

## Updates

When a newer version is out, an "Update ready" button appears under "Pick unlocks (F8)" on the main menu. Nothing is installed until you press it. From version 1.8 the new version takes over right away, without restarting the game. While the main menu is open the mod now and then reads `latest.json` from this page on GitHub, and sends nothing about you or your game.
