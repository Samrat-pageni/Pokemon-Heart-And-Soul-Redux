# Changelog

All notable updates to **Pokémon Heart & Soul Redux** and **Pokémon Access for mGBA (`NVDA_Access`)** are listed here.

## \[v1.1.1\] - 2026-12-28

### ROM Updates (`Pokemon_HeartAndSoul_Redux.bps`)

* **All Pokémon Legends: Z-A Mega Stones:** Added all Mega Stones from Pokémon Legends: Z-A.
* **Audio Ducking & Independent Volume Controls:** Added **Audio Ducking** options along with separate `BGM VOLUME` and `SFX VOLUME` sliders (10% steps from `100%` down to `10%` and `OFF`) in the Options -> `SOUND` tab.
* **Audio Crackling Fix:** Fixed audio crackling across screen transitions, battles, and menus. *(Note: you may still experience subtle crackles or glitches when playing with Dynamic Music enabled during fast-forward.)*
* **Patch Compatibility:** Rebuilt `Pokemon_HeartAndSoul_Redux.bps` for full compatibility with RomPatcher.js, Flips, and mGBA (`Target CRC32: 3AA46891`).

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
* **Dynamic Music Toggle:** Fixed and cleaned up the dynamic music toggle.
* **Team Plasma Battle Music:** Remastered the Team Plasma battle theme for cleaner playback.
* **Patch Compatibility:** Rebuilt `Pokemon_HeartAndSoul_Redux.bps` using `SourceRead` and `TargetRead` actions only (zero `SourceCopy` / `TargetCopy`) for full compatibility with RomPatcher.js, Flips, and mGBA (`Target CRC32: D618F259`).

## \[v1.0\] - Initial Public Release

* Expanded Johto and Kanto journey forked from Pokémon Heart & Soul 2.0 with Gen 1–9 Pokémon, moves, abilities, items, and modern battle mechanics.
* Added the **Qual Tool Kit** (Remote PC, Poké Vial, Poké Rider Fly & Flash), revamped high-quality audio engine, and **7-Mode Music Player** with extended melodic studio loops.
* Added **Mega Evolution**, **16 Mega Master Trainers**, **4 Ace Pro Trainers**, **10 Raid Dens**, **Gen 1–9 Starter Researcher**, **Kanto Post-Game Expansion** (Team Rainbow Rocket & Alola Z-Masters), and the optional **Pokémon Center Master NPC**.
* Included **Pokémon Access for mGBA** (`NVDA_Access`) for Windows screen-reader accessibility.