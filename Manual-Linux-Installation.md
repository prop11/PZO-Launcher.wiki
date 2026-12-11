# Manual Linux Installation Guide

This guide shows how to install **Project Zomboid Optimiser (PZO)** by hand on **Linux** (Ubuntu, Debian, Arch, Fedora, openSUSE, Gentoo), **Steam Deck (SteamOS)**, **Flatpak Steam**, and **headless Linux dedicated servers / containers**. It sets up the same files PZO Setup would.

Most players should use **PZO Setup**: run `pzo_optimizer.sh` from `PZO_Optimizer_macOS_Linux.zip` (Python 3.9 or newer; add `--cli` for the terminal version). It finds the game, picks memory and collector settings for your PC, backs up your files, detects Proton, and can repair or uninstall later. See [[Client Installation]]. Use this guide if you'd rather do it yourself, or for a custom layout.

> [!NOTE]
> On Windows, or on Linux when Steam runs the **Windows** version of the game under Proton, follow [[Manual Windows Installation|Manual-Windows-Installation]] instead. See [Part 2](#part-2-steam-deck-and-proton).

---

## What You Need

From the [PZO Releases](https://github.com/prop11/PZO-Launcher/releases) page (or inside `PZO_Optimizer_macOS_Linux.zip`):

1. **`PZOptimEngine.jar`**: the client engine.
2. **`libpzo_native64.so`**: the Linux native library. On Linux it is what loads `PZOptimEngine.jar` into the game, so a manual install needs it. It stays at version **1.9.7** on purpose (the binary hasn't changed since), so always take it from the [V1.9.7 release](https://github.com/prop11/PZO-Launcher/releases/tag/V1.9.7) or the current zip. Its SHA-256 is `f5333959f6843e3294d3328dc7b638ae074f56ef125ad4f8793da86c6743aa67`.
3. **`PZOServerEngine.jar`** *(servers only)*.
4. **Steam Workshop mod** *(recommended)*: subscribe to [Project Zomboid Optimiser](https://steamcommunity.com/sharedfiles/filedetails/?id=3787481250) and enable it for the PZO options menu and in-game status.

You can check the native library with:
```bash
sha256sum libpzo_native64.so
```

---

## Finding Your Game Folder

The folder you want is the one that holds `ProjectZomboid64.json` and `projectzomboid.jar`.

| Setup | Typical path |
|---|---|
| **Steam (native Linux)** | `~/.local/share/Steam/steamapps/common/ProjectZomboid/` |
| **Other Steam paths** | `~/.steam/steam/steamapps/common/ProjectZomboid/` or `~/.steam/root/steamapps/common/ProjectZomboid/` |
| **Flatpak Steam** | `~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/ProjectZomboid/` |
| **Steam Deck (internal)** | `/home/deck/.local/share/Steam/steamapps/common/ProjectZomboid/` |
| **Steam Deck (microSD)** | `/run/media/mmcblk0p1/steamapps/common/ProjectZomboid/` (or `/run/media/deck/<card>/...`) |
| **Other Steam library** | `/<mount-point>/steamapps/common/ProjectZomboid/` |
| **Dedicated server** | `/opt/pzserver/`, `/home/steam/pzserver/`, or `/home/container/` (Pterodactyl) |

> [!NOTE]
> On Build 42 the game files usually sit in a nested `projectzomboid` folder (`ProjectZomboid/projectzomboid/`). Use whichever folder directly contains `ProjectZomboid64.json`.

Save the path in a variable to make the commands below easier:
```bash
export PZ_DIR="$HOME/.local/share/Steam/steamapps/common/ProjectZomboid/projectzomboid"
# Flatpak:    export PZ_DIR="$HOME/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/ProjectZomboid/projectzomboid"
# Steam Deck: export PZ_DIR="/home/deck/.local/share/Steam/steamapps/common/ProjectZomboid/projectzomboid"
ls "$PZ_DIR/ProjectZomboid64.json"
```

---

## Part 1: Desktop Client

### Step 1: Back up your launcher file
```bash
cd "$PZ_DIR"
cp ProjectZomboid64.json ProjectZomboid64.json.bak
```

### Step 2: Copy the engine and native library
```bash
cp /path/to/PZOptimEngine.jar "$PZ_DIR/"
mkdir -p "$PZ_DIR/linux64" "$PZ_DIR/natives"
for d in "$PZ_DIR" "$PZ_DIR/linux64" "$PZ_DIR/natives"; do
  cp /path/to/libpzo_native64.so "$d/"
done
```

### Step 3: Edit `ProjectZomboid64.json`

```bash
nano "$PZ_DIR/ProjectZomboid64.json"
```

Change these parts and leave the rest of the file as it is.

#### 1. `mainClass`
```json
"mainClass": "com/pzoptimizer/PZOEntrypoint",
```
PZO runs its startup checks first, then hands over to the game's own main class.

#### 2. `classpath`
Add `"PZOptimEngine.jar"` straight after `"."` (add `"."` first if it isn't there). Keep the other entries:
```json
"classpath": [
  ".",
  "PZOptimEngine.jar",
  "projectzomboid.jar"
],
```
If you use ZombieBuddy, put `"ZombieBuddy.jar"` after `"PZOptimEngine.jar"`.

#### 3. `vmArgs`
Make sure these are in the `vmArgs` list:

| Argument | Why |
|---|---|
| `-agentlib:pzo_native64` | Loads `libpzo_native64.so`, which attaches `PZOptimEngine.jar`. Required on Linux. |
| `-Djava.library.path=linux64/:natives/:.` | Linux uses `:` between folders. Never point it at `win64/`. |
| `--add-exports=java.base/jdk.internal.misc=ALL-UNNAMED` | Used by the game and PZO. |
| `--enable-native-access=ALL-UNNAMED` | Build 42 (Java 25). |
| `-Dzomboid.steam=1` and `-Dzomboid.znetlog=1` | Stock game flags, keep them. |
| One collector, e.g. `-XX:+UseG1GC` | Exactly one. Remove any other `-XX:+Use...GC`, including inside a `"linux"` block. |
| `-Xms` / `-Xmx` | Memory, see below. |

You no longer need `-javaagent:PZOptimEngine.jar` on Linux: the native library loads the engine. If an older install left one in, remove it so the engine doesn't load twice.

#### 4. Memory and collector

These are the values PZO Setup picks:

| Installed RAM | `-Xmx` | `-Xms` |
|---|---|---|
| 5 GB or less | `-Xmx4096m` (or about half your RAM if you have under 6 GB) | `-Xms1024m` |
| 6-12 GB | `-Xmx6144m` | `-Xms1024m` |
| 13-20 GB (Steam Deck: 16 GB) | `-Xmx8192m` | `-Xms1024m` |
| More than 20 GB | `-Xmx16384m` | `-Xms1024m` |

* **Collector:** `-XX:+UseG1GC` suits every PC. On Build 42 (Java 25) with 16 GB or more and more than 4 CPU threads, Setup uses Generational Shenandoah instead: `-XX:+UseShenandoahGC` and `-XX:ShenandoahGCMode=generational`.
* **With G1**, Setup also adds `-XX:InitiatingHeapOccupancyPercent=45` and `-XX:G1ReservePercent=15`.
* **On PCs with more than 4 CPU threads and 8 GB or more of RAM**, Setup also adds `-XX:+AlwaysPreTouch` and `-XX:+UseNUMA`. Leave them out on smaller machines.

> [!WARNING]
> Never give `-Xmx` all of your RAM. The game also uses memory outside the Java heap (textures, audio, networking). Leave 2-4 GB for the system.

#### Complete example (Build 42, 16 GB RAM, G1)
```json
{
  "mainClass": "com/pzoptimizer/PZOEntrypoint",
  "classpath": [
    ".",
    "PZOptimEngine.jar",
    "projectzomboid.jar"
  ],
  "vmArgs": [
    "-Djava.awt.headless=true",
    "-XX:+UseG1GC",
    "-XX:-CreateCoredumpOnCrash",
    "-XX:-OmitStackTraceInFastThrow",
    "-XX:+PerfDisableSharedMem",
    "-XX:+UnlockExperimentalVMOptions",
    "-XX:+UseSuperWord",
    "-XX:MaxInlineLevel=15",
    "-XX:InlineSmallCode=2500",
    "-Xms1024m",
    "-Xmx8192m",
    "-Dzomboid.steam=1",
    "-Dzomboid.znetlog=1",
    "-XX:+AlwaysPreTouch",
    "-XX:+UseNUMA",
    "-XX:InitiatingHeapOccupancyPercent=45",
    "-XX:G1ReservePercent=15",
    "-agentlib:pzo_native64",
    "--add-exports=java.base/jdk.internal.misc=ALL-UNNAMED",
    "--enable-native-access=ALL-UNNAMED",
    "-Djava.library.path=linux64/:natives/:."
  ]
}
```

Check the file is still valid JSON before you launch:
```bash
python3 -m json.tool "$PZ_DIR/ProjectZomboid64.json" > /dev/null && echo OK
```

### Step 4 (optional): Keep your collector

On startup PZO can change the collector to the one it recommends for your PC. To keep the one you set, add `"preserve_gc": true` to `~/Zomboid/Lua/pzo_config.json` (create the file if it doesn't exist):
```bash
mkdir -p "$HOME/Zomboid/Lua"
[ -f "$HOME/Zomboid/Lua/pzo_config.json" ] || echo '{ "preserve_gc": true }' > "$HOME/Zomboid/Lua/pzo_config.json"
```
If the file already exists, add the key by hand rather than overwriting it. PZO Setup does this for you.

You don't need to create `pzo_status.json` any more: the engine writes it on every launch.

### Step 5: Launch

Start the game from Steam as normal. You don't need Steam launch options for PZO.

After each launch PZO checks `ProjectZomboid64.json` and fixes what it needs to (for example a Windows-style library path, or a class path pin left by another mod). Your own arguments are kept. When a mod manager starts the game itself, PZO leaves the file alone.

---

## Part 2: Steam Deck and Proton

### Native Linux (default, recommended)
Steam runs the native Linux version unless you forced a compatibility tool. Follow Part 1 in **Desktop Mode** (Power menu > Switch to Desktop), then go back to Gaming Mode and launch from Steam.

### Proton (Windows version)
If you forced Proton under **Properties > Compatibility**, the game folder holds `ProjectZomboid64.exe` and `win64/`, and the game runs as Windows. PZO Setup detects this on its own. For a manual install:

1. Follow [[Manual Windows Installation|Manual-Windows-Installation]] for the json: `mainClass` `com/pzoptimizer/PZOEntrypoint`, `-XX:+EnableDynamicAgentLoading`, and `-Djava.library.path=win64/;natives/;.` (Windows uses `;`).
2. Copy only `PZOptimEngine.jar`. **No native library at all**: not `libpzo_native64.so`, not `pzo_native64.dll`, and no `-agentlib:pzo_native64` or `-javaagent:` argument. The Windows engine loads itself.
3. The `Zomboid` folder lives inside the Proton prefix:
   ```
   ~/.local/share/Steam/steamapps/compatdata/108600/pfx/drive_c/users/steamuser/Zomboid/
   ```
   That is where `Lua/pzo_config.json` and `Lua/pzo_engine.log` are.

---

## Part 3: Headless Linux Dedicated Server

### Step 1: Copy `PZOServerEngine.jar`
Copy it into the server folder (the one holding `ProjectZomboid64.json`):
```bash
cp /path/to/PZOServerEngine.jar /opt/pzserver/
```

### Step 2: Edit the server's `ProjectZomboid64.json`

> [!CAUTION]
> **Don't change `"mainClass"` on a Linux dedicated server.** Keep `"mainClass": "zombie/network/GameServer"`. The Linux server launcher checks for that exact value; if it changes, the launcher treats the process as a desktop client, `SteamAPI_Init()` fails and the server stops. Load PZO with `"-javaagent:PZOServerEngine.jar"` in `"vmArgs"` instead.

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
    "-Xmx6G",
    "-Dzomboid.server=1",
    "-Dzomboid.steam=1",
    "-Dzomboid.znetlog=1",
    "-Djava.library.path=linux64/",
    "-Djava.security.egd=file:/dev/urandom",
    "-XX:+UseG1GC",
    "-XX:-OmitStackTraceInFastThrow",
    "-XX:+UseStringDeduplication",
    "-XX:+PerfDisableSharedMem",
    "-XX:+DisableExplicitGC",
    "-XX:+ExitOnOutOfMemoryError"
  ]
}
```
Keep your server's own classpath entries if they differ. For memory sizes per server plan, hosts without a `ProjectZomboid64.json`, and more, see [[Server Installation]].

### Step 3: Steamworks
1. Make sure `steam_appid.txt` exists in the server folder:
   ```bash
   echo "108600" > steam_appid.txt
   ```
2. Put `steamclient.so` where Steam expects it, if it isn't there yet:
   ```bash
   mkdir -p "$HOME/.steam/sdk64"
   cp -f linux64/steamclient.so "$HOME/.steam/sdk64/steamclient.so" 2>/dev/null || true
   ```

---

## Part 4: File Permissions

The copied files should belong to your normal user, not `root`:
```bash
chmod 644 "$PZ_DIR/PZOptimEngine.jar" "$PZ_DIR/ProjectZomboid64.json"
chmod 755 "$PZ_DIR/libpzo_native64.so" "$PZ_DIR/linux64/libpzo_native64.so" "$PZ_DIR/natives/libpzo_native64.so" 2>/dev/null || true

# If you ran any of the commands with sudo:
sudo chown -R "$USER:$USER" "$PZ_DIR" "$HOME/Zomboid"
```

---

## Checking It Works

Start the game and wait for the main menu, then look at the logs:

* Engine log: `~/Zomboid/Lua/pzo_engine.log`
* Game log: `~/Zomboid/console.txt`
* Server telemetry: `~/Zomboid/Lua/pzo_server_telemetry.json`

(With `-cachedir=...` the `Zomboid` folder is wherever that points; under Proton it is in the prefix, see Part 2.)

The game log should show the native library attaching the engine:
```text
[PZONative] JVMTI Agent_OnLoad: PZOptimEngine.jar successfully attached as instrumentation agent!
```
and `pzo_engine.log` should start with:
```text
Project Zomboid Build 42 - Config & Engine Optimizer (PZO)
```

With the Workshop mod enabled, the PZO status shows on the main menu and the PZO options open in game.

---

## Common Linux Problems

### `SteamAPI_Init() failed` on a dedicated server
`"mainClass"` was changed away from `"zombie/network/GameServer"`. Put it back and load `PZOServerEngine.jar` with `"-javaagent:PZOServerEngine.jar"`.

### `Could not find or load main class com.pzoptimizer.PZOEntrypoint`
`PZOptimEngine.jar` is missing from the game folder or from `classpath`, or another mod pinned `-Djava.class.path=` to `projectzomboid.jar` only (PZOptPreloader does this). Add the jar to the pin or remove the pin.

### `Could not find agent library pzo_native64`
`libpzo_native64.so` isn't in any folder on `-Djava.library.path`. Copy it to `$PZ_DIR`, `$PZ_DIR/linux64/` and `$PZ_DIR/natives/`, and check the path is `linux64/:natives/:.`.

### Game starts but PZO does nothing
The `-agentlib:pzo_native64` argument is missing, so nothing loads the engine. Add it to `vmArgs`.

### `Multiple garbage collectors selected`
There is more than one `-XX:+Use...GC` (check platform blocks and Steam launch options). Keep exactly one.

### `Could not reserve enough space for object heap`
`-Xmx` is bigger than your free RAM. Lower it (e.g. `-Xmx8192m` to `-Xmx6144m`).

### ZombieBuddy
PZO works next to ZombieBuddy. Keep both agents and both jars:
```json
"classpath": [".", "PZOptimEngine.jar", "ZombieBuddy.jar", "projectzomboid.jar"],
```
```json
"-agentlib:zbNative",
"-agentlib:pzo_native64",
```
If `libzbNative.so` is missing, remove `-agentlib:zbNative`, or the game won't start.

More fixes: [[Troubleshooting and FAQ|Troubleshooting-and-FAQ]].

---

## Uninstalling

1. Restore your backup:
   ```bash
   cp -f "$PZ_DIR/ProjectZomboid64.json.bak" "$PZ_DIR/ProjectZomboid64.json"
   ```
2. Delete the PZO files:
   ```bash
   rm -f "$PZ_DIR/PZOptimEngine.jar" "$PZ_DIR/PZOServerEngine.jar"
   rm -f "$PZ_DIR/libpzo_native64.so" "$PZ_DIR/linux64/libpzo_native64.so" "$PZ_DIR/natives/libpzo_native64.so"
   rm -f "$HOME/Zomboid/Lua"/pzo_*
   ```
3. Or in Steam: right-click **Project Zomboid** > **Properties** > **Installed Files** > **Verify integrity of game files**, then delete the files from step 2.

If you installed with PZO Setup before, run `./pzo_optimizer.sh` again and choose **Uninstall**: it restores from its own backups.
