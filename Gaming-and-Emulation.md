# Gaming and Emulation

SkillFishOS ships the **tools**, not the games — you bring your own games and ROMs.

## PC gaming

- **Steam** (+ Big-Picture), **Heroic** (Epic/GOG), **Proton** — **GE-Proton 11** installed and set as the default for both from the Control Center's Games section.
- Our own **Mesa** build: **RADV** with compute queues and **FSR 4** support, applied per launcher or system-wide (system-wide needs the SkillFishOS kernel). FSR 4 is enabled per game through [OptiScaler](https://github.com/optiscaler/OptiScaler); gamescope's own **FSR 1 / NIS** upscaling is still there too.
- **gamescope**, **GameMode** (arming the `scx_bpfland` scheduler), **MangoHud** for the on-screen overlay.

### Frame generation (FreeFG)

Since 26.11.3 the Control Center's **Games** section (and the Remote Manager's Games page) installs [FreeFG](https://github.com/daniel-h-0/freefg) by daniel-h-0 (MIT) one game at a time: Intel's XeSS frame generation with shaders written for the BC-250, together with FSR 4. The list shows every Steam and Heroic game with FreeFG's own verdict; **Install in the game** and **Remove from the game** do the rest, with the launcher closed.

- Measured on a BC-250, Cyberpunk 2077 at 1080p Quality: about **130 fps shown against 90**. They are generated frames: the game itself still runs at about 65, and latency goes up a little.
- In the game, pick DLSS, FSR or XeSS as the upscaler and leave the game's own frame generation off.
- In a FreeFG game, GE-Proton's own FSR 4 (the switch in the FSR 4 card) is turned off for that game only, because FreeFG brings its own; removing FreeFG puts the game's launcher settings back exactly as they were. Since 26.11.4 removing also deletes the earlier records FreeFG sets aside when it is reinstalled in the same game, but only those that say everything was put back; a record that still holds original files is kept.
- FreeFG's version is pinned and checked by hash; it is also available from a terminal as `skillfish-freefg`.

### Direct3D 12 and GE-Proton 11-13 to 11-19

These releases can show glitches in Direct3D 12 games: their vkd3d-proton skips a barrier after a buffer is cleared. On a BC-250 our test reads old data every single time with 11-19, and never with the fix. The Games page marks them.

For GE-Proton11-19 there is a **Fix Direct3D 12** button, in the Control Center and in the web panel. It makes a second copy called `GE-Proton11-19-SkillFish` next to the original, and changes nothing else. Restart Steam or Heroic, then pick it for the game you want. The copy shares its files with the original and takes almost no space.

To go back, pick another Proton. The sources of the fix and the script that builds it are in [`proton/`](https://github.com/MTSistemi/SkillFishOS/tree/main/proton).

### CPU vs GPU bound

Some titles — like *Black Myth: Wukong* gameplay — are **CPU/draw-call bound**: FPS don't scale with resolution or GPU clock. There, **CPU** stability and good cooling matter more than GPU clock. Other workloads (and the Wukong benchmark flythrough) **are** GPU-bound and benefit from a higher ceiling — the Control Center Tuner section's **Performance** preset. See [[GPU Governor and Tuning]] and [[Benchmarks]].

## Console mode

The Control Center's **Console** section launches Steam Big Picture inside gamescope right now; `skillfish-console` also adds a **"SkillFishOS Console (Big Picture)"** entry on the SDDM login screen for booting straight into it, SteamOS-style. Quitting Steam returns to the login screen. Session log: `~/.local/state/skillfish-console.log`. Resolution/refresh can be overridden with `GAMESCOPE_W/H/R`.

## Emulation

- **EmuDeck** to install and configure emulators in a few clicks.
- **ES-DE** (EmulationStation Desktop Edition) as the frontend.

## Get the most out of it

- Pick a **[[SkillFishOS Control Center]]** Profile (Quiet/Balanced/Performance), or dial in a higher ceiling in the Tuner section for GPU-bound games, and keep the fan high.
- Unlock **[[Compute Units (40-CU)|40 CUs]]** for the extra compute throughput.
- Grow the **[[Memory VRAM and GTT|UMA VRAM]]** if a game wants more dedicated GPU memory.
- Use **MangoHud** to watch FPS and frametimes; the live **HUD** shows clocks/temps/power.

See also [[Troubleshooting]] for display/audio quirks (e.g. active DP→HDMI adapters can break audio).
