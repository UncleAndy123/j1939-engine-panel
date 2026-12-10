## J1939 Engine Panel v1.1.0

### Added
- **CAN log window** (**CAN LOG** button on the LOG panel):
  - Live trace of every frame, received and sent, with PGN names, source, destination, priority and data.
  - Summary view with one row per ID: count, rate, period, last data and the bytes that change. Click a column to sort.
  - Filters by ID, PGN, SA and DA (values, ranges, `x` wildcards, `!` to exclude), RX/TX and 11/29-bit, and a *changed data only* view. Right-click a row for quick filters.
  - Recording to CSV or `candump` log (SavvyCAN, python-can, can-utils), optionally filtered only, and **Save buffer** for the last 100,000 frames.
- **RAW CAN mode** for RP1210 adapters: connects with the RP1210 `CAN` protocol to capture every frame, including 11-bit IDs and non-J1939 traffic. Listen-only. 29-bit frames still feed the dashboard.
- **CH** selector for multi-channel RP1210 adapters such as the INLINE 8.
- CAN speeds of 125 and 1000 kbps for RP1210 adapters.
- **Engine sound in DEMO mode:** a real-time inline-6 diesel sound that follows the displayed RPM and load.
  - Each cylinder firing rings a modeled engine structure (block, manifold, exhaust) with an exhaust pulse whose length and pitch follow RPM, so the engine note tracks speed naturally.
  - Load shifts it from idle clatter to a deep roar under load. Each cylinder has its own character and small timing variations, giving a natural lope.
  - Gear-train whine, a turbo whistle and air rush with spool-up lag, and stereo width.
  - A **SOUND** button appears in the header only while DEMO is connected.
  - It needs the optional `numpy` and `sounddevice` packages. The Windows exe includes them; without them, the app runs silently.

### Changed
- The 5-second bus report names the likely fix when no traffic arrives: the CAN channel on multi-channel adapters, or RAW CAN mode for non-J1939 buses.

### Download
**`J1939EnginePanel.exe`**: a single file with no install, and no Python needed. Windows 10/11.

> Windows may show a SmartScreen warning because the exe isn't code-signed. Click **More info → Run anyway**.

Full history: [CHANGELOG.md](https://github.com/UncleAndy123/j1939-engine-panel/blob/main/CHANGELOG.md)
