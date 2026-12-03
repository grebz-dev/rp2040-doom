# Performance findings: render and display path (December 2026)

This note looks at where the FC PICO firmware spends a published picture's
time. It ranks the bottlenecks and records what was changed. Instruction counts
come from `tools/perf/` (Cortex-M33 code in Unicorn, demo 1 frames). Hardware
figures come from the last serial capture in `hardware-validation-plan.md`.

## The per-picture path on core 0

1. **The engine renders the frame** on cores 0 and 1. It is not instrumented on
   the device.
2. **`compose_frame` builds 200 lines** (`src/fcpico/i_video_fcpico.c`). Each
   line goes to `fcvideo_push_line`, which scales 320 to 256 pixels into the
   staged frame. `conversion_us` does not include this step.
3. **World wait.** Frame end spins until the console has presented the previous
   world sprite generation and freed the back buffer. On hardware this averaged
   22.8 ms when it happened, with 50 ms timeouts.
4. **`fcvideo_convert_staged`** picks attributes, dithers, and packs the stream
   (7.4 ms measured on hardware, 7.9 ms modelled).
5. **Publish.**

Conversion starts only after the wait ends, so steps 2 and 4 are always on the
critical path, even when the console is the limit.

## Bottlenecks, largest first

| # | Bottleneck | Cost | Notes |
| --- | --- | --- | --- |
| 1 | Console presentation of world sprite generations | 22.8 ms average wait, up to 10 heartbeats per generation | The console uploads 4 CHR tiles per NMI, which bounds the frame rate (the cosimulation agrees). `FCPICO_WORLD_LOOSE=ON` removes the wait, but sprites then trail the picture. Real gains need fewer tiles per generation or a larger NMI upload budget (`tests/bootrom` measures NMI cycles). Both need hardware validation. |
| 2 | Core clock | Every CPU step | The FC PICO entry point never sets the clock, so the RP2350 runs at its default 150 MHz. The original RP2040 target overclocks to 270 MHz (`src/i_main.c`). The PIO bus programs only wait on edges, so a faster clock shortens their latency. But 150 MHz is the RP2350's rated speed, and the bus has only been validated at 150 MHz. Raising it is the largest CPU-side lever, and it needs a hardware session. |
| 3 | `fcvideo_push_line` byte gather | 474k instructions, about 3.8 ms per frame | It used about 9 instructions per output pixel, and `conversion_us` never showed it. **Fixed here.** |
| 4 | `choose_attributes` at -Os | 500k instructions, about half of conversion | GCC spilled the inner loop's sums to the stack. **Fixed here.** |
| 5 | Converter dither and pack loop | 377k instructions at -O2 | This is near the table design's floor. Removing the per-pixel masks would need 4x larger plane tables (16 KB of RAM). |

**Memory placement:** the converter and compose loops run from XIP flash. Their
hot loops are a few hundred bytes and stay in the 16 KB XIP cache. The modelled
conversion time, which assumes no flash stalls, is within 7% of the hardware
figure. So moving these loops to RAM is not a first-order win. The bus ISR and
the world-sprite heartbeat paths are already in RAM.

## What this change does

All of these changes are bit-exact. The 600-frame demo 1 stream dump matches
the previous build byte for byte, the engine goldens pass, and the M33 tool
reports `picture exact`.

- **`fcvideo_push_line`:** five source words become four output words, using
  shifts instead of a per-pixel indexed gather.
- **`choose_attributes`:** one 16x16 block is summed at a time, with four
  pixels per word load, so both sums and both error tables stay in registers.
- **`fcvideo.c` is built at `-O2`** on the device. The rest of the firmware
  stays at MinSizeRel. This costs 854 bytes of flash and no RAM.

| Step | Before | After |
| --- | --- | --- |
| `fcvideo_push_line`, 200 lines | 474k instructions | 74k |
| `fcvideo_convert_staged` | 977k instructions (7.9 ms) | 742k (6.0 ms) |
| Total per picture | 1.45M | 0.82M |

That saves about 630k instructions, or roughly 5 ms of core 0 time per
picture at the tool's 1.21 cycles per instruction and 150 MHz. At the 12–21 fps
measured during demo play, that is a 6–11% shorter frame.

## Verifying on hardware

Flash the default image and run the attract loop. Compare the 60-frame `video`
serial lines with a build from before this change:

- `conversion_us` should fall from about 7,400 to about 5,600 on average.
- `fps` and `rendered` should rise. The `push_line` saving appears only here,
  because `conversion_us` does not time composition.
- With `FCPICO_FRAME_TRACE=ON`, the per-picture `conv=` field shows the same
  drop, and `analyze.py` should report no new hitches or mismatches.
