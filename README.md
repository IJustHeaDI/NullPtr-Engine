<p align="center">
  <img src="icon-nullptr-128.png" width="96" alt="NullPtr Engine icon">
</p>

<h1 align="center">NullPtr Engine</h1>

<p align="center">
  <b>A fast memory scanner for single-player PC games — with eternal pointers that survive a game restart.</b><br>
  Windows 10/11 · x64 · freeware
</p>

<p align="center">
  <a href="https://github.com/IJustHeaDI/NullPtr-Engine/releases/latest"><b>⬇ Download the latest release</b></a> ·
  <a href="https://adlegacy.dev">Website</a> ·
  <a href="https://t.me/ad_tbc">Telegram</a>
</p>

![NullPtr Engine](nullptr-ui.png)

## What it does

You find a value in a game (health, money, ammo), and NullPtr Engine turns it into a table entry that keeps working **every time you launch the game** — no more `??` after a restart.

- **Value scan and filtering.** Multi-threaded core with AVX2 prefilters: first scan, next scan, changed / unchanged / increased / decreased, unknown initial value, undo.
- **Eternal pointer wizard.** Reverse pointer walk from the value back to the static data of the game module, then verification across restarts. Backup chains are kept in case one breaks.
- **Record tables.** If a value lives in an array of records (inventory, storage, squad), the wizard finds the record stride and key — and every next cell of the same table becomes eternal **without restarting the game**.
- **Data signatures.** Sometimes pointers are not needed at all: a cell is recognized by the unchanged bytes around it, with `PTR` wildcards where pointers live.
- **Player character window.** For Unreal, Unity and REDengine games NullPtr reads the engine's own field names and binds cells **by name** — Health, Stamina, money, ammo — eternal right away. Ready-made cheats on top of the list find their place in the game code by signature.
- **Speedhack, freezing, hotkeys, scripts, localization.**

### Player character window

![Player character window](hero-window.png)

*The "Player character" window for a REDengine game: ready-made code patches on top, the engine's own fields below. Tick what you need and press "Checked to table".*

Related menu items: **Object of the cell: class and fields** (inspect the object a cell belongs to, export it to `.h` / `.cpp`) and **Add an item to the game inventory** (Unreal Engine).

## Speed

Pointer search time, upper bound, confirmed on release across a wide range of hardware:

| Search depth | Time, at most |
|---|---|
| 5 levels | 30 s |
| 10 levels (deep mode) | 1 min 15 s |
| 16 levels, maximum offset | 2 min |

A 4-core / 8-thread CPU is enough. No swapping to disk, no eating gigabytes of RAM. The game can be paused during the snapshot — NullPtr does it for you if you allow it.

## Single-player only

NullPtr Engine refuses to attach to a process that has a known anti-cheat module loaded or open network connections. It is a tool for offline games, mods and learning how games work — not for online cheating.

## Install

1. Download `NullPtr_Engine_win64.zip` from [Releases](https://github.com/IJustHeaDI/NullPtr-Engine/releases/latest).
2. Unpack anywhere and run `NullPtr Engine.exe`. No installer, settings are stored next to the program.

**Antivirus note.** Memory tools read and write other processes, so heuristic engines sometimes flag them. Microsoft Defender may report a machine-learning detection (`Wacatac.!ml`) for this unsigned build; it has been submitted to Microsoft as a false positive. You can check the archive hash below.

| File | SHA-256 |
|---|---|
| NullPtr_Engine_win64.zip (0.8.2.8) | `382b3e31adfc8cc0de7fd62a61bd42504e3a54a91acf631ff4108090e43601f4` |

## Links

- Website: **[adlegacy.dev](https://adlegacy.dev)** — all projects and downloads
- Telegram channel: **[t.me/ad_tbc](https://t.me/ad_tbc)** — news and technical posts (in Russian)

## License

Freeware. Free to use; redistribution of modified binaries is not allowed. Source code is not published yet.

© 2026 A&D Software
