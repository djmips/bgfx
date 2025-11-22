# Running Poor Man's Wildcard in Emulators

## Overview

Testing and running PMWC in an emulator is often easier than using real hardware. This guide covers the major Apple II emulators and how to configure them for PMWC.

## Emulator Comparison

| Emulator | Platform | NMI Support | RAM Card | Ease of Use | Best For |
|----------|----------|-------------|----------|-------------|----------|
| **AppleWin** | Windows | ✓ Yes | ✓ Yes | ★★★★★ | General use, development |
| **izapple2** | Multi | ✓ Yes | ✓ Yes | ★★★★☆ | PMWC testing, accuracy |
| **MAME** | Multi | ✓ Yes | ✓ Yes | ★★★☆☆ | Accuracy, multiple systems |
| **Virtual II** | macOS | ✓ Yes | ✓ Yes | ★★★★☆ | Mac users |
| **LinApple** | Linux | ✓ Yes | ✓ Yes | ★★★☆☆ | Linux users |
| **KEGS** | Multi | ✓ Yes | ✓ Yes | ★★★☆☆ | IIgs emulation |
| **MicroM8** | Multi | ✓ Yes | ✓ Yes | ★★★★☆ | Modern, cross-platform |

**Note:** According to the original developer, **izapple2** may be the most compatible emulator for running Poor Man's Wildcard, particularly for testing the NMI functionality and language card interaction.

## AppleWin (Windows) - Recommended

### Installation

1. Download from https://github.com/AppleWin/AppleWin/releases
2. Extract to a folder (e.g., `C:\AppleWin\`)
3. Run `AppleWin.exe`

### Configuration for PMWC

#### Step 1: Configure Memory

1. Click **Configuration**
2. Under **Memory**, select:
   - **Main:** 64K
   - **Slot 0:** Language Card (16K)
   - Or **Saturn 128K** (also works)

#### Step 2: Configure Disk Drives

1. **Disk 1:** Insert DOS 3.3 System Master (or PMWC disk)
2. **Disk 2:** Insert blank disk for snapshots

#### Step 3: NMI Button

AppleWin has built-in NMI support!

**Default hotkey:** `F8` (Open Apple) + `F9` (Closed Apple) simultaneously

Or configure custom key:
1. **Configuration → Input**
2. Set **NMI key** to your preference (e.g., `F12`)

#### Step 4: Boot and Install PMWC

```
]LOAD PMWC V2-5
]RUN
```

Or:
```
]BLOAD PMWC V2-5,A$804A
]CALL 32842
```

#### Step 5: Test NMI

From BASIC prompt:
```
]LIST
```

Press `F12` (or your NMI key). You should see the PMWC menu!

### AppleWin Troubleshooting

**"NMI doesn't work"**
- Check NMI key in Configuration → Input
- Try default keys: Open-Apple + Closed-Apple
- Make sure focus is on AppleWin window

**"No language card detected"**
- Configuration → Memory → Slot 0: Language Card
- Restart AppleWin

**"Disk errors during save/load"**
- Use .DSK or .NIB format images
- Create blank disk: Configuration → Disk → Create Blank DSK

### Creating Blank Snapshot Disk (AppleWin)

1. **Configuration → Disk**
2. **Create Blank Disk Image**
3. Select **DOS 3.3 (140KB)**
4. Save as `snapshot1.dsk`
5. Boot DOS, format if needed:
   ```
   ]INIT HELLO
   ```

## MAME (Multi-Platform)

MAME is extremely accurate but more complex to configure.

### Installation

```bash
# Ubuntu/Debian
sudo apt-get install mame

# macOS (Homebrew)
brew install mame

# Windows
# Download from https://www.mamedev.org/
```

### Running Apple II in MAME

```bash
mame apple2e -ramsize 64k -sl0 lang -flop1 dos33.dsk
```

Flags:
- `apple2e` - Apple IIe (can also use `apple2`, `apple2p`, etc.)
- `-ramsize 64k` - 64KB RAM
- `-sl0 lang` - Language card in slot 0
- `-flop1 dos33.dsk` - Boot disk

### NMI in MAME

MAME maps NMI to a key (varies by configuration).

**Default:** `F1` (might need mapping)

To configure:
1. **Tab** key (in emulator)
2. **Input (this Machine)**
3. Find **NMI** and map to desired key

### Disk Images

MAME uses `.dsk` files:

```bash
# Create blank image
chdman createhd -o blank.dsk -chs 35,1,16 -ss 256
```

Or use pre-formatted DOS 3.3 images.

## Virtual II (macOS)

### Installation

1. Download from http://www.virtualii.com/
2. Install the app
3. Launch Virtual II

### Configuration

1. **Preferences → Peripherals**
2. **Slot 1:** Language Card
3. **Disk II:** Slot 6

### NMI Support

Virtual II supports NMI via:
- **Menu:** Debug → NMI
- **Hotkey:** `⌘ + N` (Command-N)

### Loading PMWC

1. Insert DOS 3.3 disk (drag .dsk file to drive 1)
2. Boot
3. Load and run PMWC
4. Test with `⌘ + N`

## LinApple (Linux)

Fork of AppleWin for Linux.

### Installation

```bash
# Ubuntu/Debian
sudo apt-get install linapple

# Or build from source:
git clone https://github.com/linappleii/linapple
cd linapple
make
sudo make install
```

### Configuration

Edit `~/.linapple/linapple.conf`:

```ini
[Memory]
Ram = 64
Slot0 = Language Card

[Disk]
Disk1 = /path/to/dos33.dsk
Disk2 = /path/to/snapshot.dsk
```

### NMI Key

Check `linapple.conf` for NMI mapping:

```ini
[Input]
NMI = F12
```

## MicroM8 (Multi-Platform)

Modern, actively developed emulator.

### Installation

Download from https://paleotronic.com/software/microm8/

Available for Windows, macOS, Linux.

### Features

- Excellent accuracy
- Modern UI
- Built-in debugger
- Snapshot support (emulator snapshots, not PMWC)

### NMI Configuration

1. **Settings → Input**
2. Map NMI to key (e.g., `F12`)

### Disk Management

MicroM8 has excellent disk management:
- Drag-drop disk images
- Create blank disks in UI
- Multiple disk formats supported

## Creating Disk Images

### DOS 3.3 Blank Disk

Most emulators can create blank disks, or download from:
- Apple II archive sites
- DOS 3.3 System Master images

### Format in Emulator

After creating blank `.dsk`:

```
]INIT HELLO
```

This initializes a DOS 3.3 filesystem.

### Adding Files to Disk Images

#### Using AppleCommander (Recommended)

Java tool for manipulating Apple II disk images.

**Download:** https://applecommander.github.io/

```bash
# Add file to disk
java -jar AppleCommander.jar -p disk.dsk PMWC.OBJ BIN 0x804A < pmwc.obj

# Extract file from disk
java -jar AppleCommander.jar -g disk.dsk PMWC.OBJ > pmwc.obj

# List catalog
java -jar AppleCommander.jar -l disk.dsk
```

#### Using CiderPress (Windows/macOS)

GUI tool for disk images.

**Download:** https://a2ciderpress.com/

1. Open disk image
2. Add files via drag-drop or Import
3. Set file type (Binary, load address $804A)
4. Save

## Testing PMWC Features

### Test Script

Create a simple BASIC program to test:

```basic
10 PRINT "POOR MAN'S WILDCARD TEST"
20 PRINT "PRESS NMI TO SNAPSHOT"
30 SCORE = 0
40 SCORE = SCORE + 1
50 PRINT "SCORE: ";SCORE
60 GOTO 40
```

Run it, press NMI, save snapshot, reload, verify SCORE continues.

### Expected Behavior

1. **Load PMWC:** No errors, "INSTALLED" message
2. **Press NMI:** Menu appears instantly
3. **RESUME:** Returns to program seamlessly
4. **SAVE IMAGE:** Disk activity for ~60 seconds (fast in emulators!)
5. **LOAD IMAGE:** Restores exact state

### Common Emulator Issues

**"Too fast" - Disk I/O instant:**
- Normal in emulators
- Real hardware takes 45-60 seconds
- Emulator: <1 second

**Timing issues:**
- Some programs are timing-sensitive
- PMWC should work fine
- If issues, check emulator CPU speed settings

**Screen doesn't restore:**
- Try SET SCREEN option
- Some emulators handle soft switches differently
- Usually cosmetic only

## Debugging with Emulators

### Built-in Debuggers

Most emulators have debuggers:

**AppleWin:**
- Press `F7` to enter debugger
- Set breakpoints: `BP 804A`
- Step: `T` (trace)
- Exit: `G` (go)

**MAME:**
- Start with `-debug` flag
- `bp 804a` - breakpoint
- `g` - go
- `step` - single step

### Examining PMWC Code

Set breakpoint at entry:
```
BP 804A
G
```

Watch memory:
```
D 804A 80FF
```

Watch NMI vector:
```
D FFFA FFFB
```

Should show: `CE FE` (points to $FECE after installation)

## Performance Testing

### Snapshot Time

Real hardware: ~2ms
Emulators: <1ms (nearly instant)

### Save/Load Time

Real hardware: ~45-60 seconds
Emulators: <1 second (disk I/O is instant)

This is actually GOOD for testing! Fast iteration.

## Hybrid Testing (Emulator → Real Hardware)

Workflow:

1. **Develop in emulator** (fast iteration)
2. **Export disk image** (snapshot.dsk)
3. **Transfer to real disk** (using ADTPro, etc.)
4. **Test on real Apple II** (verify timing, hardware)

### ADTPro for Disk Transfer

**ADTPro** (Apple Disk Transfer ProDOS) transfers disk images to real disks.

**Website:** https://adtpro.com/

Requires:
- Apple II with serial port or audio in/out
- PC running ADTPro server
- Null modem cable or audio cable

## Emulator-Specific Tips

### AppleWin

- **Fastest** for development
- Use breakpoints extensively
- Watch window for variables
- Step through NMI handler

### MAME

- **Most accurate** to real hardware
- Use for final testing
- Check timing behavior
- Verify disk I/O

### Virtual II

- **Best for Mac users**
- Good balance of speed and accuracy
- Native macOS app
- Great for casual use

## Creating Shareable Disk Images

To share PMWC with others:

1. **Create fresh DOS 3.3 disk image**
2. **Add PMWC binary** (AppleCommander or CiderPress)
3. **Add HELLO program:**
   ```basic
   10 PRINT CHR$(4);"BLOAD PMWC V2-5,A$804A"
   20 CALL 32842
   ```
4. **Save as HELLO**
5. **Distribute .dsk file**

Users can boot and run immediately!

## Video Recording

### Recording Emulator Sessions

**AppleWin:**
- Use OBS Studio or similar
- Record window or full screen

**MAME:**
- Built-in video recording: `-record output.avi`

**Tips:**
- Record PMWC installation
- Demonstrate snapshot/restore
- Show disk save/load process
- Create tutorial videos

## Further Resources

### Emulator Documentation

- **AppleWin:** https://github.com/AppleWin/AppleWin/wiki
- **MAME:** https://docs.mamedev.org/
- **Virtual II:** http://www.virtualii.com/
- **MicroM8:** https://paleotronic.com/software/microm8/

### Disk Image Tools

- **AppleCommander:** https://applecommander.github.io/
- **CiderPress:** https://a2ciderpress.com/
- **ADTPro:** https://adtpro.com/

### Apple II Resources

- **AppleWin Forum:** https://github.com/AppleWin/AppleWin/discussions
- **Comp.sys.apple2:** Classic newsgroup (archived)
- **/r/apple2:** Reddit community

## See Also

- `USER_GUIDE.md` - How to use PMWC
- `BUILD_GUIDE.md` - Building from source
- `ARCHITECTURE.md` - Technical details

---

**Happy emulating! Experience 1985 computing with modern conveniences!**
