# Changelog

## [3.9.0] - 2026-09-11

### Fixed
- **National Dex 1.2.x now shows correct Pokémon data** — on 1.2.0 / 1.2.1 ROMs the tracker read every party Pokémon with the old data layout, so species, level, HP, stats, and types all came out as garbage (wrong species numbers, impossible HP values, Lv.0). The newer Nat. Dex releases enlarged their internal Pokémon record, and the tracker now reads the correct layout straight from the ROM, so your party displays accurately. Earlier Nat. Dex (1.1.x) and non-Nat. Dex games are unaffected.
- **Enemy Pokémon and wild encounters now display on National Dex 1.2.x** — the Opponent panel showed "No enemy data" in battle and wild encounters were recorded as "???", because the in-battle Pokémon record was also enlarged. The tracker now reads it correctly, so enemy stats, types, and moves appear and encounters are logged.
- **Learnset "Moves learned" counter fixed on National Dex 1.2.x** — the move-learning progress read as a glitchy total with no remaining count. 1.2.x widened its level-up move data, which the tracker now reads properly, so learned/total and the next move to learn are correct.
- **Held evolution items now show their names on National Dex 1.2.x** — items like Dusk Stone, Ice Stone, Razor Claw, and other new evolution items appeared as "???" because Nat. Dex reuses some internal item slots for them. They now display the correct names.

## [3.8.0] - 2026-08-23

### Fixed
- **National Dex 1.2.x ROMs no longer show a blank tracker** — the newer Nat. Dex releases (1.2.0 / 1.2.1) reorganized their internal layout, which older builds didn't recognize, leaving the whole tracker blank. The tracker now detects them and reads the game's addresses directly from the ROM, so it keeps working across future Nat. Dex patches without needing an app update. Earlier Nat. Dex (1.1.x) ROMs continue to work as before.

### Added
- **Names for the 48 new National Dex 1.2.x Pokémon** — the mons added in 1.2.x now display their names instead of a number.

## [3.7.0] - 2026-08-14

### Added
- **New 0.5× slow-down speed** — the speed picker now offers 0.5× alongside 1–4×, so you can step through fast or fiddly moments at half pace. Audio pitch is corrected so it still sounds right.
- **"Add a Flag to Logs" tool** — a new item in the in-game Tools menu drops a marker into the logs, letting you flag a moment (e.g. "I was standing here") when reporting a bug so issues are far easier to track down.

### Fixed
- **Ice is now correctly shown as resisted by Fire-types** — on a Fire-type's defense breakdown, Ice attacks were listed as neutral; they now correctly appear as ½× (Fire resists Ice), matching the games.
- **Amnesia's description now reads "Sp. Def"** — it previously said Amnesia raises Sp. Atk, but the move raises Special Defense.

## [3.6.11] - 2026-08-09

### Fixed
- **Evolution info now shows correctly for the Ralts and Bagon lines in Emerald** — Shelgon showed no evolution info at all, and Ralts listed the wrong level (16 instead of 20). The evolution table held incorrect internal species indices for the Bagon → Shelgon → Salamence line (they were pointing at Luvdisc and Relicanth, which don't evolve) plus a wrong level for Ralts. Now corrected: Ralts → Kirlia at Lv. 20, Kirlia → Gardevoir at Lv. 30, Bagon → Shelgon at Lv. 30, and Shelgon → Salamence at Lv. 50.

## [3.6.10] - 2026-08-04

### Fixed
- **The tracker now follows the Pokémon you actually have out in battle** — after switching to a different party member mid-battle, the main panel kept showing your first party slot instead of the Pokémon on the field. It now tracks the active battler (its types, live moves, healing-item percentages, and learnset), matching the Ironmon Tracker, and returns to your lead once the battle ends.

## [3.6.9] - 2026-08-01

### Fixed
- **Tracker detail sheets now reopen every time on animations-disabled devices** — on setups with Android animation scales turned off (common on Retroid Pocket and similar handhelds), tapping a tracker item opened its move/ability/type detail sheet only the first time each run; every later tap did nothing until a new run. All 11 detail sheets now fall back to an instant, non-wedging dialog when animations are off, while keeping the normal swipe-to-dismiss sheet on standard setups.

### Changed
- **Internal groundwork for iOS** — the tracker's game-reading logic was extracted into a shared Kotlin Multiplatform module so a future iOS build can reuse it. No change to Android behavior; existing run history, saves, and settings are unaffected.

## [3.6.8] - 2026-08-01

### Added
- **Enemy stat-stage changes now show in battle**, just like your own — when the opposing Pokémon's Attack, Defense, Sp. Atk, Sp. Def, Speed, accuracy, or evasion is raised or lowered, the signed change (green for boosts, red for drops) appears in the enemy panel. Previously only the player's stat changes were displayed. Works for both battlers in double battles.

## [3.6.7] - 2026-07-31

### Fixed
- **Combined-area trainer totals no longer inflate as you fight** — in dungeons and gyms whose trainers span multiple sub-maps (Victory Road, Abandoned Ship, Seafloor Cavern, Mt. Pyre, etc.), the total could climb with each win because wins on sub-maps not in the trainer table were being added to the denominator. The total is now taken authoritatively from the trainer data, and defeats from any sub-map count toward it (capped at the total). Abandoned Ship reads /7, Seafloor Cavern /7, Victory Road /17, etc.

## [3.6.6] - 2026-07-31

### Changed
- **Multi-map dungeons and gyms now show one combined trainer count**, matching the Ironmon Tracker. Standing on any floor of Mt. Pyre, the Weather Institute, Lavaridge/Sootopolis Gym, the Magma/Aqua Hideout, the Trick House, the Space Center, S.S. Tidal, and the rest shows the area name and the total trainer count for the whole place, instead of a per-floor slice. This fixes the whole family of per-floor count bugs (trainers appearing on the wrong floor, counts overflowing their total) and also means sub-maps like Mt. Pyre Summit no longer show "Unknown Location."

## [3.6.5] - 2026-07-31

### Fixed
- **Mt. Pyre trainers now show on the Summit** — the 4 Team Aqua grunts were listed under "Mt. Pyre Ext.", but they're actually on the separate Summit map. The Exterior is now correctly trainer-less, and the Summit is named (it previously showed "Unknown Location") with its 4 trainers. Verified against the pokeemerald decompilation.

## [3.6.4] - 2026-07-30

### Fixed
- **Emerald optional double battles now count both trainers** — on NatDex/MaxFR runs the route defeat counter treated every battle as one trainer, so beating two trainers who challenge you together as a double battle only counted as one. Routes with double battles were showing fewer defeats than they should. It now credits both. Always-double single trainers (Twins, couples, etc.) are unaffected — they're one trainer and still count once.

## [3.6.3] - 2026-07-30

### Fixed
- **Emerald route trainer totals no longer count every rival variant** — a route lists all 5–6 starter/gender variants of its single rival battle, but only one is ever fought. The total now collapses them to one, matching the Ironmon Tracker. Corrects Route 110 (19→14), Route 119 (23→18), Route 103 (19→9), and the Rustboro/Lilycove rival spots (6→1).
- **Weather Institute floor split** — Aqua grunt 596 is on 2F, not 1F, so the per-floor counts now read 1F = /2 and 2F = /4 (and the 2F count no longer overflows past its total).

## [3.6.2] - 2026-07-30

### Fixed
- **Emerald route trainer counts were wrong** — Routes 121 and 123 showed "0 trainers" despite having them, and the overall counts were off. The Emerald trainer table was missing 22 maps entirely (158 trainers), including Routes 121–134, Mt. Pyre, Victory Road, the Aqua Hideout, Seafloor Cavern, the Weather Institute, and the Space Center. Five gyms (Dewford, Lavaridge 1F, Rustboro, Mossdeep, Sootopolis 1F) also had the Ruby/Sapphire trainer lists where the Emerald ones belong. The table now matches the Ironmon Tracker's `RouteData.lua` exactly (91 maps, 545 trainers).
- **Emerald location names corrected** — added names for the Weather Institute (1F/2F) and Mt. Pyre Ext., fixed a Magma Hideout floor labeling off-by-one (map 335 is the Battle Dome Room, not Magma Hideout 1F), and renamed the Lilycove hideout to "Aqua Hideout" to match Emerald.

## [3.6.1] - 2026-07-29

### Fixed
- **Log viewer trainer filters now work** — the Rival / Gym / Elite 4 / Boss filters were classifying trainers by their log class text, which didn't match reliably. They now classify by trainer ID using the Ironmon Tracker's trainer-group data, so each filter shows the correct set.

### Changed
- **Log viewer "TMs" tab is now "Gym TMs"** — instead of the full TM list, it shows each gym badge → leader → the TM that leader awards on defeat (tap a leader to open their party). Brock→TM39, Misty→TM3, Lt. Surge→TM34, Erika→TM19, Koga→TM6, Sabrina→TM4, Blaine→TM38, Giovanni→TM26.

## [3.6.0] - 2026-07-28

### Added
- **Randomizer log viewer** — when a run ends, a blue "Review Logs" banner appears at the bottom of the tracker (alongside the red next-run banner) whenever a matching randomizer log sits next to the ROM. Tapping it opens a full-screen viewer with five tabs mirroring the Lua tracker: **Pokémon** (searchable/sortable list → base stats, types, abilities, held items, evolutions, and level-up / TM moves), **Trainers** (filterable by Rival/Gym/Elite 4/Boss → full party with levels, held items, and reconstructed movesets), **Routes** (wild encounters with level ranges and rates, plus route trainers), **TMs**, and **Misc** (game, randomizer version, seed, settings string). The log is auto-detected next to the ROM as either `.log` or `.txt`, and the banner is hidden when no log is present. Route wild-encounter data is currently FireRed/LeafGreen only; all other tabs work on every supported game.

## [3.5.7] - 2026-07-28

### Fixed
- **Opponent's exact HP is no longer shown** — the enemy HP bar previously displayed the precise `current/max` HP number, which is hidden information in Ironmon. The bar (relative HP) remains; the numeric value is now shown only for the player's own Pokémon.
- **Max FR (gen4) tracking corrected — the variant is FireRed-based, not Emerald-based** — the gen4 address table (`max-fr-gen4.json`) had all of its battle-global *and* save-config addresses mistakenly copied from Emerald, while its party addresses were FireRed-based. As a result `gBattleMons`/`gBattlersCount` pointed *inside* the enemy-party memory (single battles misread as doubles, enemy unfindable; live stat stages showing −6 and Fire type flipping to Normal on battle entry), and the SaveBlock pointer/offsets were wrong (the Stats screen showed nothing or garbage). Corrected the runtime addresses to the FireRed-consistent values that match the working gen5 variant: 12 battle globals (battle mons, battler count, party indexes, type flags, outcome, weather, side statuses/timers, communication, hit marker, move-result flags, battle results) plus the SaveBlock pointers (`gSaveBlock1/2ptr` = 0x3005008 / 0x300500C, `EncryptionKeyOffset` = 0xF20). Battle tracking and route reading now work on gen4.
- **Game stats hidden on Max FR (gen4)** — the SaveBlock1 game-stats offset for this variant could not be resolved (the stats block reads all-zero/garbage at every candidate offset), so the steps / battles / center-visits row is hidden on gen4 rather than showing wrong numbers. All other variants are unaffected.
- **Doubles detection hardened** — doubles now additionally requires the engine's authoritative `BATTLE_TYPE_DOUBLE` flag bit (not just `gBattlersCount ≥ 4`), and the UI falls back to the single-column view whenever no valid second enemy is present, so a bad battler-count read can no longer hide the enemy.
- **Live player type/stat-stages guarded** — the lead's live in-battle type override and stat-stage display are now applied only when the `gBattleMons` slot-0 species matches the party lead, preventing corrupted reads from overwriting the correct static data.

## [3.5.5] - 2026-07-13

### Fixed
- **On-screen controls no longer overlap the tracker panel** — the padboard was rendering at full screen width instead of being bounded to the game zone, causing the R and A buttons to land inside the tracker. Wrapped the padboard in a clipping container that is hard-constrained to the game zone boundary; all button positions and touch targets are unaffected. Controls also cannot visually bleed past the game boundary when the size slider is set above 100%.

### Improved
- **All settings logged at ROM start** — each time a ROM loads, a single `IronmonSettings` logcat block captures split fraction, screen/game pixel widths, controls scale and opacity, FPS, speed-button config, game-over condition, ruleset, shader, and name-entry state. Filter with `adb logcat -s IronmonSettings` to snapshot a user's full configuration instantly.

## [3.5.4] - 2026-07-12

### Improved
- **Shader selection is now remembered across sessions** — the last shader picked via Tools → Shaders is automatically re-applied when the app reopens. Choosing "Clear" also persists, so no shader is applied on next launch.

## [3.5.2] - 2026-07-09

### Fixed
- **All dungeon floors now link to the image gallery** — previously only the first floor of multi-floor areas showed the ↗ indicator and gallery tap. Rock Tunnel B1F, Victory Road 2F/3F, Seafoam Islands B1F–B4F, Pokemon Tower 1F–4F/6F–7F, Rocket Hideout B2F, S.S. Anne Kitchen/Captain's Office/Rooms, and Safari Zone North/West now all open the same gallery as the corresponding dungeon's other floors.

## [3.5.1] - 2026-07-05

### Fixed
- **43 missing FRLG locations now named correctly** — S.S. Anne Rooms (IDs 177–178), Canyon Entrance / Sevault Canyon / Tanoby Ruins (255–257), Summit Path 1F–3F (282–284), Ruby Path floors (285–290), Trainer Tower 1F–8F (298–305), Lost Cave Rooms 1–14 (321–334), Tanoby Chambers / Monean / Liptoo / Weepth / Dilford / Scufib / Rixy / Viapois (335–339, 362–363) were all returning "Unknown Location". All 192 Lua-tracker FRLG mapLayoutIds are now covered.
- **Diglett's Cave correctly named "Diglett's Cave B1F"** — was missing the floor suffix, now matches the Lua tracker.
- **Image gallery no longer shows black while loading** — route map and hidden-item images now display a spinner while Glide decodes the asset, and show "Image unavailable" instead of a blank black box if the load fails.
- **Gallery image load diagnostics** — Glide load state (loading/success with size/failure with reason) is now logged under the `Gallery` tag and captured by Export Debug Logs.

## [3.5.0] - 2026-07-05

### Added
- **Doubles battle support** — the tracker now detects doubles battles and automatically switches the MY MON and OPPONENT tabs into Mon 1 / Mon 2 sub-tabs. Swipe left/right navigates between the two active Pokémon per side; the outer tab-pager becomes tap-only so inner swipes aren't hijacked. A "Mon 1 · Mon 2" indicator row appears below the tab bar to signal doubles mode. Enemy 2 species, level, types, HP, and revealed moves are fully tracked using the same `gBattleMons` slot logic as the Lua tracker.

## [3.4.11] - 2026-07-05

### Fixed
- **Underground passage now shows as a named location** — mapLayoutIds 172–174 (Underground Path Entrance, E-W tunnel between Routes 7/8, N-S tunnel between Routes 5/6) and adjacent IDs 169 (Sea Cottage), 170–171 (S.S. Anne Kitchen / Captain's Office), and 176 (Route 12 North Entrance) were missing from the FRLG route table, causing these maps to display as "Unknown Location". The N-S and E-W tunnels also now surface their hidden-item galleries (7 images each, assets were already bundled but never wired up).

## [3.4.10] - 2026-07-02

### Fixed
- **S.S. Anne now shows as a named location** — mapLayoutIds 118–123 (S.S. Anne Ext., 1F, 2F, 3F, B1F, Deck) were missing from the FRLG route table, causing the ship to display as "Unknown Location" and suppressing the image gallery and trainer count display.
- **Bug-type moves now correctly show ½× against Poison-type** — Bug attacking Poison was missing from the type chart, defaulting to 1× (neutral). Megahorn vs. Muk and similar matchups now display the correct "not very effective" multiplier in the defense tab.

### Improved
- **Gallery images are now pinch-to-zoom** — pinch to zoom up to 5× and pan around the image; horizontal swipe-to-next-page is disabled while zoomed in so gestures don't conflict.

## [3.4.7] - 2026-05-30

### Fixed
- **Enemy moves now tracked reliably at high emulation speeds** — at 3× or faster, the game can complete a full turn before the 250ms poll fires. The tracker's first poll after battle start would snapshot the already-executed move as "seen," so every subsequent poll detected no change and silently dropped it. Fixed by switching to a 50ms poll interval during active battles. Also reset `lastEnemyMoveId` to 0 at battle start (instead of pre-consuming whatever was in `gBattleResults+0x24`) and re-snapshot the enemy moveset when a trainer sends out a second Pokémon mid-battle.

## [3.4.6] - 2026-05-26

### Improved
- **Close ROM moved to third position in tools menu** — "Close ROM" now appears directly after "Memory Tools" (above "Save State") for faster access.

## [3.4.5] - 2026-05-26

### Fixed
- **Healing items now shown on NatDex** — the NatDex ROM hack expands the Items pocket from 42 to 120 slots, shifting all downstream bag pockets (KeyItems, Balls, TM/HM, Berries) to new offsets within SaveBlock1. `DataHelper` was not overriding the bag pocket fields for `FIRE_RED_NATDEX` or `EMERALD_NATDEX`, so `BagReader` was reading from the wrong SaveBlock1 region and finding no recognizable items. Corrected `bagPocket_Items_size` (120) and `bagPocket_Berries_offset` (0x684 for NatDex FR, 0x8F8 for NatDex Emerald) in both NatDex address blocks.

## [3.4.4] - 2026-05-26

### Fixed
- **Trainer defeat counts now shown on NatDex** — NatDex ROMs were not displaying any trainer count ("Trainers: X/N") per route. NatDex now uses the same battle-event tracking as MaxFR instead of SaveBlock1 flag reads, which were unreliable on ROM hacks.
- **Wild battles no longer counted as trainer defeats on MaxFR/NatDex** — when a battle ended, the wild/trainer type was read from `BattleState.NONE` (always `isWild = false`), so wild battle endings incorrectly incremented the trainer defeat counter. Fixed by tracking `lastBattleWasWild` during the active battle.
- **Oak's Lab correctly shows 1/1 on MaxFR** — Oak's Lab defines 3 trainer IDs (one per starter choice) but is a single-fight map. The single-fight cap used in vanilla was not applied for MaxFR event tracking, showing 3/3 instead of 1/1.

## [3.4.3] - 2026-05-25

### Fixed
- **Stone-evolution methods now show for Gen I–III Pokémon** — Growlithe, Vulpix, Pikachu, Eevee, Gloom, Weepinbell, Shellder, Staryu, Exeggcute, Sunkern, Lombre, Nuzleaf, Skitty, Clamperl, and others previously displayed no evolution info because only friendship evos were registered in `EvolutionLevel.GEN3_METHODS`. Stone methods (FIRE, WATER, THUNDER, MOON, LEAF, SUN) plus the compound abbreviations from the Lua tracker (LF/SN, STONE, WTR/37, 30/WTR) are now populated and match Lua `PokemonData.lua`. The Evolution detail sheet also renders descriptions for the new compound methods.
- **NatDex Fairy moves now display correct type, power, accuracy, and category** — the six NatDex-added moves (Disarming Voice, Draining Kiss, Play Rough, Fairy Wind, Moonblast, Dazzling Gleam — IDs 355–360) previously fell through to a Normal-type default with power/accuracy zeroed and no Physical/Special icon. Added a `NATDEX_STATS` table in `MoveStatsTable` populated from `NatDexExtension.lua self.Data.natDexMoves`, plus a `NATDEX_RETYPES` map that re-types Sweet Kiss (186), Charm (204), and Moonlight (236) to Fairy when running on NatDex ROMs. `isNatDex` is now threaded from `TrackerPoller` through `PokemonDecoder` and the move-display composables in `TrackerPanel` so party, enemy, revealed-moves, and history views all pick up the correct type.

## [3.4.2] - 2026-05-24

### Fixed
- **Close ROM now reliably returns to ROM list** — the v3.3.5 (`finish()`-only) and earlier v3.4.2 (`startActivity(CLEAR_TOP|SINGLE_TOP) + stopGameJNI() + finish()`) attempts both still exited to the Android launcher in practice. Lifecycle-based teardown depends on SDL's native cleanup (audio thread, GL context, Oboe, singleton mutexes/semaphores) all unwinding cleanly through `onDestroy()` — which is fragile, and any hiccup in that chain collapses the task and falls through to the launcher. Replaced with the proven Quickload "Next Run →" pattern: `startActivity(GameListMaterialActivity, NEW_TASK | CLEAR_TASK) + Process.killProcess()`. ActivityManager receives the launch intent before the process dies, so Android spawns a fresh process rooted at the ROM list — sidestepping the entire SDL teardown path. `stopGameJNI()` and the `runGame.cpp` double-`deinit()` removal stay in place (the double-free was a real latent bug for any future code path that does drive a clean SDL exit).

## [3.3.5] - 2026-05-23

### Fixed
- **"Close ROM" now returns to game list instead of exiting the app** — the Close ROM confirmation dialog was calling `Process.killProcess()` after `finish()`, which terminated the entire process (including the ROM list activity). Now correctly calls `finish()` only, so the user is returned to the game list.

## [3.3.4] - 2026-05-23

### Fixed
- **Auto-randomize timeout increased to 30s** — NatDex ROMs take longer to randomize and were hitting the previous 10s limit, causing the quickload randomize flow to fail on slower devices.

## [3.3.3] - 2026-05-23

### Fixed
- **Emerald enemy level now shows the enemy's level** — `enemyParty` was set to the player party address (`0x020244EC`) instead of the correct enemy party address (`0x02024744`), causing the tracker to display the player lead's level instead of the opponent's level.

## [3.3.2] - 2026-05-23

### Fixed
- **Trainer defeat counts now accurate on MaxFR** — the previous flag-based approach read trainer defeat bits from SaveBlock1 using vanilla FRLG trainer IDs, which differ in MaxFR ROM hacks (causing counts to show 0/N almost always). For MaxFR variants, trainer defeats are now tracked via battle-end events per route instead, giving accurate counts regardless of ROM hack trainer ID assignments. Counts persist across app restarts and reset on new run.
- **Wild battles no longer counted as trainer defeats on MaxFR** — when a battle ended, the wild/trainer flag was read from `BattleState.NONE` (always false), causing wild battle endings to increment the trainer defeat counter. Now tracked via `lastBattleWasWild` set during the active battle.
- **Oak's Lab correctly shows 1 trainer on MaxFR** — Oak's Lab has 3 trainer IDs (one per starter choice) but is a single-fight map. The single-fight cap applied for vanilla was not applied for MaxFR event tracking, showing 3/3 instead of 1/1.

## [3.3.1] - 2026-05-21

### Fixed
- **Emerald route names corrected** — all 16 city/town entries (IDs 1–16) were mapped to wrong names (e.g. Oldale Town showing as "Fortree City", Petalburg City showing as "Littleroot Town"). The full Emerald name table has been rewritten from the Lua tracker's `setupRouteInfoAsRSE()` source. Gyms, Elite Four rooms, houses, dungeons, and other key locations (IDs 54–431) have also been corrected and expanded.

## [3.3.0] - 2026-05-19

### Added
- **Per-species notes** — long-press any Pokémon name in the tracker to open a notes sheet. Notes are saved per-species (by National Dex ID) and persist across runs and sessions. Fully synced with the Lua tracker's notes feature.

## [3.2.4] - 2026-05-19

### Fixed
- **Fusion Bolt now recognized in Max5 FR** — the Max5 FR ROM places Fusion Bolt at move slot 446, but the tracker had no entry for that ID (causing it to display the raw number). Move 446 is now correctly mapped to Fusion Bolt (Electric, Physical, 100 power, 100 accuracy, 5 PP).

## [3.2.1] - 2026-05-17

### Added
- **Evolution detail sheet** — tapping the "Evo Lv.N" or "Evo METHOD" text in the learnset row now opens a bottom sheet with a plain-English description of how that Pokémon evolves (e.g. "Evolves at level 18.", "Evolves when a Leaf Stone is used.", "Evolves when traded (or via Linking Cord)."). Works in the party panel, enemy panel, and route encounter sheet.

## [3.2.0] - 2026-05-17

### Added
- **Evolution data for Gen IV/V (Max FR) and NatDex Pokémon** — the evo level and method (FRIEND, LEAF, FIRE, WATER, MOON, SUN, THUNDER, ICE, DUSK, SHINY, LINK, FEMALE) now display correctly for all supported ROM hacks. Covers 93 Gen IV + 150 Gen V entries for Max FR variants, and 824 entries (IDs 412–1235, Gen IV through Gen IX) for NatDex ROMs.

## [3.1.4] - 2026-05-17

### Fixed
- **Move stats now read from ROM on Max FR / Max EM** — power, type, accuracy, and PP for all moves (Gen III and Gen IV–V) are now read live from the ROM's `gBattleMoves` table instead of a hardcoded lookup table. This fixes incorrect stats for any move rebalanced by the ROM hack (e.g. Outrage showing 90 instead of 120 power on Max FR).

## [3.1.3] - 2026-05-16

### Fixed
- **MaxFR Gen4 species showing as #16669** — `pstats` and `estats` in `max-fr-gen4.json` pointed to Emerald's party RAM addresses instead of FireRed's, so the party struct was read from the wrong location. `gBaseStats` similarly pointed to Emerald's ROM table instead of the Gen4 MaxFR `gSpeciesInfo` at `0x08268F00`. All three corrected to values from the upstream git offsets.
- **MaxFR (gen3/standard) completely broken** — `max-fr.json` had 24 wrong addresses: party base, enemy party, all battle-engine RAM (gBattleMons, gBattleTypeFlags, gBattlersCount, gBattleWeather, gSideStatuses/Timers, gBattleOutcome, gBattleResults, gBattlerPartyIndexes, gHitMarker, gMoveResultFlags, gBattleCommunication), SaveBlock pointers, bag pocket offsets, gameStatsOffset, gameFlagsOffset, and encryptionKeyOffset — all were Emerald values. Corrected to vanilla FireRed values matching the upstream git offsets.
- **MaxFR (gen3) gBaseStats** pointed to Emerald's ROM table; corrected to gen3 MaxFR `gSpeciesInfo` at `0x082671AC`.

## [3.1.2] - 2026-05-16

### Fixed
- **NatDex steps/battles/centers now show correct values** — NatDex FireRed relocates the `gSaveBlock1ptr` and `gSaveBlock2ptr` variables to different IWRAM addresses (`0x03004C38/3C`). Reading the vanilla FR locations gave a garbage pointer, producing garbage stat values. The correct NatDex pointer addresses are now used.

## [3.1.1] - 2026-05-16

### Fixed
- **Steps/battles/centers now visible on MaxFR and NatDex ROMs** — the stat row was hidden while offsets were unverified. Offsets are now computed and confirmed for all supported variants: MaxFR Gen5 FR (`0x1220`), MaxFR Gen4 (`0x15A9`), NatDex FR (`0x1394`), NatDex Emerald (`0x1764`).

## [3.1.0] - 2026-05-16

### Added
- **Intro name entry buttons** — a new Settings → Name Entry toggle adds two overlay buttons (**tName** / **rName**) to the game screen at run start. When tapped, they auto-type your pre-configured trainer or rival name using the existing naming-screen replay engine. Buttons appear between L and the D-pad, centered vertically, and auto-hide once the intro ends (detected via map load). Also hidden when a gamepad is connected. Names are configured in Settings → Name Entry.
- **Enter Trainer Name / Enter Rival Name keybindings** — two new bindable actions in Settings → Input → Set Keybindings. Triggers the same name replay as the on-screen buttons, usable with a controller even when the on-screen buttons are hidden.

## [3.0.3] - 2026-05-15

### Fixed
- **MaxFR Gen5 route encounter species names and sprites** — wild Pokémon on the route tracker now show correct names and sprites for Gen5 species. Names and sprites now use the same `extPokemonMap` lookup as the player and opponent panels (single source of truth).
- **MaxFR Gen5 species ID base corrected** — Gen4 species ID base updated to 412 (matching the NatDex extension scheme) for both the Gen4 and Gen5 FR ROM variants.

### Note
⚠️ **Run counts reset on update.** After installing this update your run counter will be reset to 0. To restore your previous count, long-press your ROM on the ROM select screen → Settings and enter the number manually.

## [3.0.2] - 2026-05-14

### Fixed
- **MaxFR Gen5 / Gen4 species names** — Gen4 Pokémon on MaxFR Gen5 FR and MaxFR Gen4 ROMs were mapped to wrong names (e.g. Skuntank appearing as Hippowdon). The internal species ID base is now correctly set to 412, matching the NatDex extension species ID scheme used by these ROM hacks.

## [3.0.1] - 2026-05-14

### Fixed
- **ROM select run count sync** — the run count editor on the ROM select page (long-press a ROM family → Settings) now reads and writes the same key as the in-game tracker, so edits made there are reflected correctly when you load the ROM.
- **Steps/battles/centers hidden on NatDex** — the stats row (steps, battles, Pokémon Center visits) is now hidden when running a NatDex ROM hack, matching the existing behavior for MaxFR variants where those offsets are unverified.

## [3.0.0] - 2026-05-14

### Added
- **MaxFR / MaxEM ROM hack support** — the tracker now auto-detects three Emerald-based ROM hack variants (MaxFR, MaxFR-Gen4, MaxEM) at load time by fingerprinting the ROM's `gBattleMoves` table. No configuration needed; the correct address set is selected automatically.
- **146 new Gen IV–V moves (IDs 355–500 + Fusion Bolt 559)** — all added moves display correct name, type, base power, accuracy, and PP. Includes Relic Song, Close Combat, Flare Blitz, Aura Sphere, Brave Bird, Earth Power, Draco Meteor, Leaf Storm, and more.
- **51 new abilities (IDs 77–127)** — full name and description for all MaxFR abilities including Technician, Multiscale, Contrary, Prankster, Moxie, and others. Ability 77 correctly resolves to Tangled Feet (instead of vanilla Air Lock) on MaxFR ROMs.
- **Gen IV physical/special split** — move category (Physical / Special / Status) is now read live from the ROM's move struct rather than inferred from type. Physical moves show the orange icon, Special moves show blue, Status moves show pink. Applies to both player and enemy moves.
- **Fairy-type color** — Fairy (type 18) now displays with its canonical pink color (`#EE99AC`) in type chips and coverage sheets on MaxFR and NatDex ROMs.
- **Name Entry Keyboard** — a new overlay lets you type a Pokémon name on your Android keyboard and automatically navigates the in-game Gen III naming screen cursor and presses A for each character. Open it from the Tools menu or bind it to a controller button in Settings → Input → Set Keybindings. Supports uppercase, lowercase, and multi-page cycling (special character page pass-through). Name is confirmed automatically with START + A when done.
- **MaxFR Gen5 species/BST/ability/move data from Lua** — Gen5 FireRed and Gen4 variants now load species names, BSTs, ability descriptions, and move descriptions directly from the ROM hack's bundled Lua data files (`gen5.lua`, `gen4.lua`, `abilities.lua`, `moves.lua`). This fixes incorrect BST display (e.g. Cottonee showing Audino's BST) and ensures kaizo-buffed stats and custom abilities/moves show correct data. Ability IDs are offset-corrected (+1 shift) to match the ROM hack's internal numbering. Sprites for extended species now resolve to the correct Ironmon NatDex tracker sprite ID (national dex +25 offset), fixing wrong sprites such as Cottonee showing as Unfezant. Move category icons (physical/special/status) are now correctly decoded from ROM bit 6 of the move flags byte instead of bit 5, fixing most moves incorrectly showing the status (pink) icon.

## [2.5.1] - 2026-05-11

### Added
- **Coverage Calculator** — tap "Coverage ›" next to your Pokémon's types on the MY MON or OPPONENT tab to open an offensive coverage sheet. Select up to 4 move types to see how well they cover all 17 defender types, sorted best to worst and color-coded (green = super-effective, red = resisted, gray = immune). Fairy type is included automatically on NatDex ROMs.
- **Invert controls layout toggle** — Settings → Layout now has an "Invert tools and start/select" switch. When enabled, the tools button moves to the top of the game zone and the start/select buttons move to the bottom (default keeps tools at bottom, start/select at top).

## [2.5.0] - 2026-05-05

### Added
- **NatDex ROM hack support** — the tracker now detects NatDex FireRed and NatDex Emerald ROM hacks automatically at load time. Species 412–1235 (Gen IV–IX) display correct names, sprites, base stats, types, and Fairy-type effectiveness. Learnset and route encounter lookups are extended to cover the full NatDex range.
- **Fairy type** — Fairy-type effectiveness is now correctly calculated for all matchups (immune to Dragon; weak to Poison and Steel; resists Fighting, Bug, and Dark). Applies to both vanilla and NatDex builds.

### Fixed
- **Bluetooth audio crash (SIGBUS)** — enabling Bluetooth or plugging in headphones while a ROM was running caused a fatal crash. The Oboe audio stream now safely restarts on a background thread after the device switch settles, and the mGBA core is paused during the switchover to prevent racing on the audio buffer.
- **GBA saves not persisting on Android 10** — `WRITE_EXTERNAL_STORAGE` was not being requested on API 29 devices, so `.sav` files were never written to disk and saves were lost on every restart. The permission flow now prompts once on affected devices.

## [2.4.3] - 2026-05-01

### Fixed
- **GBA saves not persisting between sessions on Android 10** — on Android 10 (API 29) devices, the app requested `READ_EXTERNAL_STORAGE` at runtime but never requested `WRITE_EXTERNAL_STORAGE`. Without write permission, mGBA silently failed to create the `.sav` file next to the ROM, so SRAM lived only in RAM and was lost every time the app was restarted. The permission flow now also requests `WRITE_EXTERNAL_STORAGE` on API 29 and below, prompting the user once to grant it. Saves to the API 30+ path (`MANAGE_EXTERNAL_STORAGE`) are unaffected.

## [2.4.2] - 2026-05-01

### Fixed
- **Bluetooth audio crash (SIGBUS)** — enabling Bluetooth or connecting a Bluetooth headset while a ROM was running caused a fatal `SIGBUS` crash. When Android re-routes audio to a Bluetooth device, the underlying AAudio stream is disconnected and its memory-mapped buffer is unmapped. The Oboe audio callback now implements `onErrorAfterClose` to safely restart the audio stream on a background thread after the device switch settles (~200 ms). A paired `AudioDeviceCallback` in `GameActivity` also pauses the mGBA core during the switchover so the emulation thread is not racing the stream teardown.
- **`oboe-audio.cpp` now tracked in git** — the file was previously in the gitignored `mgba/` external-dependency directory and would be lost on a fresh `setup.sh` run. Moved to the tracked `app/src/main/cpp/` directory and updated `CMakeLists.txt` accordingly.

## [2.4.1] - 2026-04-13

### Fixed
- **Thermal throttle crash on Android 11+** — reading thermal headroom was gated on API 29+ but the API requires 30+, causing a crash on some devices during heavy emulation. Now correctly guarded behind API 30.

## [2.4.0] - 2026-04-13

### Added
- **Move history sheet** — tapping the "Revealed Moves* (N)" header on the opponent tab opens a full history sheet listing every move ever seen from that species across all encounters, sorted by first-seen level, with min and max level columns. Each move is tappable for the full move detail sheet.

### Improved
- **Enemy move tracking now matches Lua tracker parity** — the move store is now keyed by species only (not species+level), so moves seen at level 20 persist when you encounter the same species at level 25. Mirrors the Lua tracker's `Tracker.TrackMove` persistent list.
- **Move ordering** — new moves are inserted at the front of the display list; re-seen moves that have slipped past the display window are bubbled back to the front, matching Lua's display window logic.
- **All-four-confirmed display** — when all 4 moves are seen in a single battle, they switch to usage order for the rest of that battle (Lua `BattleNotes.FourMovesIfAllKnown`). Reverts to persistent list at battle end.
- **Staleness indicators** — moves that may have been replaced since last seen are marked with `*` (Lua `calculateMoveStars` logic). The header shows `*` and a total count when more than 4 moves are tracked for a species.
- **Move validation** — moves are only recorded if they were in the enemy's starting moveset (guards against Sketch / Mimic recording incorrect moves).

## [2.3.5] - 2026-04-09

### Fixed
- **ROM launch crash on Android 10** — on devices running Android 10 (API 29) such as the Pocophone F1, tapping a ROM would crash with "Ironmon_emu has stopped" immediately. Root cause: `targetSdk=34` activates scoped storage, which blocks the native emulator core from opening ROM files via raw file paths even with `READ_EXTERNAL_STORAGE` granted. Fixed by adding `requestLegacyExternalStorage="true"` to the manifest, restoring full native file access on Android 10.

## [2.3.4] - 2026-04-08

### Fixed
- **Blank screen on Android 10 (API 29)** — the app showed a grey blank screen on launch on Android 10 devices. The permission check only handled Android 11+ (`MANAGE_EXTERNAL_STORAGE`) with no fallback, so the ROM list never loaded. Now correctly requests `READ_EXTERNAL_STORAGE` on Android 10 and below, then proceeds to the ROM list.

## [2.3.3] - 2026-04-08

### Added
- **Live battle type tracking** — the tracker now reads Pokémon types directly from the battle struct (`gBattleMons`) instead of static ROM data. This means type-changing moves and abilities automatically update the displayed types and type effectiveness in real time: Conversion (user's type → one of their move types), Conversion 2 (user's type → resists last move taken), Camouflage (user's type → terrain type), and Color Change / Kecleon (user's type → type of move just received). Both player and enemy types update. Types revert to base stats at battle end.

## [2.3.2] - 2026-04-01

### Fixed
- **Trash files no longer appear in the ROM list** — files and folders whose names start with `.trash` (case-insensitive) are now skipped during ROM folder scanning. Some phones move deleted files to a `.Trash` folder instead of removing them immediately, causing phantom entries in the family list.

## [2.3.1] - 2026-04-01

### Changed
- **Opponent move list is now a table** — revealed enemy moves display in the same column layout as the player's move table (category icon, type dot, move name, Pwr, Eff, Acc, PP). The Eff column shows how each enemy move hits *our* lead Pokémon (instead of the other way around). STAB moves are highlighted green using the opponent's types.

## [2.3.0] - 2026-03-31

### Added
- **Game Over Condition setting** — new dropdown in Emulator Settings under the Tracker section lets you choose what triggers a run-end: "Lead Pokémon faints" (default), "Highest level faints", or "Entire party faints". Mirrors the three options in the Lua Ironmon Tracker's Game Over settings. Persisted across sessions.

## [2.2.2] - 2026-03-31

### Changed
- **Settings page reorganized** — Emulator Settings now has five labeled sections (Speed, Input, Layout, Tracker, Display) with dividers, making it easier to find settings as the list grows.
- "Hold-Button Speed" renamed to "Fast Forward Speed" throughout.
- **Version display combined** — the version label and update-available banner are now a single line. Shows "Current version: vX.X.X. Up to date." in gray, or "Current version: vX.X.X, vY.Y.Y available — tap to download" in red when an update exists.

### Fixed
- **L button = Fast Forward now fully blocks GBA L** — two bugs fixed: (1) the intercept was gated on Fast Forward Speed ≠ Default Speed, so GBA L still fired when speeds matched; (2) the on-screen L button called `onNativeKeyDown` directly via touch listener, bypassing the intercept entirely. Both paths now respect the setting.

## [2.2.1] - 2026-03-31

### Added
- **Volume key binding** — volume up, volume down, and mute keys can now be captured in the Button Bindings dialog and assigned to any action (quick save, load state, fast forward, etc.). Previously these keys were silently ignored during capture.
- **L button as Fast Forward** — new toggle in Emulator Settings ("L button = Fast Forward (disables GBA L)") that intercepts the physical L button and uses it for fast forward instead of sending it to the GBA emulator.
- **Fast Forward toggle mode** — new toggle in Emulator Settings ("Fast Forward: Toggle (instead of Hold)") that makes the fast forward button press-once-to-activate / press-again-to-deactivate, instead of requiring the button to be held down.

### Changed
- "Fast Forward (Hold)" renamed to "Fast Forward Speed" in the Button Bindings dialog.

## [2.2.0] - 2026-03-31

### Added
- **GachaMon star rating** — the main tracker tab now displays a ★★★★☆☆ star rating (1–5, or 5+) for the lead Pokémon, computed from the same formula used by the Lua Ironmon Tracker's GachaMon system. The score accounts for ability quality, move ratings (with STAB, accuracy, and recoil bonuses), offensive/defensive/speed base stat thresholds, and nature. The numeric score is shown alongside the stars (e.g. `★★★☆☆ (38)`).
- **Rating Ruleset setting** — a new "Rating Ruleset" dropdown in Emulator Settings lets you choose which ruleset to evaluate against: Standard, Ultimate, Kaizo, Survival, Super Kaizo, or Subpar. Banned and adjusted moves/abilities are scored at 0 or 50% per the selected ruleset. Defaults to Standard. Persisted across sessions.

## [2.1.1] - 2026-03-31

### Added
- **Starter ball randomizer** — when a new run begins and the player is in the starter lab with no Pokémon, the tracker now displays a ball picker showing Left / Middle / Right positions. One is randomly highlighted with a ▼ arrow to tell you which starter to grab. A **Reroll** button lets you re-randomize the choice. The picker dismisses automatically once you pick up your starter. Mirrors the Lua tracker's ball picker feature; trigger locations match Lua `RouteData.Locations.IsInLab` (FRLG: Oak's Lab, RSE/Emerald: Route 101).

## [2.1.0] - 2026-03-31

### Added
- **Variable-power move calculations in battle** — move power is now computed live during battle for HP-based, weight-based, friendship-based, and weather-dependent moves. Calculated values display in gold to distinguish them from static labels. Affected moves:
  - **Flail / Reversal** — shows actual power (200/150/100/80/40/20) based on player's current HP
  - **Eruption / Water Spout** — shows computed power (1–150) based on player's current HP
  - **Low Kick** — shows weight bracket (20/40/60/80/100/120) based on enemy species weight (static table from Lua tracker)
  - **Return / Frustration** — shows computed power when friendship is near max (≥100), matching Lua tracker behavior
  - **Hidden Power** — shows power (30–70) computed from player's IVs
  - **Weather Ball** — shows 50 (clear) or 100 (active weather)
- Outside battle, all moves continue showing static labels (`>HP`, `<HP`, `WT`, `VAR`, `>FR`, `<FR`, etc.) unchanged

## [2.0.9] - 2026-03-30

### Added
- **GBA button keyboard bindings** — the "Button Bindings" dialog now has a "GBA Controls" section with all 10 GBA buttons (A, B, L, R, Start, Select, D-pad Up/Down/Left/Right). Each can be rebound to any keyboard key via live capture; defaults match the standard mGBA keyboard layout (X=A, Z=B, Q=L, U=R, Y=Start, N=Select, arrow keys=D-pad). Gamepad button mapping is unchanged.
- **Always hide on-screen controls** — new toggle in Emulator Settings (below "Always show on-screen controls") that permanently hides the padboard. Intended for keyboard or gamepad-only users who don't need touch controls on screen.
- **Tools Menu key binding** — "Tools Menu" added to the bindable actions list so any hardware key can open the in-game tools popup.

### Fixed
- **Button Bindings dialog Save button was off-screen** — the scrollable binding list now caps its height at 55% of the screen height (computed from `LocalConfiguration`), keeping the title and Save/Cancel buttons always visible on all screen sizes.

### Changed
- Key display names now show readable labels ("X", "Z", "DPAD UP") instead of raw numeric codes ("Key(52)") throughout the Button Bindings dialog.

## [2.0.8] - 2026-03-30

### Fixed
- **Catching tutorial battle no longer triggers game-over** — the Old Man / Wally catching demonstration battle is now detected via `sSpecialFlags` (mirrors Lua `Program.updateCatchingTutorial`): when the flag reads 3 the battle is marked as tutorial and the lead-fainted game-over check is suppressed for that battle.

## [2.0.7] - 2026-03-29

### Added
- **Update check** — on each app open the ROM list checks the GitHub releases API for a newer version; if one is found a green banner appears with a tap-to-open link to the release page. The result is cached in SharedPreferences so the banner persists offline until the app is updated.
- **Version display** — current app version (e.g. `v2.0.7`) is shown below the Export Debug Logs button on the ROM list page.

## [2.0.6] - 2026-03-29

### Fixed
- **Audio thread crash on ROM exit** — the Oboe audio stream (`AAudio_1`) kept running after `mCoreThreadJoin` freed `mCoreThread::impl`, causing a null-pointer dereference (`SIGSEGV` at fault addr `0x160`) in the audio callback. Fixed by calling `mOboeDeinit()` before `mCoreThreadJoin()`. Added a defensive `mThread->impl` null check in `onAudioReady` as a secondary guard.
- **Save state load crash** — `QuickLoadState`/`QuickSaveState` called `mCoreLoadState`/`mCoreSaveState` from the JNI thread while the mGBA core thread was running, racing on the GBA timing system (`mTimingSchedule` SIGSEGV). Fixed by wrapping calls with `PauseGame()`/`ResumeGame()` (mCoreThreadInterrupt) so the core is halted before state is touched.
- **Visual freeze after save state load** — `mCoreLoadState` raced with the Oboe audio callback on the `blip_t` audio buffers. The race corrupted the blip read pointer, causing `mCoreSyncProduceAudio` to block forever after the core resumed (GBA CPU blocked → SwappyGL kept swapping the last framebuffer at 60fps, appearing frozen). Fixed by holding `audioBufferMutex` via `mCoreSyncLockAudio`/`mCoreSyncUnlockAudio` around `mCoreLoadState`, and calling `blip_clear` on both channels after load to reset audio to a clean slate.
- **ResumeGame symmetry in save/load state dialogs** — replaced the double-call pattern with a `resumed` guard flag: `ResumeGame()` fires immediately in `onPositive`/`onNegative`, and `onDismiss` calls it only if neither branch ran (back-button/touch-outside dismissal). Exactly one resume per pause, regardless of how the dialog closes.
- **Added GBA-blocked freeze detector** (`mGBA_Freeze` logcat tag) — logs when the GBA core stops delivering video frames for >1.5 s, distinguishing a true GBA thread block from a visually static game state. Also added `mGBA_Load` trace logs for `PauseGame`/`ResumeGame`/`QuickLoadState` showing `interruptDepth` and load result to aid ongoing diagnosis of the post-load freeze.

## [2.0.5] - 2026-03-29

### Added
- **Hide on-screen collapse button** — new toggle in Settings, visible only when "Collapsible tracker panel" is on. When enabled, the ◀/▶ arrow strip is removed from the tracker edge; collapse/expand is then driven exclusively by the "Tracker Open/Close" key binding. A hint below the toggle reminds you to bind the key. When collapsed without the button, the tracker slides fully off-screen (no stub remains).

## [2.0.4] - 2026-03-29

### Fixed
- **30fps lock on retro/handheld devices (root cause fix)** — The Swappy swap interval was set to 16742707ns (59.7275fps = actual GBA rate), which is 76µs longer than one 60Hz frame (16666667ns). Swappy rounded this up to 2 frames = 30fps on all fixed-60Hz devices (Retroid Pocket, Anbernic, etc.). Changed to 16666667ns (60fps) so Swappy always uses exactly 1 frame. Also added `SwappyGL_setMaxAutoSwapIntervalNS(16666667)` to hard-cap auto-doubling, and added a return-value check on `SwappyGL_init`. LTPO tearing prevention on Pixel 7 Pro is unaffected — that is handled by `Surface.setFrameRate(59.7275)` in `surfaceCreated()`, which is unchanged.

## [2.0.3] - 2026-03-29

### Fixed
- **30fps lock on retro/handheld GBA devices** — `SDL_GL_SetSwapInterval(1)` (vsync on) was left as a fallback in `mSDLGLCommonInit`. When Swappy is active, SDL vsync and Swappy both wait on the display — the double-wait halves the effective frame rate to 30fps on 60Hz displays. Now set to `0` so Swappy is the sole frame-pacing authority.

## [2.0.2] - 2026-03-29

### Fixed
- **UPR quickload "cannot save ROM" error** — `overwriteWithRandomizer()` was building a `file://` DocumentFile URI, which UPR-Android's OverwriteService cannot write to under Android 10+ scoped storage. Now resolves the target file from the SAF tree URI (already granted when the user picked their ROM folder) to get a `content://` URI, then explicitly grants UPR-Android (`ly.mens.rndpkmn`) read+write permission on that URI via `grantUriPermission` before sending it to the service. Also added detailed `Quickload` log tags throughout the UPR path to aid future diagnostics.

## [2.0.1] - 2026-03-29

### Fixed
- **Battle stat boost labels were wrong** — stat stages read from `gBattleMons+0x18` were off-by-one (byte 0 is HP, not Atk) and Spe/SpA were swapped. Now reads all 8 bytes and remaps to the correct `[Atk, Def, SpA, SpD, Spe, Acc, Eva]` display order per the Lua tracker source.

## [2.0.0] - 2026-03-28

### Added
- **ROM Family Mode** — each ROM family can now be set to **Batch** (existing behavior: advance through numbered ROMs sequentially) or **UPR** (a single unmodified ROM that gets re-randomized via UPR-Android on every "Next Run"). Switch modes by long-pressing a family card and choosing Family Mode in the settings dialog.
- **UPR-Android integration** — when a family is in UPR mode (or when a batch is exhausted), the tracker binds to UPR-Android's `OverwriteService` (`ly.mens.rndpkmn`), receives the randomized ROM as shared memory, writes it back to disk, and reloads. Requires UPR-Android installed with a version that exposes `OverwriteService`. Requires Android 8.1+ (API 27) for SharedMemory support.
- **Randomizer status indicator** — the ROM list footer now shows "✓ Randomizer installed" (green) or "✗ Randomizer not installed" (grey) so users can tell at a glance whether UPR mode will work.
- **Single-ROM families now appear in the ROM list** — previously only families with 2+ numbered ROMs were shown; a single un-numbered ROM now gets its own family card, enabling UPR-mode solo play.
- **Mode chips on family cards** — every family card shows a blue **BATCH** or orange **UPR** badge so the current mode is always visible at a glance. UPR cards also show "UPR · re-randomized each run" as a subtitle.
- **Family Settings dialog: mode selector** — the long-press settings dialog includes a Batch / UPR chip toggle above the ROM number field. The ROM number field is hidden when UPR is selected (not applicable). Selecting UPR when UPR-Android is not installed shows a red "not installed" error and disables Save.
- **Family tile updates immediately** — switching mode in the settings dialog now refreshes the family card badge in real time without requiring an app restart or ROM reload.
- **`loadNextRom()` helper in GameActivity** — extracted shared quickload logic (used by both the tracker panel button and the game-over Next Run path) into a single private function.

## [1.3.9] - 2026-03-28

### Fixed
- **Audio continues when backgrounded (Z Flip 4)** — `onPause` now always mutes audio when the app leaves foreground; `onWindowFocusChanged` restores the user's mute preference when focus is regained. Fixes audio playing through the SDL AudioTrack thread while the phone is folded/backgrounded.

## [1.3.8] - 2026-03-28

### Added
- **Controls opacity slider** — Emulator Settings dialog (accessible from ROM list and in-game Tools → Settings) now includes a slider (0–100%) to adjust on-screen controls transparency; default 70%
- **Controls scale slider** — Emulator Settings dialog now includes a slider (50–150%) to resize the on-screen controls; default 100%
- **Close ROM** option in Tools menu — shows a "Return to game list?" confirmation dialog; terminates the process cleanly so the ROM list is fully responsive
- **Crash log** — unhandled exceptions are appended to `crash_log.txt` in the app's external files directory for easier debugging (`adb pull` to retrieve)

### Fixed
- **D-pad drag** — finger tracks across the 4 directional buttons: sliding from one direction to another releases the first and fires the second in real time; sliding off releases with no press
- **Multi-touch action buttons** — A, B, L, R, Start, and Select now each use independent per-finger touch listeners, so holding B while pressing a d-pad direction (or any combination of action buttons) works simultaneously
- **App non-responsive after Close ROM** — `finish()` alone left the SDL/mGBA core thread alive; now calls `killProcess()` after finish, matching the quickload pattern

## [1.3.7] - 2026-03-28

### Fixed
- **Xiaomi/MIUI phantom gamepad** — virtual input devices registered by MIUI were falsely detected as gamepads, hiding on-screen controls on Xiaomi devices at launch. Fixed by skipping virtual devices (`InputDevice.isVirtual`) in gamepad detection.

## [1.3.6] - 2026-03-28

### Added
- **General button binding system** — Settings dialog now has a "Set Keybindings" button that opens a dedicated Key Bindings dialog. All six emulator actions (Fast Forward Hold, Save State, Load State, Tracker Open/Close, Next Run, Mute Toggle) can be bound to any physical controller button via live capture: tap an action row, press a button on the controller, binding is saved. Save/Cancel at the bottom. Bindings persist across sessions.
- **One-time migration** — existing "Trigger Button" preference (L2/R2/X/Y chip) is automatically migrated to the new Fast Forward binding on first launch; no manual re-binding needed.

### Changed
- **Collapsible tracker panel toggle** is now always visible in Settings. In overlay modes (100%/0% or 0%/100%) it is greyed out and locked to ON (overlay modes always require collapse/expand behavior).

### Removed
- Removed the 4-chip "Trigger Button" selector from the Settings dialog (superseded by Key Bindings).

## [1.3.5] - 2026-03-28

### Fixed
- **Crash on ROM load** — `ResumeGame()` was being called from `onWindowFocusChanged` on initial launch before the mGBA core thread was initialized, causing SIGSEGV (null pointer dereference in `mCoreThreadContinue → pthread_mutex_lock`). Fix: `ResumeGame()` is now only scheduled when returning from background (after the core has been started and paused at least once), not on the initial activity start.

## [1.3.4] - 2026-03-28

### Added
- **Tracker Size dropdown** in Tools menu — choose any 10%-increment split from 100%/0% to 0%/100% without restarting the game; change takes effect immediately
- **Overlay mode** for 100%/0% (Game Overlay) and 0%/100% (Tracker Overlay) splits — both panels go full-screen and the tracker toggle arrow slides the panel on/off-screen
- **Settings dialog dropdown** — the 3-chip Game/Tracker split selector is replaced with a full 11-option dropdown; the "Collapsible tracker panel" toggle is hidden in overlay modes (forced on automatically)
- Font scale now adjusts proportionally as tracker width changes (scales up for wider tracker panels)

## [1.3.3] - 2026-03-27

### Changed
- Route encounter detail sheet simplified to match opponent tab info only: removed individual base stats (HP/Atk/Def/SpA/SpD/Spe) and abilities
- Route encounter sheet now shows which route(s) the Pokémon was seen on ("Wild on: Route 1, Route 22")
- Route encounter sheet now shows revealed moves (tappable for move detail) when the sheet is opened mid-battle against that species

## [1.3.2] - 2026-03-27

### Fixed
- Release signing configured — APKs are now signed with a stable release keystore instead of the per-machine debug keystore, fixing "application appears to be invalid" on Samsung Knox / flagship devices when sideloading

## [1.3.1] - 2026-03-27

### Added
- **Turbo mode performance logging** — when fast-forward is active, per-frame swap timing is measured via `clock_gettime(CLOCK_MONOTONIC)` around `SwappyGL_swap()`; any frame taking >33ms logs a `mGBA_Perf` warning with duration and cumulative stall count. FPS divergence (actual < 80% of target) and thermal headroom (API 29+, threshold < 0.5) are also logged every 500ms from the FPS coroutine. Run `adb logcat -s mGBA_Perf` to observe. Stall count is also exposed via `getStallCount()` JNI for future UI display.

## [1.3.0] - 2026-03-27

### Added
- **Route encounter detail sheet** — tapping any discovered wild Pokémon sprite in the Routes tab opens a bottom sheet showing the Pokémon's sprite, name, types, base stats (HP/Atk/Def/SpA/SpD/Spe), BST, evolution info, and both abilities. Tapping the type chip row opens the Type Defense sheet; tapping an ability name opens the Ability detail sheet. Undiscovered `?` slots remain non-tappable.

## [1.2.15] - 2026-03-25

### Fixed
- Route encounters no longer persist into the next run — removing `resetGameOver()` from the GAME OVER banner (the run-count double-increment fix in 1.2.13) had the side effect of stopping route data from being cleared on new runs. `manualNextRun()` now always calls `resetGameOver()` after handling the run count, so encounters and revealed moves are wiped at the start of each new run regardless of how it was triggered.

## [1.2.14] - 2026-03-25

### Changed
- Settings dialog: speed-trigger button options reduced to L2, R2, X, and Y only (removed L and R shoulder buttons)
- Settings dialog: chip rows now wrap to the next line on narrow screens instead of overflowing horizontally (`FlowRow`)
- Settings dialog: "Show FPS" toggle moved to the bottom of the dialog
- Settings dialog: "Always show on-screen controls" toggle no longer shows a subtitle — the label alone is sufficient
- Settings dialog: removed capture-from-gamepad feature (auto-detect / default-trigger buttons) — speed trigger is now set by tapping a labeled chip directly

## [1.2.13] - 2026-03-25

### Fixed
- Run count double-incrementing on death: the GAME OVER banner button was calling `resetGameOver()` (setting `isGameOver=false`) before invoking the quickload, which caused `manualNextRun()` to see a false `isGameOver` and increment a second time. Removed the redundant `resetGameOver()` call — the process is killed by quickload anyway
- Additional guard: `manualNextRun()` now uses `AtomicBoolean.getAndSet` so it only increments when transitioning from non-game-over state, preventing any remaining double-count edge cases

## [1.2.12] - 2026-03-23

### Fixed
- Collapsible tracker arrow (`◀`/`▶`) was pushed off-screen when the panel collapsed — the game surface now stops 24dp short of the full width so the arrow strip stays visible
- Arrow direction swapped: `▶` when expanded (tap to collapse), `◀` when collapsed (tap to expand)
- Removed slide animation on collapse/expand — tracker panel now shows/hides instantly

## [1.2.11] - 2026-03-23

### Changed
- APK output file renamed to `ironmon_emulator.apk`

## [1.2.10] - 2026-03-22

### Added
- **Configurable game/tracker split ratio** — choose 70/30, 80/20, or 90/10 in Emulator Settings; tracker fonts scale automatically to fit the narrower panel
- **Collapsible tracker panel** — enable in settings to get a 24dp arrow strip that hides/shows the tracker with a tap or horizontal swipe, giving the game the full screen when collapsed
- **Always show on-screen controls** toggle in settings — disables auto-hide when a gamepad is detected (workaround for controller misfire on padboard buttons)
- **Export Debug Logs** button at the bottom of the ROM list page — captures `logcat` output to a timestamped file and opens the system share sheet

### Fixed
- 19 Psychic-type moves (Future Sight, Calm Mind, Hypnosis, Agility, Reflect, Light Screen, Rest, Amnesia, Kinesis, Psywave, Meditate, Teleport, Barrier, Role Play, Magic Coat, Skill Swap, Imprison, Cosmic Power, Psycho Boost) were incorrectly showing as Ice type — corrected against Lua tracker `PokemonData.TypeIndexMap` (Psychic=14, Ice=15 in ROM)

## [1.2.9] - 2026-03-17

### Added
- Route header now shows trainer count (`Trainers: X/Y`) next to the route name above the tabs — turns green when all trainers on the current route are defeated

## [1.2.8] - 2026-03-17

### Fixed
- Type defense sheet is now scrollable when fully expanded — prevents content being cut off for Pokémon with many weakness/resistance entries
- Type defense sheet now hides 1× (neutral) matchups — only weaknesses, resistances, and immunities are shown
- Variable-power moves (Magnitude, Endeavor, Low Kick, Flail, Reversal, Return, Frustration, Hidden Power, Eruption, Water Spout, Present, Spit Up, OHKO moves, and others) now display the correct label (e.g. `RNG`, `WT`, `<HP`, `>HP`, `>FR`, `<FR`, `VAR`, `100x`, `—`) instead of `1` in the move table and move detail sheet — matching Lua tracker display conventions

## [1.2.7] - 2026-03-16

### Fixed
- Oak's Lab trainer count now shows `0/1` / `1/1` instead of `0/3` — only one rival fight occurs per run (which of the 3 trainer flag IDs fires depends on starter choice); all 3 flags are still checked so the defeat is detected regardless of which starter was picked

## [1.2.6] - 2026-03-16

### Fixed
- MoveStatsTable: Ice and Psychic type IDs were swapped throughout — 12 Ice-type moves (including Ice Beam, Blizzard, Powder Snow, Icy Wind, Sheer Cold) were coded as Psychic, and 9 Psychic moves (including Psychic, Psybeam, Confusion, Extrasensory) were coded as Ice. All corrected to match Lua tracker type constants (Ice=15, Psychic=14)
- EvolutionLevel: Gen III section was keyed by national Dex numbers instead of internal ROM species IDs, causing wrong evolution levels (e.g. Milotic showed "evo lv45", Swablu showed wrong level). Completely rebuilt using correct internal IDs from PokemonData.lua `idInternalToNat` mapping

## [1.2.5] - 2026-03-16

### Fixed
- Route tab now shows all wild Pokémon slots as `?` immediately when entering a route with defined encounters, instead of waiting until the first battle — matches Lua tracker discovery display
- ItemTable corrected against Lua tracker source: multiple sections had wrong IDs (held items off by 2, sellable items off by 4, contest scarves/key items/TMs/HMs all shifted). Shell Bell now correctly shows as Shell Bell instead of Silk Scarf, etc.

## [1.2.0] - 2026-03-15

### Added
- Route image gallery overlay: tapping any route name with available images opens a full-screen tabbed gallery (Maps + Hidden Items) above the game
- 106 hidden-item location images sourced from the FR/LG imgur album, organized by route/dungeon
- 11 dungeon/building route maps (Mt. Moon, Rock Tunnel, Power Plant, Rocket Hideout, Safari Zone, Seafoam Islands, Silph Co., Victory Road, Poke Mansion, Saffron Gym, S.S. Anne)
- `ImageAssetMap` — explicit route-name → asset-path mapping covering 46 FRLG locations
- `GalleryOverlay` — full-screen Compose Dialog with HorizontalPager, ◀ ▶ navigation, and per-tab empty state
- Routes with images show a `↗` indicator in both the header and the Routes tab
- `download_imgur_items.py` — Imgur API script for fetching additional hidden-item images (gitignored)

## [1.1.1] - 2026-03-15

### Fixed
- Gen III Pokémon with internal species ID > 386 (e.g. Beldum = 398, Metang = 399, Metagross = 400, and others) were silently rejected by an incorrect `in 1..386` bounds check. The Lua tracker uses 411 as `baseGameTotal` — all three checks updated to `in 1..411`
- Affected: enemy battle detection, wild encounter recording, and learnset lookup (`TrackerPoller`, `LearnsetReader`)

## [1.1.0] - 2026-03-15

### Added
- Trainer defeat counts in the Routes tab: every location with trainers (gyms, dungeons, routes) now shows `(defeated/total)` next to its name, read live from SaveBlock1 trainer flags — matching the `TrainersOnRouteScreen.lua` display in the reference tracker
- Trainer-only locations (gyms with no wild Pokémon) now appear in the Routes tab with a "no wild Pokémon" note instead of being hidden
- Trainer tables ported from `RouteData.lua` for all 5 supported games (FR/LG, Emerald, Ruby, Sapphire)
- `gameFlagsOffset` added to `GameAddresses` for all game variants (FR/LG: 0xEE0, Emerald: 0x1270, Ruby/Sapphire: 0x1220 — from Lua tracker JSON files)

## [1.0.6] - 2026-03-15

### Fixed
- Opponent tab blank when facing a trainer's non-first Pokémon (e.g. Beldum as last mon): level, HP, and PP were always read from enemy party slot 0 instead of the active slot. Now uses `gBattlerPartyIndexes[2]` (matching Lua tracker) to find the correct slot.

## [1.0.5] - 2026-03-15

### Changed
- Move table: stacked Unicode arrows (⇈/↑/↓/⇊) replace side-by-side text (▲▲/▲/▼/▼▼) for type effectiveness
- Move table: accuracy column added; Pwr/Eff/Acc/PP columns center-aligned; move name font reduced to 13sp

## [1.0.4] - 2026-03-15

### Fixed
- Route encounters now persist across app restarts — closing and reopening the app no longer wipes the route tab for the current run
- Fixed a timing bug where `count == 0` (party transiently empty at ROM load) was clearing restored route encounters immediately after loading them from disk
- Skip the first battle frame when recording wild encounters to avoid capturing stale enemy data from the previous battle at high emulation speeds

## [1.0.3] - 2026-03-14

### Fixed
- AbilityTable was missing Hyper Cutter (52), Pickup (53), and Truant (54) — every ability from Hustle onward was shifted 3 slots too low, causing wrong ability names to display (e.g. Truant shown as Plus).  This has beeen addressed and all tables have been fully compared to the original tracker to ensure this was the only mistake still existing.
- ItemTable corrected several name mismatches vs. Lua tracker source: "Poké Ball", "Poké Doll", "Pokéblock Case", "S.S. Ticket", "Moomoo Milk"

### Changed
- Route tab renamed from "ROUTE" to "ROUTES"
- Routes tab now sorted numerically, with the current route pinned to the top
- "Next Run →" button moved from the tracker header into the emulator Tools popup (middle button) to prevent accidental taps; run counter is incremented when triggered from there
- Opponent sprite shrunk from 80dp to 48dp (matching the player sprite size) to prevent overflow of text to multiple lines.  See below entry as well
- Opponent BST/learnset row moved below the sprite+name header row for more horizontal space

## [1.0.2] - 2026-03-14

### Changed
- BST (Base Stat Total) is now sourced from a static lookup table matching the Ironmon Tracker Lua source (`PokemonData.lua`) instead of being computed by summing individual base stat bytes read from ROM. Previously, hidden information to the player was leaking; this is no longer the case.

## [1.0.1] - 2026-03-14

### Fixed
- Gamepad button capture in settings was completely broken — Compose `AlertDialog` creates its own Android window, so the activity's `dispatchKeyEvent` never fired while the dialog was open. Key events are now handled directly inside the dialog via `Modifier.onKeyEvent`.
- L2 was incorrectly mapped to the GBA R shoulder button (should be R1).

### Added
- X, Y, L2, and R2 controller buttons can now be bound as the speed-trigger button. These buttons are not used for GBA game input, making them ideal for speed control.

## [1.0.0] - 2026-03-12

Initial release of Ironmon Tracker for Android — a merged single-APK combining mGBA emulator and the Ironmon Tracker overlay.

### Features
- 70/30 split layout: game on the left, tracker panel on the right
- Live Pokémon data: species, level, HP bar, nature, ability, types, base stats, shiny/Pokérus/gender indicators
- 3-tab tracker carousel: Main, Stats, Defenses
- Battle panel: enemy species/level/types/revealed moves/weather
- Tap-for-detail sheets: move descriptions, ability info, type defense chart
- Route detection via SaveBlock1 pointer
- Run tracking: run count per ROM, game-over detection, GAME OVER banner
- Game stats: steps, battles, Pokémon Center visits
- Full Gen III support: Fire Red, Leaf Green, Emerald, Ruby, Sapphire
