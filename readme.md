# Pokémon Heart & Soul Redux

## Introduction

Pokémon Heart & Soul Redux is my expanded fork of Pokémon Heart & Soul 2.0. It keeps the Johto and Kanto journey at its core while bringing in Gen 1–9 Pokémon, Mega Evolution (including the Pokémon Legends: Z-A Mega Stones), Z-Moves, Raid Dens, new Master Trainers, reworked encounters and smarter trainer AI, a custom high-quality audio engine with a 7-mode Music Player, independent BGM/SFX volume controls, audio ducking options, and dynamic music, plus full NVDA screen-reader support for mGBA on Windows.

Whether you're replaying Johto looking for tougher battles and modern conveniences, or playing through the whole region with a screen reader, this fork is built to make the game feel bigger, faster, and a lot more replayable.

Download the latest `Pokemon_HeartAndSoul_Redux.bps` patch and `NVDA_Access.zip` from the [Releases](https://www.google.com/search?q=https://github.com/Samrat-pageni/Pokemon-Heart-And-Soul-Redux/releases/latest) page. See [`CHANGELOG.md`](CHANGELOG.md) for full release notes and bug fixes.

## Quality of Life & Changes

* **3-Tab Options Menu:** The Options menu is split into **3 tabs**—press **`R`** to switch between them—covering general options, battle options, and sound settings (including Fast Intro, Fast Battles, Challenge Settings, Dynamic Music, Audio Ducking, and independent **BGM Volume** and **SFX Volume** sliders).
* **Qual Tool Kit:** A Key Item that gives you portable Remote PC access, a Poké Vial for healing on the road, and Poké Rider Fly and Flash without wasting move slots on HMs.
* **Gen 1–9 Expansion:** Modern Pokémon, moves, abilities, items, and updated battle mechanics.
* **Reworked Encounters & Trainer AI:** Refreshed wild encounters across the regions and smarter opponent trainers.
* **Pokémon Center Master (Optional NPC):** Inside Pokémon Centers you'll find an optional Master NPC who opens a badge-scaled Battle Mart early. If you beat his opening Showdown-style 6v6 Random Battle (your real party is restored afterward), he also unlocks Random Battle rematches, Mirror Battles, Johto Gym Leader sparring, and team editing (IVs, EVs, Natures, Abilities, Move Relearner, Happiness, Level Cap, and Gender Swap).

## Audio & Dynamic Music

* **Custom High-Quality Audio Engine:** I engineered a custom audio engine for this hack—one of the highest quality audio setups GBA ROM hacks have seen—built with zero-reverb clarity, per-soundfont bus calibration, and extended studio melodic loops across the soundtrack, with audio crackling fixed across transitions, battles, and menus.
* **Independent BGM/SFX Volume & Audio Ducking:** Adjust **BGM Volume** and **SFX Volume** separately in 10% steps (from `100%` down to `10%` and `OFF`) and configure **Audio Ducking** inside the **SOUND** tab of the Options menu.
* **7-Mode Music Player:** Listen to your favorite Johto and Kanto tracks with completely different instruments anytime. Open your Bag's **Key Items** pocket and use the **Music Player** (or register it to `Select` for instant switching) to cycle through all 7 soundfonts on the fly:
  * **Modern Studio HD** *(Flagship — custom-engineered by me with a ton of work put into the instrument bank and mix for studio-grade GBA playback)*
  * **GB 8-Bit** *(Classic retro Game Boy chiptune)*
  * **GBA Emerald** *(Original Hoenn GBA soundfont)*
  * **DPPt Sinnoh DS** *(Diamond, Pearl & Platinum DS instruments)*
  * **HGSS Johto DS** *(HeartGold & SoulSilver DS instruments)*
  * **FireRed/LeafGreen** *(Kanto GBA remake instruments)*
  * **Roland SC-88Pro / SD-90** *(Classic hardware synth sound bank)*
* **Dynamic Music (Fast-Forward Pitch & Tempo Compensation):** Normally, speeding up a GBA emulator turns the soundtrack into high-pitched chipmunk noise. With **Dynamic Music** turned on (found in the **SOUND** tab of the Options menu), the game detects your emulator's fast-forward speed in real time and automatically compensates the music's tempo and pitch so your tracks keep playing at normal speed and normal pitch while you speed through the game.
  * **Fast-Forward Note:** Normal-speed audio crackling has been fixed, though you may still experience subtle crackles or glitches when playing with **Dynamic Music** enabled during fast-forward. Speeding up to **3x** is generally cleanest (going to **4x** can introduce more crackles), and because Dynamic Music locks onto your steady speed, use **toggle** fast-forward (default in mGBA is **`Shift+Tab`**) instead of holding or mashing the speed-up key.

## Mega Evolution, Master Trainers, Raids, & Post-Game

* **Mega Evolution, Legends: Z-A Mega Stones, Mega Masters & Ace Pros:** Mega Evolution is available along your journey—including all **Pokémon Legends: Z-A Mega Stones**—with 16 Mega Master Trainers and 4 Ace Pro Trainers placed across Johto and Kanto who reward Mega Stones and rare items and can be rematched later.
* **Raid Dens:** 10 Raid Dens scattered across Johto and Kanto (from Route 35 and Ecruteak all the way to Cerulean, Celadon, and Mt. Silver).
* **Gen 1–9 Starter Researcher:** Unlocks after your 4th badge so you can pick up starters from across Generations 1 through 9.
* **Kanto Post-Game Expansion:** Take on Team Rainbow Rocket (Proton, Petrel, Ariana, Archer, and Giovanni) and track down the Z-Ring Emissary and Alola Z-Masters (including Hala, Olivia, and Acerola) to unlock Z-Crystals.

## Patching the Game

Apply `Pokemon_HeartAndSoul_Redux.bps` (from the [Releases](https://www.google.com/search?q=https://github.com/Samrat-pageni/Pokemon-Heart-And-Soul-Redux/releases/latest) page) to your own legally obtained copy of **Pokémon Emerald (USA, Europe)** using [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js/), Floating IPS (Flips), or mGBA's built-in patcher.

## NVDA Accessibility (Windows / mGBA)

This release includes my own **Pokémon Access for mGBA** script. It talks directly to NVDA (and falls back to Windows SAPI5 if NVDA isn't running) to read menus, dialogue, battles and Double Battles, Pokémon gender, the starting clock, the bag, Someone's PC boxes, overworld objects, and pathfinding.

To use it:

1. Download `NVDA_Access.zip` from the [Releases](https://www.google.com/search?q=https://github.com/Samrat-pageni/Pokemon-Heart-And-Soul-Redux/releases/latest) page, extract the full ZIP into a regular folder, and keep everything inside `NVDA_Access/` together—especially `pokehns.sym` next to `mgba_native_access.lua`.
2. Open your patched ROM in mGBA, press `Alt+T`, open Scripting, go to File -> Load script, and pick `NVDA_Access\mgba_native_access.lua`.

### Experimental Puzzle Support

An experimental **Puzzle Assistant** is built into `NVDA_Access` to help navigate and solve puzzles:

* Press **`U`** inside a puzzle room (or sliding puzzle) to hear the next step, direction sequence, or target tile.
* Press **`Shift+U`** to scan the room for nearby puzzle elements (sliding tiles, switches, boulders, warp pads, ice tiles, or Farfetch'd).
* Where a target or approach tile is available (such as chasing Farfetch'd in Ilex Forest), follow the spoken steps or press **`P`** to pathfind toward the target.

### Supported Puzzles

* **Ruins of Alph Sliding Tile Puzzles** (Kabuto, Omanyte, Aerodactyl, and Ho-Oh)
* **Ilex Forest Farfetch'd Chase**
* **Ecruteak City Gym** (invisible-floor safe-path guide)
* **Vermilion City Gym** (electric trash can switch reader)
* **Saffron City Gym & Tin Tower** (warp and teleport pad guide)
* **Ice Path & Mahogany City Gym** (ice-sliding puzzle guide)
* **Strength Boulder Puzzles** (Cianwood City Gym, Victory Road, and boulder-to-switch or hole rooms)
* **Cracked Ice, Spinner, Rock Climb & Switch Rooms** (Goldenrod Underground switches, Rocket HQ, etc.)

### Hotkeys (active while mGBA is focused)

* Overworld & scanner: `J` / `K` / `L` for previous, current, and next object; `Shift+J` / `Shift+L` to change category filters; `M` for map name; `Y` for coordinates; `E` for surrounding tiles; `T` to repeat text; `I` for badges, level cap, and current music mode.
* Pathfinding: `P` to pathfind to the selected object; `Shift+P` to cycle HM mode; `Shift+A` to cycle pathfinding mode.
* Battle: `H` for the opponent's HP, gender, and status; `Shift+H` for your active Pokémon's HP, gender, and status.
* Camera & puzzles: `R`, `V`, `D`, and `G` to move the camera up, down, left, and right (`Shift+D` moves left through walls); `F` to snap back to the player; `Shift+F` to pathfind to the camera; `Shift+Y` for camera coordinates; `Shift+C` to toggle camera follow; `U` to solve or guide a puzzle; `Shift+U` to scan the room.

## Recommended Emulators

* **Windows:** **mGBA** is the primary tested emulator and is required if you are using the NVDA Accessibility scripts.
* **Android:** Can also be played on **RetroArch** (using the mGBA core).

## Note on Graphics & AI Use

I'm a screen-reader user, so to keep things transparent: AI tools were used to help create and integrate additional sprites and graphic work (such as the Redux logo and title banner) where visual pixel editing isn't accessible to me.

## Credits

This project builds on a lot of great community work:

* The **Pokémon Heart & Soul Team** for `pokehns-expansion` 2.0, **resetes12** for **Modern Emerald**, **RHH (ROM Hacking Hideout)** and its contributors for **pokeemerald-expansion v1.15.1**, and **pret** for the **pokeemerald** decompilation.
* **nuive** ([`nuive/pokemon-access`](https://github.com/nuive/pokemon-access)) and **Tyler Spivey (`tspivey`)** ([`tspivey/pokecrystal-access`](https://github.com/tspivey/pokecrystal-access)) for creating the original **Pokémon Access** VBA-ReRecording screen-reader scripts.
* **RHH / pokeemerald-expansion** and the community sprite projects (Sugimori Palettes & Sprites, DS Style Gen VI Sprites, Gen VII & Beyond Sprites, Pokémon Gaia icons), **princess-phoenix**, **larryturbo**, and **kidkatt** for Mega Evolution overworld sprites, and the **Pokémon Heart & Soul** art contributors.
* **Frank Wen** for **FluidR3_GM** (MIT License), the **Pokémon Heart & Soul** soundtrack and MIDI contributors, and the GB, GBA, DS, and Roland SC-88Pro / SD-90 style sound banks used in the Music Player.
* The **mGBA** team, **NV Access** (`nvdaControllerClient32.dll`), and **Davy Kager** (`Tolk.dll`).