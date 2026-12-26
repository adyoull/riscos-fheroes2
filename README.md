# riscos-fheroes2

A port of [fheroes2](https://github.com/ihhub/fheroes2) 1.1.18, the free
re-creation of the Heroes of Might and Magic II engine, to RISC OS 5
(tested on the Raspberry Pi 4).

You need the data of the original game, or of the free demo, to play; see
the application's `!Help`.

## How it's built

- **Toolchain:** [riscos-crossdev](https://github.com/adyoull/riscos-crossdev)
  1.20 (GCCSDK GCC 10.2, UnixLib 5.0.3.18, PThreadTicker 0.04; static
  only). The versions are in `.riscos-deps`; GitHub builds every push in
  riscos-crossdev's container image, and opens a pull request when one of
  them makes a release (see BUILDING.md).
- **SDL2:** the riscos-mesa devkit 20.3.5-36 (SDL 2.32 with the RISC OS video
  and SharedSoundBuffer sound drivers), used as it is.
- **SDL2_mixer 2.6.3**: WAV; Ogg Vorbis, MP3 and FLAC with its bundled
  decoders (stb_vorbis, dr_mp3, dr_flac); and MIDI through a new decoder
  that plays it with [riscos-softmidi](https://github.com/adyoull/riscos-softmidi)
  0.5.0's midisynth library (`patches/sdl2_mixer`; 0002 renames SDL_mixer's stb_vorbis so it
  doesn't clash with midisynth's).
- **fheroes2 1.1.18** with the patches in `patches/fheroes2` (see `series`):

  | Patch | What |
  |---|---|
  | 0001 | Build: `PTHREAD_FLAG` (GCCSDK has no `-pthread`) |
  | 0002 | Settings and saves in `<Choices$Write>.fheroes2`; `fheroes2$Data`; case-insensitive names |
  | 0003 | Draw straight into the window surface (no accelerated renderer); scaling; software cursor |
  | 0004 | Output to `fheroes2$Log`, never the screen; heap in a dynamic area |
  | 0005 | Waits that let the desktop run; 4096-sample audio buffer |
  | 0006 | Present only what changed (`src/engine/riscos_present.h`): pixels that differ from the last frame, colours the palette cycling changed |
  | 0007 | `fheroes2$AudioRate` to choose the sound output rate |
  | 0008 | Log stalls (with a log): what held the game, and the heap's size |
  | 0009 | Lock-up watchdog (with a log): logs every 5 s while the game is stuck |
  | 0010 | Directory listing with OS_GBPB, so maps are found on FAT32 (Fat32FS) drives |

- The program is linked statically and converted to an Absolute (AIF)
  file with elf2aif, so `!SharedLibs` isn't needed.

See [BUILDING.md](BUILDING.md) for the steps and checks, and
[CHANGELOG.md](CHANGELOG.md) for what changed in each build.

## Licence

fheroes2 is GPL 2 or later, and so is this port's work on it (see COPYING). The build
scripts and tools are under the same licence. SDL2 and SDL2_mixer are
zlib-licensed, riscos-softmidi and TinySoundFont MIT, the TimGM6mb
SoundFont GPL 2. The application's `docs.licences` has every notice.

Heroes of Might and Magic is a trademark of its owners. This port isn't
connected with them and doesn't include any of the original game.

Parts of this port were written with the help of an AI assistant.
