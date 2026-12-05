# Cease & Desist VI

*A satirical name for a fork of [VIctory](https://github.com/Marvisak/VIctory).*

A compatibility layer that runs an Xbox Series title natively on Windows from
files the user supplies. This fork is tuned for **NVIDIA on modest hardware**:
the goal is to run the title on a machine like mine — **Ryzen 7 5700X, 24 GB of
RAM, RTX 3090** — with as few resources as possible. It is not there yet.

**This repository contains no game files, code or assets.** You need your own
copy of the game. It is not affiliated with or endorsed by the game's developer
or publisher.

## Goal

Run the title on NVIDIA with low requirements, and keep the picture. The target
machine is the one this fork was built on: **Ryzen 7 5700X, 24 GB RAM, RTX 3090**.
Everything here is measured and tuned for that box first; other NVIDIA cards are
welcome, and the smaller the better.

Concretely, the next goals are:

- **30 fps native** (no frame generation). Today the base rate is about 20 fps.
- **Steady frame times while the camera turns**: the lows matter more than the
  average, because frame generation doubles whatever the base rate does.
- **Fit comfortably in 24 GB of RAM**, with room left for Windows and other programs.
- **Clean picture**: no square shadows, no square fire, no black or stretched faces.

## Where it stands

The numbers below were measured on the target PC (RTX 3090, Ryzen 7 5700X,
24 GB RAM, Windows 11) with a scripted walk-and-turn test in the same spot, or
with a saved game kept fixed. They come from the builds that were played on this
PC, not from the code in this repository, which does not yet carry those
switches. **This repository has no measurements of its own yet.** Run-to-run
noise is about ±1 fps.

| Build and settings | Native fps | Notes |
|---|---|---|
| Start of the 30 fps goal | about 15 | same test scene |
| Launcher defaults, without `-Rapida` | 17.0 | |
| Fast build (`-Rapida`), FSR performance | 20.5 to 21.3 | median; daytime scene |
| Turning the camera non-stop, 1 to 2 Dec | 18.5 to 20.8 | up from 17.6 before the last fixes |
| Stable card, 3 Dec: `-Rapida -Detalle 0.35 -EscalaHD 0.65 -CascadasSombra 2` | 18.3 | median 54 ms, 99th percentile 78 ms; lower draw distance, see below |

The current stable card (4 Dec) is `-Rapida -EscalaHD 0.8 -CascadasSombra 2` with
`VICTORY_RAISE_OURS=1` and no `-Detalle`. It has not been measured yet.

**Frame generation (DLSS-G)** doubles what is shown. The stable card runs 2x,
adaptive to 3x. The launcher now accepts 2x to 6x, but 4x to 6x has not been tried
in the game. On a 60 Hz monitor a base rate of 20 fps can show at most 3x, so
higher multipliers only help with a higher base rate.

**Memory**: the game takes about 20 to 24 GB of private memory depending on the
build, and about 3 GB stays free while it runs. With less free RAM, Windows pages
and frames can stall for up to a second. The test PC has 16 + 8 GB of mismatched
modules; in an earlier build, running the RAM at 3200 MHz instead of 2933 MHz
gave about 2 to 3 fps more (12.6 to about 15).

## Still open

What is known to be wrong, and whether it is fixed in the builds we play:

- **Frame rate**: native stays near 21 fps, not 30. The limit is the thread that
  prepares submissions, about 42 ms a frame (a ceiling near 23 fps). The GPU is
  busy about 29 ms a frame. Translating the title's draw lists is about half of the
  CPU time.
- **Spikes while turning**: the 99th-percentile frame time is about 78 ms at 18 fps.
  Pipelines compiled on a first run, texture streaming and peaks on the submission
  thread are the known causes.
- **Square shadows**: at low sun, shadows and characters show square blocks in
  every setting tried. Not caused by frame generation. The suspected cause is the
  title's tiled shadow shaders (16×16 groups of four console waves) translated
  without wave-pair support. A fix exists in another fork; in our tests it made the
  picture black, so it is not enabled.
- **Fire**: it looks like a square sprite with an opaque orange background. Cause
  not found; the suspect is an approximated light-atlas shader.
- **Dark interiors**: lamps do not light rooms. The suspect is approximated
  clustered-light shaders. A pair-based fix is written but has not been tested
  indoors.
- **Audio**: the stable build still cuts out at times. The fix is in the build but
  has not been confirmed. The phone and plane-radio voices fix is ported and not
  yet confirmed either.
- **Water and stretched people**: the fixes for both have not been verified in the
  game. The fill-speed setting `VICTORY_FILL_TITLE=2` can stretch people;
  `VICTORY_FILL_TITLE=0` turns that off.
- **Draw distance**: `-Detalle` shortens it (trees appear at about 2 m), so it is
  not on by default.
- **Ray tracing**: full ray tracing froze the picture in a sibling build. The fix is
  in a different path and not yet verified. `-RayTracing` has not been tested on
  this repository.
- **Faces**: `-TexturaMs 6` leaves faces permanently black. Keep it at 0, the default.
- **Ambient light**: `-Ambiente 1.2` makes black squares over vegetation. Off by default.

What is known to be wrong in upstream, from the earlier runs, still applies: trees
and far buildings flicker outdoors in some places; textures of what just came into
view appear late while the title streams; the first run with a new driver or build
stutters while the driver makes pipelines (`victory warm` makes them ahead).

Upstream's own measurements on an RX 7900 XTX (i9-12900K, 64 GB, 1440p) are in
[docs/findings.md](docs/findings.md). They are a different GPU and profile, so they
are not comparable with the numbers above.

## Help wanted

This is a one-person fork and I would rather not keep it that way. If you can
help with any of these, open an issue or a pull request:

- **NVIDIA tuning**: descriptors, pipelines and the shader cache on Ampere/Ada.
- **Frame rate and spikes**: the submission thread and the list translation (see
  the list above).
- **Lower memory use**: fitting the world into 24 GB of system RAM.
- **Shader translation**: the programs that are still approximated or dropped, in
  particular the shadow, fire and interior-light programs.
- **Testing**: other NVIDIA cards, especially smaller ones, and your own logs. The
  numbers from this repository itself are still to be collected.
- **Documentation**: making the setup painless for the next person.

No game files, ever — see [docs/asset-policy.md](docs/asset-policy.md).

## How to run it

You need Windows 10/11 x64, a CPU with AVX2, a Direct3D 12 GPU with shader
model 6.6 and mesh shaders, Rust (the toolchain is pinned), the MSVC build
tools, and your own dump of the title.

```powershell
git clone https://github.com/pititochico/Cease-and-Desist-VI
cd Cease-and-Desist-VI
copy victory.example.toml victory.toml      # then set your paths, outside this folder
cargo build --locked --profile diag -p victory --features diagnostics
scripts\play.ps1 -Exe <path of your copy's executable>
```

`scripts\play.ps1 -Safe` leaves out the newest, faster ways; try it first when
something is wrong. `-RayTracing` turns the title's ray-traced indirect light on.

Before the first run, ahead of time (both can be stopped and go on later):

```powershell
target\diag\victory.exe shaders <the shader archives>   # every shader translated, minutes
target\diag\victory.exe warm --used                     # pipelines earlier runs drew with, for a new driver or build
```

Commands, debugging switches and upstream's own description:
[docs/README-fxceless.md](docs/README-fxceless.md). Every `VICTORY_...` switch is
described in a comment where it is read.

## What is different here

In short; the reasons and the measurements are in [docs/findings.md](docs/findings.md).

- **List calls are written down, not carried out, on the title's threads**
  (`VICTORY_THIN`): eight threads of ours translate them.
- **Submissions are prepared by a thread of ours and joined**
  (`VICTORY_ASYNC_SUBMIT`, `VICTORY_JOIN_PARTS`), with what can be spread over
  threads spread: refreshes, compares (AVX2), descriptor records, landings.
- **What shaders wrote comes back beside the write guards**, by the dwords that
  changed, on a thread of its own (`VICTORY_RELAY`, `VICTORY_LAND`).
- **Buffer fills that need bytes still on the card are done on the card**
  (`VICTORY_CARD_STEPS`) instead of waiting for it.
- **The title's writes are caught more cheaply**: one view opened at a fault,
  blocks that rest, places in the title's code that look before they write.
- **Textures go up on a copy queue of their own** and a slot shows one only after
  its upload ran, which also ended a device loss that came every 15 minutes or so.
- **Boats float**: textures that shaders write and the title's CPU reads go back
  to title memory (from fxceless and Geckomacabre, on by default here).
- **Frame record and replay** with per-pass times and shader variants compared
  turn by turn ([docs/replay.md](docs/replay.md)).

## Credits

This is a tree of other people's work with more on top. The history is kept, and
commits taken from elsewhere name the commit and its author.

- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and its
  contributors: the loader, the runtime services, the Direct3D 12 back end and
  the shader recompiler.
- **[fxceless/victory-fork](https://github.com/fxceless/victory-fork)**: the fork
  this one started from, and the people whose pull requests it carries.
- **[DexNom/VIctory](https://github.com/DexNom/VIctory)**: ray tracing fixes,
  cube gradients, sparse textures.
- **[Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD)**:
  the ambient light idea, pipeline workers, and work by romainhedouin.
- **[FQY55kai/ZJOU-VICTORY](https://github.com/FQY55kai/ZJOU-VICTORY)**.
- **[myokex/victory-amd](https://github.com/myokex/victory-amd)**: the guard over
  every view of a page (with Spexivus, joroyt and tightfall), and Joshua Odom's
  reads into title memory.
- **Geckomacabre** and **cxy0072019-sketch**: the texture read-back.
- **[XCL](https://github.com/ivall/xcl)** (GPL-2.0-only) was read for how the same
  title behaves under another layer; no code of it is here.

## License

GPL-3.0-or-later, as VIctory. See [LICENSE](LICENSE); the one file that is not
covered is named in [docs/asset-policy.md](docs/asset-policy.md).
