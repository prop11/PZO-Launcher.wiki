# Dedicated Server Setup Without `ProjectZomboid64.json` (GTXGaming / Windows / Linux Scripts)

If you are setting up **`PZOServerEngine.jar`** on a dedicated server host (such as **GTXGaming**, **BisectHosting**, **Nitrado**, **G-Portal**, or a self-hosted **Windows / Linux Dedicated Server**) and cannot find `ProjectZomboid64.json` in your server's root directory, **this is completely normal**.

---

## Why Is `ProjectZomboid64.json` Missing?

Unlike the desktop game (`ProjectZomboid64.exe`), the **Project Zomboid Dedicated Server** (Steam AppID `380870`) often launches Java directly through startup scripts or web panel command lines rather than reading a root `ProjectZomboid64.json` file:

1. **Windows Dedicated Servers (e.g., GTXGaming, Windows Server VPS)**:
   * Windows dedicated servers do **not** use `ProjectZomboid64.exe` or `ProjectZomboid64.json`.
   * Instead, they launch `java.exe` directly via **`StartServer64.bat`** (or `StartServer64_nosteam.bat`), or via the hosting provider's **Commandline Manager**.
2. **Linux Dedicated Servers (`start-server.sh`)**:
   * On Linux dedicated server depots, `ProjectZomboid64.json` is either located inside the **`java/`** subfolder (`java/ProjectZomboid64.json`) instead of the root directory, or the server launches Java directly inside **`start-server.sh`**.

Follow the section below that matches the files you see in your server's root folder.

---

## Step 1: Upload `PZOServerEngine.jar`

Using your hosting control panel's **File Manager** or an **FTP / SFTP client** (FileZilla / WinSCP):

1. Download **`PZOServerEngine.jar`** from the [latest GitHub Release](https://github.com/prop11/PZO-Launcher/releases/latest).
2. Upload **`PZOServerEngine.jar`** directly into your **server's main root folder** (the same folder where `StartServer64.bat`, `start-server.sh`, or the `java/` folder is located).
3. *(Optional Native Companion)*:
   * **Windows Server**: Upload `pzo_native64.dll` into the root folder (and `win64/` if present).
   * **Linux Server**: Upload `libpzo_native64.so` into the root folder (and `linux64/` if present).

---

## Step 2: Hook `-javaagent:PZOServerEngine.jar` Into Your Server Startup

Choose **Option A**, **Option B**, or **Option C** depending on your hosting panel and operating system:

### Option A: Hosting Panel Commandline Manager / Custom JVM Arguments (GTXGaming, TCAdmin, Pterodactyl)

Many 3rd-party game hosts (especially **GTXGaming** and **TCAdmin**-based panels) automatically regenerate `.bat` and `.sh` files every time you click Restart, and provide a web setting for JVM arguments instead.

1. Open your server control panel and look for **Commandline Manager**, **Startup Parameters**, or **Configuration Files / Custom JVM Arguments**.
2. If your panel has a **Custom Commandline** or **Extra JVM Arguments** field, add:
   ```text
   -javaagent:PZOServerEngine.jar
   ```
3. Save/Apply the commandline in your panel and restart the server.

---

### Option B: Windows Dedicated Server (`StartServer64.bat`)

If you see **`StartServer64.bat`** (or `StartServer64_nosteam.bat`) in your server's root directory:

1. In your File Manager, right-click **`StartServer64.bat`** and click **Edit** (also edit `StartServer64_nosteam.bat` if your server runs in `-nosteam` mode).
2. Find the line that launches `".\jre64\bin\java.exe"`.
3. Add **`-javaagent:PZOServerEngine.jar`** right after `".\jre64\bin\java.exe"`:

#### Before:
```bat
".\jre64\bin\java.exe" -Djava.awt.headless=true -Dzomboid.steam=1 -Dzomboid.znetlog=1 -XX:+UseZGC -XX:-CreateCoredumpOnCrash -XX:-OmitStackTraceInFastThrow -Xms16g -Xmx16g -Djava.library.path=win64/;.; -cp %PZ_CLASSPATH% zombie.network.GameServer -statistic 0
```

#### After:
```bat
".\jre64\bin\java.exe" -javaagent:PZOServerEngine.jar -Djava.awt.headless=true -Dzomboid.steam=1 -Dzomboid.znetlog=1 -XX:+UseZGC -XX:-CreateCoredumpOnCrash -XX:-OmitStackTraceInFastThrow -Xms8g -Xmx8g -Djava.library.path=win64/;.; -cp %PZ_CLASSPATH% zombie.network.GameServer -statistic 0
```

4. Save the file and start/restart your server.

> **Note for GTXGaming Users**: If GTXGaming overwrites your `StartServer64.bat` edits when you restart the server, use **Option A (Commandline Manager)** in the GTX web panel, or check if GTX has a `StartServer64.bat` template inside their **Configuration Files** tab.

---

### Option C: Linux Dedicated Server (`start-server.sh` or `java/ProjectZomboid64.json`)

If your server is running on Linux and you see **`start-server.sh`** or a **`java/`** folder in the root directory:

#### Method 1: Check inside the `java/` subfolder
On many Linux dedicated server installations, `ProjectZomboid64.json` is located inside the **`java/`** subfolder (`java/ProjectZomboid64.json`):
1. Make sure `PZOServerEngine.jar` is uploaded to the **main server root directory** (and optionally a copy inside `java/`).
2. Open **`java/ProjectZomboid64.json`** and add `"-javaagent:PZOServerEngine.jar",` to the top of `"vmArgs"`:
   ```json
   "vmArgs": [
     "-javaagent:PZOServerEngine.jar",
     "-Djava.awt.headless=true",
   ```
3. Keep `"mainClass": "zombie/network/GameServer"` untouched.

#### Method 2: Edit `start-server.sh` directly
If your Linux server launches Java inside **`start-server.sh`**:
1. Open **`start-server.sh`** in your File Manager or text editor.
2. Locate the line towards the bottom that invokes `jre64/bin/java` (or `ProjectZomboid64`).
3. If it runs `jre64/bin/java`, insert **`-javaagent:"${INSTDIR}/PZOServerEngine.jar"`** (or `-javaagent:PZOServerEngine.jar`) right after `jre64/bin/java`:
   ```bash
   "${INSTDIR}/jre64/bin/java" -javaagent:"${INSTDIR}/PZOServerEngine.jar" -Djava.awt.headless=true ...
   ```
4. Save `start-server.sh` and restart the server.

---

## Step 3: How to Verify PZO Server Engine Is Active

After restarting your server, open your **Server Console / Live Logs** (or check `server-console.txt`). Right at the very beginning of the server boot sequence, you will see:

```text
================================================================================
[PZO Server] Project Zomboid Dedicated Server Optimizer (PZO Server Suite)
[PZO Server] Version: 1.5.1 | Java Runtime: ...
================================================================================
[PZO Server] Host Server Resources: X CPU Cores | Max JVM Heap: XXXX MB
...
[PZO Server] [SUCCESS] All server optimization pipelines armed in XXms!
================================================================================
```

You will also find two new files generated automatically by the engine:
* **`pzo_server.log`** (in your server root or `Zomboid/Lua/` folder)
* **`pzo_server_telemetry.json`** (updated every 5 seconds with live TPS, heap memory, GC pause times, and thread counts)

---

### Related Guides
* [[Dedicated Server Installation Guide|Server-Installation]] — General server guide, RAM sizing table (`-Xms` / `-Xmx`), and telemetry details.
* [[Manual Linux Installation|Manual-Linux-Installation]] — Detailed Linux CLI setup and permissions.
