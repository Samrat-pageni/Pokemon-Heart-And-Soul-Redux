# Pokémon Heart & Soul Redux

## Introduction

Pokémon Heart & Soul Redux is my expanded fork of Pokémon Heart & Soul 2.0. It keeps the Johto and Kanto journey at its core while bringing in Gen 1–9 Pokémon, Mega Evolution, Z-Moves, Raid Dens, new Master Trainers, reworked encounters and smarter trainer AI, a custom high-quality audio engine with a 7-mode Music Player and dynamic music, DexNav wild Pokémon hunting, and full NVDA screen-reader support for mGBA on Windows.

Whether you're replaying Johto looking for tougher battles and modern conveniences, or playing through the whole region with a screen reader, this fork is built to make the game feel bigger, faster, and a lot more replayable.

Download the latest `Pokemon_HeartAndSoul_Redux_v1.2_Patch.zip` and `NVDA_Access.zip` from the [Releases](https://www.google.com/search?q=https://github.com/Samrat-pageni/Pokemon-Heart-And-Soul-Redux/releases/latest) page. See [`CHANGELOG.md`](CHANGELOG.md) for full release notes and bug fixes.

## Quality of Life & Changes

* **3-Tab Options Menu:** The Options menu is split into **3 tabs**—press **`R`** to switch between them—covering general options, battle options, and sound settings (including Fast Intro, Fast Battles, Challenge Settings, Audio Ducking, independent `BGM VOLUME` and `SFX VOLUME` sliders, and Dynamic Music).
* **Choose Any Gen 1–9 Starter:** Start your adventure with any of the 27 starter Pokémon across Generations 1 through 9.
* **Qual Tool Kit:** A Key Item earned with your first badge in Violet City Gym (also given automatically when healing at a Pokémon Center if you already have Badge 1 on an updated save). It includes portable **Remote PC** access, a **Poké Vial** (6 healing charges refilled at Pokémon Centers), **Poké Rider Fly and Flash** without wasting move slots on HMs, an **Infinite Repel** toggle, and a **Time Changer**.
* **DexNav Wild Pokémon Hunting:** Scan for specific wild Pokémon in any route or cave right from the Start Menu, complete with extended search time and full screen-reader support.
* **Gen 1–9 Expansion & Z-A Mega Stones:** Modern Pokémon, moves, abilities, items, updated battle mechanics, and all Mega Stones from Pokémon Legends: Z-A.
* **HGSS-Style Follower Pokémon:** Your lead Pokémon walks behind you across Johto and Kanto. (There are no roaming wild overworld Pokémon sprites in the grass.)
* **Reworked Encounters & Trainer AI:** Refreshed wild encounters across the regions and smarter opponent trainers.
* **Pokémon Center Master (Optional NPC):** Inside Pokémon Centers you'll find an optional Master NPC who opens a badge-scaled Battle Mart early and lets you redeem **Mystery Gift Codes** right away. If you beat his opening Showdown-style 6v6 Random Battle (your real party is restored afterward), he also unlocks Random Battle rematches, Mirror Battles, Wonder Trade, Johto Gym Leader sparring, and team editing (IVs, EVs, Natures, Abilities, Move Relearner, Happiness, Level Cap, and Gender Swap).

## Qual Tool Kit: Infinite Repel, Time Changer & More

Open your Bag's **Key Items** pocket and select the **Qual Tool Kit** (or register it to **`Select`** for quick access) to use:

* **Remote PC:** Access your Pokémon storage boxes from anywhere.
* **Poké Vial:** Heal your entire party on the road (holds **6 charges**, automatically refilled whenever you heal at a Pokémon Center).
* **Poké Rider Fly & Flash:** Fly between visited towns or light up dark caves without teaching HMs to your party.
* **Infinite Repel (Toggle):** Turn Infinite Repel **ON** or **OFF** anytime—no more buying or reapplying Repels every few hundred steps.
* **Time Changer:** Switch the in-game time of day whenever you like for time-based encounters and evolutions:
  * **Morning** (`7:00 AM`)
  * **Day** (`12:00 PM`)
  * **Evening** (`6:30 PM`)
  * **Night** (`9:00 PM`)

## How to Use the DexNav

The **DexNav** lets you search for and encounter specific wild Pokémon in any area you visit.

### Opening & Starting a Search

1. Open the **Start Menu** and select **DEXNAV**.
2. Choose a Pokémon shown on the radar for the current area to start scanning for it.
3. A hidden target tile will rustle or shake somewhere nearby, and you now have **60 seconds** to reach it before the Pokémon flees (extended from 15 seconds of emerald expansion default. ).

### Approaching & Catching Without Scaring It Away

DexNav encounters are sensitive to movement speed. If you move too fast near the shaking tile, the Pokémon will run away:

* **Within 4 tiles:** Do **not** run or ride a Bike—switch to walking.
* **Within 2 tiles:** **Hold `A`** while stepping with the D-pad to **creep** slowly up to the target tile.
* **Auto-Run Note:** If you have **Auto-Run** turned on in your Options, either turn Auto-Run off before approaching or hold **`B` + `A`** together while stepping so your character creeps instead of running.

### Using the DexNav with NVDA (`NVDA_Access`)

* `NVDA_Access` reads out DexNav menu options, target species details, distance alerts, and creeping reminders automatically.
* Press **`P`** to pathfind toward the detected DexNav Pokémon, and watch for the spoken **"Hold A to creep"** reminder as you close in within 3 tiles.

## How to Get the DexNav When Updating a Save File

If you are continuing from an older save file created before the DexNav was added:

1. Make sure you have already received the **Pokédex** from Professor Oak.
2. Visit **Professor Elm** inside his lab in **New Bark Town**.
3. Talk to him—he will automatically recognize your Pokédex and install the **DexNav upgrade** right away.
4. Once installed, **DEXNAV** will appear in your **Start Menu**.

## Mystery Gift Codes

Talk to the **Pokémon Center Master NPC** inside any Pokémon Center and select **Mystery Gift Code**. Each code can be redeemed once per save file (spaces and capitalization do not matter). All Mystery Gift Pokémon come with at least **3 perfect IVs**!

### Mystery Gift Pokémon

| Code | Reward | Notes |
| --- | --- | --- |
| `AAAAA` | Random Wonder Pokémon | Lv. 5–15 (scaled), 10% Shiny chance |
| `UUUUU` | Random Wonder Pokémon | Lv. 5–15 (scaled), 10% Shiny chance |
| `HAPPYNEWYEAR` | Cosmog | Lv. 5, holds Star Piece |
| `CELEBRATE30TH` | Shiny Xerneas | Lv. 50, holds Power Herb |
| `ENJ0YH0L1DAYS` | Shiny Yveltal | Lv. 50, holds Life Orb |
| `P1KACHUGET` | Original Cap Pikachu | Lv. 25, holds Light Ball |
| `1CH00SEY0U` | Partner Cap Pikachu | Lv. 25, holds Light Ball |
| `TRA1NERSCUP` | Shiny Celebi | Lv. 50, holds Lucky Egg |
| `GL0BALCHAMP2021` | Shiny Zacian | Lv. 70, holds Rusted Sword |
| `UM1N0KESH1N` | Victini | Lv. 50, holds Starf Berry |
| `P25MUS1C` | Shiny Toxtricity | Lv. 50, holds Throat Spray |
| `SLEEPTALKW0RLDS` | World Champ Sylveon | Lv. 50, Hidden Ability, holds Throat Spray |
| `SEEY0U1NPALDEA` | Paldean Gimmighoul | Lv. 20, holds Amulet Coin |
| `TEAMSTAR` | Team Star Revavroom | Lv. 50, holds Air Balloon |
| `L1KEAFLUTE` | Ferocious Cetitan | Lv. 50, holds Sitrus Berry |
| `ILOVEZARDS` | Delta Charizard | Lv. 50, Ghost/Dragon, Hidden Ability, holds Delta Charizardite |
| `DELTAVENUSAUR` | Delta Venusaur | Lv. 50, Fairy/Psychic, Hidden Ability, holds Delta Venusaurite |
| `DELTABLASTOISE` | Delta Blastoise | Lv. 50, Dark/Fighting, Hidden Ability, holds Delta Blastoisinite |
| `EVE` *(or `EEVEE`)* | Partner Eevee | Lv. 15, Hidden Ability, holds Soothe Bell |
|  ` random6 ` |  | Get a set of 6 random lv:5 mons
### Mystery Gift Item Packs

| Code | Reward |
| --- | --- |
| `PREPAR1NG` | Battle Prep Kit (5 Max Revives, 10 Full Restores, 10 Ultra Balls) |
| `THX4Y0URHELP` | Treasure & Candy Pack (5 Rare Candies, 5 Star Pieces, 5 Big Nuggets) |
| `ARCEUSADVENTURE` | Explorer Ball Pack (30 Ultra Balls, 15 Heavy Balls, 15 Quick Balls) |
| `TOKUSE1STUDY` | Ability Master Pack (3 Ability Capsules, 3 Ability Patches) |
| `L0VEL0VEL0VE` | Love Ball Bundle (5 Love Balls, 2 Heart Scales) |
| `HAPPYVALENT1NE` | Breeder's Kit (1 Destiny Knot, 1 Everstone, 5 Rare Candies) |
| `RARECANDY99` | 99 Rare Candies |
| `MASTERMIND` | 10 Master Balls |

## Audio & Dynamic Music

* **Custom High-Quality Audio Engine:** I engineered a custom audio engine for this hack—one of the highest quality audio setups GBA ROM hacks have seen—built with zero-reverb clarity, per-soundfont bus calibration, Audio Ducking, independent `BGM VOLUME` and `SFX VOLUME` sliders, and extended studio melodic loops across the soundtrack.
* **7-Mode Music Player:** Listen to your favorite Johto and Kanto tracks with completely different instruments anytime. Open your Bag's **Key Items** pocket and use the **Music Player** (or register it to `Select` for instant switching) to cycle through all 7 soundfonts on the fly:
  * **Modern Studio HD** *(Flagship — custom-engineered by me with a ton of work put into the instrument bank and mix for studio-grade GBA playback)*
  * **GB 8-Bit** *(Classic retro Game Boy chiptune)*
  * **GBA Emerald** *(Original Hoenn GBA soundfont)*
  * **DPPt Sinnoh DS** *(Diamond, Pearl & Platinum DS instruments)*
  * **HGSS Johto DS** *(HeartGold & SoulSilver DS instruments)*
  * **FireRed/LeafGreen** *(Kanto GBA remake instruments)*
  * **Roland SC-88Pro / SD-90** *(Classic hardware synth sound bank)*
* **Dynamic Music (Fast-Forward Pitch & Tempo Compensation):** Normally, speeding up a GBA emulator turns the soundtrack into high-pitched chipmunk noise. With **Dynamic Music** turned on (found in the **SOUND** tab of the Options menu), the game detects your emulator's fast-forward speed in real time and automatically keeps both tempo and pitch steady—even across track changes—so your music stays smooth while you speed through the game.
  * **Fast-Forward Tip:** You can speed up cleanly to **3x**; going to **4x** can introduce audio crackles. Because Dynamic Music locks onto your steady speed, holding or mashing the speed-up key won't work well—use **toggle** fast-forward instead (default in mGBA is **`Shift+Tab`**).

## Mega Evolution, Master Trainers, Raids, & Post-Game

* **Mega Evolution, Mega Masters & Ace Pros:** Mega Evolution is available along your journey, with 16 Mega Master Trainers and 4 Ace Pro Trainers placed across Johto and Kanto who reward Mega Stones and rare items and can be rematched later.
* **Raid Dens:** 10 Raid Dens scattered across Johto and Kanto (from Route 35 and Ecruteak all the way to Cerulean, Celadon, and Mt. Silver).
* **Gen 1–9 Starter Researcher:** Unlocks after your 4th badge so you can pick up starters from across Generations 1 through 9.
* **Kanto Post-Game Expansion:** Take on Team Rainbow Rocket (Proton, Petrel, Ariana, Archer, and Giovanni) and track down the Z-Ring Emissary and Alola Z-Masters (including Hala, Olivia, and Acerola) to unlock Z-Crystals.

## What's New in v1.2

* **Full DexNav Support:** Extended the DexNav search timer from 15 seconds to **60 seconds**, added full screen-reader support and distance-based creeping reminders (`Hold A to creep`), and enabled `P` pathfinding to detected DexNav Pokémon.
* **Unified Menu Cursor Sound & Soundfont Fix:** Scrolling through menus and the Bag now uses the crisp DexNav-style scroll sound while dialogue and pressing `A` keep the classic click. Menu navigation sound effects now play reliably on **all 7 soundfonts**.
* **Smooth Track Changes with Dynamic Music & Fast-Forward:** Fixed the brief pitch spike that occurred when music tracks changed while playing with both Dynamic Music and fast-forward enabled.
* **Instant, Clean Accessibility Startup:** Eliminated startup lag, freezes, and random/garbage speech before the title screen loads.
* **Accurate Map Announcements:** Fixed New Bark Town and Johto map names so exiting buildings (including your house) always announces the correct location.
* **Party, Summary & Puzzle Refinements:** Fixed Party Menu and Summary screen readouts and expanded puzzle assistance across Johto and Kanto Gyms, all floors of Ice Path, Ilex Forest Farfetch'd, and the Game Corner Slot Machine (including Sonic Cry audio feedback).

See [`CHANGELOG.md`](CHANGELOG.md) for the complete version-by-version history.

## Patching the Game

Apply `Pokemon_HeartAndSoul_Redux.bps` (from the [Releases](https://www.google.com/search?q=https://github.com/Samrat-pageni/Pokemon-Heart-And-Soul-Redux/releases/latest) page) to your own legally obtained copy of **Pokémon Emerald (USA, Europe)** using [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js/), Floating IPS (Flips), or mGBA's built-in patcher.

## NVDA Accessibility (Windows / mGBA)

This release includes my own **Pokémon Access for mGBA** script. It talks directly to NVDA (and falls back to Windows SAPI5 if NVDA isn't running) to read menus, dialogue, battles and Double Battles, Pokémon gender, the starting clock, the bag, Someone's PC boxes, DexNav encounters, the Game Corner Slot Machine, overworld objects, puzzles, and pathfinding.

To use it:

1. Download `NVDA_Access.zip` from the [Releases](https://www.google.com/search?q=https://github.com/Samrat-pageni/Pokemon-Heart-And-Soul-Redux/releases/latest) page, extract the full ZIP into a regular folder, and keep everything inside `NVDA_Access/` together next to `mgba_native_access.lua`.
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
* **Ice Path (all floors) & Mahogany City Gym** (ice-sliding puzzle guide)
* **Strength Boulder Puzzles** (Cianwood City Gym, Victory Road, and boulder-to-switch or hole rooms)
* **Cracked Ice, Spinner, Rock Climb & Switch Rooms** (Goldenrod Underground switches, Rocket HQ, etc.)
* **Game Corner Slot Machine** (accessible reel readout & Sonic Cry audio cue support)

### Hotkeys (active while mGBA is focused)

* Overworld & scanner: `J` / `K` / `L` for previous, current, and next object; `Shift+J` / `Shift+L` to change category filters; `M` for map name; `Y` for coordinates; `E` for surrounding tiles; `T` to repeat text; `I` for badges, level cap, and current music mode.
* Pathfinding: `P` to pathfind to the selected object (including detected DexNav Pokémon); `Shift+P` to cycle HM mode; `Shift+A` to cycle pathfinding mode.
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