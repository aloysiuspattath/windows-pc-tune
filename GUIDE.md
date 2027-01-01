# PC Tuning Field Guide (Windows Laptops & Desktops)

This guide accompanies [`PROMPT.md`](./PROMPT.md). It explains what actually moves the needle on CPU thermals, GPU frame rates, and RAM usage without breaking Windows or relying on snake-oil tweaks.

---

## 0. Check what hardware you actually have first

Before installing any tuning tool, figure out which branch applies to you:

- **Laptop vs desktop:** Laptops are almost always power- and heat-limited, with shared heatpipes and OEM apps (`Legion Toolkit`, `Armoury Crate`, `Vantage`) that override power plans on battery vs AC. Desktops usually have more thermal headroom, BIOS fan curves, and **XMP/EXPO** memory profiles worth checking.
- **Intel vs AMD vs ARM:**
  - **Intel 4th-10th Gen (or 11th+ HX/K):** May support undervolting via **ThrottleStop** (if BIOS and VBS allow it). If ThrottleStop isn't installed yet, download it only from [TechPowerUp](https://www.techpowerup.com/download/techpowerup-throttlestop/).
  - **Intel 12th+ Gen non-HX mobile (H/P/U):** Intel permanently locked undervolting. ThrottleStop can still tweak power limits (`TPL`), not voltage.
  - **AMD Ryzen:** **Do not install ThrottleStop or Intel XTU.** Neither works on AMD CPUs. On Ryzen **desktops**, use **BIOS PBO / Curve Optimizer** (or Ryzen Master). On Ryzen **laptops**, stick to OEM power modes, clean cooling, and optional community TDP tools only if you know what you're doing.
  - **ARM / Snapdragon Windows:** Skip x86 overclock/undervolt tools completely and focus on RAM, startup, and OS hygiene.
- **Discrete GPU vs integrated only:** Only overclock a dedicated GPU (NVIDIA via **MSI Afterburner**, AMD Radeon via **Adrenalin** or Afterburner). If you only have integrated graphics, skip GPU OC.

---

## 1. Check the basics before changing clocks

Half of "my laptop runs hot / slow" complaints are caused by one of these:

- **Uptime & Fast Startup:** Windows Fast Startup (`HiberbootEnabled = 1`) hibernates the kernel on Shut down instead of doing a fresh boot. It is common to find 5+ days of uptime, stale driver states, and bloated RAM. Always use **Restart** for a clean boot, or disable Fast Startup on NVMe systems (boot time barely changes).
- **Hidden RAM hogs:** Look at processes *grouped by name*, not one-by-one. Browsers, overlays, and local dev databases (`OracleServiceXE`, `SQL Server`, `Docker`) often eat 6-10 GB quietly.
- **Always-on overlays:** NVIDIA Instant Replay keeps a rolling GPU video buffer running continuously. On laptops, that alone pins the GPU in P0 state at 14-17 W and keeps temps 3-5°C higher at idle.
- **Thermal paste / pads:** If your laptop is over 2-3 years old on stock paste, software can only mask the issue. If you use phase-change material like **Honeywell PTM7950**, check core-to-core spread under load (`TS Bench`): a 2-3°C spread across cores means contact is still solid.

---

## 2. CPU undervolting (ThrottleStop)

### Check if undervolting is even allowed
1. **VBS / Memory Integrity (Windows 11):** If Core Isolation is enabled, Windows blocks ThrottleStop from writing to `MSR 0x150`. You can check `VirtualizationBasedSecurityStatus` via PowerShell (`0` = off).
2. **BIOS Plundervolt lock:** On many Intel 8th-11th Gen laptops, later BIOS updates lock FIVR voltage controls. Open ThrottleStop -> **FIVR** and look at the top-right table. If it says **Locked**, sliders do nothing.
3. **12th Gen+ non-HX mobile chips:** Intel permanently locked undervolting on standard H/P/U CPUs. Only HX/K parts allow it.

If FIVR is locked and you don't want to downgrade your BIOS, you still have safe controls in ThrottleStop's **TPL** window:
- Lower **Long Power Max (PL1)** to `35-42 W` and **Short Power Max (PL2)** to `50-55 W` (adjust for your chip's TDP).
- Optionally lower all-core turbo ratios by 2-3 bins (e.g. `40` -> `37` or `38`).

### The Core vs Cache trap (read this twice)
On Intel 8th/9th Gen (and several other gens), **CPU Core** and **CPU Cache** must both be undervolted. If Core shows `-0.1250` and Cache stays at `+0.0000`, the hardware uses the higher rail voltage and your Core undervolt effectively does nothing.

**Real bug we hit on ThrottleStop 9.7.3 (and official root cause from `unclewebb`):**
- `CPU Core` showed `0.3799 V` instead of `Default`, and `ThrottleStop.ini` had `FIVRVoltage20=0xEF600093` (Cache slider showed `-129.9 mV`, yet the top-right hardware readout stayed `+0.0000`).
- Per ThrottleStop author **`unclewebb`**, a **`0.3799 V`** reading means ThrottleStop was run earlier while Windows **VBS / Core Isolation** was enabled (confirmed in registry by `WasEnabledBy : 1`). Turning VBS off later does not automatically clear those stale entries from `ThrottleStop.ini`.
- **Cleanest official fix:** Disable VBS -> **back up `ThrottleStop.ini` first** -> exit ThrottleStop -> **delete `ThrottleStop.ini`** -> **reboot** -> re-apply your offsets fresh on both Core and Cache with **`OK - Save voltages immediately.`** (In our test, deleting the stale `.ini` also restored `IccMax` from `100.75 A` back to `128.00 A`, dropped `Voltage ID` from `1.1648 V` to `1.0110 V`, and brought `TS Bench` peaks down from `86-88°C` to **`81-85°C`** at `46.5 W`.)

Always verify in the **top-right FIVR table**, not the sliders. Also check all 4 profiles (`Performance`, `Game`, `Internet`, `Battery`) so switching profiles never drops your undervolt back to `0 mV`.

### Should you install ThrottleStop if it isn't already installed?

| System | Install ThrottleStop? | Why |
| :--- | :---: | :--- |
| **Intel 4th-10th Gen laptop (or 11th+ HX)** | **Yes (optional, ask first)** | Best case for ThrottleStop: real undervolt + `TPL` thermal control (if BIOS/VBS allow it) |
| **Intel 12th+ Gen non-HX mobile (H/P/U)** | **Usually no** | Undervolting is locked by Intel. Only install if you specifically want `TPL` power caps or thermal logging |
| **Intel desktop** | **Usually no** | Setting voltage/power limits directly in BIOS is cleaner and requires no background app |
| **AMD Ryzen (laptop or desktop)** | **No** | ThrottleStop does not support AMD CPUs |
| **ARM / Snapdragon Windows** | **No** | x86 Intel tool only |

If you do install it, grab it **only** from [TechPowerUp](https://www.techpowerup.com/download/techpowerup-throttlestop/), extract it to a permanent folder (not `Downloads`), and keep a backup of `ThrottleStop.ini` once tuned.

### ThrottleStop thermal options (pick what matches your goal)

Even with a clean undervolt (or when FIVR is locked), ThrottleStop's other thermal controls give you predictable temps:

| Goal | TPL (PL1 / PL2) | Turbo Ratio | Speed Shift EPP | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Cool daily / balanced** (45 W chip) | `38-42 W` / `50-55 W` | Stock | `84-128` | Keeps brief bursts snappy without soaking at 95°C |
| **Gaming (max stability)** | `40-45 W` / `55-60 W` | Stock, or `-2` bins if >88°C | `0-32` (AC) | Pair with `Sync MMIO` / `Lock` if OEM EC overrides limits |
| **Max cooling / fan noise drop** | `28-35 W` / `40-45 W` | `-3` to `-4` bins (e.g. `40` -> `36`) | `84-128` | Big temp drop, usually small FPS hit in GPU-bound games |
| **Battery / quiet mode** | `15-25 W` / `30-35 W` | Optional cap | `160-200` | Stretch battery life and keep fans off |

*(Scale wattages to your CPU's rated TDP: lower for 15-28 W ultrabook chips, higher for 55 W+ desktop/HX parts.)*

Things to leave alone unless you have a specific reason:
- **BD PROCHOT:** Leave checked. Only disable temporarily if you confirmed a faulty sensor is locking clocks at 400-800 MHz while temps are cool.
- **PROCHOT Offset:** Do not raise your thermal ceiling past stock just to hide high temps.
- **Disable Turbo:** Last resort only (kills performance hard). Prefer TPL caps or a 2-3 bin turbo reduction first.
- **Log File:** Turn on during `TS Bench` / game testing, turn off afterward so it doesn't keep writing logs every day.

### Verify CPU stability
1. Open ThrottleStop -> **TS Bench** -> `960M`, 8 threads (or your CPU's thread count).
2. Watch for:
   - Zero errors / no crash
   - Peak temperature well below `PROCHOT` (e.g. `86-88°C` vs `94°C` PROCHOT)
   - Tight core-to-core spread (`2-4°C` difference is healthy)
3. Later, play a CPU-heavy, bursty game (like **Valorant** or **CS2**) for one full match. Games often catch slight undervolt instability faster than synthetic loops. If it crashes, dial both Core and Cache back by `15-20 mV`.

---

## 3. GPU overclocking (MSI Afterburner + Unigine Superposition)

First check if your laptop tool (like Lenovo Legion Toolkit) actually supports GPU OC on your model. On some older models (such as Legion Y540 `81SY`), editing `gpu_oc.json` gets overwritten back to `false / 0 / 0` on startup. Use **MSI Afterburner** instead.

### Stepped tuning method
Never jump straight to someone else's numbers.

1. Run **Unigine Superposition** (`1080p Medium`) at **stock (`0 / 0`)**. Record score, min/avg/max FPS, and max GPU temp.
2. Check thermal headroom:
   - Under `70°C`? Plenty of room.
   - Around `75-80°C`? Keep steps small and prioritize efficiency.
   - Above `83°C`? Fix airflow/paste/CPU heat first before OC.
3. Step up slowly in MSI Afterburner (click **Apply / checkmark** each time):
   - Pass 1: `+100` Core / `+300` Memory (for power-limited mobile GPUs like GTX 1650/1660 Ti/RTX 3050-3060)
   - Pass 2: `+130` Core / `+450` Memory
   - Pass 3: `+155` Core / `+550` Memory
4. Compare **every** run against the previous one:
   - Score goes up with no flashing textures or driver resets? Keep going one small notch if you want.
   - Score **drops** even without crashing? Memory is likely hitting error correction. Back Memory down `50-100 MHz`.
   - Flicker, green/pink pixels, or black-screen driver reset? Back Core down `15-25 MHz` and stop.

On a power-limited mobile GPU (e.g. 50 W GTX 1650), a Core offset actually behaves like an undervolt: the chip hits higher clocks inside the same power budget, so it is common to see **higher FPS and 1-2°C lower peak temps** at the same time.

### Do not save to startup immediately
Test your winning offset in real games first:
- **Heavy shader/particle game** (e.g. Mortal Kombat, Cyberpunk, RDR2) for 15-20 minutes -> tests GPU OC stability
- **High-FPS CPU-bound game** (e.g. Valorant, CS2) for 1 match -> tests CPU undervolt stability
- **Balanced sustained load** (e.g. PES / eFootball, Rocket League) -> checks combined CPU+GPU heat

Once all feel clean with zero glitches, save to **Profile 1** in Afterburner and enable the **Windows startup** icon.

---

## 4. Storage and driver sanity checks

- **Map Event Log errors to physical disks.** Seeing `disk 153` or `Ntfs 7` ("torn write") does not automatically mean your OS SSD is dying. Check `Get-Partition` -> `DiskNumber` first. External USB drives routinely log torn writes when unplugged without Safely Remove or when USB sleep kicks in.
- **Keep `DXCache`.** Clearing NVIDIA's shader cache saves a few GB, but games will stutter rebuilding shaders afterward. Clear leftover **installer** folders (like `ProgramData\NVIDIA Corporation\NVIDIA app\UpdateFramework\ota-artifacts\grd`) and old `CrashDumps` instead.
- **Ask before touching dev caches.** `npm-cache` and `pip\Cache` can easily hit 10-15 GB on dev machines. Only clear them if you actually need the disk space.
- **Use `winget` for tools.** Install Afterburner (`Guru3D.Afterburner`) and Superposition (`Unigine.SuperpositionBenchmark`) via `winget` so hashes are verified automatically.

---

## 5. Rollback checklist

If anything misbehaves after tuning:

- **ThrottleStop:** Close ThrottleStop, restore `ThrottleStop.ini.bak` -> `ThrottleStop.ini`, reopen or reboot.
- **MSI Afterburner:** Hit **Reset** (curved arrow) and uncheck the Windows startup icon. If it crashes on boot, hold `Ctrl` while Windows signs in to skip applying startup profiles.
- **Oracle / background services:** `Set-Service <name> -StartupType Automatic` (or just start them manually when you need them).
- **Fast Startup / HAGS / GameDVR:** Re-import the `.reg` backups saved before editing, or toggle them back in Windows Settings -> System -> Display -> Graphics / Gaming.
