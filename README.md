# TriBA

**AAL > TNRP > TRIBA**

TriBA is a free fan project by Animorph Allocations (AAL), from the makers of The Nimbus Recompilation Project (TNRP). It is a small native app for Linux, Windows and Android that holds three classic Game Boy Advance adventures. There is no emulator underneath. You bring your own game files.

The first release, Alpha 1.0, carries the earlier working name ZelBA in its file names and on its screens. The project name is TriBA from here on.

**Official website:** [nimbusrecomp.org](https://nimbusrecomp.org/)

## The three TriBA games

All three are on two cartridges: the first two share one. In the Alpha 1.0 app the two cartridges appear as the cards **Fourfold Sanctuary** (A Link to the Past and Four Swords, game ID AZLE01) and **Realm of the Tiny Cap** (The Minish Cap, game ID BZME01).

Two of the three are world firsts, and they are the first released static recompilations of the GBA cartridge. TriBA uses none of the projects named below: its ports were lifted from the original cartridges by TNRP itself.

### The Legend of Zelda: Four Swords (GBA, USA): world first playable release

The first native version of the GBA game that anyone can download and run, the first on Linux and Android, and the first with native online crossplay in place of link cable emulation.

Other active projects:

* [FourSwordsRecomp](https://github.com/Jyhsus/FourSwordsRecomp): a static recompilation for PC. Since November 2026 it runs local multiplayer for 2 to 4 players on Windows for people who build it themselves. It has no release and no online play yet.
* [lttp-recompiled](https://github.com/sp00nznet/lttp-recompiled): a static recompilation of the whole cartridge for Windows. By its own status table it does not reach the title screen yet.
* [zeldaalttp](https://github.com/camthesaxman/zeldaalttp): a partial disassembly of the cartridge. It is not a port.

What sets TriBA apart:

* A finished download for Linux, Windows and Android. Nothing to build.
* Online play for 2 to 4 players with rollback and crossplay between all three platforms, with Quick Match, friends and parties.
* 2 to 4 players on one screen.
* A mode for one player (work in progress, see below).
* HD asset packs.

### The Legend of Zelda: A Link to the Past (GBA, USA): world first playable native port of the GBA version

The GBA version, with its voice clips, the Palace of the Four Sword and the Riddle Quest, had no playable native port until now.

Other active projects:

* The SNES game has a well known PC port, [zelda3](https://github.com/snesrev/zelda3), and newer SNES recompilations such as [ZeldaAlttPSNESRecomp](https://github.com/mstan/ZeldaAlttPSNESRecomp). Those are the SNES game, not the GBA version.
* For the GBA version there are [lttp-recompiled](https://github.com/sp00nznet/lttp-recompiled) and the [zeldaalttp](https://github.com/camthesaxman/zeldaalttp) disassembly named above. Neither is playable.

What sets TriBA apart:

* It is the GBA version, complete, on Linux, Windows and Android.
* It shares one card and one library with Four Swords, as on the original cartridge.
* HD asset pack.

### The Legend of Zelda: The Minish Cap (GBA, USA): not a world first

Other active projects:

* [zeldaret/tmc](https://github.com/zeldaret/tmc): the decompilation of the game.
* [Project Picori](https://github.com/999sian/tmc): a native PC port made from that decompilation, for Linux, Windows and macOS, with community versions for Android and several handhelds.
* [MinishCapRecomp](https://github.com/mstan/MinishCapRecomp): a static recompilation for PC, with a community Android version.

What sets TriBA apart:

* All three games in one app with one library: that is a first.
* One build for Linux, Windows and Android.
* HD asset pack. Single player.

## Online play: rollback, with the numbers

Online play uses rollback. Your own buttons act at once, the other players' inputs are predicted, and when a prediction turns out wrong the game quietly rewinds and replays the few frames in question. A short loss of signal does not freeze the game.

* Input delay: 1 frame.
* Prediction window: up to 45 frames.
* Every 60 frames all players compare the complete game state. A single difference would be reported as a desync.
* Saving or restoring a full snapshot of two linked consoles takes about 0.16 milliseconds, and about 0.3 milliseconds for four.

Measured with the Alpha 1.0 release files on 30 November 2026, two players going into a Four Swords stage and playing it:

* Linux and Windows, online: 24,359 frames (6.8 minutes), 405 state comparisons, **0 desyncs**, 0 stalls.
* Linux and Android, online: 57,682 frames (16.1 minutes), 961 state comparisons, **0 desyncs**, 0 stalls.

Measured on earlier builds with the same game core:

* Linux and Windows, home network: 27,310 frames (7.6 minutes), 455 state comparisons, **0 desyncs**, 0 stalls.
* Linux and Windows, one session of 5.1 hours: 1,101,363 frames, 18,354 state comparisons, **0 desyncs**, 854 rollbacks.
* A short four player stress test with 5 percent packet loss, 15 milliseconds of lag and 20 milliseconds of jitter added on purpose: 0 stalls, 0 desyncs.

Speed: 59.7 frames per second, the speed of the original hardware, measured on an Android handheld with four players on one screen.

Picture: the largest picture size in Alpha 1.0 is 1080p. Up to 4K will follow quickly in an update.

## Four Swords for one player: work in progress

Four Swords was made for 2 to 4 players. Alpha 1.0 lets one person play it with one controller, in the spirit of the later Anniversary Edition. This part is not finished. The honest state as of Alpha 1.0:

* What works: you control one hero and a second hero is your partner. One button swaps heroes. The partner can wait, follow you, or move together with you for the jobs that need two heroes, such as pushing a heavy block or pulling a pair of levers.
* The partner follows by itself in the Sea of Trees and in the first room of the Chambers of Insight. It stops at pits, water and other hazards and waits for you.
* In Talus Cave, Death Mountain and Vaati's Palace the partner does not follow by itself yet. You move each hero in turn with the swap button.
* It is two heroes, not four.
* A whole stage cleared by one player from start to boss has not been proven yet. Expect rough edges.

With two or more people, local or online, the game plays as it always did.

## Downloads

**[Download TriBA Alpha 1.0](https://github.com/AAL-TNRP-TRIBA/TriBA/releases/latest)** for Linux, Windows and Android. Every file has a checksum beside it. The release is also linked from [nimbusrecomp.org](https://nimbusrecomp.org/). The optional HD asset packs for both cartridges are on the same release page: leave the ZIP zipped and link it with Find My Files.

You need your own game files (USA versions). The app finds them with Find My Files. TriBA includes no game files, no ROMs and no BIOS files.

## The 16 TNRP games

TriBA's bigger sibling, [The Nimbus Recompilation Project](https://github.com/thebabyhippo303/nimbus-recompilation-project), holds sixteen native ports from four consoles in one app, with online crossplay across Linux, Windows and Android. Dragon Ball is the heart of TNRP.

GameCube

* Dragon Ball Z: Budokai
* Dragon Ball Z: Budokai 2
* Dragon Ball Z: Sagas

Game Boy Advance

* Dragon Ball Z: Supersonic Warriors
* Dragon Ball Z: Taiketsu

PlayStation Portable

* Dragon Ball Z: Tenkaichi Tag Team
* Dragon Ball Z: Shin Budokai
* Dragon Ball Z: Shin Budokai Another Road
* Ridge Racer 2
* Mobile Suit Gundam: Gundam vs. Gundam NEXT PLUS
* Bleach: Heat the Soul 7

PlayStation 2

* Dragon Ball Z: Infinite World
* Super Dragon Ball Z
* Dragon Ball Z: Budokai Tenkaichi 3
* Naruto Shippuden: Ultimate Ninja 5
* Yu Yu Hakusho Forever

Nineteen native ports across the two projects: 16 in TNRP and 3 in TriBA. Sixteen of the nineteen are world firsts: 14 in TNRP and 2 in TriBA.

> **Legal notice:** TriBA ships only the native runtime. It includes no copyrighted game assets, ROMs or BIOS files. You need to supply your own legally dumped game files. TriBA is a fan project and is not affiliated with or endorsed by Nintendo.
