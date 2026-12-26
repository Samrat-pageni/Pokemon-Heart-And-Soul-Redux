# Pokémon Heart & Soul Redux

## Introduction

Pokémon Heart & Soul Redux is my expanded fork of Pokémon Heart & Soul 2.0. It keeps the Johto and Kanto journey at its core while bringing in Gen 1–9 Pokémon, Mega Evolution, Z-Moves, Raid Dens, new Master Trainers, reworked encounters and smarter trainer AI, a new Pokémon Center Master NPC, a 7-mode Music Player, and full NVDA screen-reader support for mGBA on Windows.

Whether you're replaying Johto looking for tougher battles and modern conveniences, or playing through the whole region with a screen reader, this fork is built to make the game feel bigger, faster, and a lot more replayable.

## The Pokémon Center Master

Inside Pokémon Centers you'll meet a new Master NPC. To unlock his full menu, you first have to beat him in a Pokémon Showdown-style Random Battle where both of you are handed a temporary randomized team of 6 Pokémon (your real party is safely restored as soon as the battle ends). If you'd rather hold off on that fight, he'll still open his Battle Mart for you early.

Once you beat him, his full menu opens up:

* Pokémon Showdown-style Random Battle rematches whenever you want a quick randomized 6v6 match.
* Mirror Battle, where he copies your current team (2 levels lower) and plays it with smart battle AI. Your Pokémon can still evolve normally after winning.
* Gym Leader Rematch Sparring so you can refight Johto Gym Leaders (Falkner through Clair) anytime, with a free heal afterward.
* A tiered Battle Mart whose stock expands as you earn more badges.
* Full team editing: IV Editor (Hyper Training), EV Editor, Nature Changer, Ability Changer, Move Relearner, Happiness Booster, Level Cap adjustments, and Gender Swap.

## Mega Evolution, Master Trainers, Raids, & Post-Game

* **Korrina & Mega Evolution:** Meet Korrina in Goldenrod City's Pokémon Center to challenge her and earn your Mega Ring and Lucario.
* **Mega Master & Ace Pro Trainers:** 16 Mega Master Trainers and 4 Ace Pro Trainers are placed across Johto and Kanto. Beating them unlocks Mega Stones and rare items, and you can rematch them later.
* **Raid Dens:** 10 Raid Dens scattered across Johto and Kanto (from Route 35 and Ecruteak all the way to Cerulean, Celadon, and Mt. Silver).
* **Gen 1–9 Starter Researcher:** Unlocks after your 4th badge so you can pick up starters from across Generations 1 through 9.
* **Kanto Post-Game Expansion:** Take on Team Rainbow Rocket (Proton, Petrel, Ariana, Archer, and Giovanni) and track down the Z-Ring Emissary and Alola Z-Masters (including Hala, Olivia, and Acerola) to unlock Z-Crystals.

## Quality of Life & Changes

* **Qual Tool Kit:** A Key Item that gives you portable Remote PC access, a Poké Vial for healing on the road, and Poké Rider Fly and Flash without wasting move slots on HMs.
* **Gen 1–9 Expansion:** Modern Pokémon, moves, abilities, items, and updated battle mechanics.
* **Reworked Encounters & Trainer AI:** Refreshed wild encounters across the regions and smarter opponent trainers.
* **QoL Options:** Fast Intro, Fast Battles, Challenge Settings, and cleaner Options menus.
* **Music & Audio:**
  * A 7-mode Music Player that lets you switch soundfonts between Modern Studio HD, GB 8-Bit, GBA Emerald, DPPt Sinnoh DS, HGSS Johto DS, FireRed/LeafGreen, and Roland SC-88Pro / SD-90.
  * Extended studio melodic loops across the soundtrack, plus an uncompressed Mega Evolution sound effect.

## Patching the Game

Apply `Patch/Pokemon_HeartAndSoul_Redux.bps` to your own legally obtained copy of **Pokémon Emerald (USA, Europe)** using [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js/) or Floating IPS (Flips).

## NVDA Accessibility (Windows / mGBA)

This release includes my own Pokémon Access for mGBA script. It talks directly to NVDA (and falls back to Windows SAPI5 if NVDA isn't running) to read menus, dialogue, battles, the bag, PC boxes, overworld objects, pathfinding, and puzzles.

To use it:

1. Extract the full ZIP into a regular folder and keep everything inside `NVDA_Access/` together—especially `pokehns.sym` next to `mgba_native_access.lua`.
2. Open your patched ROM in mGBA, press `Alt+T`, open Scripting, go to File -> Load script, and pick `NVDA_Access\mgba_native_access.lua`.

### Hotkeys (active while mGBA is focused)

* Overworld & scanner: `J` / `K` / `L` for previous, current, and next object; `Shift+J` / `Shift+L` to change category filters; `M` for map name; `Y` for coordinates; `E` for surrounding tiles; `T` to repeat text; `I` for badges, level cap, and current music mode.
* Pathfinding: `P` to pathfind to the selected object; `Shift+P` to cycle HM mode; `Shift+A` to cycle pathfinding mode.
* Battle: `H` for the opponent's HP and status; `Shift+H` for your active Pokémon's HP and status.
* Camera & puzzles: `R`, `V`, `D`, and `G` to move the camera up, down, left, and right (`Shift+D` moves left through walls); `F` to snap back to the player; `Shift+F` to pathfind to the camera; `Shift+Y` for camera coordinates; `Shift+C` to toggle camera follow; `U` to solve or guide a puzzle; `Shift+U` to scan the room.

## Note on Graphics & AI Use

I'm a screen-reader user, so to keep things transparent: AI tools were used to help create and integrate additional sprites and graphic work (such as the Redux logo and title banner) where visual pixel editing isn't accessible to me.

## Credits

This project builds on a lot of great community work:

* The **Pokémon Heart & Soul Team** for `pokehns-expansion` 2.0, **resetes12** for **Modern Emerald**, **RHH (ROM Hacking Hideout)** and its contributors for **pokeemerald-expansion v1.15.1**, and **pret** for the **pokeemerald** decompilation.
* **RHH / pokeemerald-expansion** and the community sprite projects (Sugimori Palettes & Sprites, DS Style Gen VI Sprites, Gen VII & Beyond Sprites, Pokémon Gaia icons), **princess-phoenix**, **larryturbo**, and **kidkatt** for Mega Evolution overworld sprites, and the **Pokémon Heart & Soul** art contributors.
* **Frank Wen** for **FluidR3_GM** (MIT License), the **Pokémon Heart & Soul** soundtrack and MIDI contributors, and the GB, GBA, DS, and Roland SC-88Pro / SD-90 style sound banks used in the Music Player.
* The **mGBA** team, **NV Access** (`nvdaControllerClient32.dll`), and **Davy Kager** (`Tolk.dll`).
