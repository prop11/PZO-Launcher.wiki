# Zomdroid (Android) Support & Installation Guide

This guide covers installing and running **Project Zomboid Optimiser (PZO)** on Android devices using **[Zomdroid](https://github.com/udarmolota/zomdroid)**, the open-source Linux translation launcher for Project Zomboid (Build 42 & Build 41).

---

## What is Zomdroid?

**Zomdroid** is an unofficial community launcher that allows you to play the PC version of *Project Zomboid* on 64-bit Android smartphones and tablets. 

Unlike traditional emulators (such as Winlator or Mobox) which emulate the Windows API and DirectX, Zomdroid utilizes lightweight Linux containerization and `box64` translation to run the **native Linux PC build** of Project Zomboid directly on Android hardware.

> [!IMPORTANT]
> **Prerequisites for Zomdroid**:
> 1. You must own a legitimate copy of *Project Zomboid* on Steam or GOG. Zomdroid does not provide game files and does not condone piracy.
> 2. You need the **Linux PC version** of the game files (downloaded via Steam on PC or via `DepotDownloader` in Termux).
> 3. Android 11+ with a 64-bit ARM processor (ARM64 / AArch64). Snapdragon devices with Adreno GPUs (using Turnip drivers) provide the smoothest performance.

---

## Why PZO is Critical for Zomdroid & Mobile Play

Mobile devices face severe constraints that desktop PCs do not: **thermal throttling**, **battery drain**, and aggressive **Android Low Memory Killer (LMK)** daemons. 

Stock Project Zomboid generates heavy memory churn, unoptimized full-screen fog fillrate math, and linear line-of-sight loops that can cause mobile phones to overheat and drop to single-digit framerates. PZO directly tackles these bottlenecks:

1. **Single-Pass Quarter-Resolution Fog (`FogQuarterBufferGovernor`)**:
   * Stock draws weather fog across 50–100+ separate draw calls across the screen buffer.
   * PZO batches fog into a single GPU draw call at 25% fragment fill rate with bilinear filtering, cutting **75% of GPU fragment math**. This drastically reduces mobile GPU heat and power consumption.
2. **Immediate Chunk Streamer Dispatch (`StreamerWake`)**:
   * Unparks the chunk loading streamer immediately, reducing mobile stutter when exploring the map or driving.
3. **$O(1)$ Line-of-Sight Visibility Caching (`PlayerLosOptimizer`)**:
   * Replaces expensive $O(N)$ linear scans with thread-local hash lookups during zombie encounters.
4. **Blood Decal & Audio Concurrency Capping (Lua Mod)**:
   * Limits cumulative blood decals and limits overlapping zombie audio voices, preventing mobile audio DSP buffer underruns (crackling) and VRAM exhaustion.
5. **Low-Latency Garbage Collection Tuning**:
   * Reduces stop-the-world GC pauses on mobile CPU cores.

---

## Architectural Compatibility Breakdown

PZO is engineered to run seamlessly across PC, server, and translated mobile environments:

| PZO Component | Zomdroid Compatibility | Behavior on Mobile |
|---|---|---|
| **PZO Steam Workshop Mod** (Item 3787481250) | **100% Native** | Executes inside the game's internal Kahlua Lua VM without translation overhead. Controls blood decals, corpse sweeps, and audio throttling. |
| **PZO Java Engine** (`PZOptimEngine.jar`) | **100% Native** | Runs directly on the OpenJDK runtime inside the Zomdroid Linux environment. Powers fog optimization, LOS caching, and chunk streaming. |
| **Native SIMD Library** (`libpzo_native64.so`) | **Graceful Fallback** | Compiled for x86_64. If `box64` or your mobile SoC does not support desktop AVX2 instructions, PZO's **hardware safety guard** catches this and automatically falls back to pure Java processing without crashing. |
| **Persistent VBOs** | **Automatic Fallback** | If the mobile GPU driver (Turnip/Zink) does not expose desktop OpenGL 4.4 `GL_ARB_buffer_storage`, PZO dynamically reverts to standard streaming vertex buffers. |

---

## Installation Methods

You can install PZO either **before packaging your game ZIP** (recommended for new setups) or **into an existing Zomdroid instance**.

---

### Method 1: Pre-Packaging (Recommended for New Setups)

When preparing your Project Zomboid Linux game files on your PC or in Termux before importing into Zomdroid:

#### Step 1: Download PZO Binaries
From the [PZO Releases](https://github.com/prop11/PZO-Launcher/releases) page, download:
* `PZOptimEngine.jar`
* `libpzo_native64.so`

#### Step 2: Stage Files into the Game Directory
In your Linux game directory (where `ProjectZomboid64.json` and `projectzomboid.jar` reside):
1. Place **`PZOptimEngine.jar`** into the game root.
2. Place **`libpzo_native64.so`** into the root, as well as `linux64/` and `natives/` (create folders if missing).

#### Step 3: Configure `ProjectZomboid64.json`
Open `ProjectZomboid64.json` in a text editor:

1. Keep `"mainClass": "zombie/gameStates/MainScreenState"`.
2. Ensure `"PZOptimEngine.jar"` and `"."` are in `"classpath"`.
3. Add `"-javaagent:PZOptimEngine.jar"` to `"vmArgs"`.
4. **Tune `-Xmx` for Mobile RAM**:
   * **6 GB RAM Devices**: Set `-Xmx2560m` and `-Xms1536m`
   * **8 GB RAM Devices**: Set `-Xmx3584m` and `-Xms2048m`
   * **12 GB+ RAM Devices**: Set `-Xmx5120m` and `-Xms2048m`

> [!WARNING]
> Never set `-Xmx` equal to your total phone RAM! Mobile operating systems share RAM between the Linux environment, Android OS, and the Adreno GPU. Setting `-Xmx` too high will cause Android's Low Memory Killer (LMK) to terminate Zomdroid during world loading.

#### Example `ProjectZomboid64.json` for Zomdroid:
```json
{
  "mainClass": "zombie/gameStates/MainScreenState",
  "classpath": [
    "PZOptimEngine.jar",
    ".",
    "java/.",
    "java/projectzomboid.jar"
  ],
  "vmArgs": [
    "-javaagent:PZOptimEngine.jar",
    "-Djava.library.path=linux64/:natives/:.",
    "-Xmx3584m",
    "-Xms2048m",
    "-XX:+UseG1GC",
    "-XX:+PerfDisableSharedMem",
    "-XX:InitiatingHeapOccupancyPercent=45",
    "-XX:G1ReservePercent=15",
    "-XX:+AlwaysPreTouch",
    "-XX:+UnlockExperimentalVMOptions",
    "-XX:+UseSuperWord",
    "-XX:MaxInlineLevel=15",
    "-XX:InlineSmallCode=2500",
    "-Djava.awt.headless=true",
    "-Dzomboid.steam=1"
  ]
}
```

#### Step 4: Add the Workshop Lua Mod
Copy the [PZO Steam Workshop Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3787481250) (Folder `3787481250` or `Contents/mods/Project-Zomboid-Optimiser`) into your game's `mods/` directory.

#### Step 5: Zip and Import
Select all files **inside** the game directory (not the enclosing folder) and pack them into a `.zip` archive. Open Zomdroid, create a new instance, and select your ZIP file.

---

### Method 2: Installing into an Existing Zomdroid Instance

If you already have a working Zomdroid instance on your phone:

1. Open a mobile file manager with access to app storage (e.g., **ZArchiver**, **MT Manager**, or **Solid Explorer**).
2. Locate your Zomdroid instance storage directory. Depending on the Zomdroid build, this is typically located in:
   * `/storage/emulated/0/Android/data/com.zomdroid/files/instances/<InstanceName>/`
   * or `/sdcard/Zomdroid/instances/<InstanceName>/`
3. Copy **`PZOptimEngine.jar`** and **`libpzo_native64.so`** into that instance directory.
4. Open `ProjectZomboid64.json` using a built-in text editor and insert `"-javaagent:PZOptimEngine.jar"` into `"vmArgs"` and adjust `-Xmx` as shown above.
5. Create the file `Zomboid/Lua/pzo_status.json` containing:
   ```json
   {"optimized":true,"ram_gb":4,"g1gc":true,"pretouch":true,"version":"0.9.9.5"}
   ```

---

## Recommended Zomdroid Settings for Optimal Performance

To achieve stable 40–60 FPS on mobile:

### 1. Zomdroid App Settings
* **Graphics Driver / Renderer**:
  * **Snapdragon (Adreno)**: Select **Turnip** (Vulkan) for the highest compatibility and framerates.
  * **MediaTek / Exynos (Mali)**: Select **GL4ES** or **ANGLE** depending on your SoC generation.
* **Internal Resolution**:
  * Set rendering resolution to **720p (1280x720)** or **1080p (1920x1080)**.
  * *Tip*: Avoid running at your phone's native 1440p/4K resolution; 720p on a 6-inch phone display looks sharp while dramatically reducing thermal load.

### 2. In-Game Project Zomboid Display Options
* **Texture Quality**: Medium (saves critical mobile VRAM).
* **Dynamic Puddle Quality**: None or Low.
* **Lighting Quality**: Low or Medium.
* **Zoom Levels**: Uncheck 200% and 250% zoom to reduce offscreen tile generation.

### 3. PZO In-Game Control Center (F10)
* In Zomdroid, open the virtual keyboard or use an on-screen button mapped to **F10** to access the PZO Control Center:
  * **Quarter-Res Fog**: Keep **Enabled** (reduces fragment shader math by 75%).
  * **Blood Decal Limiter**: Set to **Low (500)** to prevent memory buildup during combat.
  * **Corpse Audio Limiter**: Keep **Enabled** to stop FMOD sound glitches.

---

## Troubleshooting Mobile & Zomdroid Issues

### 1. Game Force-Closes During World Loading (OOM / Signal 9)
* **Cause**: Android Low Memory Killer terminated the app because the JVM heap plus native memory exceeded the device's available RAM.
* **Fix**: Lower `-Xmx` in `ProjectZomboid64.json` (e.g. from `-Xmx4096m` down to `-Xmx3072m` or `-Xmx2560m`). Close background applications before launching.

### 2. Black Screen on Launch
* **Cause**: Incompatible graphics renderer selected in Zomdroid settings.
* **Fix**: Switch graphics drivers in the Zomdroid instance configuration (e.g. switch between Turnip, GL4ES, and VirGL/Zink).

### 3. Missing F10 Key for Control Center
* **Fix**: Use Zomdroid's on-screen controls customizer to add a virtual key mapped to `KEY_F10` (or plug in a Bluetooth keyboard / controller).

### 4. PZO Engine Status Shows "Inactive"
* **Checks**:
  1. Verify `PZOptimEngine.jar` is in the same directory as `ProjectZomboid64.json`.
  2. Confirm `"-javaagent:PZOptimEngine.jar"` is present in `"vmArgs"`.
  3. Ensure `Zomboid/Lua/pzo_status.json` exists in your user profile directory.

### 5. Characters and Zombies Appear Solid Red
* **Cause**: Desktop shaders using `#version 330` with `layout (location = ...) in` fail to compile or link on mobile GL4ES / OpenGLES 2.0 when paired with `#version 110` fragment shaders, causing a shader fallback where `vertColour` evaluates to pure red `(1.0, 0.0, 0.0)`.
* **Fix**: Use the dedicated **`zomdroid`** branch of PZO. The `zomdroid` branch converts all character, zombie, and clothing mask shaders (`basicEffect`, `basicEffect_static`, `bodyMask`, `dirtMask`, `overlayMask`) to strict GLSL 1.20 with standard `attribute` and `varying` syntax and sets clean unit vertex colors.

### 6. Vehicles Missing Textures or Rendering Pitch Black
* **Cause**: Stock desktop vehicle shaders (`vehicle.frag`, `vehicle_multiuv.frag`) declare 10 texture samplers (including reflection cubemaps). Mobile OpenGLES 2.0 and GL4ES have a hardware limit of `GL_MAX_TEXTURE_IMAGE_UNITS = 8` (units 0–7). Texture units 8 and 9 fail to bind on mobile GPUs, causing vehicle body textures to drop completely.
* **Fix**: Use the **`zomdroid`** branch of PZO. The `zomdroid` branch replaces vehicle shaders with the optimized 8-sampler non-reflection pipeline, ensuring vehicles render with full textures, paint colors, blood, rust, and damage overlays without exceeding mobile texture unit limits.

---

## Community & Resources

* **Zomdroid Official GitHub**: [udarmolota/zomdroid](https://github.com/udarmolota/zomdroid)
* **Zomdroid Community Subreddit**: [r/zomdroid](https://www.reddit.com/r/zomdroid/)
* **PZO Steam Workshop Mod**: [Project Zomboid Optimiser (Item 3787481250)](https://steamcommunity.com/sharedfiles/filedetails/?id=3787481250)
* **PZO GitHub Releases**: [prop11/PZO-Launcher](https://github.com/prop11/PZO-Launcher/releases)
