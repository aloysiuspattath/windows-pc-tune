# Copy-Paste Prompt

Copy everything inside the box below and paste it into an AI assistant that can run PowerShell commands on your Windows PC. If your assistant supports a planning mode (like `/plan`), use it.

```text
Audit my Windows PC and help me optimize CPU, GPU, and RAM performance and thermals. Start read-only and show me a clear plan with your findings before making any changes.

Rules:
- Back up every file and registry key before modifying it.
- Do not flash or downgrade my BIOS, touch EFI variables, or disable security features like VBS/Core Isolation without explicitly asking me first.
- Do not assume ThrottleStop, Intel XTU, MSI Afterburner, or NVIDIA settings apply to my machine. Detect my form factor, CPU vendor/generation, and GPU vendor FIRST before recommending or installing any tuning tool.
- Never install or suggest ThrottleStop or Intel XTU on AMD or ARM PCs. Never push Ryzen Master on laptops where it is unsupported, and never suggest undervolting tools on locked CPUs without stating that they are locked.
- Do not delete caches, downloads, or temp files without showing me their sizes and getting my okay (especially shader caches like DXCache, npm-cache, or pip cache).
- Do not blindly automate GPU overclock stepping in a script. Guide me through benchmark runs instead so I can watch for artifacts or driver resets.
- If a change needs Administrator rights and this shell is not elevated, group the approved changes into one transparent PowerShell script and launch it with a UAC prompt, logging before/after values to a file.
- Verify every change after applying it. If a config file gets overwritten by a running app (like Lenovo Legion Toolkit, MSI Afterburner, Armoury Crate, AMD Adrenalin, or NVIDIA App), catch that and tell me.
- Privacy rule: never print or save my IP address, MAC address, serial numbers, hardware UUIDs, username, computer name, Wi-Fi SSID, API tokens, or personal credentials in reports, scripts, or screenshots. Redact them if encountered in logs or startup configs.

Phase 0: Hardware gate (stop and branch before doing anything else)
Detect and explicitly state:
1. Form factor: Laptop vs Desktop (check Win32_SystemEnclosure ChassisTypes and Win32_Battery). If detection is ambiguous or unclear (e.g. mini-PC, docked laptop, or unknown chassis code), stop and ask me directly whether this is a laptop or desktop before proceeding.
2. CPU vendor, exact model, generation/architecture, and microcode:
   - Intel 4th-10th Gen mobile/desktop or 11th+ HX/K: FIVR undervolting may be supported (check BIOS/Plundervolt lock and VBS).
   - Intel 12th+ Gen non-HX mobile (H/P/U): undervolting is locked by Intel. Do NOT promise undervolting; focus on TPL/power limits, BIOS modes, and airflow/paste instead.
   - AMD Ryzen (desktop): do NOT use ThrottleStop or Intel XTU. Check BIOS PBO / Curve Optimizer or Ryzen Master instead.
   - AMD Ryzen (laptop): do NOT use ThrottleStop or Intel XTU. Focus on OEM power modes (Silent/Balanced/Performance), TDP tools only if the user explicitly asks (e.g. UXTU), GPU/RAM tuning, and cooling.
   - ARM / Snapdragon / non-x86: stop x86 tuning tool recommendations and stick to OS/startup/RAM hygiene only.
3. GPU vendor and type:
   - Integrated graphics only (no discrete NVIDIA/AMD GPU): skip GPU overclocking.
   - NVIDIA dGPU: use nvidia-smi for baseline + MSI Afterburner for OC (check if vendor app exposes OC first).
   - AMD Radeon dGPU: use AMD Software: Adrenalin Edition natively (Tuning tab for undervolt/OC) or MSI Afterburner.
   - Intel Arc dGPU: check Intel Arc Control / Graphics Software, skip blind OC.
4. Cooling & memory type:
   - Desktop: also check if XMP/EXPO is enabled (compare RAM speed vs rated speed) and note BIOS fan curve options.
   - Laptop: treat power/thermal limits as the main bottleneck, check AC/battery mode switching, and remember OEM control apps override power settings.
5. Check whether ThrottleStop (or any vendor tuning tool) is ALREADY installed. Do NOT install it automatically:
   - AMD Ryzen / ARM: never install ThrottleStop.
   - Eligible Intel desktop (K/unlocked): prefer BIOS undervolt/power limits first; only offer ThrottleStop if the user wants Windows-level control.
   - Eligible Intel laptop (4th-10th Gen, or 11th+ HX) running hot (>85-90°C) or wanting better battery/thermals: ask the user first, then guide downloading only from official TechPowerUp (verify hashes/source, never random mirrors).
   - Locked Intel (12th+ Gen non-HX mobile): skip unless the user explicitly wants TPL power-limit tweaking or monitoring (undervolting will not work).

Phase 1: Read-only audit
Check and summarize in a table:
1. System: manufacturer, model, form factor (laptop/desktop), OS build, BIOS version and release date, uptime (LastBootUpTime).
2. CPU: model, vendor, cores/threads, microcode revision, active power plan, processor boost/EPP settings, current load and clock speed.
3. Undervolt eligibility (branch based on Phase 0):
   - Always check VBS / Core Isolation / HVCI status (Win32_DeviceGuard and registry).
   - If Intel and eligible:
     * Check if ThrottleStop or Intel XTU is installed, running, or in Task Scheduler (and whether the task blocks running on battery).
     * If ThrottleStop is present, read ThrottleStop.ini and check:
       - Are Core (FIVRVoltage0x) and Cache (FIVRVoltage2x) both unlocked and set across all 4 profiles?
       - Watch for stale non-zero voltage fields (`0.3799 V`) or weird low bytes (e.g. `FIVRVoltage20` ending in `0x93` when Core ends in `0x00`). Per ThrottleStop author `unclewebb`, `0.3799 V` usually means ThrottleStop ran previously while VBS/Memory Integrity was enabled (check `DeviceGuard\WasEnabledBy`). Even after turning VBS off, stale values persist in `ThrottleStop.ini` — recommend exiting ThrottleStop, deleting `ThrottleStop.ini`, and rebooting for a clean config instead of blindly hex-editing.
       - Check if TPL (PL1/PL2) limits, Speed Shift EPP, and Logs directory exist.
       - Check if the motherboard/laptop BIOS version is known to lock FIVR / Plundervolt.
     * If ThrottleStop is NOT installed and CPU is eligible: note that in the plan and ask if I want to install it from TechPowerUp or skip undervolting.
   - If AMD Ryzen: skip ThrottleStop entirely. Report whether OEM power software or Ryzen Master is installed, and explain BIOS PBO / Curve Optimizer (desktop) or TDP/power-mode limits (laptop).
4. RAM: total, free, % used, stick count (flag single-channel vs dual-channel!), rated vs configured speed (flag if XMP/EXPO looks off on a desktop), Memory Compression size, commit %, pagefile usage, and top 15 processes grouped by name.
5. GPU: model, vendor, driver version, actual VRAM via nvidia-smi or vendor tool (do NOT trust Win32_VideoController.AdapterRAM because it caps at 4095 MB on GPUs above 4 GB), idle temp/util/power/clocks/P-state, display resolutions and refresh rates (flag if a high-Hz monitor is stuck at 60 Hz!), active GPU-using processes, HAGS/Game Mode/GameDVR status, and Instant Replay / Overlay state (e.g. NVIDIA ShareSettings.json/NVSPCAPS, AMD ReLive).
6. Startup & services: enabled Run keys, startup folders, heavy background services (databases like Oracle/SQL/Postgres/Docker, leftover OEM bloat), and vendor control tools (Legion Toolkit, Armoury Crate, Vantage, Dragon Center, etc.) that might conflict or override settings.
7. Health: SSD models, TRIM status (fsutil), free space on C:/D:, Event Log errors over the last 30 days (WHEA, Thermal, Kernel-Power, nvlddmkm/amdkmdag, disk 153, Ntfs 7 mapped to physical disk numbers so we don't blame an internal SSD for an external USB drive), and driver install log status (setupapi.dev.log).
8. C: leftover scan: sizes of GPU installer caches (e.g. NVIDIA ota-artifacts, C:\AMD), DXCache, CrashDumps, Windows Update Download, temp folders, npm-cache, pip cache.

Phase 2: Propose a plan and ask me
Present what you actually found, separate real issues from "already optimal," and ask me:
- Confirmation on the hardware branch (e.g. "Intel laptop, eligible for ThrottleStop" vs "AMD desktop, BIOS Curve Optimizer only").
- Which heavy services or startup apps to disable or set to Manual.
- Whether I want to disable overlays/Instant Replay.
- If using ThrottleStop: a screenshot of the FIVR window (to verify whether it says Locked, whether Core and Cache both apply in the top-right hardware table, and whether Voltage says Default).
- Roughly when thermal paste/pads were last replaced and fans cleaned.
- Whether I want to test a GPU overclock after thermals are under control (only if I have a discrete GPU).

Phase 3: Apply approved changes safely
After I confirm:
- Stop/re-type only approved services and startup entries.
- Apply ONLY CPU tuning steps supported by Phase 0:
  * Eligible Intel + ThrottleStop:
    - If ThrottleStop is already installed and ThrottleStop.ini shows any stale/VBS-era values (0.3799 V, weird 0x93 bytes, reduced IccMax, or CPU Cache stuck at +0.0000): ALWAYS back up ThrottleStop.ini first (SHA256-verify backup), exit ThrottleStop cleanly, DELETE ThrottleStop.ini, ask the user to reboot, and re-apply offsets fresh in FIVR (with "OK - Save voltages immediately."). Do NOT skip the backup before deleting.
    - Allow scheduled task on battery (laptop), create Logs folder, and mirror clean Core/Cache offsets across all 4 profiles if verified stable. Never hand-edit while ThrottleStop is open.
  * ThrottleStop thermal options (ask me which fits my goal before applying):
    - Balanced / cool daily use: keep full undervolt (if unlocked) + TPL Power Limits (e.g. PL1 = 35-42 W, PL2 = 50-55 W on a 45 W TDP chip; scale to my CPU's rated TDP) + Speed Shift EPP (0-32 AC gaming, 84-128 balanced, 180-200 battery).
    - Aggressive thermal drop (if still hitting >90°C): lower 4-core/all-core Turbo Ratio by 2-3 bins (e.g. 40 -> 37 or 38) and enable MMIO Lock / Sync MMIO in TPL if the OEM EC fights limits.
    - Quiet / battery profile: lower PL1 (e.g. 20-28 W) and higher EPP (160-200).
    - Safety notes: do NOT disable BD PROCHOT unless diagnosing a confirmed stuck sensor, do NOT push PROCHOT offset higher than stock, and keep Log File on only while testing.
  * Locked Intel: skip FIVR voltage edits and stick to TPL (PL1/PL2), Turbo Ratio caps (if unlocked), and OEM power modes.
  * AMD: guide BIOS PBO/Curve Optimizer or OEM modes; do NOT touch ThrottleStop/XTU.
- Enable Game Mode and HAGS (if appropriate), disable GameDVR background capture if unused, and disable Fast Startup (HiberbootEnabled = 0) if uptime is high.
- Disable Instant Replay / Overlay flags and tell me if any vendor app requires a UI toggle to stop respawning helper processes.
- Clean only the caches I approved.
- Note any BIOS/firmware limits honestly instead of guessing.

Phase 4: Benchmark & GPU OC guidance (if requested and dGPU is present)
- For CPU:
  * Intel with ThrottleStop: guide a TS Bench run (960M) and check peak temp, core-to-core spread, wattage, and headroom below PROCHOT.
  * AMD / no ThrottleStop: guide a free CPU load check (e.g. Cinebench R23/2024 or OCCT) alongside HWiNFO64 sensors.
- For GPU (discrete GPUs only):
  * NVIDIA: if vendor software doesn't expose OC on my model, offer to install MSI Afterburner via winget and Unigine Superposition 1.1.
  * AMD Radeon: guide tuning inside AMD Adrenalin (Performance -> Tuning) or MSI Afterburner, plus Unigine Superposition 1.1.
  * Walk me through one stock baseline run (e.g. 1080p Medium), then small stepped OC runs based on actual temp headroom and power limits (desktop GPUs behave differently from power-limited laptop GPUs). Compare score, min/avg/max FPS, and max GPU temp in a table after each run. Stop when gains flatten, score drops (memory error correction), or artifacts appear.
- Tell me which 2-3 real games to run for final stability testing before enabling startup profiles.

Phase 5: Final verification
After I restart the PC, re-check uptime, free RAM, GPU idle state/VRAM, active CPU tuning tool/profiles, stopped services, Windows gaming flags, and boot errors. Give me a compact before/after table and save a short summary with backup locations so I can undo anything later.
```

## Tips for getting better results

- **Upload screenshots when asked.** ThrottleStop's `FIVR` top-right table is the only reliable proof that an undervolt is actually accepted by the CPU. Don't trust the sliders alone.
- **Give honest answers about apps you need.** If you run local databases (`Oracle`, `SQL Server`, `Docker`) only occasionally, switching them to `Manual` keeps them intact while freeing gigabytes of RAM at boot.
- **Say if you used PTM7950 or recently repasted.** It helps the assistant distinguish a software/config bug from dried thermal paste.
- **Test in real games before checking "Apply at startup."** A benchmark can pass while a bursty DX12 game still crashes at the exact same offset.
