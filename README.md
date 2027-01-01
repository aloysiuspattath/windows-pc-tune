# Windows PC Tune (`windows-pc-tune`)

A copy-paste prompt and step-by-step field guide for safely auditing and tuning a Windows gaming laptop or desktop PC using **Claude Code**, **Google Antigravity**, **OpenAI Codex**, or any shell-capable AI assistant.

Instead of running mystery "debloat" scripts or risky registry tweaks, it starts **read-only**, detects your exact hardware first (laptop vs desktop, Intel vs AMD vs ARM, discrete GPU vs integrated), backs up every file/key before changing it, and verifies results with real benchmarks before and after a reboot.

---

## Files

- [`PROMPT.md`](./PROMPT.md) - copy-paste prompt to drop into your assistant
- [`GUIDE.md`](./GUIDE.md) - complete step-by-step manual guide (CPU, ThrottleStop, GPU OC, RAM, storage, rollback)
- [`assets/`](./assets/) - real before/after proof screenshots from the Legion Y540 test run

---

## Hardware compatibility matrix

| System | CPU tuning path | GPU tuning path |
| :--- | :--- | :--- |
| Intel 4th-10th Gen / 11th+ HX or K | ThrottleStop (`FIVR` undervolt + `TPL`, ask before installing) | MSI Afterburner / AMD Adrenalin (if dGPU) |
| Intel 12th+ Gen non-HX mobile (H/P/U) | Power limits (`TPL`) / OEM modes only (undervolt locked) | MSI Afterburner / AMD Adrenalin (if dGPU) |
| AMD Ryzen desktop | BIOS PBO / Curve Optimizer or Ryzen Master (no ThrottleStop) | AMD Adrenalin / MSI Afterburner (if dGPU) |
| AMD Ryzen laptop | OEM power modes and cooling (no ThrottleStop) | AMD Adrenalin / MSI Afterburner (if dGPU) |
| Integrated graphics only / ARM Windows | OS, RAM, startup, and thermal hygiene only | Skip GPU OC |

---

## Quick start (Claude Code, Antigravity, Codex)

1. Open your assistant on the Windows PC you want to tune:
   - **Google Antigravity:** Start with `/plan` and paste the prompt from [`PROMPT.md`](./PROMPT.md).
   - **Claude Code:** Switch to plan mode (`Shift+Tab` twice) and paste [`PROMPT.md`](./PROMPT.md) (or reference `@PROMPT.md` if cloned locally).
   - **OpenAI Codex:** Paste [`PROMPT.md`](./PROMPT.md) into a session with local shell access and keep approval prompts enabled.
2. Confirm the detected hardware branch (laptop/desktop, CPU, GPU, undervolt eligibility).
3. Answer the short checklist (services/startup apps to keep, ThrottleStop thermal mode if applicable, overlay toggle, GPU OC preference).
4. Review and approve any UAC prompt for admin-only steps (service startup type, scheduled tasks, Fast Startup).
5. **Restart** once (not Shut down) and run the final check.

---

## Real proof: Lenovo Legion Y540 (i5-9300HF / GTX 1650 / 16 GB)

Tested on Windows 11 Pro (Build 26300), BIOS `BHCN45WW`, and a 1-year-old PTM7950 thermal pad. **No BIOS flash, no EFI edits, no core OS components removed, no startup apps deleted, and every change is reversible.**

### Summary of verified results

| Metric | Before | After | Change |
| :--- | :---: | :---: | :---: |
| Free RAM (16 GB total) | 3.04 GB (80.9% used) | **7.47 GB (53.1% used)** | **+4.43 GB free** |
| GPU idle util / VRAM | 17% / 1,293-1,585 MiB | **1% / 887 MiB** | **-16% util** |
| NVIDIA Overlay | 5 procs, Instant Replay on | **0 procs, off** | Lower idle power/RAM |
| ThrottleStop `FIVR` | Core `-129.9 mV`, Cache **`+0.0000`**, `VID 1.16 V` | **Both `-129.9 mV` (all 4 profiles), `VID 1.01 V`** | Real undervolt restored |
| `TS Bench 960M` (8T) | 92-96°C pre-optimization | **86-88°C max at 46.6 W** (`PROCHOT 94°C`), `140.208 s` | **6-8°C headroom, 0 errors** |
| Superposition `1080p Medium` | `6521` (48.78 avg FPS, 68°C) | **`7200` (53.86 avg FPS, 67°C)** | **+10.4% score, -1°C cooler** |
| Storage cleanup (approved) | Leftover installers + dumps | Freed **4.12 GB** (`ota-artifacts` + `CrashDumps`) | `DXCache`, `npm`, `pip` kept |

### 1. CPU undervolt fix (ThrottleStop `0.3799 V` / `0x93` VBS leftover)

`ThrottleStop.ini` had `FIVRVoltage00=0xEF618500` (`0.3799 V` on Core) and `FIVRVoltage20=0xEF600093` (a leftover `0x93` byte on CPU Cache). Because Intel 9th Gen shares the voltage rail between Core and Cache, leaving Cache at `+0.0000` effectively canceled the Core undervolt.

**Why it happened (confirmed by `unclewebb`, the author of ThrottleStop):** a `0.3799 V` reading in `FIVR` usually means ThrottleStop was run earlier while Windows **VBS / Memory Integrity** was enabled (registry still showed `WasEnabledBy : 1`). Even after turning VBS off, those stale entries stay baked into `ThrottleStop.ini`. The cleanest official fix is: **disable VBS → exit ThrottleStop → delete `ThrottleStop.ini` → reboot**, then re-apply your offsets fresh across all 4 profiles. Clearing the stale bytes immediately restored `-0.1299` on both rails and dropped `VID` from `1.1648 V` to `1.0125 V` at the same ratio.

*(Note: lowering `TPL` from stock `70 / 107 W` to `40 / 52 W` only shaved ~`1°C` off Valorant peaks (`90°C -> 89°C`) while risking micro-hitches with `Clamp` enabled, so `TPL` was left at stock and FPS capping + undervolting handled thermals.)*

| Before (Cache stuck at `+0.0000`, Core at `0.3799 V`) | After (Both Core & Cache at `-0.1299`, `Default`) |
| :---: | :---: |
| ![FIVR Before](./assets/fivr-before.png) | ![FIVR After](./assets/fivr-after.png) |

`TS Bench 960M` (8 threads) after the fix: **`86-88°C` max at `46.6 W`** (`2°C` spread across all cores, confirming healthy PTM7950 contact):

![TS Bench 960M](./assets/ts-bench-960m.png)

### 2. GPU overclock progression (MSI Afterburner + Unigine Superposition `1080p Medium`)

| Step (Core / Memory) | Score | Min FPS | Avg FPS | Max FPS | Max GPU Temp |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Stock (`0 / 0`) | `6521` | `39.09` | `48.78` | `63.01` | `68.0°C` |
| `+100 / +300` | `6970` (`+6.9%`) | `41.61` | `52.14` | `69.32` | `67.0°C` |
| `+130 / +450` | `7094` (`+8.8%`) | `42.72` | `53.06` | `68.97` | `66.0°C` |
| **`+155 / +550`** | **`7200` (`+10.4%`)** | **`42.98` (`+10.0%`)** | **`53.86` (`+10.4%`)** | **`70.39` (`+11.7%`)** | **`67.0°C` (`-1°C`)** |

| Stock (`6521`, 68°C) | `+155 / +550` (`7200`, 67°C) |
| :---: | :---: |
| ![Superposition Stock](./assets/superposition-stock.jpg) | ![Superposition OC +155/+550](./assets/superposition-oc-155-550.jpg) |

*(Intermediate steps: [`+100/+300`](./assets/superposition-oc-100-300.jpg) and [`+130/+450`](./assets/superposition-oc-130-450.jpg).)*

### 3. What was kept untouched (fully reversible)

- BIOS (`BHCN45WW`), EFI variables, VBS/Core Isolation (already off), Windows Defender, and core OS components
- All user startup apps (only switched unused local Oracle XE services from `Automatic` to `Manual`)
- `DXCache` shader cache, `npm-cache`, `pip` cache, and all personal files
- Backups saved for `ThrottleStop.ini`, `ShareSettings.json`, and every edited registry key before applying changes

---

## What the prompt refuses to do automatically

- Install ThrottleStop or Intel XTU on AMD, ARM, or unsupported systems
- Flash/downgrade BIOS or modify EFI locks
- Blindly step GPU clocks in a script (visual artifacts require human eyes)
- Delete caches or personal files without showing sizes and asking first
- Print IPs, MAC addresses, usernames, machine names, API tokens, or other PII

---

## Disclaimer

Undervolting and overclocking can cause crashes, freezes, or BSODs if pushed too far for your specific chip. Keep offsets conservative, back up configs first, and verify stability in real games before enabling startup profiles.

## License

[MIT](./LICENSE)
