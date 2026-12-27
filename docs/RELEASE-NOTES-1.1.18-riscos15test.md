## fheroes2 1.1.18 for RISC OS (test build riscos15test)

**This is a test build** (a pre-release): fheroes2 1.1.18, with fixes from the forum, ahead of the next release. It hasn't been tested on a Pi yet. It logs by default (see "Problems").

[fheroes2](https://github.com/ihhub/fheroes2) is a free re-creation of the Heroes of Might and Magic II engine.

**You need the original game's data.** That means the `DATA` and `MAPS` directories from the GOG or CD version, or from the free demo:
https://archive.org/download/HeroesofMightandMagicIITheSuccessionWars_1020/h2demo.zip

Copy them into `!fheroes2`, or put them anywhere you like and set `fheroes2$Data` to that directory. This build contains none of the original game.

### What's new since riscos14test
- **riscos14test couldn't find the game's data on any drive** ("No AGG data files found"). Thanks to André Timmermans for trying it straight away. The new directory listing gave file names in RISC OS form, so the game didn't recognise them. Fixed, and the listing is now logged.
- **UnixLib 5.0.3.20-rc1**, whose own directory reading also copes with FAT32 drives (Fat32FS).

### What's new since riscos5
- **fheroes2 1.1.18** (was 1.1.17): new bundled maps, health bars for monsters in battle, AI improvements, a reworked High Scores dialog and more (`docs.Changes`).
- **Maps on a FAT32 drive.** Thanks to André Timmermans for the report. With the game on a Fat32FS drive, "Standard Game" found no maps. The game now reads directories the RISC OS way, so it finds them wherever they are.
- **`!Run` loads SharedUnixLibrary and ARMEABISupport** if they aren't loaded already, and says what to install if they're missing. Before, the game stopped with "SWI not known". Thanks to André and David.
- **Rebuilt with** riscos-crossdev 1.20 (with UnixLib 5.0.3.20-rc1 in place of its 5.0.3.18; PThreadTicker 0.04) and the riscos-mesa 20.3.5-36 devkit (SDL 2.32.10).
- To upgrade, replace the whole application and copy your `DATA`, `MAPS` (and `MUSIC`) across. Settings and saves in `<Choices$Write>.fheroes2` aren't touched.

### Requirements
- RISC OS 5 on an ARMv7 machine (Raspberry Pi 2 or later recommended).
- The ARMEABISupport module and SharedUnixLibrary 1.16 or later, both from !PackMan.
- **For sound:** SharedSoundBuffer and StreamManager, in ssb.zip from https://orac.co.uk/software/rdpclient/rdpclient.html. Merge its `!System` with yours.
  - John Duffell's own site has more details: https://web.archive.org/web/20110920080106/http://www.duffell.riscos.me.uk/
  - SharedSound is part of RISC OS.
- PThreadTicker 0.04 is included.

### Problems
This test build writes a log to `<Wimp$ScrapDir>.fheroes2log`. If anything goes wrong, please post on the ROOL forum or in GitHub Issues with the log and what you did. To stop logging, put a `|` in front of `Set fheroes2$LogOn 1` in `!fheroes2.!Run`.

### Known limitations
- "Resume music where it left off" starts the track again from the beginning.
- Error boxes from other programs can appear over the game in full screen, as over any desktop window.

### Files
- `fheroes2-1.1.18-riscos15test.zip`: the application.
- **Source** (GPL corresponding source, together with this repository's patches and build scripts):
  - `fheroes2-1.1.18.tar.gz`;
  - `SDL2_mixer-2.6.3.tar.gz`;
  - `riscos-softmidi-0.5.0.tar.gz`.
  - SDL2 is the riscos-mesa 20.3.5-36 devkit's, and the toolchain is riscos-crossdev 1.20 with riscos-unixlib 5.0.3.20-rc1's libunixlib.a.

See CHANGELOG.md for the details and BUILDING.md to build it yourself.

Heroes of Might and Magic is a trademark of its owners. This port isn't connected with them.

Parts of this port were written with the help of an AI assistant.
