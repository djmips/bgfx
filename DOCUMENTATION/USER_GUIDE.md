# Poor Man's Wildcard - User Guide

## Introduction

Welcome to Poor Man's Wildcard V2.5! This program allows you to "freeze" your Apple II at any moment and save its complete state to disk. Later, you can restore that exact state and continue where you left off - perfect for:

- **Games:** Save your progress at any point
- **Programming:** Save your work-in-progress
- **Debugging:** Capture system state for analysis
- **Experimentation:** Try something risky, then undo it

Think of it as a "time machine" for your Apple II!

## What You'll Need

### Required Hardware

1. **Apple II Computer**
   - Apple II, II+, IIe, or compatible
   - 48K RAM minimum (64K recommended)

2. **16K RAM Card (Language Card)**
   - Must be installed in **Slot 1**
   - Compatible cards:
     - Apple Language Card
     - Saturn 128K (set to 16K mode)
     - Microsoft RAM Card
     - Any language card compatible

3. **NMI Button**
   - Hardware switch connected to NMI pin on CPU
   - Available from:
     - Electronics hobbyist stores
     - Vintage computer suppliers
     - DIY (see HARDWARE_GUIDE.md for circuit)

4. **Disk Drive**
   - 5.25" floppy drive (Disk II or compatible)
   - One blank disk for snapshot storage

### Optional but Recommended

- Second disk drive for keeping snapshots separate
- Write-protect tabs for master disks
- Multiple blank disks for different snapshots

## Installation

### First-Time Setup

1. **Boot your Apple II**
   ```
   Boot DOS 3.3 or your preferred operating system
   ```

2. **Insert Poor Man's Wildcard disk**
   ```
   Place disk in drive 1
   ```

3. **Load and run the installer**
   ```
   LOAD PMWC V2-5
   RUN
   ```

   Or if it's a binary file:
   ```
   BLOAD PMWC V2-5
   CALL 32842
   ```
   (32842 decimal = $804A hex)

4. **Verify installation**

   You should see:
   ```
   POOR MAN'S WILDCARD V2.5
   BY ROBIN HOOD
   COPYRIGHT 1984
   BY SHOE STRING ENTERPRISES

   (Testing for RAM card...)

   POOR MAN'S WILDCARD IS INSTALLED
   AND READY TO USE !
   ```

5. **Test the NMI button**

   From BASIC prompt, type:
   ```
   ]PRINT "HELLO"
   HELLO
   ]
   ```

   Press the NMI button. You should see the PMWC menu.

### If Installation Fails

**Error: "16 RAM CARD NOT IN SLOT ONE!"**

- Check that your language card is firmly seated in slot 1
- Verify the card is functioning (test in another program)
- Make sure it's a 16K RAM card, not just regular RAM
- Turn off computer before moving cards

**No error but NMI doesn't work:**

- Check NMI button wiring
- Verify button is connected to CPU pin 6
- Test button with multimeter (should short NMI to ground)

## Basic Usage

### Taking a Snapshot

1. **Start your program**
   - Load a game, BASIC program, or whatever you want to snapshot
   - Get to the point you want to save

2. **Press the NMI button**
   - The screen will change to show the PMWC menu:

   ```
   :                   :
    POOR MAN'S WILDCARD
    BY DAVID GALLOWAY
     (C) 1984/85 BY
    SHOE-STRING ENT.
   :                   :

   → SET SCREEN          ← (use arrows to select)
     RESUME
     BOOT DISK
     SAVE IMAGE
     LOAD IMAGE
     ENTER MONITOR
   ```

3. **Save your snapshot**
   - Use UP/DOWN arrows to highlight "SAVE IMAGE"
   - Press RETURN
   - Disk will spin for about 45-60 seconds
   - When complete, you'll return to the menu

4. **Resume your program**
   - Highlight "RESUME"
   - Press RETURN
   - You'll be right back where you were!

### Restoring a Snapshot

1. **Boot your Apple II**
   - Start with a fresh boot (turn on computer)

2. **Install Poor Man's Wildcard**
   ```
   LOAD PMWC V2-5
   RUN
   ```

3. **Press NMI button**
   - This brings up the PMWC menu

4. **Load your snapshot**
   - Highlight "LOAD IMAGE"
   - Press RETURN
   - Insert snapshot disk if not already in drive
   - Wait 45-60 seconds for disk to load
   - When complete, you're back at the menu

5. **Resume**
   - Highlight "RESUME"
   - Press RETURN
   - Your program continues exactly where you saved it!

## Menu Options Explained

### SET SCREEN

Toggles through Apple II display modes:

- Text mode
- Mixed text/graphics
- Full graphics
- Lo-res graphics
- Hi-res graphics
- Various combinations

Use this if the display looks wrong when you resume. The Apple II has many soft switches for graphics modes, and PMWC tries to restore them all. If something's off, manually cycle through until it looks right.

**How to use:**
1. Highlight "SET SCREEN"
2. Press RETURN repeatedly
3. Watch screen change
4. When it looks right, press RETURN once more
5. Select RESUME to go back

### RESUME

Returns to your interrupted program.

**What it does:**
- Restores all CPU registers
- Restores zero page memory
- Restores stack
- Restores screen
- Jumps back to exactly where NMI occurred

It's like the NMI never happened!

### BOOT DISK

Reboots from the disk drive.

**Use cases:**
- You're done with PMWC, want to boot another program
- Need to reload DOS
- Want to start fresh

**What it does:**
- Jumps to $C600 (Disk II ROM)
- Executes normal boot sequence
- Your snapshot is lost (unless you saved it first!)

### SAVE IMAGE

Saves current memory snapshot to disk.

**Disk format:**
- Starts at Track 3, Sector 0
- Uses about 14 tracks (tracks 3-16)
- 256 bytes per sector
- Total: ~53KB

**Important notes:**
- **Overwrites existing snapshot** on the disk
- Takes 45-60 seconds
- Don't interrupt! (Wait for disk to stop spinning)
- Make sure disk is NOT write-protected

**What's saved:**
- All memory from $0800-$BFFF
- Zero page ($00-$FF)
- Stack ($100-$1FF)
- CPU registers (A, X, Y, S, P, PC)
- Screen memory ($400-$7FF)
- Display mode settings

**What's NOT saved:**
- ROM ($C000+ - can't be changed anyway)
- PMWC itself (already installed)
- Peripheral card states
- Disk drive positions

### LOAD IMAGE

Loads previously saved snapshot from disk.

**Process:**
1. Reads tracks 3-16 from disk
2. Restores memory
3. Returns to menu (doesn't auto-resume)

**Important notes:**
- Takes 45-60 seconds
- Must have PMWC already installed
- Will overwrite current memory!
- Doesn't verify data (make sure disk is good)

**After loading:**
- Select RESUME to start the program
- Or select another option (save again, boot, etc.)

### ENTER MONITOR

Drops to the Apple II machine language monitor.

**For advanced users only!**

**What it does:**
- Saves PMWC menu location at $3F8-$3FA
- Jumps to monitor at $FF59
- You can examine/modify memory
- Type Ctrl-C or "G" to return to PMWC menu

**Example monitor session:**
```
*4000.400F      (display memory $4000-$400F)
*4000:20 30 40  (store bytes at $4000)
*3F8G           (return to PMWC menu)
```

This is useful for debugging or modifying snapshots.

## Best Practices

### Snapshot Management

**Organize your disks:**
- Label each snapshot disk clearly
- Note the program and state saved
- Date your snapshots
- Keep master program disks separate

**Example labels:**
```
PMWC Snapshot #1
Program: Castle Wolfenstein
State: Level 3, 200 points
Date: May 15, 1985
```

**Disk care:**
- Store disks in sleeves
- Keep away from magnets
- Don't touch the magnetic surface
- Make backup copies of important snapshots

### When to Save

**Good times to snapshot:**
- Before trying something risky
- After making significant progress
- Before a difficult section
- When you need to stop but want to continue later

**Bad times to snapshot:**
- During disk access (wait for drive to stop)
- During screen draws (might capture mid-frame)
- During time-critical code (may not resume properly)

### Troubleshooting

**Snapshot doesn't restore correctly:**

1. Check disk for errors
   ```
   Try loading again from a different disk
   ```

2. Verify PMWC installed correctly
   ```
   Look for "INSTALLED AND READY" message
   ```

3. Test with a simple program
   ```
   10 PRINT "TEST"
   20 GOTO 10
   RUN
   (press NMI, save, reboot, load, resume)
   ```

**Program crashes after resume:**

Some programs won't work with PMWC:
- Programs that disable NMI hardware
- Programs using timing-critical code
- Programs with heavy I/O during snapshot
- Copy-protected programs (sometimes)

**Disk errors during save/load:**

- Clean disk drive heads
- Try a different disk
- Format a new disk properly (DOS 3.3 format)
- Check disk isn't write-protected (for saves)

## Advanced Usage

### Multiple Snapshots

You can keep multiple snapshots on different disks:

1. Save snapshot #1 to Disk A
2. Remove Disk A, insert Disk B
3. Save snapshot #2 to Disk B
4. Etc.

Each disk holds one complete snapshot in tracks 3-16.

### Snapshot Disk Template

To prepare a snapshot disk:

1. Format a new disk with DOS 3.3
2. Copy PMWC V2-5 to the disk (optional, for convenience)
3. Label it "PMWC Snapshot"
4. It's ready to use!

Tracks 0-2 can hold DOS and PMWC, tracks 3-34 are for the snapshot.

### Combining with Other Tools

PMWC works alongside:
- **Copy programs:** Use PMWC to snapshot your copying progress
- **Debuggers:** Snapshot before testing suspect code
- **BASIC programming:** Save program mid-execution to examine variables

### Programming with PMWC

For BASIC programmers:

```basic
10 REM Set up important variables
20 SCORE = 0: LEVEL = 1
30 REM Main loop
40 PRINT "SCORE: ";SCORE
50 PRINT "Press NMI to save!"
60 REM ... your program ...
```

When you press NMI and save, all variables are preserved!

For assembly programmers:
- Your code keeps running after resume
- All registers restored
- Stack intact
- Perfect for debugging

## Keyboard Reference

### In PMWC Menu

| Key | Function |
|-----|----------|
| ↑ (Up Arrow) | Move selection up |
| ↓ (Down Arrow) | Move selection down |
| RETURN | Execute selected option |
| ESC | (no function) |

Note: Only arrow keys and RETURN work in the menu. No other keys are recognized.

### In Monitor (after "ENTER MONITOR")

| Key | Function |
|-----|----------|
| Ctrl-C | Return to PMWC menu |
| G | Go (execute at address) |
| L | List disassembly |
| M | Memory modify |
| (See Apple II manual for full monitor commands) |

## Technical Specifications

### Memory Usage

```
$0000-$00FF   Zero page (backed up)
$0100-$01FF   Stack (backed up)
$0800-$BFFF   Your program (saved to disk)
$D000-$DFFF   PMWC code (in language card)
$FECD-$FED8   NMI handler patch (in ROM space)
```

### Disk Usage

```
Track 0: Boot sector (DOS)
Track 1-2: DOS (if present)
Track 3-16: Snapshot data
Track 17-34: Available
```

### Timing

- NMI to menu: <2ms
- Menu to resume: <1ms
- Save to disk: 45-60 seconds
- Load from disk: 45-60 seconds

## Frequently Asked Questions

### Q: Can I snapshot copy-protected programs?

**A:** Sometimes. PMWC snapshots the memory state, not the disk. As long as the program is in memory and not performing active copy-protection checks, it should work. Your mileage may vary.

### Q: Can I move snapshots between Apple II models?

**A:** Generally yes, but:
- II to II+ to IIe usually works
- Different ROM versions may cause issues
- Different memory sizes (48K vs 64K) may cause issues
- Peripheral cards may differ

### Q: How many snapshots fit on one disk?

**A:** Only one. Each snapshot uses tracks 3-16, overwriting the previous snapshot. Use multiple disks for multiple snapshots.

### Q: Can I snapshot to a hard drive?

**A:** Not with the stock PMWC. It's designed for 5.25" floppies. A modified version could support hard drives, but you'd need to modify the RWTS code.

### Q: What if I press NMI twice quickly?

**A:** The NMI handler disarms itself immediately, so the second press does nothing. You'd need to resume first, then press NMI again.

### Q: Can I use Slot 6 for the language card?

**A:** No, must be Slot 1. The disk drive typically goes in Slot 6. Slot 1 is reserved for language cards.

### Q: Does this work with ProDOS?

**A:** Not tested, but probably. PMWC doesn't depend on DOS 3.3 after installation, it uses direct disk I/O.

### Q: Can I snapshot DOS itself?

**A:** Yes! You can snapshot DOS, BASIC, or any other software. Everything in memory is captured.

## Warranty and Support

**Poor Man's Wildcard V2.5**
Copyright 1984-85 Shoe-String Enterprises

This software is provided as-is with no warranty. The author is not responsible for data loss, disk corruption, or any other issues arising from use of this software.

**Original author:** David Galloway (pseudonym: Robin Hood)

**Support in 2020+:** This is vintage software from 1985. No official support is available. However, the retrocomputing community may be able to help:
- Apple II enthusiast forums
- Vintage computer clubs
- Reddit: r/apple2, r/retro computing
- Comp.sys.apple2 newsgroup (archive)

## Version History

**V2.5** (1985) - Current version
- Improved stability
- Fixed display mode issues
- Enhanced disk I/O
- Added monitor entry option

**V2.0-2.4** - Earlier versions with various features

**V1.0** - Original release

## Credits

**Programming:** David Galloway
**Published by:** Shoe-String Enterprises
**NMI Handler Design:** Based on Apple II ROM conventions
**RWTS Code:** Adapted from DOS 3.3
**SWEET 16:** Wozniak's virtual machine (extended)

## Further Reading

- `ARCHITECTURE.md` - Technical system design
- `NMI_HANDLER.md` - How the snapshot mechanism works
- `RWTS_DISK_IO.md` - Disk I/O internals
- `BUILD_GUIDE.md` - How to assemble from source
- `HARDWARE_GUIDE.md` - NMI button circuit and installation
- `EMULATION_GUIDE.md` - Running in emulators

---

**Happy time-traveling on your Apple II!**
