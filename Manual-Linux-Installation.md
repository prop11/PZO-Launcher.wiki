# Manual Linux Installation Guide

This guide provides a comprehensive, step-by-step manual installation procedure for **Project Zomboid Optimiser (PZO)** on **Linux distributions** (Ubuntu, Debian, Arch, Fedora, openSUSE, Gentoo), **Steam Deck (SteamOS)**, **Flatpak Steam**, and **Headless Linux Dedicated Servers / Containers**.

If you prefer not to run the automated shell script (`pzo_optimizer.sh`), or are configuring a headless environment or custom directory layout, follow the manual steps below.

---

## Prerequisites & Required Files

Before starting, acquire the PZO release files from the [PZO Releases](https://github.com/prop11/PZO-Launcher/releases) page:

1. **Client Engine**: `PZOptimEngine.jar` (or download `PZO_Optimizer_macOS_Linux.zip` which contains all client binaries).
2. **Native Linux Acceleration Companion**: `libpzo_native64.so` (AVX2 SIMD math, high-precision timer governor, and native thread scheduler).
3. **Dedicated Server Engine** *(Servers only)*: `PZOServerEngine.jar`.
4. **Steam Workshop Mod** *(Optional, Recommended)*: Subscribe to [Project Zomboid Optimiser on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3787481250) to enable the in-game **F10 Control Center**, **F9 HUD**, and main menu status telemetry.

---

## Locating Your Project Zomboid Directory

The game root folder is the directory containing `ProjectZomboid64.json` and `projectzomboid.jar`. Depending on your environment, locate your path:

| Platform / Setup | Typical Path |
|---|---|
| **Standard Steam (Native Linux)** | `~/.local/share/Steam/steamapps/common/ProjectZomboid/` |
| **Alternative Steam Path** | `~/.steam/steam/steamapps/common/ProjectZomboid/` or `~/.steam/root/steamapps/common/ProjectZomboid/` |
| **Flatpak Steam** | `~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/ProjectZomboid/` |
| **Steam Deck (Internal SSD)** | `/home/deck/.local/share/Steam/steamapps/common/ProjectZomboid/` |
| **Steam Deck (MicroSD Card)** | `/run/media/mmcblk0p1/steamapps/common/ProjectZomboid/` |
| **Custom Steam Library Drive** | `/<mount-point>/steamapps/common/ProjectZomboid/` |
| **Dedicated Server (Standard / Docker)** | `/opt/pzserver/`, `/home/steam/pzserver/`, or `/home/container/` (Pterodactyl) |

> [!NOTE]
> On certain Linux depots and game versions, game files may reside inside a nested `projectzomboid` subfolder (e.g. `ProjectZomboid/projectzomboid/`). The target directory is whichever folder directly contains `ProjectZomboid64.json`.

Assign your game directory to a variable for ease of use in terminal commands:
```bash
# Example for standard Steam:
export PZ_DIR="$HOME/.local/share/Steam/steamapps/common/ProjectZomboid"

# Example for Flatpak Steam:
# export PZ_DIR="$HOME/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/ProjectZomboid"

# Example for Steam Deck:
# export PZ_DIR="/home/deck/.local/share/Steam/steamapps/common/ProjectZomboid"
```

---

## Part 1: Desktop Client Manual Installation

### Step 1: Backup Your Existing Configuration
Always backup `ProjectZomboid64.json` before making modifications:
```bash
cd "$PZ_DIR"
cp ProjectZomboid64.json ProjectZomboid64.json.bak
```

---

### Step 2: Deploy Engine and Native Libraries

1. Copy **`PZOptimEngine.jar`** into your game root directory:
   ```bash
   cp /path/to/PZOptimEngine.jar "$PZ_DIR/"
   ```

2. Copy **`libpzo_native64.so`** into the game directory as well as the native library search paths:
   ```bash
   cp /path/to/libpzo_native64.so "$PZ_DIR/"
   mkdir -p "$PZ_DIR/linux64" "$PZ_DIR/natives"
   cp /path/to/libpzo_native64.so "$PZ_DIR/linux64/"
   cp /path/to/libpzo_native64.so "$PZ_DIR/natives/"
   ```

---

### Step 3: Configure `ProjectZomboid64.json`

Open `ProjectZomboid64.json` in your favorite text editor (e.g., `nano`, `vim`, `kate`, `gedit`, or VS Code):
```bash
nano "$PZ_DIR/ProjectZomboid64.json"
```

Make the following adjustments:

#### 1. Entrypoint (`mainClass` and `classpath`)
You can configure the client entrypoint in one of two ways:
* **Option A (Recommended - JavaAgent)**: Keep `"mainClass": "zombie/gameStates/MainScreenState"` and add `"-javaagent:PZOptimEngine.jar"` to `"vmArgs"`.
* **Option B (Direct Main Entrypoint)**: Set `"mainClass": "com/pzoptimizer/PZOEntrypoint"`.

Ensure `"PZOptimEngine.jar"` and `"."` are in the `"classpath"` array:
```json
"classpath": [
  "PZOptimEngine.jar",
  ".",
  "java/.",
  "java/projectzomboid.jar"
]
```

#### 2. Native Library Path & Agent Arguments
In the `"vmArgs"` array:
* Ensure `-Djava.library.path` points to Linux library directories (do not let it point to `win64/`):
  ```json
  "-Djava.library.path=linux64/:natives/:."
  ```
* Add the native C++ acceleration agent:
  ```json
  "-agentlib:pzo_native64"
  ```
* If using the JavaAgent approach, add:
  ```json
  "-javaagent:PZOptimEngine.jar"
  ```

#### 3. RAM Allocation Guidelines (`-Xmx`)
Match `-Xmx` to your system memory capacity:

| Total System RAM | Recommended `-Xmx` | Recommended `-Xms` |
|---|---|---|
| **8 GB RAM (or Steam Deck)** | `-Xmx6144m` | `-Xms2048m` |
| **16 GB RAM** | `-Xmx8192m` | `-Xms4096m` |
| **32 GB+ RAM** | `-Xmx12288m` | `-Xms4096m` |

> [!WARNING]
> Do not assign 100% of your system RAM to `-Xmx`. Project Zomboid uses off-heap direct native memory for OpenGL textures, persistent VBOs, FMOD audio buffers, and Netty networking. Leaving 2–4 GB for the OS and off-heap allocations prevents out-of-memory kernel kills.

#### Complete Client `ProjectZomboid64.json` Example:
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
    "-agentlib:pzo_native64",
    "-Djava.library.path=linux64/:natives/:.",
    "-Xmx8192m",
    "-Xms4096m",
    "-XX:+UseG1GC",
    "-XX:+PerfDisableSharedMem",
    "-XX:InitiatingHeapOccupancyPercent=45",
    "-XX:G1ReservePercent=15",
    "-XX:+AlwaysPreTouch",
    "-XX:+UnlockExperimentalVMOptions",
    "-XX:+UseSuperWord",
    "-XX:MaxInlineLevel=15",
    "-XX:InlineSmallCode=2500",
    "-XX:+UseNUMA",
    "--enable-native-access=ALL-UNNAMED",
    "--add-exports=java.base/jdk.internal.misc=ALL-UNNAMED",
    "-Djava.awt.headless=true",
    "-Dzomboid.steam=1"
  ]
}
```

---

### Step 4: Create the Lua Status Bridge File

PZO's in-game UI and main menu indicator check `~/Zomboid/Lua/pzo_status.json` to verify engine activation and pass configuration parameters to Lua scripts.

Run the following command to generate this file:
```bash
mkdir -p "$HOME/Zomboid/Lua"
cat << 'EOF' > "$HOME/Zomboid/Lua/pzo_status.json"
{"optimized":true,"ram_gb":8,"g1gc":true,"pretouch":true,"version":"0.9.9.5"}
EOF
```
*(Adjust `"ram_gb": 8` to match the integer GB you allocated in `-Xmx`)*.

---

## Part 2: Steam Deck Specifics & Proton Mode

### Native Linux vs. Proton Compatibility Mode

By default, Steam on Linux runs the **Native Linux** version of Project Zomboid. However, if you explicitly forced Proton under **Game Properties > Compatibility > Force the use of a specific Steam Play compatibility tool**, note the following differences:

### 1. If Running Native Linux on Steam Deck (Default & Recommended)
Follow the standard Linux steps in Part 1. Your paths are:
* Game Root: `/home/deck/.local/share/Steam/steamapps/common/ProjectZomboid/`
* User Data: `/home/deck/Zomboid/Lua/pzo_status.json`
* Native Library: `libpzo_native64.so`

### 2. If Running Under Proton (Windows Compatibility Mode)
> [!TIP]
> **Automatic Proton Detection**: As of v0.9.9.5+, running `pzo_optimizer.sh` on Linux or Steam Deck automatically detects whether your installation is running the Windows depot under Proton (by checking for `ProjectZomboid64.exe` or `win64/`). It will deploy `pzo_native64.dll`, configure `win64/` paths, and sync `pzo_status.json` into your Proton prefix automatically!

If performing a manual setup under Proton:
1. Copy **`PZOptimEngine.jar`** and **`pzo_native64.dll`** into your game directory (`ProjectZomboid/` and `win64/`).
2. In `ProjectZomboid64.json`, ensure `-Djava.library.path=win64/;natives/;` is retained.
3. The Zomboid user profile lives inside the Proton prefix. Also copy `pzo_status.json` into the prefix:
   ```bash
   export PROTON_PZ="$HOME/.local/share/Steam/steamapps/compatdata/108600/pfx/drive_c/users/steamuser/Zomboid/Lua"
   mkdir -p "$PROTON_PZ"
   cp "$HOME/Zomboid/Lua/pzo_status.json" "$PROTON_PZ/pzo_status.json"
   ```

---

## Part 3: Headless Linux Dedicated Server Manual Installation

When setting up a dedicated server on Ubuntu Server, Debian, Arch Linux, Pterodactyl, or Docker:

### Step 1: Deploy `PZOServerEngine.jar`
Copy **`PZOServerEngine.jar`** into your dedicated server directory (the folder containing `ProjectZomboid64.json` or `projectzomboid.jar`):
```bash
cp /path/to/PZOServerEngine.jar /opt/pzserver/
```

### Step 2: Configure Dedicated Server `ProjectZomboid64.json`

> [!CRITICAL]
> **DO NOT modify `"mainClass"` on Linux Dedicated Servers!**
> Keep `"mainClass": "zombie/network/GameServer"`.
> The Linux server binary (`ProjectZomboid64` / `pzexe`) specifically checks if `mainClass` is `"zombie/network/GameServer"`. If changed, the launcher misidentifies the process as a desktop client and triggers a failing `SteamAPI_Init()` call, aborting the server immediately.
> Always load PZO via `"-javaagent:PZOServerEngine.jar"` in `"vmArgs"`.

#### Dedicated Server `ProjectZomboid64.json` Example:
```json
{
  "mainClass": "zombie/network/GameServer",
  "classpath": [
    "java/.",
    "java/projectzomboid.jar"
  ],
  "vmArgs": [
    "-javaagent:PZOServerEngine.jar",
    "-Djava.awt.headless=true",
    "-Xmx8192m",
    "-Xms4096m",
    "-Dzomboid.server=1",
    "-Dzomboid.steam=1",
    "-Dzomboid.znetlog=1",
    "-Djava.library.path=linux64/:natives/:.",
    "-Djava.security.egd=file:/dev/urandom",
    "-XX:+UseZGC",
    "-XX:-OmitStackTraceInFastThrow",
    "-XX:+UseCompactObjectHeaders",
    "-XX:+UseStringDeduplication",
    "-XX:+PerfDisableSharedMem",
    "-XX:+DisableExplicitGC",
    "-XX:+ExitOnOutOfMemoryError"
  ]
}
```

### Step 3: Steamworks & SDK Setup
Headless servers need proper Steamworks SDK library linking:
1. Ensure **`steam_appid.txt`** exists in the server directory with content `108600`:
   ```bash
   echo "108600" > steam_appid.txt
   ```
2. Symlink `steamclient.so` to the 64-bit Steam SDK path (if not already present):
   ```bash
   mkdir -p "$HOME/.steam/sdk64"
   cp -f linux64/steamclient.so "$HOME/.steam/sdk64/steamclient.so" 2>/dev/null || true
   ```

---

## Part 4: File Permissions & Ownership

Ensure that the files you copied are owned by your standard user (not `root`) and have appropriate read/execute permissions:

```bash
# For standard desktop user:
chmod 644 "$PZ_DIR/PZOptimEngine.jar"
chmod 755 "$PZ_DIR/libpzo_native64.so" "$PZ_DIR/linux64/libpzo_native64.so" 2>/dev/null || true
chmod 644 "$PZ_DIR/ProjectZomboid64.json"
chmod -R 755 "$HOME/Zomboid/Lua"

# If commands were inadvertently executed with sudo:
sudo chown -R "$USER:$USER" "$PZ_DIR" "$HOME/Zomboid"
```

---

## Verifying Your Installation

Launch Project Zomboid via Steam (or start your server daemon). Verify the engine using the following checks:

### 1. Main Menu Status Icon (Desktop)
* Check the **top-right corner** of the Project Zomboid main menu.
* Hovering over the gear icon should display: `"PZO Engine Active"`.

### 2. In-Game F10 Control Center
* Load any single-player or multiplayer game.
* Press **F10** to open the Control Center.
* **Tab 7 ([+] JVM Engine)** should display live hardware gauges, real-time GC pause latency, and multi-core thread status.

### 3. Log File Confirmation
Check your log output:
* Client log: `~/Zomboid/console.txt`
* Engine log: `~/Zomboid/Lua/pzo_engine.log`
* Server telemetry: `~/Zomboid/Lua/pzo_server_telemetry.json`

Look for the initialization banner:
```text
[PZO Agent] Build 42 JVM Instrumentation Agent Active
[PZO Agent] Bytecode Transformer registered successfully
[PZONative] Loaded libpzo_native64.so
[PZO] Project Zomboid Optimiser Initialized
```

---

## Troubleshooting Common Linux Issues

### 1. `SteamAPI_Init() failed - Steam must be running`
* **Cause**: On a dedicated server, `"mainClass"` was changed away from `"zombie/network/GameServer"`.
* **Fix**: Restore `"mainClass": "zombie/network/GameServer"` and load `PZOServerEngine.jar` using `"-javaagent:PZOServerEngine.jar"` in `"vmArgs"`.

### 2. `Could not reserve enough space for object heap`
* **Cause**: `-Xmx` was set higher than physical free RAM or system swap.
* **Fix**: Lower `-Xmx` in `ProjectZomboid64.json` (e.g. from `-Xmx16384m` to `-Xmx8192m` or `-Xmx6144m`).

### 3. `UnsatisfiedLinkError: libpzo_native64.so`
* **Cause**: The native library was not placed in a directory listed in `-Djava.library.path`.
* **Fix**: Ensure `libpzo_native64.so` is copied to `$PZ_DIR/linux64/libpzo_native64.so` and `$PZ_DIR/libpzo_native64.so`, and verify that `-Djava.library.path=linux64/:natives/:.` is included in `"vmArgs"`.

### 4. Coexistence with ZombieBuddy (`zbNative`)
* PZO fully coexists with ZombieBuddy on Linux.
* In `ProjectZomboid64.json`, you can safely keep both:
  ```json
  "-agentlib:zbNative",
  "-agentlib:pzo_native64",
  "-javaagent:PZOptimEngine.jar"
  ```

---

## Manual Uninstallation / Reverting

To completely revert to stock vanilla settings:

1. Restore your original JSON configuration:
   ```bash
   cp -f "$PZ_DIR/ProjectZomboid64.json.bak" "$PZ_DIR/ProjectZomboid64.json"
   ```
2. Delete the PZO binaries:
   ```bash
   rm -f "$PZ_DIR/PZOptimEngine.jar" "$PZ_DIR/PZOServerEngine.jar"
   rm -f "$PZ_DIR/libpzo_native64.so" "$PZ_DIR/linux64/libpzo_native64.so" "$PZ_DIR/natives/libpzo_native64.so"
   rm -f "$HOME/Zomboid/Lua"/pzo_* "$HOME/Zomboid"/pzo_*
   ```
3. Alternatively, in Steam, right-click **Project Zomboid** > **Properties** > **Installed Files** > **Verify integrity of game files**.
