# Known issues

Current limitations of the FC PICO port. Each entry gives the symptom, when it
applies, and a workaround where one exists.

## Performance

- **Low frame rate with actors on screen.** The last hardware capture measured
  12.4–21.3 fps during demo play. Frame end waited 22.8 ms on average for the
  console to present the previous world sprite generation, and background
  conversion took 7.4 ms. Converter changes since then model about 5.6 ms for
  conversion, plus about 3 ms less for scaling each composed frame. They have
  not been measured on hardware. In cosimulation the device-timing model
  gives 13–14.5 fps with native enemy and pickup sprites and about 17.7 fps
  when actors are streamed. The serial `video` lines report published and
  rendered FPS on a running console. See `docs/performance-findings.md`.
- **Native sprites can lag or flash.** A picture waits until the console shows
  its world sprite generation, so sprite uploads (four tiles per NMI) can hold
  back pictures. Occasional whole-frame flashes or desyncs near the
  native/streamed distance threshold are reduced but not confirmed resolved.
  No long soak run has been done. `FCPICO_WORLD_LOOSE=ON` publishes pictures
  without waiting for sprites, which raises frame rate at the cost of trailing
  sprites.

## Display

- **Picture geometry is unverified.** The 224-line picture displays correctly
  on an NES-001, but exact geometry has not been checked against an
  independent reference.
- **Per-map background palettes are estimated, and untested on hardware.**
  They are chosen from each map's textures and flats, not from what the
  player sees. On the three shareware demo maps they capture 81–100% of the
  colour-error gain of palettes chosen from the demos' own frames. The table
  rebuild at each level start and end briefly holds the picture (modelled at
  about 180 ms).
- **The HUD tints with damage and pickup flashes.** The status bar shares a
  background palette with the game view, so palette flashes affect it too.
- **Native UI symbols once dropped out after power cycles.** In early sprite
  tests, two symbols intermittently disappeared after power cycling. Later
  captures showed all symbols, but the cause was never identified.

## Input, saves and options

- **Controller mapping is incomplete.** Movement, fire, B use/strafe, weapon
  cycling, automap, menus and pause work. Other context-dependent mappings
  are not implemented.
- **Saving and loading have not been validated** on the cartridge.

## Build and assets

- **Doom cannot start at power-on.** Starting Doom immediately breaks the
  console's boot-ROM version check (`PICO NOT FOUND`) and USB enumeration,
  even with Doom's bus output held back until the console negotiates. The
  firmware idles for 3 seconds first, which fixes both on hardware. Why the
  idle window is needed, and its minimum length, have not been isolated.
- **Device builds without `FCPICO_DIAGNOSTIC_ENGINE_DELAY=ON` are untested**
  since the startup idle window was found. Earlier builds without it failed
  to start. `tools/build_device.sh` always enables it.
- **A plain CMake device build embeds an old console ROM.** Without
  `tools/build_device.sh`, the firmware embeds `bootrom/src/PG_main.asm`
  (`20DOOM-02-0002`), the fully streamed profile. The current ROM is generated
  by `tools/build_world_sprite_rom.py`.
- **Native world sprites need a firmware build from your own IWAD.** The atlas
  identity is compiled into the firmware, so a different WAD needs a rebuild.
  Only shareware sprite families have reviewed palettes. With the shareware
  WAD the atlas, with its light bands, uses 438 KB of its 512 KB flash region.
  `FCPICO_WORLD_SCOPE=auto` derives the families from the engine tables and
  the WAD, including Doom II actors. It drops the least-placed families to fit
  the flash region; dropped and absent families are streamed. Only the bundled
  shareware `doom1.whx` is wired into the build, so other WADs are untested
  end to end.
- **`whd_gen` output differs from the bundled `doom1.whx` in encoded sound
  effects.** Built with GCC 13, it regenerates a WHX of the same size whose
  picture data plays identically (host demo 1, 400 frames). About 112 KB of
  sound-effect bytes differ; FC PICO synthesizes effects from the WAD instead.

## Coverage

- **Only tested on an NTSC NES-001.** PAL consoles and the Famicom have not
  been tested.
- **The original RP2040 Doom VGA targets** have not been verified since the
  engine changes. The changes are behind `FCPICO`/`FCPICO_SUPERBUILD`.
- **Cosimulation runs the console only.** MesenCE runs the 6502 and PPU
  against the host cartridge model. It does not emulate the ARM, PIO or bus
  electrical timing, and the full engine-to-console loop runs only from
  recorded host frames.
- **The PIO bus-direction handshake** (`fcppu_r` → `fcppu_dir`) is not covered
  by the PIO emulator tests and is checked only on hardware.

## Licensing

- The licence terms of impact soft's modifications to `fcbus/fcppu.pio` and
  of the boot ROM derived from the FC PICO tutorial are unconfirmed.
