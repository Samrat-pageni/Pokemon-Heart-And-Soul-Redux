# Changelog

All notable updates to **Pokémon Heart & Soul Redux** and **Pokémon Access for mGBA (`NVDA_Access`)** are listed here.

## [v1.1] - 2026-12-27

### NVDA Accessibility (`NVDA_Access`)
- **In-Battle Party & Bag Menus:** Fixed an issue where opening your Party or Bag mid-battle stopped the action menu (`SWITCH`, `SHIFT`, `SEND OUT`, `SUMMARY`, `USE`, `CANCEL`) from being read.
- **Yes/No Prompts:** Fixed Yes/No cursor reading across Overworld dialogues, Save prompts, Poké Mart, Party Menu, Wall Clock confirmation, and Battles (including Double Battles).
- **Dynamic Screen Reader for Multichoice & PC Boxes:** Added dynamic on-screen reading for multichoice menus and fixed Someone's PC box labels reading falsely or exiting early.
- **Double Battles:** Fixed move reading for your second active Pokémon, added Double Battle target selection reading, and updated battle HP announcements to read both Left and Right active slots on both sides.
- **Move Learning Fix:** Fixed move-learning text dropping short wrapped move names mid-sentence.
- **Pokémon Gender Support:** Added `Male`, `Female`, and `Genderless` announcements across the Party Menu, Summary Screen, Battle Health Bars, Double Battle target selection, and wild encounters.
- **Starting / Wall Clock Support:** Added speech support for setting, confirming, and viewing the in-game Wall Clock.

### ROM Updates (`Pokemon_HeartAndSoul_Redux.bps`)
- **Level 50 Glitch Fix:** Fixed the level 50 bug.
- **Move Relearner Fix:** Fixed the Pokémon Center Master Move Relearner service.
- **Dynamic Music Toggle:** added a dynamic music toggle to the game, speeding up keeps music at normal. [https://github.com/Samrat-pageni/Pokemon-Heart-And-Soul-Redux/releases/new]

--** reengineered the audio engine for the best possible music. 
## [v1.0] - Initial Public Release

- Expanded Johto and Kanto journey forked from Pokémon Heart & Soul 2.0 with Gen 1–9 Pokémon, moves, abilities, items, and modern battle mechanics.
- Added the **Qual Tool Kit** (Remote PC, Poké Vial, Poké Rider Fly & Flash), revamped high-quality audio engine, and **7-Mode Music Player** with extended melodic studio loops.
- Added **Mega Evolution**, **16 Mega Master Trainers**, **4 Ace Pro Trainers**, **10 Raid Dens**, **Gen 1–9 Starter Researcher**, **Kanto Post-Game Expansion** (Team Rainbow Rocket & Alola Z-Masters), and the optional **Pokémon Center Master NPC**.
- Included **Pokémon Access for mGBA** (`NVDA_Access`) for Windows screen-reader accessibility.
