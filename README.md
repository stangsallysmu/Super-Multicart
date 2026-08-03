# SUPER MULTICART ENTERTAINMENT SYSTEM

### `S M E S`  ·  SSD EDITION

**Multi-game cartridges for your Steam library.**

Plug in a SATA SSD full of Steam games and a retro console-style picker takes
over the screen showing every game on that drive. Pick one, and Steam launches
it.

```
   ╔════════════════════════════════════════════════════╗
   ║             SUPER MULTICART                        ║
   ║  ▄▄▄ E N T E R T A I N M E N T   S Y S T E M ▄▄▄   ║
   ║                  S S D   E D I T I O N             ║
   ║         CARTRIDGE DETECTED - SELECT A GAME         ║
   ║                                                    ║
   ║    [GAME]    [GAME]    [GAME]    [GAME]            ║
   ║    [GAME]    [GAME]                                ║
   ║                                                    ║
   ║   ARROWS: MOVE    ENTER: LAUNCH    ESC: CANCEL     ║
   ╚════════════════════════════════════════════════════╝
```

---

## Install

**Windows:** download this repo (**Code → Download ZIP**), unzip it, and
**double-click `INSTALL.bat`**.

That's it. It finds or installs Python, sets everything up, builds the app, and
makes it start automatically when you plug a drive in. Then plug in your games
SSD.

**macOS / Linux:** open Terminal in the project folder and run:

```bash
bash install.sh
```

Then launch it on your drive:

```bash
./smes /Volumes/YourDriveName
```

*(Auto-launch-on-insert is Windows-only for now, see [Linux](#linux).)*

To remove it on Windows, double-click `UNINSTALL.bat`.

---

## Credit where it's due

This project stands entirely on the shoulders of
**[PC-Cartridge-System](https://github.com/LewdM3at/PC-Cartridge-System)** by
**LewdMeat**, which came up with the whole idea: treat a 2.5" SATA SSD like a
game cartridge, detect it the moment it's plugged in, and have Steam launch
what's on it. The drive-detection approach here (the Windows
`Win32_VolumeChangeEvent` watcher, the debounce, the trusted-hash safeguard,
the `steam://` launch handoff) is directly derived from that project.

If you want single-game cartridges, custom per-drive launch scripts, GOG
support, Big Picture navigation, or the **3D-printable cartridge shells and
dock**, go to the original. It does more than this does, and the 3D print
files are what make the whole thing feel real:
[MakerWorld cartridge system](https://makerworld.com/en/models/3057977-2-5-ssd-dock-cartridge-system#profileId-3440827)

**What gameLoader changes:** the original's launch scripts are built around
*one game per cartridge*: `02-Launch-game.ps1` deliberately errors out with
"More than one game found inside steamapps" when a drive holds several. If you
put a whole library on one SSD, you either pick a game by editing a script, or
it tries to act on all of them. gameLoader replaces that step with a picker UI:
scan every `appmanifest_*.acf` on the drive, show them all, let the user choose.

Original project is MIT licensed (Copyright (c) 2026 LewdMeat); this one keeps
the same license. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

---

## Disclaimer

This is a hobby project and is not an official Steam product.

Auto-launching on drive insertion depends on your OS settings and security
policies. Some systems need extra configuration to automount drives or to allow
scripts to run at login.

gameLoader only ever executes **one** trusted, hash-verified program: its own
installed `gameLoader.exe`. It does **not** run scripts found on the inserted
drive, which is a meaningful difference from the original design. Still, anyone
with physical access to your machine could tamper with the install folder.
**Use at your own risk.**

---

## What you need

- Windows 10/11 (macOS/Linux can run the picker manually)
- Steam installed
- A drive with Steam games on it (Steam → Settings → Storage → Add Drive)

You do **not** need to install Python yourself; `INSTALL.bat` handles it.

### What the installer actually does

So you know what you're running before you double-click it:

1. Finds Python, or installs it via `winget` if it's missing
2. Creates a private environment in `.venv` (nothing installed system-wide)
3. Downloads the components it needs (Pillow, PyInstaller)
4. Builds `dist\gameLoader.exe`
5. Copies it to `%LOCALAPPDATA%\gameLoader`, records its SHA256 as the one
   trusted program, and sets the drive monitor to start at login

Nothing needs admin rights; it all installs for your user account only.

### Troubleshooting

**"Python is installed but not working from this window"**
Windows needs a fresh window to see a newly installed Python. Close it, open a
new one, run `INSTALL.bat` again.

**Windows SmartScreen warns about the `.bat`**
Expected for an unsigned script off the internet. Click *More info → Run
anyway*, or read the file first (it's plain text).

**Nothing pops up when I plug the drive in**
Check `%LOCALAPPDATA%\gameLoader\monitor.log`. Most likely the drive has no
`steamapps` folder, or you rebuilt the `.exe` without re-running the installer
(the trusted hash is tied to that exact build).

---

## Running it manually

You can always open the picker for a drive yourself, without waiting for an
insertion event:

```powershell
gameLoader.exe D:\
```

Handy for testing, or if you'd rather skip the auto-start monitor entirely and
just pin a shortcut to your taskbar.

---

## Building from source

**Build on Windows.** PyInstaller bundles the Python interpreter for whatever
OS it runs on. It cannot cross-compile, so building on macOS or Linux gives
you a macOS/Linux binary, not a `.exe`.

Requires Python 3.9+ ([python.org](https://www.python.org/downloads/), tick
**"Add Python to PATH"** during install).

```powershell
python -m pip install -r requirements.txt
python -m pip install pyinstaller
python -m PyInstaller build\gameLoader.spec
```

The result lands at `dist\gameLoader.exe`, a single self-contained file with
the pixel font baked in. Then run `install.ps1` as above.

To run straight from source without building:

```powershell
python run_gameloader.py D:\
```

### Previewing on macOS / Linux

Handy for working on the UI without a Windows machine. The bundled pixel font
is loaded through a Windows API though, so on macOS/Linux the picker falls
back to a plain monospace font. Layout is accurate, typography isn't.

Homebrew and most Linux distros mark their Python as "externally managed"
(PEP 668), so install into a virtual environment rather than system-wide:

```bash
python3 -m venv .venv
.venv/bin/python3 -m pip install -r requirements.txt
.venv/bin/python3 run_gameloader.py /Volumes/YourDrive
```

Your Python also needs Tkinter, which some builds omit. Check with
`python3 -c "import tkinter"`. If it fails, install a build that includes it
(on macOS: `brew install python-tk@3.12`, then use `python3.12` above).

---

## Turning it off temporarily

Edit `%LOCALAPPDATA%\gameLoader\settings.conf`:

```
MODE=stopped
```

Set it back to `MODE=running` to re-enable. No restart needed: the monitor
checks this on every drive insertion.

---

## How it works

**1. Detection.** A background PowerShell monitor subscribes to
`Win32_VolumeChangeEvent` and wakes on drive insertion (with a 5-second
debounce, since Windows likes to fire duplicates).

**2. Safety check.** Before doing anything, it verifies that the installed
`gameLoader.exe` still matches the SHA256 recorded at install time. Mismatch
means it refuses to launch and logs why.

**3. Quick scan.** If the drive has no `steamapps` folder with any
`appmanifest_*.acf` in it, the monitor ignores the drive silently. Plugging in
a backup drive won't throw a game picker in your face.

**4. The picker.** `gameLoader.exe` scans *every* `steamapps` folder on the
drive (a drive can hold more than one Steam library), parses each
`appmanifest_*.acf` for the app ID and game name, and renders them as a grid of
cartridge tiles.

**5. Artwork,** resolved per game in this order:
1. Steam's own already-downloaded cover art on your machine (`appcache/librarycache`)
2. Steam's public CDN, fetched by app ID (needs internet, cached afterwards)
3. A colored placeholder tile with the game's name (always works offline)

**6. Launch.** Your pick is handed to Steam as `steam://launch/<appid>/dialog`,
the same mechanism the original project uses.

> If Steam offers to *install* the game instead of launching it, Steam hasn't
> registered the drive as a library yet. Cancel, then go to
> **Steam → Settings → Storage → Add Drive**. (Same caveat as the original.)

---

## Controls

| Input | Action |
|---|---|
| Arrow keys | Move between games |
| Enter | Launch selected game |
| Esc | Close without launching |
| Mouse | Hover to select, click to launch |

Full keyboard control is deliberate: the whole point is a couch/console feel,
and it means the picker is usable without a mouse.

---

## Logs

Something not working? Check:

```
%LOCALAPPDATA%\gameLoader\monitor.log
```

It records every drive insertion, why a drive was skipped, and any hash
mismatch.

---

## Linux

Not wired up yet. The picker itself is cross-platform Python and already
handles `steam://` links on Linux. What's missing is the insertion trigger.
The original project's `udev` rule + `systemd` template service is the right
model to copy; it just needs to call `gameLoader` with the mount path instead
of running a `launch.sh` from the drive.

---

## Credits

- **[LewdMeat / PC-Cartridge-System](https://github.com/LewdM3at/PC-Cartridge-System)** — the original idea, the detection architecture, and the 3D-printable cartridges. Go star it.
- **[Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P)** by CodeMan38 — the pixel font, used under the SIL Open Font License (see `assets/fonts/OFL.txt`).
- Cover art and game data come from Steam. Not affiliated with or endorsed by Valve.
