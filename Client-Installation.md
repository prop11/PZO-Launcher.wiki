# Client Installation Guide

This guide covers installing and checking the **Project Zomboid Optimiser (PZO)** client engine (`PZOptimEngine.jar`) on Windows, Linux, Steam Deck and macOS.

---

## Prerequisites

1. **Project Zomboid**: Build 42 (Stable) or Build 41 (Legacy).
2. **Steam Workshop mod** (recommended): subscribe to [Project Zomboid Optimiser](https://steamcommunity.com/sharedfiles/filedetails/?id=3787481250) and enable it for the PZO options menu and main menu status.

---

## Option 1: PZO Setup (recommended)

PZO Setup finds your game, picks memory and collector settings for your PC, backs up your files, checks the new launch settings against the game's own Java before saving them, and can update, repair or uninstall later.

### Windows
1. Download **`PZO-Setup.zip`** from the [Releases](https://github.com/prop11/PZO-Launcher/releases) page.
2. Right-click the zip and choose **Properties**. If you see **Unblock**, tick it and click **OK**. Do this **before** extracting: with Smart App Control on, Windows otherwise blocks `install.bat` without saying why.
3. Right-click the zip and choose **Extract All**. Open the extracted folder and double-click **`install.bat`** (it may show as **install**).
4. Select your game, keep the suggested settings, choose **Review changes**, then **Install PZO**. Setup tells you how to start the game when it finishes.
5. Launch Project Zomboid from Steam as normal.

**Advanced options** let you pick an earlier release, change how the game starts (normal start, an alternative `ProjectZomboid64.bat`, or both), or adjust memory and collector. Run Setup again to update, repair the launch settings, or uninstall. If Java reports multiple garbage collectors, choose **Repair**.

> Windows has no `pzo_native64.dll` any more. The engine loads itself, so there is nothing else to copy. Prefer to set it up by hand? See [[Manual Windows Installation|Manual-Windows-Installation]].

---

### Linux Desktop & Steam Deck
Setup needs **Python 3.9 or newer**. It opens a desktop window when Tk is available; add `--cli` to use the terminal.

1. Download **`PZO_Optimizer_macOS_Linux.zip`** from the [Releases](https://github.com/prop11/PZO-Launcher/releases) page and extract it anywhere (it doesn't have to be in the game folder).
   * **Steam Deck**: switch to **Desktop Mode** first (Power menu > Switch to Desktop).
2. Open a terminal in the extracted folder and run:
   ```bash
   chmod +x pzo_optimizer.sh && ./pzo_optimizer.sh
   ```
3. Pick your game and install. Setup backs up `ProjectZomboid64.json`, copies `PZOptimEngine.jar` and `libpzo_native64.so`, and sets the launch options. If Steam runs the Windows version under Proton, it detects that and sets up the Windows way instead.
4. On Steam Deck, go back to **Gaming Mode**. Launch Project Zomboid from Steam.

> **Prefer manual setup?** See [[Manual Linux Installation|Manual-Linux-Installation]] (Flatpak Steam, Proton, custom layouts and servers).

---

### macOS
1. Download **`PZO_Optimizer_macOS_Linux.zip`** and extract it.
2. Double-click **`pzo_optimizer.command`** (or run `bash pzo_optimizer.sh` in Terminal). If macOS refuses to open it, right-click it and choose **Open**. Python 3.9 or newer is needed.
3. Launch Project Zomboid from Steam.

---

### Android (Zomdroid)
See **[[Zomdroid Support & Installation Guide|Zomdroid-Support-and-Installation]]** for instance setup, mobile memory (`-Xmx`), box64 and Turnip driver advice.

---

## Option 2: Manual Installation

Both platforms now start the game through PZO's own entry point (`"mainClass": "com/pzoptimizer/PZOEntrypoint"`) with `PZOptimEngine.jar` on the class path. What loads the engine differs:

| Platform | Files | How the engine loads |
|---|---|---|
| **Windows** (and Proton) | `PZOptimEngine.jar` only | Loads itself; needs `-XX:+EnableDynamicAgentLoading`. No DLL, no `-javaagent`. |
| **Linux** (native) | `PZOptimEngine.jar` + `libpzo_native64.so` (1.9.7) | `-agentlib:pzo_native64` |

Step-by-step guides:
* **[[Manual Windows Installation|Manual-Windows-Installation]]**
* **[[Manual Linux Installation|Manual-Linux-Installation]]**

---

## Checking It Works

* **Engine log:** open `Zomboid/Lua/pzo_engine.log` (in your user folder, or under the `-cachedir` you play with). It should start with `Project Zomboid Build 42 - Config & Engine Optimizer (PZO)`.
* **Main menu:** with the Workshop mod enabled, the PZO status shows on the main menu.
* **In game:** the PZO options open from the Workshop mod.

---

## Uninstalling

* **Installed with Setup:** run Setup again and choose **Uninstall**. It restores your launch settings from its backups.
* **By hand:** restore `ProjectZomboid64.json.bak` (or use Steam: right-click **Project Zomboid** > **Properties** > **Installed Files** > **Verify integrity of game files**), then delete `PZOptimEngine.jar` and, on Linux, `libpzo_native64.so` from the game, `linux64/` and `natives/` folders.
