# J1939 Engine Gauge Panel With TSC1 Throttle Controls
## Control Dashboard for J1939 based Engines, connected via Standard 9-pin Diagnostics port and cable. 

Dark, digital-gauge dashboard and TSC1 throttle control for Cummins engines over SAE J1939. Works with the
[Copperhill jCOM.J1939.USB gateway](https://copperhilltech.com/sae-j1939-starter-kit-and-network-simulator/)
(SAE J1939 Starter Kit) **or any RP1210 adapter** (Cummins INLINE 6/7/8, Nexiq USB-Link, etc.). Built and tested against a **Cummins QSC8.3 / CM850 (CM2850)** on a test bench.

Single Python file, Tkinter UI. `pyserial` is the only dependency (needed only for the jCOM gateway).

> ### 🆕 RP1210 adapter support
> Use the diagnostic adapter you already have. The app now works with **RP1210 adapters**, the
> same driver standard Cummins INSITE uses, including the **Cummins INLINE 8**. Installed adapters are found
> automatically and appear in the **PORT** menu (for example `RP1210 · INLINE8, USB`), so you don't need a
> separate gateway. The live dashboard has been tested with the INLINE 8 on a CM850 bench engine. See [Requirements](#requirements) for the
> 32-bit Python note.

![Screenshot](docs/screenshot.png)

## Features

- **Live dashboard**
  - Engine RPM (big dial, with a marker at the requested speed while throttle is active).
  - Dials for oil pressure, coolant temp, boost and engine load, with warning and critical zones.
  - Tiles for oil, fuel and intake temps, fuel rate, fuel pressure, battery, torque, pedal, coolant level and ECM temp.
  - Engine hours and total fuel used, read on request.
- **Throttle (TSC1 engine speed control)**
  - Slider, presets and ±50 rpm buttons; arrow keys change the request by ±25.
  - Min/max RPM limits.
  - Live **Engine Torque Mode** readout, and an indicator showing whether the ECM is accepting or ignoring TSC1.
- **Faults (DM1)**: protect, amber, red stop and MIL lamps, water-in-fuel, and active codes (SPN, FMI, occurrence count) with descriptions.
- **Diagnostics log**
  - Every new PGN and source address seen on the bus.
  - Gateway version, heartbeat and serial error counters.
  - A 5-second bus health report after connecting.
- **CAN log** (**CAN LOG** button on the LOG panel)
  - Live **trace** of every frame, received and sent, with PGN names, source/destination and data.
  - **Summary** view: one row per ID with count, rate, period, last data and which bytes are changing.
  - **Filters** by ID, PGN, SA and DA (values, ranges, `x` wildcards, `!` to exclude), RX/TX and 11/29-bit, plus a *changed data only* view. Right-click a row for quick filters.
  - **Record to file** as CSV or `candump` log (opens in SavvyCAN, python-can and can-utils), optionally filtered. **Save buffer** writes the last 100,000 frames if you forgot to press record.
  - **RAW CAN mode** (RP1210): every frame on the bus including 11-bit IDs and non-J1939 traffic, listen-only. **CH** selects the CAN channel on multi-channel adapters such as the INLINE 8.
- **Two adapter backends**
  - **jCOM.J1939.USB** serial gateway — cross-platform.
  - **RP1210** — Cummins INLINE 6/7/8, Nexiq, and other RP1210 adapters (Windows only). Detected automatically from the installed drivers and listed in the port menu.
- **DEMO mode**: a simulated gateway and engine, so the UI can be tried without hardware. It includes a live **engine sound** that follows RPM and load; toggle it with the **SOUND** button, which appears while DEMO is connected. It needs the optional `numpy` and `sounddevice` packages, which the exe includes.

## Requirements

- Python 3.9+ with Tkinter (included in the standard Windows installer)
- `pyserial` (for the jCOM gateway)
- **For the jCOM gateway:** Copperhill jCOM.J1939.USB board. USB chip is a SiLabs CP2102 — Windows 10 installs the driver automatically; on Windows 11, get it from [silabs.com](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).
- **For an RP1210 adapter:** the adapter's driver installed (e.g. Cummins INLINE 8 drivers — the same ones INSITE uses). The RP1210 driver DLLs are 32-bit, so **run the app with 32-bit Python** on Windows. Close INSITE first; two programs can't share one adapter.

## Download (Windows)

Get **`J1939EnginePanel.exe`** from the [latest release](https://github.com/UncleAndy123/j1939-engine-panel/releases/latest). It's a single file: no install, and no Python needed. It's built as 32-bit, so RP1210 adapters work out of the box.

- Windows may show a SmartScreen warning because the exe isn't code-signed. Click **More info → Run anyway**.
- The app checks GitHub for a newer release at startup. When one is available, the version label in the header turns yellow; click it to open the download page. Click the label at any other time to check manually.

## Run from source

```bash
pip install -r requirements.txt
python j1939_engine_panel.py
```

Behind an SSL-inspecting proxy:

```bash
pip install -r requirements.txt --trusted-host pypi.org --trusted-host files.pythonhosted.org
```

## Usage

1. Pick the adapter in the **PORT** menu: a jCOM COM port, an `RP1210 · …` entry (e.g. `RP1210 · INLINE8, USB`), or **DEMO**. Set CAN **250** kbps (CM850/CM2850). Baud **115200** applies to the jCOM gateway only.
2. Click **CONNECT**. The adapter starts in listen-only mode and the dashboard fills in.
3. **Throttle:** with the engine running, set **My SA** (default `3`), **Engine SA** (`0`) and min/max RPM, then **ARM**.
   - The app claims the address and the gateway sends TSC1 every 10 ms.
   - Move the slider and watch the response line and the torque mode.
4. **READ HOURS & FUEL** claims an address and requests engine hours and total fuel used every 5 s.

### CAN log

Click **CAN LOG** (on the LOG panel) to open the log window. It runs alongside the dashboard and can stay open on a second screen.

- **MODE** (in the header, before connecting): **J1939** shows J1939 messages; multi-packet messages arrive reassembled. **RAW CAN** (RP1210 adapters only) shows every frame on the bus, including 11-bit IDs and transport-protocol packets. Raw mode is listen-only: ARM and READ HOURS & FUEL are disabled.
- **CH**: the CAN channel on multi-channel adapters. **Default** leaves the driver's choice. On the INLINE 8, channel 1 is the J1939 pair on the 9-pin (C/D).
- **CAN** speed: 250, 500, 125 or 1000 kbps (jCOM: 250 or 500 only).
- **Filters**: ID and PGN are hex; SA and DA are decimal (`0x` for hex). Separate terms with commas: `F004, FEE0-FEFF, !FECA`. ID wildcards: `xxFEF1xx` matches PGN FEF1 from any source. Press Enter or **APPLY**.
- **● REC** starts recording; choose CSV or candump first. *Record filtered only* writes just the frames that pass the filter. Recording continues if you close the log window; the LOG panel button turns red while it runs.
- **Changed data only** hides frames whose data is the same as the last one for that ID, which is useful for finding which message a switch or sensor changes.

If the ECM ignores TSC1, try another source address (for example 39 / 0x27, 17 / 0x11, or 230 / 0xE6). Some calibrations only accept TSC1 from specific addresses.

## ⚠️ Safety

- **jCOM gateway:** while ARMED the gateway repeats TSC1 on its own. If the PC or app crashes, the engine **holds the last requested speed** until you cut it off.
- **RP1210 adapter:** the app itself repeats TSC1, gated by a heartbeat from the running UI. If the app freezes or crashes, TSC1 stops within ~0.5 s and the ECM releases the override after its timeout, which is a safer failure mode than the jCOM. The fail-safe **latches off**: the throttle won't come back on its own, so you must ARM again.
  - On Windows, dragging or resizing the window pauses the UI, so it trips this fail-safe. Don't move the window while armed.
- Kill switch either way: **STOP / Esc / Space**, **unplug the adapter**, or **key off**.
- Built-in watchdogs drop the override:
  - if RPM data is lost for 1.5 s;
  - on overspeed (max RPM + 300).
- ARM is refused unless the engine is running (above 400 rpm).
- Test on a bench or with the machine in neutral and parked. Keep max RPM conservative.
## Tested/Supported Models
If anyone tests another model of engine, please open a Github issue, and I will update status here.

Currently tested on:
  - Cummins 8.3 CM2850 CP3 Fuel Pump
  - Cummins 8.9 

**In theory this should work on any engine that communicates over J1939 CAN bus, but use caution when trying. I assume no responsibility for any issues and mechanical or bodily harm caused by using this software.**

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `GATEWAY OK` but `BUS 0 msg/s` | Key off; CAN-H/CAN-L swapped; termination wrong (aim for ~60 Ω between CAN-H and CAN-L with power off) |
| No gateway ACKs | Old ACK setting stored in the gateway. Connect now forces ACKs back on |
| Wrong CAN speed | CM850/CM2850 = 250 kbps. Some newer engines use 500 kbps |
| ECM ignores TSC1 | TSC1 not allowed from that source address in the calibration. Try other SAs |
| RP1210: `Could not load ….dll` | Driver DLLs are 32-bit. Run the app with 32-bit Python |
| RP1210: connect fails or `GATEWAY RP1210 (no data)` | Close INSITE or any other program using the adapter. Check the adapter is plugged in and the driver is installed |
| RP1210 connects but `BUS 0 msg/s` | Multi-channel adapter on the wrong channel: set **CH** 1 or 2. Bus not J1939 (11-bit IDs): set **MODE** RAW CAN |
| RP1210 adapter missing from the PORT menu | Install its driver, then click ⟳. Adapters are read from `C:\Windows\RP121032.ini` |

## How it works

- **Adapter backends:** both present the same internal message interface, so the dashboard, faults and throttle logic are shared.
  - **jCOM:** the documented serial protocol ([PDF](https://copperhilltech.com/content/jCOM1939-Protocol.pdf)) — byte-stuffed frames starting with `0xC0` and a 2's-complement checksum. Commands used: RESET, ADDFILTER, SETPARAM1 (address claim), TXDATA / TXDATAP (periodic transmit), REQINFO.
  - **RP1210:** the standard `RP1210_*` C API via `ctypes`. Adapters are discovered from `RP121032.ini` and each vendor `.ini`. Connects with `J1939:Baud=…`, passes all filters, claims the address with the Protect-J1939-Address command, and sends/reads J1939 messages. TSC1 is repeated from a worker thread gated by a UI heartbeat.
- **J1939 data:** decoded per SAE J1939-71.
  - Parameter groups: EEC1/2, ET1/2, EFL/P1, LFE, IC1, VEP1, HOURS, LFC, WFI.
  - Fault codes: DM1 (J1939-73).

## Releasing a new version

1. Bump `__version__` in `j1939_engine_panel.py` (for example `1.0.1`).
2. In [`CHANGELOG.md`](CHANGELOG.md), rename `[Unreleased]` to the new version and date, add a fresh empty `[Unreleased]` section, and update the compare links at the bottom.
3. Copy that version's entries into `CHANGELOG-latest.md` (it becomes the GitHub release text) and replace `vNEXT` with the version.
4. Commit and push to `main`.

That's it. GitHub Actions ([`release.yml`](.github/workflows/release.yml)) sees the new version, builds the exe with 32-bit Python and PyInstaller, creates the `v1.0.1` tag, and publishes the release with the exe attached. Pushes that don't change the version don't publish anything. You can also push a `vX.Y.Z` tag yourself; it must match `__version__`.

## License

[GNU General Public License v3.0 or later](LICENSE). You may use, modify and redistribute this software, but any
distributed modified version must also be released under the GPL with its source code.
