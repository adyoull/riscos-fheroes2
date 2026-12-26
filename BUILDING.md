# Building riscos-fheroes2

The easy way is riscos-crossdev's container image, as the GitHub workflows
do (below). Otherwise, on an x86_64 Linux machine (tested: Ubuntu 24.04)
with `build-essential`, `autoconf`, `libtool`, `pkg-config`, `gettext`,
`gawk`, `curl`, `unzip`, `python3` and `python3-pil`.

## What it's built with

`.riscos-deps` names the releases of the owner's other repositories:

```
riscos-crossdev v1.20      the toolchain (GCCSDK GCC 10.2, UnixLib 5.0.3.18, static)
riscos-mesa v20.3.5-36     the devkit: SDL2 with the RISC OS drivers, zlib
riscos-softmidi v0.5.0     the MIDI synthesiser (its library is midisynth) and the TimGM6mb SoundFont
```

`build/fetch.sh` (run by `prepare-toolchain.sh`) downloads into `dl/`
what isn't there yet, and checks everything against
`build/SHA256SUMS.txt`:

| File | From |
|---|---|
| `fheroes2-1.1.18.tar.gz` | GitHub's archive of fheroes2's tag 1.1.18 |
| `SDL2_mixer-2.6.3.tar.gz` | SDL_mixer's GitHub release 2.6.3 |
| `riscos-softmidi-0.5.0.tar.gz` | GitHub's archive of riscos-softmidi's tag v0.5.0 |
| `SoftMIDI-0.5.0.zip` | riscos-softmidi's release zip (the SoundFont, `!SoftMIDI.SoundFont`, is TimGM6mb 1.3) |
| `riscos-mesa-devkit-20.3.5-36.tgz` | riscos-mesa's release (only if `RISCOS_DEVKIT` isn't that version; unpacked into `devkit/`) |

Outside the image, `prepare-toolchain.sh` also downloads riscos-crossdev's
prebuilt toolchain of that release
(`riscos-crossdev-toolchain-1.20-x86_64-linux.tar.xz`) into `dl/`.
`h2demo.zip` (the HoMM II demo) is only for testing by hand; it's never
shipped.

## Steps

```sh
build/prepare-toolchain.sh     # the toolchain (unless the image's), then build/fetch.sh
build/build-deps.sh            # midisynth, SDL2_mixer -> stage/
build/build-fheroes2.sh unpack # fresh tree in src/, patches, build (about 4 min on 2 cores)
build/package.sh               # checks, then dist/!fheroes2 and the zip
```

In the image:

```sh
docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD":/src ghcr.io/adyoull/riscos-crossdev:1.20 \
  sh -c 'build/prepare-toolchain.sh && build/build-deps.sh && build/build-fheroes2.sh unpack && build/package.sh'
```

There the toolchain is `$RISCOS_TOOLCHAIN` (left as it is), and
riscos-crossdev's own checks run too (`$RCD_DIR`). `GCCSDK_ENV`,
`DEVKIT`, `DL`, `SRC`, `STAGE` and `JOBS` can be set before running (see
`build/env.sh`). `build-fheroes2.sh` without `unpack` rebuilds the
existing tree (only what changed).

## Building on GitHub

`.github/workflows/` has riscos-crossdev's two workflows (its `docs/CI.md`):

- `riscos-build.yml` builds and checks every push in the image of the
  riscos-crossdev release in `.riscos-deps`, runs the host test of the
  present path, and keeps `dist/*.zip` on the run's page. It needs
  `gettext` on top of the image (`PACKAGES`); the image has had
  `python3-pil` since riscos-crossdev 1.8.3.
- `riscos-deps-update.yml` looks once a day for a newer release of what
  `.riscos-deps` names. If there is one, it moves the pin (and, through
  `ci/riscos-deps-hook.sh`, the checksums in `build/SHA256SUMS.txt`),
  builds with it, and opens a pull request saying whether that passed.
  The hook moves the toolchain tarball's checksum with riscos-crossdev
  too, for builds outside the image.
  Nothing is merged or released by itself: merge, test on a Pi, release.

On GitHub, Settings > Actions > General needs "Workflow permissions: Read
and write" and "Allow GitHub Actions to create and approve pull requests".

## Releases

Releases are made by hand as before (tag `v1.1.18-riscosN`, the release
folder, `gh release create`). Mark test builds as pre-releases: the
workflows of repositories built on this one only see the release marked
latest.

## Checks (package.sh runs them)

- `tools/check-unixlib.sh`: the program has UnixLib 5.0.3.1+'s 640-byte
  pthread ticker block, consistently.
- `tools/check-stack-probes.py`: every function with a stack frame of
  4 KB or more probes the stack (`-fstack-clash-protection`).
- No `/home/` paths or "claude" in the binary (`-ffile-prefix-map`).

Also worth running after changing code:

- Alignment: RISC OS faults unaligned loads. Compile every file with
  `-fsyntax-only -Wcast-align=strict` (0 warnings for 1.1.17; not rechecked for 1.1.18), and run a
  host build with `-fsanitize=alignment` through a game (see below).
- `tests/mixer-midisynth/run.sh`: the SDL_mixer MIDI decoder on the host
  with ASan/UBSan.
- `tests/present/run.sh`: the present path (patch 0006) on the host with
  ASan/UBSan: random changes, colour cycling, new palettes and sizes,
  scaled and unscaled; the surface and the plotted rectangles must always
  equal a full conversion.
- `tests/present/bench.cpp` replays frames recorded from a game through
  the old and the new present path and compares them (see the comment at
  its top). To record, build the host copy below with a trace writer in
  `_riscosRender` (`FH2_TRACE`); it isn't part of the patches.

## Host test of the RISC OS drawing code

The present path in patch 0003 is RISC OS only. To try it on Linux, copy
the tree, `sed -i 's/defined( __riscos__ )/1/' src/engine/screen.cpp`,
and build with the host compiler:

```sh
CXXFLAGS="-O1 -g -fsanitize=alignment,undefined" LDFLAGS=-fsanitize=alignment,undefined \
  make -C src/dist PLATFORM=all
```

Run it in a directory with `files/data/*.h2d` and the demo's `DATA` and
`MAPS` (e.g. under Xvfb, `HOME` set to a scratch directory). Choose a
scaled resolution such as "640 x 480 (x2.0)" to check scaling and the
mouse mapping.

## Editing the patches

```sh
tools/fh2-patches.sh checkout   # work/fheroes2: git, tag pristine + one commit per patch
# edit, then commit (or amend/fix up the patch's commit)
FH2_TREE=$PWD/work/fheroes2 build/build-fheroes2.sh
tools/fh2-patches.sh export     # -> patches/fheroes2/*.patch and series
tools/fh2-patches.sh check      # the series reproduces the work tree
```

## RISC OS rules for this port

- Nothing may print in the desktop (patch 0004 sends output to a file).
- Never wait without letting the Wimp poll (SDL_Delay does; UnixLib's
  sleep functions don't).
- No popen/system/fork/exec.
- A file can be open for writing only once.
- No unaligned loads or stores.
- SDL2 changes go to riscos-mesa as a handoff; UnixLib changes to the
  UnixLib project.
