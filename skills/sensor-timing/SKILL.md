---
name: sensor-timing
description: Port or debug the video timing of a mainline V4L2 image sensor on the Ingenic open-ISP path. Use when adding or converting a sensor driver, wiring HTS/VTS/blanking/pixel rate/exposure, debugging a wrong frame rate, AE breathing, a bad exposure range, or an unprogrammable blanking value, auditing a sensor patch series, or changing the t20/t31/t41 V4L2 bridge.
license: MIT
---
# sensor-timing

A sensor frame is a fixed number of lines, each line a fixed number of pixel
clocks, and only part of either is picture. Every frame rate, line time and
exposure limit follows from that arithmetic. Most sensor "driver bugs" are
one of those numbers disagreeing with another.

Full text: `docs/dev/sensor-timing-porting-guide.md` in the firmware repo.
History and audit findings: `docs/dev/v4l2-sensor-timing-roadmap.md`.
The display-format version of the model:
<https://nearfieldnotes.com/notes/video-timing/>.

## Model

```text
HTS          = width + hblank            pixel clocks per line
VTS          = height + vblank           lines per frame
line time    = HTS / pclk                seconds
frame rate   = pclk / (HTS * VTS)
exposure max = VTS - sensor_exposure_offset      lines
```

All integers. A frame rate is only reachable when `pclk` is an integer
multiple of `HTS * VTS * fps`; exposure is quantised to whole lines. Round
and then believe the value the hardware accepted, not the one requested.

Examples from the tree: JXF23 2560x1350 at 86.4 MHz = 25 fps, offset 4;
SC2336 2250x1200 at 81 MHz = 30 fps, offset 4; OS03B10 2716x1590 at
107.961 MHz = 25 fps, offset 9 (the sensor sends two pixels per clock, so
its register HTS is 1358).

## Contract

The driver owns the timing. The bridge must not keep a second copy.

Driver:

- expose `V4L2_CID_HBLANK`, `V4L2_CID_VBLANK`, `V4L2_CID_PIXEL_RATE`;
- expose `V4L2_CID_EXPOSURE` in lines, maximum `VTS - offset`;
- recompute the exposure range inside the VBLANK handler;
- write registers in the register's unit, V4L2 controls in pixels/lines.

Bridge (`driver/t20|t31|t41/*_v4l2_sensor.c` in open-tx-isp):

- read the controls and derive HTS, VTS, line time, max integration;
- use `V4L2_CID_EXPOSURE.maximum`; no per-sensor constants;
- round the VTS division, bounds-check against the VBLANK range, write,
  read back, recompute.

The current implementation is patches `package/open-tx-isp/0046`..`0049`.

## Process

1. **Vendor truth.** Read the SDK driver, not the port's comments: SCLK or
   pixel rate and its PLL/link, total width/height, default VTS, every
   frame-rate constant, exposure offset, and the register units/page.
2. **Check the arithmetic.** Compute `pclk = HTS * VTS * fps` and
   `line_us = HTS * 1e6 / pclk`. Check the link
   (`pclk <= link_freq * 2 * lanes / bpp`). A pixel rate below
   `width * height * fps` is impossible. If total width is below the active
   width, the bus sends more than one pixel per clock; convert to pixels for
   V4L2 and back for the register write.
3. **Map to V4L2.** `HBLANK = HTS - width`, `VBLANK = VTS - height`,
   `PIXEL_RATE = pclk`. Control minimums must be real; a negative HBLANK
   minimum means the units are wrong.
4. **Implement.** Define the offset per sensor, clamp exposure to
   `VTS - offset`, update the exposure range on VBLANK, use
   `DIV_ROUND_CLOSEST_ULL`, keep one unit system, and derive the pixel rate
   per mode if the driver has more than one.
5. **Wire it.** DT fragment, `BR2_SENSOR_1_NAME`, Kconfig/Makefile entry.
   See the `open-sensor-drivers` skill for the rest of the port.
6. **Check the bridge.** All five controls present; bridge max integration
   equals the driver's exposure maximum at init, stream-on and after a
   blanking change. If the bridge warns that the maximum is not below VTS,
   fix the driver.
7. **Host validation.**

   ```bash
   python3 scripts/check-sensor-timing.py --verbose
   # enable the driver's Kconfig symbol in a prepared kernel tree, then
   make ARCH=mips CROSS_COMPILE=<...> drivers/media/i2c/<sensor>.o
   ```

   A camera config only compiles its own sensor; a port no camera selects
   needs the explicit object build. Restore `.config` afterwards.
8. **Camera validation.** `cat /proc/jz/isp/isp-m0`: output size and fps
   match the mode, `Max Integration Time` equals `VTS - offset` for this
   sensor, integration moves under AE and stays at or below the max, stream
   runs, no I2C/CSI errors. Check AE stability on a static scene and the
   stream latency.
9. **Record.** Add a `KNOWN` entry in the checker only when a finding needs
   a datasheet, with the reason; remove it when fixed. Update the roadmap's
   milestones and note the hardware. Put the reasoning in the commit, not
   in the shipped driver.

## Pitfalls

| Symptom | Cause | Fix |
| --- | --- | --- |
| HBLANK control creation or probe fails | HTS below the active width: register clocks treated as pixels | Convert to pixels for V4L2, back for the register |
| Advertised fps wrong | Table named for the maximum but containing the default | Name the table for its content; reach max through VBLANK |
| AE integrates more lines than allowed | Bridge keeps its own offset | Read the exposure control maximum |
| Frame period differs from request | Stored requested VTS, not applied | Read VBLANK back |
| 30 fps lands a line short | Truncating division | `DIV_ROUND_CLOSEST_ULL` |
| Driver truncated at the last field | Patch hunk header line count wrong | Recount the added lines |
| Second mode wrong | One pixel-rate constant reused | Per-mode or link-derived rate |
| Exposure steps, mains flicker | Line time assumed instead of computed | HTS/pclk, whole mains cycles |

## Commands

```bash
# host timing check over every in-tree port
python3 scripts/check-sensor-timing.py --verbose

# rebuild one package after a bridge patch change
CAMERA=<camera> IP=<ip> make rebuild-open-tx-isp
```

Do not edit the fetched open-tx-isp tree; add numbered patches under
`package/open-tx-isp/`, and check that each applies after the previous one.
