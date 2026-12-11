# Manual Windows Installation Guide

This guide shows how to install **Project Zomboid Optimiser (PZO)** on **Windows 10/11** by hand, without PZO Setup. It sets up the same files PZO Setup would.

Most players should use **PZO Setup** (`PZO-Setup.zip`, see [[Client Installation]]). It picks memory and collector settings for your PC, backs up your files, checks the launch settings against the game's own Java before it saves them, and can repair or uninstall later. Use this guide only if you want to do it yourself or Setup can't run on your PC.

> [!IMPORTANT]
> **There is no `pzo_native64.dll` on Windows any more.** Since PZO 2.1 the Windows engine makes its OS calls from Java and loads itself. If an old guide tells you to copy `pzo_native64.dll` or add `-agentlib:pzo_native64` or `-javaagent:PZOptimEngine.jar`, skip that step. On Windows those arguments stop the game from starting.

---

## What You Need

From the [PZO Releases](https://github.com/prop11/PZO-Launcher/releases) page:

1. **`PZOptimEngine.jar`**: the engine. This is the only file a manual Windows install needs.
2. **Steam Workshop mod** *(recommended)*: subscribe to [Project Zomboid Optimiser](https://steamcommunity.com/sharedfiles/filedetails/?id=3787481250) and enable it for the PZO options menu and in-game status.

---

## Step 1: Find Your Game Folder

The game folder is the one that holds `ProjectZomboid64.exe`, `projectzomboid.jar` and `ProjectZomboid64.json`. The usual path is:

```
C:\Program Files (x86)\Steam\steamapps\common\ProjectZomboid\
```

If your game is in another Steam library, right-click **Project Zomboid** in Steam > **Manage** > **Browse local files**.

---

## Step 2: Back Up `ProjectZomboid64.json`

Copy `ProjectZomboid64.json` and name the copy `ProjectZomboid64.json.bak`. Keep it: it is the quickest way back to stock.

---

## Step 3: Copy the Engine

Put **`PZOptimEngine.jar`** in the game folder, next to `projectzomboid.jar`.

If Windows marked the download as coming from the internet, right-click the jar > **Properties**, tick **Unblock** if you see it, and click **OK**.

---

## Step 4: Edit `ProjectZomboid64.json`

Open `ProjectZomboid64.json` in Notepad or VS Code. Change these parts and leave the rest of the file alone.

### 1. `mainClass`
```json
"mainClass": "com/pzoptimizer/PZOEntrypoint",
```
PZO starts first, loads itself, then hands over to the game's own main class.

### 2. `classpath`
Add `"PZOptimEngine.jar"` straight after `"."`:
```json
"classpath": [
  ".",
  "PZOptimEngine.jar",
  "projectzomboid.jar"
],
```
If you use ZombieBuddy, put `"ZombieBuddy.jar"` after `"PZOptimEngine.jar"`.

### 3. `vmArgs`
Make sure these are in the `vmArgs` list:

| Argument | Why |
|---|---|
| `-XX:+EnableDynamicAgentLoading` | Lets PZO load itself without a Java warning. Required. |
| `-Djava.library.path=win64/;natives/;.` | Where the game's own native libraries are. |
| `--enable-native-access=ALL-UNNAMED` | Lets PZO make its Windows calls from Java. |
| `--add-exports=java.base/jdk.internal.misc=ALL-UNNAMED` | Used by the game and PZO. |
| `-Dzomboid.steam=1` and `-Dzomboid.znetlog=1` | Stock game flags, keep them. |
| One collector, e.g. `-XX:+UseG1GC` | See the warning below. |
| `-Xms` / `-Xmx` | Memory, see the table below. |

Do **not** add `-javaagent:...` or `-agentlib:pzo_native64`.

### 4. Remove the collector from the `"windows"` block

The stock file has a `"windows"` section at the bottom that picks a collector per Windows version:
```json
"windows": {
  "6.1": { "vmArgs": ["-XX:+UseG1GC"] },
  "10.0.17134": { "vmArgs": ["-XX:+UseZGC"] }
}
```
The game launcher adds these to the main `vmArgs`. If you also set a collector in `vmArgs`, Java sees two and refuses to start ("Multiple garbage collectors selected"). Put your one collector in the main `vmArgs` and remove the whole `"windows"` section (or every `-XX:+Use...GC` inside it).

### 5. Memory and collector

These are the values PZO Setup picks:

| Installed RAM | `-Xmx` | `-Xms` |
|---|---|---|
| 5 GB or less | `-Xmx4096m` (or about half your RAM if you have under 6 GB) | `-Xms1024m` |
| 6-12 GB | `-Xmx6144m` | `-Xms1024m` |
| 13-20 GB | `-Xmx8192m` | `-Xms1024m` |
| More than 20 GB | `-Xmx16384m` | `-Xms1024m` |

* **Collector:** `-XX:+UseG1GC` suits every PC. On Build 42 (Java 25) with 16 GB or more, Setup uses Generational Shenandoah instead: `-XX:+UseShenandoahGC` and `-XX:ShenandoahGCMode=generational`.
* **With G1**, Setup also adds `-XX:InitiatingHeapOccupancyPercent=45` and `-XX:G1ReservePercent=15`.
* **On PCs with more than 4 CPU threads and 8 GB or more of RAM**, Setup also adds `-XX:+AlwaysPreTouch` and `-XX:+UseNUMA`. Leave them out on smaller PCs.

### Complete example (Build 42, 16 GB RAM, G1)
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
    "-XX:+EnableDynamicAgentLoading",
    "--enable-native-access=ALL-UNNAMED",
    "--add-exports=java.base/jdk.internal.misc=ALL-UNNAMED",
    "-Djava.library.path=win64/;natives/;."
  ]
}
```

Save the file. JSON is strict: every entry but the last in a list needs a comma, and every value needs double quotes.

---

## Step 5 (optional): Keep Your Collector

On startup PZO can change the collector to the one it recommends for your PC. To keep the one you set, create or edit `C:\Users\<you>\Zomboid\Lua\pzo_config.json` and add:
```json
{ "preserve_gc": true }
```
If the file already exists, add `"preserve_gc": true` to it instead of replacing it. PZO Setup does this for you.

---

## Step 6: Launch

Start Project Zomboid from Steam as normal. You don't need Steam launch options for PZO.

After each launch PZO checks `ProjectZomboid64.json` and fixes what it needs to (for example, a class path pin left by another mod). Your own arguments are kept. When a mod manager starts the game itself, PZO leaves the file alone.

---

## Checking It Works

Open `C:\Users\<you>\Zomboid\Lua\pzo_engine.log` after the game reaches the main menu. You should see:
```text
Project Zomboid Build 42 - Config & Engine Optimizer (PZO)
[PZO Agent] Loaded through the JRE's instrument.dll from PZOEntrypoint (... ms, no native bridge)
```
If you play with `-cachedir=...`, the `Zomboid` folder is wherever that points.

With the Workshop mod enabled, the PZO status shows on the main menu and the PZO options open in game.

---

## Common Problems

| What you see | Cause and fix |
|---|---|
| Game closes at once, "Could not find agent library instrument" | `-javaagent:` or `-agentlib:` for PZO is in the json. Remove it. Windows PZO loads itself. |
| "Multiple garbage collectors selected" | A second collector is in the `"windows"` block or in Steam launch options. Keep exactly one. |
| "Could not find or load main class com.pzoptimizer.PZOEntrypoint" | `PZOptimEngine.jar` is missing from the game folder or from `classpath`, or another mod pinned `-Djava.class.path=` to `projectzomboid.jar` only (PZOptPreloader does this). Add the jar to the pin or remove the pin. |
| "Could not reserve enough space for object heap" | `-Xmx` is bigger than your free RAM. Lower it. |
| Game won't start after editing | The JSON is broken (missing comma or quote). Restore `ProjectZomboid64.json.bak` and edit again. |

More fixes: [[Troubleshooting and FAQ|Troubleshooting-and-FAQ]].

---

## Uninstalling

1. Copy `ProjectZomboid64.json.bak` back over `ProjectZomboid64.json`.
2. Delete `PZOptimEngine.jar` from the game folder.
3. Optional: delete the `pzo_*` files in `C:\Users\<you>\Zomboid\Lua\`.

Or in Steam: right-click **Project Zomboid** > **Properties** > **Installed Files** > **Verify integrity of game files** to get the stock `ProjectZomboid64.json` back, then delete `PZOptimEngine.jar`.

If you installed with PZO Setup before, run Setup again and choose **Uninstall** instead: it restores from its own backups in `Installer_Backups\`.
