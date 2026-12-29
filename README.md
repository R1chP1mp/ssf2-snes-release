# Super Street Fighter II — SNES Arcade Restoration

<p align="center">
  <img src="docs/logo.png" width="480" alt="Super Street Fighter II: The New Challengers title logo">
</p>

A patch for the SNES **Super Street Fighter II: The New Challengers** (US) that brings back arcade
content the 1994 port left out, plus an Expert mode. The game itself **stays Super Street Fighter II**: its moves, hit data,
timing, AI, colours and rules are the SNES game's, with the original SNES assets used wherever they exist.

- **Two builds:** a standard **SPC** build and an **MSU-1** build with the arcade's QSound soundtrack.
- **Hardware targets:** SD2SNES / FXPak Pro and MiSTer; developed and tested in Mesen 2.
- **Distributed as a BPS patch only.** No ROMs are included; you need your own clean US ROM.

Also by RichPimp: [*Street Fighter II* Arcade Restoration](https://github.com/R1chP1mp/sf2-snes-release) · [*Street Fighter II Turbo* Arcade Restoration](https://github.com/R1chP1mp/sf2t-snes-release).

---

## Contents

- [Features at a glance](#features-at-a-glance)
- [Features in detail](#features-in-detail)
- [Fixes](#fixes)
- [Download and patching](#download-and-patching)
- [Credits](#credits)

---

## Features at a glance

| Area | What's new |
|---|---|
| 🎮 **Game modes** | **Expert Battle**: all 16 opponents, no bonus stages, the Genesis Expert ladder and ending |
| 🖼️ **Presentation** | Uncensored defeated portraits · Arcade staff credits in both ending rolls · Restoration credit |
| 🥋 **Animation** | The arcade's walk-back animations for 11 fighters |
| 🔊 **Sound** | Round-start announcer voices · Full arcade KO cries for all 16 fighters · Dhalsim's stage elephants as in the arcade |
| 🎵 **Music** | Arcade low-health ("pinch") songs for all 16 stages · New **MUSIC** option · Seamless round breaks |
| 💿 **MSU-1** | The arcade's QSound soundtrack, with heavy-damage tracks |

---

## Features in detail

### 🎮 Game modes

**Expert Battle** (new title-menu line, under SUPER BATTLE)
- All 16 opponents, in the Genesis version's Expert order, with no bonus stages.
- 8 × 2 map cards and "BATTLE nn" banners.
- The Genesis Expert ending grade and credits fights.
- The normal Super Battle ladder is unchanged, bonus stages included.

### 🖼️ Presentation

| Feature | Description |
|---|---|
| **Defeated portraits** | The beaten faces on the win and continue screens are uncensored, using the Genesis version's art on the SNES grid and recoloured to the SNES palettes, with a maroon blood colour and hand edits. They work in every colour a fighter can be picked in. M. Bison's aura is kept. |
| **Staff credits** | The SSF2 arcade staff credits now run in both SNES ending rolls. In the CAST roll they scroll smoothly, in place of the cast list. Over the credits fights they are typed out one card at a time, as in the SNES SF2 Turbo; the last fight has no text. |
| **Title text** | "SUPER STREET FIGHTER II" with its space before the II, and all menu lines centred, including EXPERT, VERSUS and TOURNAMENT BATTLE. |
| **Credits** | An *Arcade Restoration* line on the opening screen and a last section in both staff rolls. |

### 🥋 Animation

- **Walk back:** the arcade's own walk-back images replace the forward walk played in reverse for Ryu, Ken, Blanka, Guile, Chun-Li, Zangief, Dhalsim, Cammy, T. Hawk, Fei Long and Dee Jay. Blanka has the arcade's 8-image cycle.
- **Balrog** walks back with his forward walk, as in the arcade. Honda, Sagat, Vega and M. Bison need no change.

### 🔊 Sound

- **Round-start announcer:** "Round… One / Two / Three… Fight!" and "Final Round… Fight!", using the arcade's QSound clips.
- **Arcade KO cries** for all 16 fighters. The SNES cut each cry short and repeated it; now the whole arcade cry plays. This includes the cry at the end of the continue countdown.
- **Dhalsim's stage:** the elephants trumpet after a KO as they do in the arcade.
- **Round ends at the arcade's pace:** the announcer, the crowd and the winner's voice load while the game runs on, so the win pose and "You Win" come on the arcade's frame. The black screens before a round are shorter too.
- **Sounds on the arcade's timing:** whooshes, voices and hits of 10 fighters corrected against the arcade, among them Dhalsim's Yoga Flame and Teleport, Guile's sweep and Balrog's Turn Punch.

### 🎵 Music

- **Low-health music.** Once a round has been won and a fighter drops to a third of their health, the stage theme switches to the arcade's own "pinch" arrangement, as the arcade does. The original SNES only sped up the theme. All 16 stages are covered, mixed to share the sound chip with the sound effects.
- **MUSIC option** (OPTION MODE, SPC build): **ARCADE** (default) plays the pinch songs; **NORMAL** keeps the original SNES speed-up.
- **Seamless round breaks** (ARCADE): the stage theme plays on through the break between rounds, as in the arcade, and no longer pauses while the round announcer loads.

### 💿 MSU-1 build

- The music comes from the arcade's **QSound soundtrack**, as MSU-1 tracks. Sound effects and voices still play on the SNES sound chip.
- **Heavy-damage tracks** (65–80) take over at low health, following the arcade's rule.
- Round breaks keep the stage track at full volume; it fades only at the end of the match.
- The Capcom logo keeps the SNES jingle. Without an MSU-1, or with a track missing, the game plays the SNES music.
- The MSU-1 build has no MUSIC option, since its heavy-damage tracks take that role.
- **Music tracks:** included in the MSU-1 zip on the [Releases](https://github.com/R1chP1mp/ssf2-snes-release/releases/latest) page, or download them from [archive.org](https://archive.org/details/super-street-fighter-ii-snes-msu).

---

## Fixes

Bugs and gaps in the original SNES release that this patch addresses:

| Original SNES behaviour | Now |
|---|---|
| KO cries cut short and repeated | The arcade's whole cry plays, and the win pose waits for it |
| The game stopped to load sounds after a KO | They load in the background |
| The thrower's grunt started six times in a row | Once, as in the arcade |
| Lost frames in fights at 3 stars | Next to none |
| A CPU fighter on the left side used the wrong walk animation | Fixed |
| Walking back played the forward walk in reverse | The arcade's walk-back images |
| Defeated portraits censored | Uncensored, in every colour |
| Low-health music only sped up the stage theme | The arcade's pinch songs play |
| The music stopped between rounds | The theme plays on, as in the arcade (ARCADE) |
| No staff credits in the ending rolls | The arcade's staff credits |

Fixes to the patch itself during testing:
- Fighters picked with Start (and a second player joining with Start) no longer show the defeated portrait's blood colours on the select, VS and winner screens (v1.1).
- M. Bison's defeated portrait: the tops of his ears are his cap's colour, not blood (v1.2).
- A fireball's hit draws all three of its stars in the right place (v1.3).
- The music plays in the round after a double KO (v1.3).
- MSU-1: the staff roll's music loops instead of stopping after 98 seconds (v1.3).
- A defeated M. Bison's aura no longer turns the winner's portrait blue.
- Menu lines stay centred after pressing Start.
- No slowdown and no stage sounds during the seamless round break.
- Fei Long's stage sound stops with the round, and the dizzy sound stops at a KO.
- The ending scroll stops at the CAPCOM card.
- Blanka's walk back: arcade image order and stray pixels removed.
- Low-health songs: voice priority and mixes tuned for every fighter (Blanka, M. Bison, Sagat and T. Hawk in particular).

---

## Download and patching

Get the latest version from the **[Releases page](https://github.com/R1chP1mp/ssf2-snes-release/releases/latest)**:

| File | For |
|---|---|
| `Super.Street.Fighter.II.Arcade.Restoration.vX.Y.zip` | Standard edition: BPS patch and readme |
| `Super.Street.Fighter.II.Arcade.Restoration.vX.Y.MSU-1.zip` | MSU-1 edition: BPS patch, readme, `.msu` file and the music tracks |
| `Super.Street.Fighter.II.Arcade.Restoration.RHDN.zip` | Both patches and both readmes, without the music tracks |

**ROM to patch** (No-Intro: *Super Street Fighter II (USA)*): 4,194,304 bytes, no copier header, CRC32 `F16D5CE9`, SHA-1 `8E67787988024503C4ADEADD5FE50A340AA860D7`.

**How to patch:** open [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), pick your clean ROM and the `.bps` file, apply, and save the result as `.sfc`. [Floating IPS (Flips)](https://github.com/Alcaro/Flips) works offline. BPS checks the source ROM, so if patching fails, your ROM is not the one listed above. The `readme.txt` in each zip has the full steps, and the MSU-1 setup.

No ROMs are included or distributed here.

---

## Credits

<p align="center">
  <img src="docs/opening.png" width="384" alt="Opening screen with the Arcade Restoration credit">
</p>

- **Arcade restoration:** RichPimp, © 2026
- **Seamless round breaks:** technique learned from joflof's *Street Fighter Alpha 2* SNES Enhanced Edition.
- *Super Street Fighter II* © Capcom. This is an unofficial fan patch, not affiliated with or endorsed by Capcom or Nintendo.
