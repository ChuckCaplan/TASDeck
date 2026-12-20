# TASDeck

[![CI](https://github.com/ChuckCaplan/TASDeck/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ChuckCaplan/TASDeck/actions/workflows/ci.yml)
[![YouTube](https://img.shields.io/badge/YouTube-console%20verifications-informational?logo=youtube&logoColor=white)](https://www.youtube.com/@TASDeck)
[![Verified runs](https://img.shields.io/badge/verified%20runs-52-success)](#verified-tas-runs)

TASDeck lets you control a real NES from a browser and play tool-assisted speedrun (TAS) files on
real hardware using an Arduino UNO R4. The browser provides live controller input and TAS
controls, a small Node middleware owns the Arduino USB connection, and the firmware drives the NES controller ports.

Every run that has completed on real hardware will be recorded on the
**[TASDeck YouTube channel](https://www.youtube.com/@TASDeck)** — see [Verified TAS Runs](#verified-tas-runs)
for the full list.

## Why This Project Exists

Other projects can already play TAS files on real NES hardware, but I wanted something that could run on a single Arduino UNO
R4 board — no physical shift register, breadboard, resistors, or other external components —
with the controller ports wired directly to the Arduino's pins.

## TASDeck In Action

### Main TASDeck Screen

![Main TASDeck browser interface with controller, playback controls, connection status, and event log](docs/images/TASDeck.png)

### Arduino UNO R4 WiFi (Two Controller Ports Connected)

<img src="docs/images/arduino.jpg" alt="Arduino UNO R4 WiFi wired to the NES controller ports for TASDeck" width="600">

## Get Started

Follow the [Installation guide](INSTALL.md) for prerequisites, controller-port wiring, firmware
upload, TAS preparation, and the first real-console run.

Once TASDeck is installed and the firmware is uploaded, start the web app and middleware with:

```sh
npm start
```

Open `http://localhost:8000`, or use one of the printed LAN URLs from a phone on the same network. Press `Connect` in the web app to open the Arduino USB bridge. Rotate the phone to landscape mode for the touch controller view; the layout is designed to feel like a handheld controller for driving the real NES.

TASDeck supports live controller input from the on-screen controls or keyboard, routes input to NES
port 1 or port 2, and plays versioned `.tdmask` streams or raw `.r08` replay files on a real NES. An
`.fm2` (FCEUX) or `.bk2` (BizHawk) TAS movie is converted with the scripts in `scripts/` (see the
[Installation guide](INSTALL.md)) rather than loaded into the web UI directly; the FM2 converter
writes both a per-latch `.r08` and a `.tdmask` from one FCEUX pass. `npm run bk2` does the same for a
`.bk2` on any system by building BizHawk's NES core from source, and can check how a file will play
on the console before you try it. An `.r08` can be played as-is
with no conversion, defaulting to a per-strobe mode that matches default TAStm32 replay semantics.

TASDeck drives standard NES controllers on either port. Zapper, Arkanoid paddle, Power Pad, Four
Score, microphone, and expansion-port input are outside its scope, and the converters reject movies
that use them.

During hardware TAS playback, the on-screen controller lights up the buttons for the selected NES
port. The `Show both controllers` checkbox stacks both input streams vertically, using compact
controllers on larger screens and full-width controllers in phone portrait. The compact phone
landscape view keeps one controller with the P1/P2 selector. A run timer shows elapsed
time and an approximate total for every movie format because real-hardware loading and
no-read gaps can differ from the source movie. The event log can capture firmware traces for
diagnosing playback alignment and hardware timing.

Keyboard input uses the common NES emulator mapping for the selected controller. When both controllers are visible, that mapping controls P1 and a second mapping is enabled for P2:

| NES button | P1 / selected controller | P2 in dual view |
| --- | --- | --- |
| D-pad | Arrow keys | `WASD` |
| `B` | `Z` | `F` |
| `A` | `X` | `G` |
| `Start` | `Enter` | `T` |
| `Select` | `Shift` | `R` |

## How It Fits Together

```txt
Browser UI  <-- WebSocket -->  Node middleware  <-- USB serial -->  UNO R4 firmware  -->  NES
```

- `apps/web` contains the dependency-free browser control deck and TAS parsing helpers.
- `scripts/bridge-server.js` serves the app, owns the serial port, and streams hardware TAS data.
- `firmware/uno_r4_wifi` implements the serial protocol and NES controller-port timing.

## Documentation

- [Installation](INSTALL.md) — complete first-time setup, prerequisites, wiring, firmware upload,
  and initial verification.
- [Hardware TAS playback and troubleshooting](docs/hardware-tas-workflow.md) — understand the
  `.tdmask` and `.r08` formats and perform advanced trace-based desync diagnosis.
- [Firmware guide](firmware/uno_r4_wifi/README.md) — pin assignments, serial protocol, firmware
  behavior, compilation, upload, automatic per-mode interrupt paths, and diagnostic builds.
- [Web app guide](apps/web/README.md) — browser controls, middleware connection, TAS playback
  options, event-log tracing, and web-specific test commands.
- [Contributor and agent guide](AGENTS.md) — repository architecture, development constraints,
  testing guidance, and the manual QA checklist.

## Verified TAS Runs

The following **52** runs have completed successfully on real NES hardware with TASDeck.

Unless the notes say otherwise, each run uses the defaults: a `.tdmask` plays in `completed reads`
sync mode at start delay 0, an `.r08` plays in `per strobe` mode at start delay 1, both controller
ports are driven, and `Skip first` is 0.

| Game and run | Time | TAS Link | Original Format | Hardware | Notes |
| --- | ---: | --- | --- | --- | --- |
| 8 Eyes — "2 players" by Slotermeyer | 16:40.28 | [1158M](https://tasvideos.org/1158M) | `.r08` | EverDrive N8 Pro | 2 controllers |
| Archon: The Light and the Dark by ShesChardcore | 01:00.88 | [4666M](https://tasvideos.org/4666M) | `.r08` | EverDrive N8 Pro | — |
| [Arkanoid — "warpless" by eien86](https://www.youtube.com/watch?v=_Aq-DNFsMJ8) | 10:56 | [5327M](https://tasvideos.org/5327M) | `.bk2` | EverDrive N8 Pro | — |
| [Batman by Aglar](https://www.youtube.com/watch?v=_Kj6cqIJKss) | 09:21.93 | [1049M](https://tasvideos.org/1049M) | `.r08` | EverDrive N8 Pro | Sync mode `completed reads`, start delay 0. Plays TASBot's frame dump `algar-batman.frame.r08` |
| Battle Chess — "3D Pieces" by FractalFusion | 00:46.62 | [5158M](https://tasvideos.org/5158M) | `.bk2` | EverDrive N8 Pro | `.r08` converted with `npm run bk2` |
| [Battletoads — "game end glitch", 2 players by MESHUGGAH, feos & Koh1fds](https://www.youtube.com/watch?v=D_07CxTXzIw) | 00:55.66 | [3528M](https://tasvideos.org/3528M) | `.r08` | Real cartridge | 2 controllers, start delay 4. Resync: the published `.r08` plus one P1 Right press after its last input, [`Battletoads_GEG+tail1830R.r08`](docs/games/battletoads/Battletoads_GEG+tail1830R.r08) — see [Battletoads](docs/games/battletoads/README.md) |
| [Battletoads — "warpless, 2 players" by Lobsterzelda](https://www.youtube.com/watch?v=yU8oSNCAbnU) | 19:15.11 | [4267M](https://tasvideos.org/4267M) | `.r08` | Real cartridge | 2 controllers; boot lottery, plays out only on some power-on boots — see [Battletoads](docs/games/battletoads/README.md) |
| [Battletoads — "warps, 2 players" by Lobsterzelda](https://www.youtube.com/watch?v=6aBn6uj1ANk) | 10:40.61 | [4271M](https://tasvideos.org/4271M) | `.r08` | Real cartridge | 2 controllers; boot lottery, plays out only on some power-on boots — see [Battletoads](docs/games/battletoads/README.md) |
| Bionic Commando by nEilfox, Alyosha & Challenger | 12:25.62 | [3613M](https://tasvideos.org/3613M) | `.r08` | EverDrive N8 Pro | — |
| [Chip 'n Dale Rescue Rangers — 2 players by dragonxyk](https://www.youtube.com/watch?v=FdtvpdCli3k) | 09:33 | [1128M](https://tasvideos.org/1128M) | `.r08` | EverDrive N8 Pro | 2 controllers |
| [Disney's The Little Mermaid by McBobX](https://www.youtube.com/watch?v=6GE6xpsqm-g) | 06:41.32 | [3298M](https://tasvideos.org/3298M) | `.fm2` | EverDrive N8 Pro | — |
| [Donkey Kong — "all items" by Phil, Spikestuff, GoddessMaria & Alyosha](https://www.youtube.com/watch?v=I4crTwfEUwo) | 01:16 | [5254M](https://tasvideos.org/5254M) | `.bk2`, `.r08` | EverDrive N8 Pro | Boot lottery — took dozens of attempts to sync |
| [Double Dragon by Alyosha](https://www.youtube.com/watch?v=wcYWtg0kqyw) | 08:52 | [3211M](https://tasvideos.org/3211M) | `.r08` | EverDrive N8 Pro | — |
| [Double Dragon II — 2 players by Xipo](https://www.youtube.com/watch?v=VIkQfI6XHhE) | 08:23 | [2607M](https://tasvideos.org/2607M) | `.r08` | EverDrive N8 Pro | 2 controllers |
| Dr. Mario by CtrlAltDestroy | 01:12.83 | [1290M](https://tasvideos.org/1290M) | `.r08` | EverDrive N8 Pro | Sync mode `completed reads`, start delay 0. TASBot's `cad-drmario.r08` holds one record per frame, and the game strobes twice per frame, so `per strobe` mode runs through the input twice as fast |
| [Ghosts 'n Goblins by Arc & Koh1fds](https://www.youtube.com/watch?v=YX-PX36qvdo) | 08:07.55 | [3173M](https://tasvideos.org/3173M) | `.fm2` | EverDrive N8 Pro | — |
| [Golf by link_7777](https://www.youtube.com/watch?v=OwDKHgDyLVg) | 04:58.49 | [3445M](https://tasvideos.org/3445M) | `.r08` | Real cartridge (work RAM primed) | Will not run from the EverDrive menu; needs a real cartridge, primed work RAM, and a per-console start delay (255 on the verified console) — see [Golf and uninitialized work RAM](docs/games/golf-uninitialized-ram.md) |
| [Kaizo Mario Bros. 3 by Lord_Tom](https://www.youtube.com/watch?v=0q-wFUS73OM) | 14:42.71 | [3119M](https://tasvideos.org/3119M) | `.fm2` | EverDrive N8 Pro | ROM hack: Obitus1's v1.0 patch ([romhacking.net 2477](https://www.romhacking.net/hacks/2477/)) on the SMB3 PRG1 ROM. `.tdmask` converted with `npm run bk2` from Alyosha's [BizHawk resync](https://github.com/alyosha-tas/NES_replay_files/blob/main/bk2_files/lordtom-kaizomariobros3.bk2), whose input is the `.fm2`'s one frame earlier |
| [Lode Runner by adelikat](https://www.youtube.com/watch?v=AQCvccbO2ls) | 17:42 | [4559M](https://tasvideos.org/4559M) | `.r08` | EverDrive N8 Pro | — |
| Mighty Bomb Jack by ktwo & SpaceColonizer | 05:59.41 | [6444M](https://tasvideos.org/6444M) | `.r08` | EverDrive N8 Pro | — |
| [Mike Tyson's Punch-Out!! by adelikat](https://www.youtube.com/watch?v=KTQPddGjbb8) | 17:35 | [1695M](https://tasvideos.org/1695M) | `.r08` | EverDrive N8 Pro | Sync mode `completed reads`, start delay 0 |
| [Monopoly by adelikat](https://www.youtube.com/watch?v=MBKtSSF3uyc) | 00:31 | [4104M](https://tasvideos.org/4104M) | `.r08` | EverDrive N8 Pro | — |
| Monopoly by FractalFusion | 00:28.92 | [6041M](https://tasvideos.org/6041M) | `.r08` | EverDrive N8 Pro | — |
| Monopoly — "7 CPUs" by FractalFusion | 01:37.45 | [6074M](https://tasvideos.org/6074M) | `.r08` | EverDrive N8 Pro | — |
| [Pac-Man (Tengen) by eien86](https://www.youtube.com/watch?v=ke553evnN2I) | 12:04 | [5231M](https://tasvideos.org/5231M) | `.bk2` | EverDrive N8 Pro | — |
| [Prince of Persia by eien86](https://www.youtube.com/watch?v=-pI4v2DWXAQ) | 15:20.05 | [4651M](https://tasvideos.org/4651M) | `.bk2` | EverDrive N8 Pro | `.r08` converted with `npm run bk2` |
| [R.B.I. Baseball — "playaround" by adelikat](https://www.youtube.com/watch?v=1z95yioeaVA) | 04:28.79 | [1118M](https://tasvideos.org/1118M) | `.fcm` | Real cartridge (work RAM primed) | Will not run from the EverDrive menu; needs a real cartridge, work RAM primed the same way as Golf, and the converter's `.polls.r08` at start delay 0 — see [R.B.I. Baseball and uninitialized work RAM](docs/games/rbi-baseball-uninitialized-ram.md) |
| Strider by Baddap1 | 03:04.56 | [3995M](https://tasvideos.org/3995M) | `.r08` | EverDrive N8 Pro | Looks glitchy by design: the run clips through walls and takes damage on purpose |
| [Super Mario Bros. — "warps" by HappyLee](https://www.youtube.com/watch?v=wT-2EFStFg0) | 04:57.31 | [1715M](https://tasvideos.org/1715M) | `.fm2` | EverDrive N8 Pro | — |
| [Super Mario Bros. — "warpless" by HappyLee & Mars608](https://www.youtube.com/watch?v=JpjCpAvx-Nk) | 18:36.78 | [3728M](https://tasvideos.org/3728M) | `.fm2` | EverDrive N8 Pro | — |
| [Super Mario Bros. — "Playaround" by flamexx](https://www.youtube.com/watch?v=OOrngcD9NOQ) | 23:30.36 | [User File](https://tasvideos.org/UserFiles/Info/638765452219459600) | `.fm2` | EverDrive N8 Pro | Ends on 7-1 |
| [Super Mario Bros. — "maximum score" by HappyLee, DaSmileKat, Kzwbz, Asumeh & Kosmic](https://www.youtube.com/watch?v=NeRRpmQHe9o) | 19:01 | [6555M](https://tasvideos.org/6555M) | `.r08` | EverDrive N8 Pro | — |
| Super Mario Bros. — Two Players Hack (v1.0) by HappyLee & Kzwbz | 04:49.09 | [6963M](https://tasvideos.org/6963M) | `.fm2` | EverDrive N8 Pro | 2 controllers. Played the FCEUX export `SMB-Two-Players.polls.r08` in `per strobe` mode at start delay 1. |
| [Super Mario Bros. 2 (FDS / Japan) — "all items, Mario" by Kzwbz, Argentu-M & Endless Wind](https://www.youtube.com/watch?v=roWEV2iQf7M) | 23:33 | [5049M](https://tasvideos.org/5049M) | `.fm2` | EverDrive N8 Pro | — |
| [Super Mario Bros. 2 (FDS / Japan) — "warps, Mario" by HappyLee](https://www.youtube.com/watch?v=oDotKGDbRio) | 08:04.83 | [3348M](https://tasvideos.org/3348M) | `.fm2` | EverDrive N8 Pro | — |
| [Super Mario Bros. 2 (FDS / Japan) — "SMB2J ACE Total Control example", 2 controllers by threecreepio](https://www.youtube.com/watch?v=bP5bhUHO9tk) | 14:44 | [GitHub](https://github.com/threecreepio/smb2j-ace-tc) | `.fm2` | EverDrive N8 Pro | 2 controllers; the ~6 min black screen is the payload streaming in, not a fault |
| [Super Mario Bros. 2 (USA) — "warpless" by Aglar, andrewg & Alyosha](https://www.youtube.com/watch?v=u-r19EgH4cY) | 18:24 | [6366M](https://tasvideos.org/6366M) | `.bk2` | EverDrive N8 Pro | — |
| [Super Mario Bros. 2 (USA) — "warps" by Aglar & andrewg](https://www.youtube.com/watch?v=YYqVx4bTyT8) | 07:41.16 | [1724M](https://tasvideos.org/1724M) | `.fm2` | EverDrive N8 Pro | — |
| [Super Mario Bros. 2 (USA) — "game end glitch" by dillthepill08](https://www.youtube.com/watch?v=z97rZTlReaA) | 00:11.612 | [7280M](https://tasvideos.org/7280M) | `.r08` | EverDrive N8 Pro | 2 controllers; needs the bridge started with `BRIDGE_TAS_OVERREAD=pressed`. Plays the published `.r08` unchanged; each EverDrive launch is a DMC-phase lottery that the guarded copy, [`Super_Mario_Bros_2_GEG.guarded.r08`](docs/games/smb2/Super_Mario_Bros_2_GEG.guarded.r08), removes — see [Super Mario Bros. 2 game-end glitch](docs/games/smb2/README.md) |
| [Super Mario Bros. 3 — "all levels" (100%) by Lord_Tom & Tompa](https://www.youtube.com/watch?v=cB5zRV_KQ60) | 01:04:37 | [2835M](https://tasvideos.org/2835M) | `.fm2` | EverDrive N8 Pro | Boot lottery at the World 4 middle fortress |
| [Super Mario Bros. 3 — "warps" by Lord_Tom, Maru & Tompa](https://www.youtube.com/watch?v=gfD4Rx75C1g) | 10:24.338 | [3922M](https://tasvideos.org/3922M) | `.fm2` | Real cartridge | — |
| [Super Mario Bros. 3 — "game end glitch" by Lord_Tom & Tompa](https://www.youtube.com/watch?v=A12l7o14aHw) | 02:54.98 | [4288S](https://tasvideos.org/4288S) | `.fm2` | Real cartridge & EverDrive N8 Pro | Wins the game on World 7-1 |
| [Super Mario Bros. 3 — "game end glitch" in 0.32 seconds by OnehundredthCoin](https://www.youtube.com/watch?v=QEjLUvKlxWg) | 00:00.316 | [4554M](https://tasvideos.org/4554M) | `.bk2` | EverDrive N8 Pro | 2 controllers. Plays the `.bk2` converted to one record per latch, [`smb3-032-100thCoin-latched-598.r08`](docs/games/smb3/smb3-032-100thCoin-latched-598.r08) — see [Super Mario Bros. 3 game-end glitch in 0.32 seconds](docs/games/smb3/README.md) |
| [Super Mario Bros. 3 — "arbitrary code execution, playaround" (Total Control) by Lord_Tom](https://www.youtube.com/watch?v=saY9KeJyx6s) | 08:16.233 | [3050M](https://tasvideos.org/3050M) | `.fm2` | Real cartridge & EverDrive N8 Pro | 2 controllers; needs the PRG1 ROM and the bridge started with `BRIDGE_TAS_WINDOW_US=3000` — see [Latch Window](docs/hardware-tas-workflow.md#latch-window) |
| [Tecmo Super Bowl by Arc](https://www.youtube.com/watch?v=vCKRAUU1gmQ) | 07:10.092 | [5171M](https://tasvideos.org/5171M) | `.fm2` | EverDrive N8 Pro | — |
| [Tetris — "maximum score" by r57shell & Archanfel](https://www.youtube.com/watch?v=A2dBl0pKB0A) | 02:53.13 | [4853M](https://tasvideos.org/4853M) | `.fm2` | EverDrive N8 Pro | — |
| [Tetris — "playaround" by Baxter](https://www.youtube.com/watch?v=FT3IpLBWAPE) | 02:17.36 | [1502M](https://tasvideos.org/1502M) | `.fm2` | EverDrive N8 Pro | — |
| Tetris — "Mode B" by Baxter | 00:38.85 | [925M](https://tasvideos.org/925M) | `.r08` | EverDrive N8 Pro | Sync mode `completed reads`, start delay 0. Plays TASBot's lag-stripped frame dump `baxter-tetris-modebx2.r08` |
| [The Legend of Zelda — 2 controllers by Baxter & jprofit22](https://www.youtube.com/watch?v=go0Gdj3tPLY) | 22:38.13 | [1685M](https://tasvideos.org/1685M) | `.fm2` | EverDrive N8 Pro | 2 controllers — P2 presses Up+A to save and continue (7x) |
| [The Legend of Zelda — "Swordless Challenge", 2 controllers by Lord_Tom](https://www.youtube.com/watch?v=i4vA6L4wWBU) | 24:39.71 | [3289M](https://tasvideos.org/3289M) | `.fm2` | EverDrive N8 Pro | 2 controllers — P2 presses Up+A to save and continue (10x) |
| [Tiger-Heli by adelikat & ThunderAxe31](https://www.youtube.com/watch?v=YqREIOvE25Y) | 12:54 | [5037M](https://tasvideos.org/5037M) | `.r08` | EverDrive N8 Pro | — |
| [Zelda II: The Adventure of Link — "warp glitch" by Inzult](https://www.youtube.com/watch?v=_Acsmk_eTaY) | 05:43.47 | [1082M](https://tasvideos.org/1082M) | `.r08` | EverDrive N8 Pro | Sync mode `completed reads`, start delay 0. Plays TASBot's lag-stripped frame dump `inzult3-zelda2.frame.r08` |

## Background

TASDeck was inspired by [TAStm32](https://github.com/Ownasaurus/TAStm32), [TASBot](https://tas.bot/),
[NESBot](https://www.instructables.com/NESBot-Arduino-Powered-Robot-beating-Super-Mario-/), and
[VeriTAS](https://github.com/bigbass1997/VeriTAS).

Created by [Chuck Caplan](https://github.com/ChuckCaplan).
