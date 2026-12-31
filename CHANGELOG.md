# Changelog

All notable updates to **Pokémon Heart & Soul Redux** and **Pokémon Access for mGBA (`NVDA_Access`)** are listed here.

## \[v2.0.0\] - 2026-12-31

### ROM Updates (`Pokemon_HeartAndSoul_Redux.bps`)

* **Added DexNav: with complete nvda accessibility:
Unlocked after getting the pokedex and visiting prof. Elm's lab.
for Updated Saves:** Players updating an existing save file who already have the Pokédex can now visit **Professor Elm** in New Bark Town Lab to receive the **DexNav** upgrade automatically.
* **Qual Tool Kit — Infinite Repel & Time Changer:** Added an **Infinite Repel** toggle (`ON`/`OFF`) and a **Time Changer** (Morning `7:00 AM`, Day `12:00 PM`, Evening `6:30 PM`, Night `9:00 PM`) to the Qual Tool Kit Key Item.
* ** Added the delta starter trio from Pokémon Insurgence, Delta Charizard: Dragon/ghost type,  Delta Venusaur: fairy/psychic type, Delta Blastoise: Dark/Fighting type. All can be redeemed using Mystery Gift codes.
* **Mystery Gift Code System:** Added 27 redeemable Mystery Gift codes through the Pokémon Center Master NPC (including Wonder Pokémon, Shiny Legends, Cap Pikachus, Delta Starters with their Mega Stones, Partner Eevee, and item packs), with every Mystery Gift Pokémon guaranteed at least 3 perfect IVs.
* **Menu Sound Effects Across All 7 Soundfonts:** Fixed menu navigation sound effects getting muted when switching the Music Player to soundfonts other than Modern Studio HD or HGSS.
* **Dynamic Music Track-Change Pitch Fix:** Fixed the brief pitch spike that occurred when changing music tracks while playing with both **Dynamic Music** and fast-forward enabled, while keeping performance smooth with zero extra lag.
* **Patch Compatibility:** Rebuilt and verified `Pokemon_HeartAndSoul_Redux_v1.2.bps` against a clean **Pokémon Emerald (USA, Europe)** ROM for full compatibility with RomPatcher.js, Flips, and mGBA.
* ** Added a wider variety of Pokémons spanning gen 1 to 9 in the 6 v 6 random battel. And also added a 6 v 6 random battel with Dynamax Enabled.

### NVDA Accessibility (`NVDA_Access`)

* **New Bark Town & Johto Map Name Fixes:** Fixed exiting New Bark Town buildings (including your house) announcing the wrong area, and corrected Johto map names including Safari Zone Gate, Mahogany Town, and Blackthorn City.
* **DexNav Accessibility & Creeping Hints:** Added full DexNav screen-reader support, pathfinding (`P`) to detected DexNav Pokémon, and spoken reminders to **hold `A` to creep** (and `B` + `A` if Auto-Run is enabled) when closing within 2–3 tiles.
* **Party Menu & Summary Fixes:** Fixed Party Menu cancel behavior, Summary screen Move 1 announcements, and brief Level 0 display flashes.
* **Expanded Puzzle & Minigame Support:** Added guidance across 6 Gym puzzles, all 5 Ice Path floors, Ilex Forest Farfetch'd chasing, and Game Corner Slot Machine accessibility with Sonic Cry audio puzzle cues.

## \[v1.1.1\] - 2026-12-28

### ROM Updates (`Pokemon_HeartAndSoul_Redux.bps`)

* **Choose Any Gen 1–9 Starter:** You can now choose your starting Pokémon from any of the 27 starters across Generations 1 through 9.
* **All Pokémon Legends: Z-A Mega Stones:** Added all Mega Stones from Pokémon Legends: Z-A.
* **Audio Ducking & Independent Volume Controls:** Added **Audio Ducking** options along with separate `BGM VOLUME` and `SFX VOLUME` sliders (10% steps from `100%` down to `10%` and `OFF`) in the Options -> `SOUND` tab.
* **Audio Crackling Fix:** Fixed audio crackling across screen transitions, battles, and menus.

### NVDA Accessibility (`NVDA_Access`)

* **Experimental Puzzle Support:** Added experimental puzzle support (`U` to solve or guide, `Shift+U` to scan the room, and `P` to pathfind where a target applies—see the **Supported Puzzles** section in `README.md` for the full list).
* **Ilex Forest Navigation & Farfetch'd Support:** Fixed navigation in Ilex Forest and added support for chasing Farfetch'd.
* **Cuttable Trees, Headbutt Trees & HM Obstacles:** Fixed Cuttable trees and Headbutt trees not being detected in certain areas, and fixed pathfinding guidance to Cuttable trees, Surf spots, Strength boulders, Rock Smash rocks, and Headbutt trees.
* **Menu Lag & Audio Crackle Fix:** Fixed audio lag and crackling that started after opening the Bag and persisted into the Party and other menus.
* **PC Box Withdraw & Deposit Fix:** Fixed Someone's PC not reading Pokémon when selecting Withdraw or Deposit.
* **Evolution & Egg Hatching Announcements:** Fixed messages not being announced when a Pokémon evolves or an Egg hatches.
* **In-Battle Menu Resume Fix:** Fixed battle narration and menus not resuming cleanly after opening Party, Summary, or Bag mid-battle.
* **Move Relearner & Multichoice Menus:** Fixed Move Relearner and multichoice options reading reliably.

## \[v1.1\] - 2026-12-27

### NVDA Accessibility (`NVDA_Access`)

* **In-Battle Party & Bag Menus:** Fixed an issue where opening your Party or Bag mid-battle stopped the action menu (`SWITCH`, `SHIFT`, `SEND OUT`, `SUMMARY`, `USE`, `CANCEL`) from being read.
* **Yes/No Prompts:** Fixed Yes/No cursor reading across Overworld dialogues, Save prompts, Poké Mart, Party Menu, Wall Clock confirmation, and Battles (including Double Battles).
* **Dynamic Screen Reader for Multichoice & PC Boxes:** Added dynamic on-screen reading for multichoice menus and fixed Someone's PC box labels reading falsely or exiting early.
* **Double Battles:** Fixed move reading for your second active Pokémon, added Double Battle target selection reading, and updated battle HP announcements to read both Left and Right active slots on both sides.
* **Move Learning Fix:** Fixed move-learning text dropping short wrapped move names mid-sentence.
* **Pokémon Gender Support:** Added `Male`, `Female`, and `Genderless` announcements across the Party Menu, Summary Screen, Battle Health Bars, Double Battle target selection, and wild encounters.
* **Starting / Wall Clock Support:** Added speech support for setting, confirming, and viewing the in-game Wall Clock.

### ROM Updates (`Pokemon_HeartAndSoul_Redux.bps`)

* **Level 50 Glitch Fix:** Fixed the level 50 bug.
* **Move Relearner Fix:** Fixed the Pokémon Center Master Move Relearner service.
* **Dynamic Music Toggle:** Added a Dynamic Music toggle to the game so speeding up keeps music playing at normal pitch and speed.
* **Audio Engine Overhaul:** Reengineered the audio engine for cleaner, higher-quality playback.

## \[v1.0\] - Initial Public Release

* Expanded Johto and Kanto journey forked from Pokémon Heart & Soul 2.0 with Gen 1–9 Pokémon, moves, abilities, items, and modern battle mechanics.
* Added the **Qual Tool Kit** (Remote PC, Poké Vial, Poké Rider Fly & Flash), revamped high-quality audio engine, and **7-Mode Music Player** with extended melodic studio loops.
* Added **Mega Evolution**, **16 Mega Master Trainers**, **4 Ace Pro Trainers**, **10 Raid Dens**, **Gen 1–9 Starter Researcher**, **Kanto Post-Game Expansion** (Team Rainbow Rocket & Alola Z-Masters), and the optional **Pokémon Center Master NPC**.
* Included **Pokémon Access for mGBA** (`NVDA_Access`) for Windows screen-reader accessibility.