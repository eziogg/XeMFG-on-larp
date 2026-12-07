# XeMFG-on-larp (6X Frame Generation Setup)

Pre-configured **OptiScaler + MFG-Unlocker + Intel XeMFG** drop-in pack to unlock **6X Frame Generation** (5 AI frames per 1 real frame) on NVIDIA RTX 20/30-series GPUs (tested on **RTX 3080 10GB**) inside **LARP**.

> **Why this is needed:** `larp.exe` calls NVIDIA's driver (`_nvngx.dll`) directly instead of Streamline, which rejects DLSS-G on non-40/50 series GPUs (`0xbad00001`). **OptiScaler (`dxgi.dll`)** intercepts the D3D12 swapchain and feeds depth + motion vectors into **Intel XeMFG (`libxess_fg.dll`)**, while **MFG-Unlocker (`winmm.dll`)** handles 6X multi-frame injection and pacing.

---

## Option 1: Quick Install (Recommended)

> **Important:** Do **not** download individual files from the repo file list—`libxess.dll` (~75 MB) exceeds GitHub's 25 MB web upload cap (see `libxess.dll.txt`). Always download the complete `.zip` from **[Releases](https://github.com/eziogg/XeMFG-on-larp/releases)**.

1. Back up your existing `larp\bin\` folder first.
2. Download the latest `.zip` from **[Releases](https://github.com/eziogg/XeMFG-on-larp/releases)**.
3. Extract all contents directly into **`larp\bin\`** (right next to `larp.exe`, **not** the root `larp\` folder).
4. Delete or move any duplicate standalone `MFGUnlocker.dll` if you previously installed one (running both `winmm.dll` and `MFGUnlocker.dll` causes multi-second stutters).
5. Apply the **Required LARP & In-Game Settings** below and launch via `series-s.cmd`.

---

## Expected Directory Layout (`larp\`)

```text
larp\
├── options.ini
├── series-s.cmd
├── data\
│   └── 7952987A\
│       └── settings.ini
└── bin\                            <-- Extract the pack HERE (next to larp.exe)
    ├── larp.exe
    ├── launch.ps1
    ├── dxgi.dll                    (OptiScaler)
    ├── OptiScaler.ini              (Pre-configured: 6X XeFG + depth/MV copies)
    ├── libxell.dll                 (Intel XeLL)
    ├── libxess.dll                 (Intel XeSS - included in Release .zip)
    ├── libxess_fg.dll              (Intel XeSS Frame Generation / XeMFG)
    ├── winmm.dll                   (MFG-Unlocker v1.7.3)
    ├── RTXMFG-Universal.json       (Pre-configured: 6X fixed, uncapped)
    ├── RTX40MFG-UI.ini
    ├── RTX40MFG-UI-layout.ini
    └── RTXMFG-XeSS\                (Required by MFG-Unlocker standalone mode)
        ├── libxell.dll
        └── libxess_fg.dll
```

---

## Required LARP & In-Game Settings

### 1. `larp\options.ini`
```ini
frame_rate = 0
resolution = default
stream_budget = 2500
licenses = all
```
* **`frame_rate = 0`** (or leave uncapped): Runs with no artificial FPS cap.
* **`stream_budget = 2500`**: **Mandatory on 8–10 GB VRAM cards** (prevents texture pools from spilling into system RAM and causing stutters/crashes).

### 2. `larp\data\7952987A\settings.ini` (under `[picture]`)
```ini
upscaler = dlss
upscaler_mode = quality
upscaler_sharpening = off
frame_generation = off
reflex = boost
motion_blur = off
```
* Keep **`frame_generation = off`** in-game so internal FG doesn't conflict with OptiScaler + XeMFG.
* Keep **`reflex = boost`** to minimize 6X frame-generation input latency.

### 3. `larp\bin\launch.ps1`
Make sure these environment variables are present before `larp.exe` starts:
```powershell
$env:LARP_MFG_UNLOCKER = '1'
$env:LARP_SUBRENDER_WORKERS = '6'
```
*(If using an older LARP build prior to v1.2.3 `#1858`, keep your broken tiled-shadow skips in `LARP_SKIP_PIPELINES`. On LARP v1.2.3+, native shadows work without skipping).*

---

## Option 2: DIY Setup From Official Releases

If you prefer setting everything up from official upstream repositories instead of downloading this pack:

1. **OptiScaler Nightly** ([optiscaler/OptiScaler-nightly](https://github.com/optiscaler/OptiScaler-nightly/releases)):
   * Extract `dxgi.dll`, `libxell.dll`, `libxess.dll`, and `libxess_fg.dll` into `larp\bin\`.
   * Also copy `libxess_fg.dll` and `libxell.dll` into `larp\bin\RTXMFG-XeSS\`.
2. **MFG-Unlocker v1.7.3** ([dashdogy/MFG-Unlocker](https://github.com/dashdogy/MFG-Unlocker/releases)):
   * Extract `MFGUnlocker.dll`, rename it to **`winmm.dll`**, and place it in `larp\bin\`.
3. **`larp\bin\OptiScaler.ini`** — set these key options:
   ```ini
   InterpolationCount = 5

   ; CRITICAL for larp.exe: copies depth/MVs before heap aliasing overwrites them
   MakeDepthCopy = true
   MakeMVCopy = true

   DontUseFakenvapiForXeLLOnNvidia = true
   ManualInputPolling = true
   FfxDx12Path = auto
   NvngxFeaturePath = auto

   [Menu]
   Scale = 0.85
   ```
4. **`larp\bin\RTXMFG-Universal.json`** — create with (no FPS cap):
   ```json
   {
       "followGame": false,
       "mode": "fixed",
       "multiplier": 6,
       "dynamicTargetFrameRate": 0,
       "dlssgPreset": 0,
       "dlssgDefaults": 1,
       "vsyncMode": 0,
       "reflexFrameLimitFps": 0,
       "generatedOnlyDebug": false,
       "intervalLogging": true,
       "version": 13,
       "xemfgStandalone": 1,
       "xemfgFrames": 6,
       "xemfgDynamic": 0,
       "xemfgTargetFps": 0,
       "xemfgRounding": 1,
       "xemfgAllow1x": 1,
       "xemfgTargetAsCap": 0,
       "latencyPacing": 1,
       "optiScalerUi": "rtxmfg"
   }
   ```

---

## Launch, Controls & Troubleshooting

* **How to Launch:** Run **`series-s.cmd`** (Series S profile is recommended on 8–10 GB GPUs; Series X exceeds 10 GB VRAM).
* **In-Game Menus:**
  * **`Insert`**: Opens the **OptiScaler** overlay (confirm XeFG / `libxess_fg.dll` is active with 5 interpolated frames).
  * **`Backspace`**: Opens the **MFG-Unlocker** overlay.
* **OBS Recording Tip:** Use **Display Capture**, **NOT Game Capture**. Game Capture hooks before XeMFG injects the 5 AI frames, so recordings will look like raw ~20–28 FPS even while your screen outputs 150+ FPS.

---

## Credits
* **[OptiScaler](https://github.com/optiscaler/OptiScaler)** (`GPL-3.0`)
* **[MFG-Unlocker](https://github.com/dashdogy/MFG-Unlocker)** (`MIT`)
* **[Intel XeSS / XeMFG](https://github.com/intel/xess)**
