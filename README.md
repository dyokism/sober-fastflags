<h1 align="center">Roblox FastFlags guide for Sober</h1>
<p align="center">Working, allowlisted FastFlags and configuration tips for Sober on Linux.</p>

## Contents

- [Quick start](#quick-start)
- [What are FastFlags?](#what-are-fastflags)
- [Built-in Sober options vs. FastFlags](#built-in-sober-options-vs-fastflags)
- [Ready-to-use presets](#ready-to-use-presets)
  - [Low-end / VRAM crash fix](#low-end--vram-crash-fix)
  - [Balanced / mid-range](#balanced--mid-range)
  - [Maximum graphics fidelity](#maximum-graphics-fidelity)
- [Allowlisted FastFlags for Sober](#allowlisted-fastflags-for-sober)
  - [Rendering and performance](#rendering-and-performance)
  - [Textures and VRAM](#textures-and-vram)
  - [UI and motion](#ui-and-motion)
  - [Windows-only flags (ignored or irrelevant on Sober)](#windows-only-flags-ignored-or-irrelevant-on-sober)
- [Uncapping your framerate](#uncapping-your-framerate)
- [Tips and extras](#tips-and-extras)
- [Troubleshooting](#troubleshooting)
- [Safety and anti-cheat](#safety-and-anti-cheat)
- [Removed and blocked flags](#removed-and-blocked-flags)
- [Sources](#sources)

## Quick start

[Sober](https://sober.vinegarhq.org/) runs the Roblox Android app natively on Linux via Flatpak (`org.vinegarhq.Sober`). It uses Vulkan by default, with OpenGL available as a fallback.

For general settings, use Sober's built-in menu: right-click Sober in your app launcher and pick **Settings**, or run `flatpak run org.vinegarhq.Sober config` in a terminal.

FastFlags themselves live in:

```text
~/.var/app/org.vinegarhq.Sober/config/sober/config.json
```

To apply a preset:

1. Close Sober completely.
2. Open `config.json` in a text editor and paste the `"fflags"` block (or merge the options you want into your existing file).
3. Save and launch Sober.

> [!WARNING]
> Invalid JSON in `config.json` will stop Sober from launching. If that happens, delete `config.json` and Sober will generate a clean default file on the next launch.

## What are FastFlags?

FastFlags (FFlags) are internal Roblox engine variables. Since September 29, 2025, Roblox has locked the Player client to an 18-flag allowlist. Everything else is silently ignored.

## Built-in Sober options vs. FastFlags

Before adding FastFlags, check whether Sober's own `config.json` options already cover what you want. Sober's maintainers recommend preferring built-in settings over `fflags` whenever possible:

- `graphics_optimization_mode`: `"balanced"` (default), `"quality"` (desktop-like visuals), or `"performance"` (lower LOD and texture quality for better FPS without manual FFlags).
- `use_opengl`: `false` by default. Set to `true` (or toggle **Force Legacy Rendering** in Settings) if Vulkan crashes or glitches on your GPU.
- `enable_gamemode`: `true` by default. Uses Linux GameMode for better frame pacing.
- `enable_hidpi`: `false` by default. Enable this on 4K or high-DPI laptop screens if the UI looks tiny.
- `close_on_leave`: `true` by default. Closes Sober automatically when you leave an experience.

## Ready-to-use presets

Paste any preset below into `~/.var/app/org.vinegarhq.Sober/config/sober/config.json` (or merge the `"fflags"` section into your existing config).

### Low-end / VRAM crash fix

Use this on GPUs with 4 GB VRAM or less, integrated graphics, or systems hitting `RBXCRASH: OutOfMemory` crashes.

```json
{
  "enable_hidpi": false,
  "fflags": {
    "DFFlagTextureQualityOverrideEnabled": true,
    "DFIntTextureQualityOverride": 1,
    "DFIntCSGLevelOfDetailSwitchingDistance": 100,
    "DFIntCSGLevelOfDetailSwitchingDistanceL12": 75,
    "DFIntCSGLevelOfDetailSwitchingDistanceL23": 100,
    "DFIntCSGLevelOfDetailSwitchingDistanceL34": 150,
    "FIntFRMMaxGrassDistance": 0,
    "FIntGrassMovementReducedMotionFactor": 0
  }
}
```

### Balanced / mid-range

This fits 4-6 GB VRAM cards (GTX 1650, RX 580 class). It keeps textures crisp without blowing past VRAM limits and turns on light 2x MSAA.

```json
{
  "enable_hidpi": false,
  "fflags": {
    "DFFlagTextureQualityOverrideEnabled": true,
    "DFIntTextureQualityOverride": 2,
    "DFIntCSGLevelOfDetailSwitchingDistance": 400,
    "DFIntCSGLevelOfDetailSwitchingDistanceL12": 200,
    "DFIntCSGLevelOfDetailSwitchingDistanceL23": 350,
    "DFIntCSGLevelOfDetailSwitchingDistanceL34": 500,
    "FIntDebugForceMSAASamples": 2,
    "FIntFRMMaxGrassDistance": 200,
    "FIntGrassMovementReducedMotionFactor": 50
  }
}
```

### Maximum graphics fidelity

Use this on systems with 8 GB+ VRAM. It pushes textures, geometry detail, MSAA, and render quality to the top of what the allowlist supports.

```json
{
  "enable_hidpi": true,
  "fflags": {
    "DFFlagTextureQualityOverrideEnabled": true,
    "DFIntTextureQualityOverride": 3,
    "DFIntCSGLevelOfDetailSwitchingDistance": 1000,
    "DFIntCSGLevelOfDetailSwitchingDistanceL34": 1000,
    "FIntDebugForceMSAASamples": 4,
    "DFIntDebugFRMQualityLevelOverride": 21
  }
}
```

> [!TIP]
> You can mix flags between presets. If your GPU has plenty of VRAM but your CPU struggles with dense maps, keep `DFIntTextureQualityOverride` at `3` and use the lower CSG LOD distances from the Balanced preset.

## Allowlisted FastFlags for Sober

These are the 18 flags currently permitted in Roblox's allowlist, grouped by how they behave on Sober.

### Rendering and performance

| Flag name | Type | Accepted values | What it does |
| :--- | :--- | :--- | :--- |
| `DFIntCSGLevelOfDetailSwitchingDistance` | int | `0` - `1000` | Master distance (in studs) where CSG models switch to simpler geometry. Lower = higher FPS. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL12` | int | `0` - `1000` | CSG detail switching distance at graphics quality 1-2. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL23` | int | `0` - `1000` | CSG detail switching distance at graphics quality 2-3. |
| `DFIntCSGLevelOfDetailSwitchingDistanceL34` | int | `0` - `1000` | CSG detail switching distance at graphics quality 3-4. |
| `DFIntDebugFRMQualityLevelOverride` | int | `0` - `21` | Locks graphics quality and render distance to a fixed level (`0` disables it). Disables the in-game slider. |
| `FIntDebugForceMSAASamples` | int | `1`, `2`, `4` | Forces MSAA anti-aliasing samples for smoother edges at a GPU cost. |
| `FIntFRMMaxGrassDistance` | int | `0` - `1000` | Maximum render distance for terrain grass. Set to `0` to disable grass. |
| `FIntFRMMinGrassDistance` | int | `0` - `1000` | Minimum distance where terrain grass starts rendering. |
| `DFFlagDebugPauseVoxelizer` | bool | `true` / `false` | Turns off voxel lighting updates. |
| `FFlagDebugSkyGray` | bool | `true` / `false` | Replaces the skybox with flat gray and removes stars. |
| `FFlagDebugGraphicsPreferVulkan` | bool | `true` / `false` | Prefers Vulkan for rendering (Sober already defaults to Vulkan). |
| `FFlagDebugGraphicsPreferOpenGL` | bool | `true` / `false` | Prefers OpenGL for rendering. Using `"use_opengl": true` in `config.json` is preferred. |

### Textures and VRAM

| Flag name | Type | Accepted values | What it does |
| :--- | :--- | :--- | :--- |
| `DFFlagTextureQualityOverrideEnabled` | bool | `true` / `false` | Lets `DFIntTextureQualityOverride` control texture resolution. |
| `DFIntTextureQualityOverride` | int | `0` - `3` | Sets texture quality (`0` = lowest, `3` = max). |

> [!WARNING]
> Setting `DFIntTextureQualityOverride` to `3` on GPUs with 4 GB VRAM or less often causes an instant `RBXCRASH: OutOfMemory` crash on Linux, especially on proprietary NVIDIA drivers. Use `2` or `1` for stability.

### UI and motion

| Flag name | Type | Accepted values | What it does |
| :--- | :--- | :--- | :--- |
| `FIntGrassMovementReducedMotionFactor` | int | `0` - `100` | Controls how much terrain grass sways (`0` stops grass movement completely). Sober's docs mistakenly list `bool` (`true`/`false`), but the engine parses this `FInt` as an integer. |

### Windows-only flags (ignored or irrelevant on Sober)

These three flags are on Roblox's global allowlist, but they don't apply to Sober's Android-on-Linux runtime:

- `FFlagHandleAltEnterFullscreenManually`
- `DFFlagDisableDPIScale`
- `FFlagDebugGraphicsPreferD3D11`

## Uncapping your framerate

`DFIntTaskSchedulerTargetFps` was removed from the allowlist. Change your FPS cap in Roblox's XML settings file instead:

1. Launch any experience in Sober once so the file exists, then close Sober completely.
2. Open `~/.var/app/org.vinegarhq.Sober/data/sober/appData/GlobalBasicSettings_13.xml`.
3. Find `<int name="FramerateCap">60</int>`.
4. Change `60` to your target framerate (`144`, `240`, etc.) or a high value like `999` to effectively uncap it. Don't set `0`; it can break Roblox's renderer or fall back to 60 FPS.
5. Save the file and relaunch Sober.

> [!NOTE]
> Always close Sober before editing `GlobalBasicSettings_13.xml`, because the client overwrites it on exit.

## Tips and extras

<details>
<summary><strong>Custom textures and cursors (asset_overlay)</strong></summary>

You can replace game assets like mouse cursors by placing files inside:

```text
~/.var/app/org.vinegarhq.Sober/data/sober/asset_overlay
```

Mirror the folder layout from `packages/*/com.roblox.client/base.apk/assets`. For custom mouse cursors:

```text
~/.var/app/org.vinegarhq.Sober/data/sober/asset_overlay
└── content
    └── textures
        └── Cursors
            └── KeyboardMouse
                ├── ArrowCursor.png
                ├── ArrowFarCursor.png
                └── IBeamCursor.png
```

Delete the files inside `asset_overlay` and restart Sober to revert.

</details>

<details>
<summary><strong>Fullscreen (F11)</strong></summary>

The in-game fullscreen toggle doesn't work on Android builds. Press `F11` to toggle fullscreen in Sober; it remembers your preference across launches.

</details>

<details>
<summary><strong>Newer Mesa drivers (AMD / Intel GPUs)</strong></summary>

If you're on a brand-new AMD or Intel GPU and Flathub's stable Mesa runtime lags behind, Vinegar's docs cover installing `org.freedesktop.Platform.GL.mesa-git` from `flathub-beta`. Keep in mind it's an unstable testing branch and doesn't apply to proprietary NVIDIA drivers. See the [Sober Tips & Tricks page](https://vinegarhq.org/Sober/Configuration/TipsAndTricks.html) for the exact commands.

</details>

## Troubleshooting

- **`RBXCRASH: OutOfMemory` crashes:** Sober runs Roblox's Android binary inside Flatpak, which expects mobile shared memory. On desktop Linux GPUs with 4 GB VRAM or less, max textures can exhaust VRAM immediately. Set `DFIntTextureQualityOverride` to `2` or `1` (with `DFFlagTextureQualityOverrideEnabled: true`), or set `"use_opengl": true` in `config.json`.
- **Sober won't start after editing `config.json`:** You likely have a JSON syntax error (like a trailing comma). Delete `~/.var/app/org.vinegarhq.Sober/config/sober/config.json` and launch Sober again to regenerate a clean config.
- **Sober refuses to launch ("already running"):** Kill any lingering background process with `flatpak kill org.vinegarhq.Sober`.
- **In-game graphics slider is stuck:** Remove `DFIntDebugFRMQualityLevelOverride` from your `fflags` block, or set it to `0`.
- **Checking logs:** Run `flatpak run org.vinegarhq.Sober` in a terminal or inspect `~/.var/app/org.vinegarhq.Sober/data/sober/sober_logs/`.

## Safety and anti-cheat

Using allowlisted FastFlags in `config.json` is safe. Trying to bypass the allowlist is not: Hyperion (Byfron) flags that as exploiting and can ban your account.

Leave `IxpSettings.json` alone (editing or marking cache files read-only trips anti-tamper checks), and stay away from memory editors or bypass tools.

## Removed and blocked flags

These flags show up in older guides, but Roblox removed them from the allowlist and Sober ignores them:

| Flag | Why it's deprecated |
| :--- | :--- |
| `DFIntTaskSchedulerTargetFps` | Removed. Edit `GlobalBasicSettings_13.xml` instead. |
| `FFlagTaskSchedulerLimitTargetFpsTo2402` | Removed from the allowlist. |
| `DFIntConnectionMTUSize` | Network tuning flags are blocked. |
| `FFlagDebugDisableTelemetryEphemeralCounter` | Telemetry flags are blocked. |
| `FFlagAdServiceEnabled` | Ad service toggling is blocked. |
| `FFlagMovePrerender` | Threading flags are blocked. |
| `DFIntDebugDynamicRenderKiloPixels` | Render resolution scaling is blocked. |

## Sources

Verified against live client data and official documentation as of December 2026:

- [Roblox DevForum: Allowlist for local client configuration via Fast Flags](https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569)
- [VinegarHQ Sober Configuration Reference](https://vinegarhq.org/Sober/Configuration/index.html)
- [VinegarHQ Sober Tips & Tricks](https://vinegarhq.org/Sober/Configuration/TipsAndTricks.html)
- [MaximumADHD Roblox-FFlag-Tracker](https://github.com/MaximumADHD/Roblox-FFlag-Tracker)
