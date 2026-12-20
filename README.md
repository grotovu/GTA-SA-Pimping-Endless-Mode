# Pimping Endless Mode (Progress Saver)

A quality-of-life mod for **Grand Theft Auto: San Andreas** that saves your Pimping sub-mission level per save slot, injects your progress on resume, and transitions past Level 10 into infinite endless pimping.

---

## Features

- **Slot-Based Persistence:** Tracks your progress per save slot (`[Pimping_Slot_0]` to `[Pimping_Slot_8]`) in `pimp_progress.ini`. Switching save slots automatically switches your tracked level.
- **Save Disk Sync:** Hooks the safehouse floppy disk save confirmation event (`0ED1`). Saving your game writes your current progress to the INI file.
- **Live Memory Tracking:** Reaching higher levels updates memory right away. If you pass Level 10 and start a new pimping run without saving, your progress is already recognized.
- **Endless Mode Leapfrog (Level 10 -> 11):** Clearing Level 10 from an earlier level triggers the normal vanilla "Pimping Complete" sequence and rewards. Once the mission ends, press the sub-mission key (`2`) to start pimping again. Instead of starting over from Level 0, the script leapfrogs straight to Level 11 after your first trick. This skips the original `== 10` completion check in `main.scm`, letting you continue into endless pimping that scales indefinitely (Level 12, 13, etc.).
- **Seamless Injection:** Complete the first trick in a Broadway to inject your saved level into the mission logic, picking up right where you left off.
- **Infinite Level Scaling:** Levels continue counting up past 11 (12, 13, 14, etc.) during endless mode and save properly.

---

## Requirements

- **GTA San Andreas** (v1.0 US Hoodlum recommended)
- [CLEO 4.4+ or CLEO 5+](https://cleo.li/)
- [CLEO+](https://github.com/JuniorDjjr/CLEOPlus) (requires CLEO+ opcodes for memory access, INI handling, and save events)
- [ModLoader](https://github.com/thelink2012/modloader) (recommended for easy installation)

---

## Installation

### Method 1: ModLoader (Recommended)
Extract the entire `Pimping Endless Mode` folder directly into your game's `modloader\` directory:

```
GTA San Andreas/
└── modloader/
    └── Pimping Endless Mode/
        └── cleo/
            ├── pimp_progress.cs
            ├── pimp_progress.ini
            └── pimp_progress.txt
```

### Method 2: Direct CLEO Installation
If you do not use ModLoader, open the `cleo` folder inside the archive and copy all three files directly into your game's root `cleo\` folder:

```
GTA San Andreas/
└── cleo/
    ├── pimp_progress.cs
    ├── pimp_progress.ini
    └── pimp_progress.txt
```

---

## Configuration (`pimp_progress.ini`)

The mod includes `pimp_progress.ini` with all slots ready. The game updates these values when saving at a floppy disk:

```ini
[Pimping_Slot_0]
SavedLevel=0

[Pimping_Slot_1]
SavedLevel=0

[Pimping_Slot_2]
SavedLevel=0

[Pimping_Slot_3]
SavedLevel=0

[Pimping_Slot_4]
SavedLevel=0

[Pimping_Slot_5]
SavedLevel=0

[Pimping_Slot_6]
SavedLevel=0

[Pimping_Slot_7]
SavedLevel=0

[Pimping_Slot_8]
SavedLevel=0
```

You can manually edit any slot value if you want to set a custom starting level.

---

## How It Works

1. **Initial Completion:** When you climb from lower levels and finish the 10th customer, the vanilla game checks `if 49@ == 10` and triggers the normal "Pimping Complete" sequence, rewards you, and ends the sub-mission.
2. **Instant Memory Promotion:** The script catches that you hit Level 10 and immediately promotes your stored level in memory to **11**.
3. **Restarting the Mission:** Hop back into the Broadway and press the sub-mission toggle key (`2`) to start pimping again.
4. **Bypassing the Completion Check:** After you deliver your first customer, the script injects Level 11 into mission memory (`0xA48A24`). Because the vanilla code specifically looks for `== 10` to terminate and reward the mission, Level 11 skips that exit check entirely.
5. **Endless Scaling:** Every trick cleared from that point forward advances your counter upward (12, 13, 14, etc.) without resetting or interrupting your gameplay.
6. **Save Slot Sync:** Whenever you save at a safehouse floppy disk, the script queries your active save slot (`0E2C`) and writes your current level to `pimp_progress.ini` under that slot.

---

## License & Credits

- Script created for GTA San Andreas modding.
- Requires CLEO+ by Junior_Djjr.
