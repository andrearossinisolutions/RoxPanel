# RoxPanel

**RoxPanel** connects the physical devices of a cockpit to the flight simulator. The first device is **RoxFCU**: an FCU (Flight Control Unit) panel for the **Airbus A320 Fenix** in **Microsoft Flight Simulator 2024**, with knobs, buttons and two displays, that behaves like the real FCU.

This repository contains **only the releases** (the Windows program and the file that lets the app know whether a newer version exists). The source code is private.

➡️ **[Download the latest version](../../releases/latest)**

---

## What it does

The RoxFCU panel has:

- **4 knobs** with rotary encoders, for **speed (SPD)**, **heading (HDG)**, **altitude (ALT)** and **vertical speed (V/S)**. Each knob can be turned, **pushed** and **pulled** (long press), like on the aircraft.
- **6 buttons**: **AP1, AP2, ATHR, LOC, EXPED, APPR**.
- **2 LCD 16×2 displays** that show the same values as the real panel, in columns:

```
 SPD         HDG        ALT      V/S
 250         090      05000·    +15oo
```

The display reproduces the FCU conventions: five-digit altitude (5000 ft = `05000`), Mach (`.78`) instead of speed when needed, dashes when a value is "dashed", the dot on the right of speed, heading and altitude when they are in *managed* mode, and the vertical speed with the last two zeros smaller.

RoxPanel also shows the **system status** in real time: whether the simulator responds, whether the device is connected, and whether an update is available.

## How it works

```mermaid
flowchart LR
    subgraph Panel["RoxFCU panel"]
        P1["Knobs and buttons"]
        P2["2 LCD displays"]
    end
    subgraph PC["Windows PC"]
        R["RoxPanel"]
        S["MSFS 2024 + Fenix A320<br/>(SimConnect)"]
    end
    P1 -- "presses and rotations<br/>(USB HID, gamepad)" --> R
    R -- "values to display<br/>(USB HID)" --> P2
    R -- "FCU commands" --> S
    S -- "FCU state" --> R
```

1. **The panel** is seen by the computer as a **USB gamepad** (a single HID interface). When you turn a knob or press a button, it sends a report with the state of all the controls.
2. **RoxPanel** reads those reports, detects the edges (a rotation, a short or long press) and translates them into **commands for the Fenix FCU**, which it sends directly to the simulator through **SimConnect**.
3. In the opposite direction RoxPanel **reads the FCU values from the simulator** (again through SimConnect): speed, heading, altitude, vertical speed and their flags. It sends them to the panel, which draws them on the displays. The panel only updates what changes.
4. The panel and the program check each other with a **heartbeat**: if RoxPanel stops, the display shows `ERROR: NO LINK`; if the simulator does not respond, it shows `ERROR: SIM OFF`.

### Why a gamepad

Some environments, such as cloud PCs, forward to the remote PC only USB devices with a single HID interface (like joysticks and throttles). A "composite" device (keyboard + serial port + disk) does not get through. RoxFCU is therefore designed as a **single HID device**, which works both on a local Windows PC and on a cloud Windows PC with USB forwarding.

### Panel modes

- **Normal operation**: HID gamepad, no disk or console exposed.
- **Maintenance** (enabled with a jumper at power-up, by holding **AP1 + AP2** while plugging it in, or by RoxPanel when it updates the firmware): the panel shows up as a USB disk to update its firmware, and sends no commands.

## Requirements

- **Windows** (tested on Windows 11), including a cloud PC with USB forwarding.
- **Microsoft Flight Simulator 2024** with the **Airbus A320 Fenix**.
- **Microsoft Edge WebView2 Runtime**, used by the RoxPanel window (normally already present on Windows 11). Without it the program does not start.
- **SimConnect.dll** (Microsoft's library to talk to the simulator): at first start, if it is not already on the PC, RoxPanel offers to download it (see below). No other program is needed.
- The **RoxFCU** panel connected via USB.
- **Power**: USB 5 V, with at least **500 mA** available for the panel. Connect it directly to the computer. If you use a hub shared with other devices, it must be a self-powered hub.

## Install and use

1. Download `RoxPanel-X.Y.Z.zip` from the **Releases** section.
2. Before extracting, right-click the zip, choose **Properties** and tick **Unblock** if shown: otherwise Windows may block some files and the window does not open. Then extract it to a folder of your choice (no need to install Python).
3. Run `RoxPanel.exe`.
4. If Windows shows the *"Windows protected your PC"* warning (SmartScreen): the executable is not digitally signed yet. Choose **More info → Run anyway**. You can check the zip with the **SHA-256** shown in the notes of each release.

The status window shows one line for each component: **simulator**, **SimConnect.dll**, reading of the **FCU** data, **RoxFCU** connected and **updates**. A **green** circle means everything is fine, **yellow** a warning, **red** an error and **grey** a pending check.

The buttons of the window:

- **Reconnect**: connects again.
- **Show log**: shows or hides the operation log.
- **Advanced > Restart**: closes and restarts RoxPanel, after confirmation.
- **Update RoxPanel** and **Update firmware**: shown when a newer version of the program or of the panel firmware is ready (see *Updates*).
- **Exit**: closes RoxPanel.

### First start without SimConnect.dll

If RoxPanel cannot find `SimConnect.dll`, the window shows only a **"Download SimConnect.dll"** button: the program waits until you provide it. After you confirm, RoxPanel downloads it from PyPI (from the `SimConnect` package, with version and SHA-256 fingerprint fixed in the program, only from `files.pythonhosted.org`) and saves it in `%LOCALAPPDATA%\RoxPanel\vendor`, then connects without a restart. Nothing is downloaded without your consent.

- The DLL belongs to Microsoft and is **not included in the zip**: the license does not clarify redistribution, so you download it yourself. The `SimConnect` package is under the AGPL-3.0 license: RoxPanel does not use or redistribute it, it only extracts that single file.
- Alternatively, copy `SimConnect.dll` yourself (64-bit, from the MSFS SDK) next to `RoxPanel.exe` or into a `vendor` folder.
- To remove it, just delete `%LOCALAPPDATA%\RoxPanel\vendor\SimConnect.dll` while RoxPanel is closed.
- The package's DLL was built for MSFS 2020 but also works with MSFS 2024.

Operation logs are in the `logs` folder next to `RoxPanel.exe`.

## Updates

At startup RoxPanel reads the [`latest.json`](latest.json) file of this repository to know the latest published version. If a newer one exists, the **Update** line turns yellow and tells you which.

From version 0.5.0 RoxPanel can **update itself**:

- It **downloads the new version in the background** (only from this repository's releases) and checks its **SHA-256** hash and size. When the package is ready the **Update RoxPanel** button turns green.
- **Nothing is installed until you press it and confirm.** RoxPanel then closes and a small separate program, `RoxPanelUpdater.exe`, replaces the program folder, keeps the previous version in `RoxPanel.old`, and reopens RoxPanel by itself. A window shows the progress: do not turn off the PC while it is open.
- If the new version does not start (or closes right away), the updater **goes back to the previous version** and tells you. Your `logs`, `SimConnect.dll` and `vendor` folder are carried over.
- The program folder must be **writable** (a normal user folder, not `Program Files`), and so must its parent folder.
- If an update is interrupted in the middle (for example a power cut), rename `RoxPanel.old` back to `RoxPanel`.
- Versions before 0.5.0 do not have the button: install 0.5.0 by hand once.

If there is no network, startup continues normally.

### Firmware updates

The firmware of the RoxFCU panel is updated from the RoxPanel window, with the **Update firmware** button (RoxPanel 0.4.0 or later, panel firmware 0.3.0 or later).

- RoxPanel reads [`firmware.json`](firmware.json) of this repository and, if there is a newer firmware, **downloads it in the background** and checks its **SHA-256** hash. When the package is ready the button turns green (**Update ready**). **Nothing is installed until you press it.**
- The installation puts the panel in maintenance mode, **makes a backup** of its files in `%LOCALAPPDATA%\RoxPanel\firmware-backup`, writes the new files, restarts the panel and checks the new version. **Do not unplug the RoxFCU** until it says *Installation completed*.
- It needs a PC with the **RoxFCU plugged in directly** (not a cloud PC with USB forwarding: there RoxPanel only tells you that an update is ready).
- The firmware packages are `RoxFCU-fw-X.Y.Z.zip`, attached to the releases tagged `fw-fcu-vX.Y.Z`.
- If an update is interrupted, connect `GP22` to `GND` before plugging the panel, then copy the backup files to the `CIRCUITPY` (`ROXFCU`) drive.

## What is in this version

- **0.6.0**: **Update RoxPanel** is now in **System > Update**, and **Update RoxFCU** is in **Devices > RoxFCU firmware**. Both buttons show the target version when the update is ready. If Windows blocks a file from the downloaded ZIP, RoxPanel explains how to unblock the ZIP before extracting it again.
- **0.5.0**: **Update RoxPanel** button: RoxPanel downloads the new version in the background and installs it when you press the button, with a small updater window, a backup in `RoxPanel.old` and an automatic return to the previous version if the new one does not start.
- **0.4.0**: **Update firmware** button: RoxPanel downloads the new RoxFCU firmware in the background and installs it when you press the button (with backup and version check). Firmware **0.4.0**: the *managed* dots are now on the right of the values (speed, heading, altitude) and the status screens show the firmware version.
- **0.3.0**: new status window with a night cockpit style, **Advanced > Restart**, and the whole interface in English. The window now needs the Microsoft Edge WebView2 Runtime.
- **0.2.0**: RoxPanel talks **directly to the simulator through SimConnect**, with no more AAO. Download of `SimConnect.dll` at first start (with your consent), with a dedicated screen. The *managed* dot is now also on speed and heading (with the preselection showing the value and then going back to dashes, like the real FCU). A more compact and tidy status window, with the RoxFCU names. Automatic reconnection if the simulator is closed and reopened.
- **0.1.0**: first public version. Status window, communication with the RoxFCU panel as an HID gamepad, reading and commanding of the Fenix A320 FCU through AAO, column displays, notice of new versions.

## Next steps

Ideas under evaluation, no promises on timing:

- **Other devices** besides the FCU, with the same approach (a single HID device per panel).
- **TRK/FPA mode** of the FCU on the displays.

## Known limits

- It works only on **Windows** and only with the **A320 Fenix**.
- The executable is **not signed**: Windows may show a warning the first time you open it.
- If the same buttons are also assigned in other programs (for example a mapping software), the command may be executed twice.

## About this repository

| File | What it is for |
|---|---|
| `latest.json` | Latest version of RoxPanel, download address and SHA-256 hash, read by the app |
| `firmware.json` | Latest RoxFCU firmware, download address, SHA-256 hash and minimum RoxPanel version, read by the app |
| Releases | The `RoxPanel-X.Y.Z.zip` packages (tag `vX.Y.Z`) and the `RoxFCU-fw-X.Y.Z.zip` firmware (tag `fw-fcu-vX.Y.Z`) |

## License

**Non-commercial** use is allowed, **without modifications**. Any commercial purpose is prohibited and must be agreed in writing by emailing **andrea@rossinisolutions.com**. The full text is in the [`LICENSE`](LICENSE) file.

A personal project by **Andrea Rossini**, **Rossini Solutions**. RoxPanel is an independent project and is not affiliated with Fenix Simulations, Microsoft or Asobo.
