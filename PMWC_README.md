# Poor Man's Wildcard V2.5

**An Apple II snapshot program requiring no more than an NMI button and a 16K RAM card.**

This repository contains the source code from a disk recovered from 1985, archived in 2020, and comprehensively documented in 2025.

![Poor Man's Wildcard Running](WorkingImage.jpg)
*Poor Man's Wildcard running in an Apple II emulator*

## What is Poor Man's Wildcard?

Poor Man's Wildcard is a **save-state/snapshot utility** for the Apple II computer, written by David Galloway (pseudonym: Robin Hood) in 1984-1985. It allows you to:

- 🕹️ **Freeze** your computer at any moment by pressing an NMI button
- 💾 **Save** the complete system state to floppy disk
- ▶️ **Resume** execution exactly where you left off
- 🔄 **Load** previously saved states to return to that exact moment

Think of it as modern emulator "save states" - but implemented in 6KB of 6502 assembly code in 1985!

## Features

- **Non-invasive**: Works with almost any Apple II software
- **Fast**: Snapshot in ~2ms, save to disk in ~60 seconds
- **Complete**: Saves all CPU registers, zero page, stack, and memory
- **Transparent**: Programs have no idea they were interrupted
- **Menu-driven**: Simple interface for save/load/resume operations

## Quick Start

### For Users

Want to try it? See **[DOCUMENTATION/USER_GUIDE.md](DOCUMENTATION/USER_GUIDE.md)** and **[DOCUMENTATION/EMULATION_GUIDE.md](DOCUMENTATION/EMULATION_GUIDE.md)**

### For Developers

Want to build it? See **[DOCUMENTATION/BUILD_GUIDE.md](DOCUMENTATION/BUILD_GUIDE.md)**

### For the Curious

Want to understand how it works? See **[DOCUMENTATION/ARCHITECTURE.md](DOCUMENTATION/ARCHITECTURE.md)**

## Repository Contents

### Source Code (1985)

**Monolithic version:**
- `PMWC V2-5.S` - Complete program in one file

**Modular version:**
- `PMWC 2.5 LOADER.S` - Installation code
- `PMWC 2.5 MAIN.S` - Menu and UI
- `PMWC 2.5 RWTS.S` - Disk I/O routines
- `PMWC 2.5 SEARCH.S` - Memory search utility

**Utilities:**
- `LOADER SETUP.S` - DOS file I/O and catalog browser
- `SWEET 16 EXTENSIONS.S` - Extensions to Wozniak's SWEET 16
- `STEPPER.S` - Disk drive diagnostic tool

### Disk Images

- `DiskImage/065-B-wildcard-one-disk-error.dsk` - Working disk image with PMWC

### Documentation (2025)

**[Complete documentation](DOCUMENTATION/README.md)** including:

- 📖 **[User Guide](DOCUMENTATION/USER_GUIDE.md)** - How to install and use PMWC
- 🎮 **[Emulation Guide](DOCUMENTATION/EMULATION_GUIDE.md)** - Running in modern emulators
- 🏗️ **[Build Guide](DOCUMENTATION/BUILD_GUIDE.md)** - Assembling from source
- 🏛️ **[Architecture](DOCUMENTATION/ARCHITECTURE.md)** - System design and memory maps
- ⚡ **[NMI Handler](DOCUMENTATION/NMI_HANDLER.md)** - Deep dive into the snapshot mechanism
- 💿 **[RWTS Disk I/O](DOCUMENTATION/RWTS_DISK_IO.md)** - Disk format and GCR encoding
- 📝 **[Code Reading Guide](DOCUMENTATION/CODE_READING_GUIDE.md)** - Learn to read 6502 assembly

### Reference Materials

- `Reference/SATURN128MAN.pdf` - Saturn 128K RAM card manual

## System Requirements

### Hardware
- Apple II, II+, IIe, or compatible
- 48K RAM minimum (64K recommended)
- 16K RAM card (language card) in Slot 1
- NMI button (hardware mod or add-on)
- 5.25" disk drive

### Emulators (Recommended)
- **AppleWin** (Windows) - Best for development
- **izapple2** (Multi-platform) - Most compatible for PMWC
- **Virtual II** (macOS) - Native Mac app
- **MAME** (Multi-platform) - Maximum accuracy

See the [Emulation Guide](DOCUMENTATION/EMULATION_GUIDE.md) for setup instructions.

## Technical Highlights

- **Elegant interrupt handling** using NMI (Non-Maskable Interrupt)
- **Self-disarming handler** prevents re-entrant crashes
- **Complete CPU state preservation** (all registers, flags, stack)
- **Language card memory banking** for minimal footprint
- **Custom RWTS** (Read/Write Track/Sector) for fast disk I/O
- **GCR encoding/decoding** handled in assembly
- **~6KB resident footprint** - remarkably compact!

## Historical Significance

This code represents:
- **1985 programming techniques** - State-of-the-art for the era
- **Deep hardware knowledge** - Direct manipulation of CPU and peripherals
- **Elegant problem-solving** - Sophisticated design in severe constraints
- **Commercial software** - Published by Shoe-String Enterprises
- **Preserved history** - Recovered from 35-year-old floppy disk

The sophistication of this design is remarkable considering it was:
- Written entirely in 6502 assembly language
- Fits in just 6KB of code
- Debugged on real hardware (no emulators existed!)
- Created by a teenager using a pseudonym

## Building from Source

### Modern Cross-Assembly (Recommended)

```bash
# Using Merlin32
merlin32 -V "PMWC V2-5.S"

# Output: PMWC V2-5.BIN
```

### Period-Correct Assembly (Apple II)

```
]LOAD MERLIN
]ASM PMWC V2-5
```

See [BUILD_GUIDE.md](DOCUMENTATION/BUILD_GUIDE.md) for detailed instructions.

## Running in Emulator

### Quick Start with AppleWin

1. Download [AppleWin](https://github.com/AppleWin/AppleWin/releases)
2. Configure: Slot 0 = Language Card (16K)
3. Insert disk image: `065-B-wildcard-one-disk-error.dsk`
4. Boot and follow on-screen instructions
5. Press F12 (or configured NMI key) to activate snapshot menu

See [EMULATION_GUIDE.md](DOCUMENTATION/EMULATION_GUIDE.md) for all emulators.

## Menu Options

Once installed, press the NMI button to access:

- **SET SCREEN** - Toggle display modes
- **RESUME** - Return to interrupted program
- **BOOT DISK** - Reboot from disk
- **SAVE IMAGE** - Save snapshot to disk (~60 seconds)
- **LOAD IMAGE** - Load snapshot from disk (~60 seconds)
- **ENTER MONITOR** - Access machine language monitor

## Credits

### Original Author (1984-1985)
**David Galloway** (pseudonym: "Robin Hood")
- Copyright © 1984-1985 Shoe-String Enterprises
- All rights reserved

### Documentation (2025)
Comprehensive technical documentation created to preserve and explain this vintage software for modern developers, students, and retrocomputing enthusiasts.

### Community
Thanks to the Apple II preservation community for:
- Disk recovery and imaging
- Emulator development
- Historical preservation
- Technical resources and support

## Resources

### Apple II Emulators
- [AppleWin](https://github.com/AppleWin/AppleWin) - Windows
- [izapple2](https://github.com/ivanizag/izapple2) - Multi-platform
- [Virtual II](http://www.virtualii.com/) - macOS
- [MAME](https://www.mamedev.org/) - Multi-platform

### Development Tools
- [Merlin32](https://www.brutaldeluxe.fr/products/crossdevtools/merlin/) - Modern Merlin assembler
- [AppleCommander](https://applecommander.github.io/) - Disk image manipulation
- [CiderPress](https://a2ciderpress.com/) - Apple II archive utility

### Learning Resources
- [6502.org](http://www.6502.org/) - 6502 reference and tutorials
- *Understanding the Apple II* by Jim Sather - Hardware reference
- *Beneath Apple DOS* by Worth & Lechner - DOS internals

## License

This is vintage commercial software from 1984-1985. Copyright status after 40+ years is unclear.

This repository and documentation are provided for:
- ✅ Educational purposes
- ✅ Historical preservation
- ✅ Technical research
- ✅ Retrocomputing enthusiasm

## Contributing

Found an error or want to improve the documentation?

1. File an issue describing the problem or suggestion
2. Submit a pull request with improvements
3. Share your discoveries about the code

## See Also

- **[Complete Documentation Index](DOCUMENTATION/README.md)** - All documentation in one place
- **[Architecture Overview](DOCUMENTATION/ARCHITECTURE.md)** - How it all works
- **[NMI Handler Deep Dive](DOCUMENTATION/NMI_HANDLER.md)** - The heart of the snapshot system

---

**"Poor Man's Wildcard - Because time travel should be accessible to everyone."**

*Last updated: 2025*
