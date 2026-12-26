# GPU Governor and Tuning

> **Warning:** **Read the [Voltage curve](#the-voltage-curve--read-this) section before pushing GPU clocks.** The wrong curve can hard-freeze the whole machine.

## Why a governor?

The standard amdgpu sysfs knobs (`power_dpm_force_performance_level`, `pp_dpm_sclk`) **do not control the BC-250** — they return errors. On the *Cyan Skillfish* GPU only the **SMU** sets the clock, through the OD voltage curve (`pp_od_clk_voltage`, `vc <point> <MHz> <mV>`).

SkillFishOS drives it with its own **V/F governor** (`skillfish-vf-governor`), a systemd service configured in `/etc/skillfish-vf-governor.json`. It looks at the load a hundred times a second, goes to the ceiling as soon as a game asks for it, and idles at **350 MHz**. Heat and package power lower the ceiling in small steps and give it back slowly.

A second service, `skillfish-vf-watchdog`, puts the GPU at 350 MHz if the governor stops or the chip reaches 98 °C. The stock [`cyan-skillfish-governor`](https://github.com/Magnap/cyan-skillfish-governor) is set aside while ours is enabled, and comes back if you disable it.

## The Tuner section: curve, ceiling and presets

The [[SkillFishOS Control Center]]'s **Tuner** section draws the V/F curve as a chart (MHz across, mV up); the knots are draggable on the chart and also editable in a table beside it. A **ceiling** caps the max MHz. Three presets: **Cautious** (1850 MHz), **Balanced** (2000 MHz), **Performance** (2100 MHz). See [Voltage curve](#the-voltage-curve--read-this) before going further by hand.

**Apply** runs the candidate curve on trial for **25 seconds**; the previous curve stays on disk unless you press **Keep**. Watch the trial in the Control Center's **Monitor** section (temperature/frequency/voltage/fan charts) instead of a separate pop-up window.

**Measured — Black Myth: Wukong benchmark, 1080p** (captured with the GPU clocked low vs. held at 2200 MHz, before the Tuner section took its current shape):

| | Lower clock | Held at 2200 MHz |
|---|---|---|
| Average FPS | 100 | **111** (+11%) |
| 5%-low FPS | 92 | **102** (+11%) |

> An older note claimed 2000 ≈ 2230 MHz gave identical FPS. That holds for **gameplay** (more CPU/draw-call bound); the **benchmark flythrough** is heavier and *is* GPU-bound, so holding a high clock clearly helps there. A higher ceiling runs hotter — keep the fan up (the Fan section controls it).

## The voltage curve — READ THIS

The governor follows a **multi-point voltage curve**. The one we ship was measured on our own board, with every compute result checked:

| MHz | mV | | MHz | mV |
|---|---|---|---|---|
| 350–1100 | 700 | | 1850 | 925 |
| 1225 | 715 | | 1900 | 945 |
| 1350 | 725 | | 1950 | 970 |
| 1475 | 765 | | 2000 | 995 |
| 1600 | 825 | | 2050 | 1020 |
| 1725 | 875 | | 2100 | 1050 |

Three rules, all learned the hard way:

1. **Too little voltage does not slow the board down, it freezes it**: ping may still answer, everything else is dead, and nothing is in the logs. Earlier versions of this page gave 1000 mV up to 2200 MHz. That is too low.
2. **Use a smooth, multi-point curve, not a 2-point line.** A straight line from idle to the top froze our board when the load went away.
3. **Every board is different.** If yours freezes under load, lower the ceiling first: Balanced (2000 MHz) or Cautious (1850 MHz).

Climbing, the governor adds 10 mV over the curve, and no single step is longer than 400 MHz.

## Manual control (advanced)

Drag the knots on the Tuner section's chart, or edit the table beside it, to write your own curve and ceiling above what the three presets offer. **Apply** runs it on trial for 25 seconds — watch the Monitor section for temperature/frequency/voltage/fan — and only **Keep** makes it permanent. The Tuner's **Test** panel also runs `vkpeak` on demand, with the helper log alongside it, so you can validate stability before keeping a setting.

Above 2100 MHz raise the voltage first, go up 25–50 MHz at a time and test 30 minutes at each step. Since 26.12.7 the governor stops at **1075 mV**: at 1110 mV our board froze at the second climb to 2100 MHz, twice out of twice, while at 1060 and 1075 mV it did 84 and 116 climbs without a fault. A knot that asks for more is not used, and the clock stays on the last one that fits. Above 2200 MHz the firmware refuses the request.

## Memory clock

Memory bandwidth was *measured* (clpeak/OpenCL) at **~350–367 GB/s** — healthy, not a bottleneck. The `Memory Clock 450 MHz` the driver reports is a reporting convention, not a 1/4 clock; the memory clock is **not** adjustable on the BC-250.

## See also

- [[CPU Overclock and Undervolt]] · [[Benchmarks]] · [[Troubleshooting]]
