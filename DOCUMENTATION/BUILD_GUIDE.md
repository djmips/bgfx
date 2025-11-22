# Build Guide - Assembling Poor Man's Wildcard from Source

## Overview

This guide explains how to build Poor Man's Wildcard V2.5 from the assembly language source files. Since this is vintage 1985 code, the build process uses period-appropriate tools.

## Source Files

The repository contains both monolithic and modular source:

###Monolithic Version (Recommended for Building)

**PMWC V2-5.S** - Complete program in one file
- Origin: $804A
- Size: ~6KB when assembled
- Includes: Loader, main code, RWTS, NMI handler

### Modular Version (For Development)

- **PMWC 2.5 LOADER.S** - Installation code
- **PMWC 2.5 MAIN.S** - Menu and UI
- **PMWC 2.5 RWTS.S** - Disk I/O (may have encoding issues)
- **PMWC 2.5 SEARCH.S** - Memory search utility

## Build Requirements

### Option 1: Period-Correct Assembly (Apple II)

**Hardware needed:**
- Apple II, II+, IIe, or compatible
- 64K RAM
- Disk drive
- Assembler disk

**Software needed:**
- **Merlin Assembler** (recommended)
  - Most popular assembler of the era
  - Supports all PMWC directives
  - Version 8.0 or later

- **Alternatives:**
  - LISA Assembler 2.5+
  - S-C Macro Assembler
  - Big Mac/Merlin Pro

### Option 2: Modern Cross-Assembly

**Software needed:**
- **cc65** suite (modern, free)
  - Includes ca65 assembler
  - Can target 6502
  - Available for Windows/Mac/Linux

- **Merlin32** (modern Merlin clone)
  - Free, cross-platform
  - Compatible with original Merlin syntax
  - Download: https://www.brutaldeluxe.fr/products/crossdevtools/merlin/

- **ACME Cross-Assembler**
  - Another modern option
  - May require syntax modifications

## Building with Merlin (Apple II)

### Step 1: Prepare Your Disk

1. Boot Merlin assembler disk
2. Insert source disk in drive 2
3. Format a destination disk for object code

### Step 2: Load Source

```
MENU command or:
/PMWC V2-5.S
```

This loads the source file into the Merlin editor.

### Step 3: Assemble

From Merlin menu:
```
ASM - Assemble
```

Or from command line:
```
]BRUN MERLIN.SYSTEM
ASM PMWC V2-5
```

### Step 4: Check for Errors

Merlin will display errors if any:
```
*** ERROR AT LINE 123
    UNDEFINED SYMBOL: FOOBAR
```

Common issues:
- **Undefined symbol**: Typo or missing EQU
- **Phasing error**: ORG/OBJ mismatch
- **Value error**: Expression out of range

### Step 5: Save Object Code

After successful assembly:
```
SAVE PMWC.OBJ
```

This creates a binary file that can be BLOADed and executed.

### Step 6: Create Bootable Disk

To make PMWC load automatically:

1. Format DOS 3.3 disk
2. Copy PMWC.OBJ to disk
3. Create HELLO program:
   ```basic
   10 PRINT "LOADING POOR MAN'S WILDCARD..."
   20 PRINT CHR$(4);"BLOAD PMWC.OBJ,A$804A"
   30 CALL 32842
   ```
4. Save as HELLO:
   ```
   SAVE HELLO
   ```

Now it boots automatically!

## Building with Merlin32 (Modern)

### Installation

1. Download Merlin32 from:
   https://www.brutaldeluxe.fr/products/crossdevtools/merlin/

2. Extract to a folder

3. Add to PATH (optional)

### Syntax Adjustments

Merlin32 mostly compatible, but check:

**Line endings:**
- Original files may have Apple II line endings
- Convert to Unix/Windows format if needed

**Directives:**
- Most Merlin directives work
- LST, ORG, OBJ, EQU, DFB, ASC, HEX all supported

### Build Command

```bash
merlin32 -V "PMWC V2-5.S"
```

Flags:
- `-V` : Verbose output
- `-C` : Case-sensitive labels (optional)

Output:
```
PMWC V2-5.BIN - Binary object file
PMWC V2-5.LST - Assembly listing
```

### Testing

Use an Apple II emulator (see EMULATION_GUIDE.md) to test the built binary.

## Building with CC65

### Installation

```bash
# Ubuntu/Debian
sudo apt-get install cc65

# macOS (Homebrew)
brew install cc65

# Windows
# Download from: https://cc65.github.io/
```

### Syntax Conversion

CC65 uses different syntax. You'll need to convert:

**Original (Merlin):**
```assembly
LABEL EQU $1234
      ORG $8000
      LDA #$00
      ASC "HELLO"
      HEX 0D
```

**CC65 equivalent:**
```assembly
LABEL = $1234
      .org $8000
      lda #$00
      .byte "HELLO"
      .byte $0D
```

Major differences:
- `.org` instead of `ORG`
- `.byte` instead of `DFB`
- ` = ` instead of `EQU`
- `"string"` instead of `ASC`
- Lowercase mnemonics (optional)

### Build Script

```bash
#!/bin/bash
ca65 -t apple2 pmwc.s -o pmwc.o
ld65 -t apple2 pmwc.o -o pmwc.bin
```

## Assembler Directive Reference

### ORG - Origin Address

```assembly
ORG $8000        ; Code starts at $8000
```

Sets the assembly address. Code will be assembled as if it's at this address.

### OBJ - Object Address

```assembly
OBJ $8000        ; Object code goes to $8000
```

Sets where the object code should be loaded. Usually same as ORG, but can differ for relocatable code.

### EQU - Equate

```assembly
SCREEN EQU $0400 ; Define constant
```

Defines a symbol with a constant value.

### DFB - Define Byte

```assembly
TABLE DFB $01,$02,$03   ; Three bytes
```

Stores byte values in memory.

### ASC - ASCII String

```assembly
MSG ASC "HELLO"         ; ASCII string
```

Stores ASCII text (high bit clear).

### INV - Inverse Video String

```assembly
MSG INV "HELLO"         ; Inverse video
```

Stores ASCII with high bit set (appears inverse on Apple II).

### HEX - Hexadecimal Data

```assembly
DATA HEX 0102030405     ; Hex bytes
```

Stores hexadecimal data directly.

### LST - Listing Control

```assembly
LST OFF                 ; Disable listing
LST ON                  ; Enable listing
```

Controls whether assembly listing is generated.

### DS - Define Storage

```assembly
BUFFER DS 256           ; Reserve 256 bytes
```

Reserves space without initializing.

## Memory Map Planning

When building, keep track of memory usage:

```
$0000-$00FF   Zero page (avoid! Used by DOS and PMWC)
$0100-$01FF   Stack (avoid!)
$0200-$02FF   Input buffer (avoid!)
$0300-$03FF   DOS vectors (careful!)
$0400-$07FF   Text screen (can use if no display)
$0800-$95FF   Free RAM (safe for code)
$9600-$BFFF   DOS 3.3 (avoid!)
$C000-$CFFF   I/O (don't use for code!)
$D000-$FFFF   Language card / ROM
```

PMWC uses:
- $804A-$8xxx for installer
- $D000-$DFFF for runtime (in language card)

## Build Verification

### Checklist

After building, verify:

1. **File size**
   - PMWC V2-5 should be ~6KB
   - Check with: `ls -l` or Apple II `CATALOG`

2. **Load address**
   - Should load at $804A (32842 decimal)
   - Verify in assembler listing

3. **Entry point**
   - First instruction at $804A should be `JSR INIT` ($20,$2F,$FB)

4. **Symbols defined**
   - All EQUs resolved
   - No "undefined symbol" errors

5. **Checksums** (if available)
   - Compare with known good build
   - Use Apple II `FP` (fingerprint) utility

### Test Program

Minimal test in BASIC:

```basic
10 PRINT "LOADING PMWC..."
20 PRINT CHR$(4);"BLOAD PMWC.OBJ,A$804A"
30 PRINT "CALLING $804A..."
40 CALL 32842
50 PRINT "RETURNED (SHOULD NOT SEE THIS IF INSTALLED)"
```

If successful, you'll see:
```
POOR MAN'S WILDCARD V2.5
BY ROBIN HOOD
COPYRIGHT 1984
BY SHOE STRING ENTERPRISES

POOR MAN'S WILDCARD IS INSTALLED
AND READY TO USE !
```

## Troubleshooting

### Error: "SYNTAX ERROR IN LINE X"

- Check for typos in opcodes (LDA, STA, etc.)
- Verify addressing modes: `LDA #$00` vs `LDA $00`
- Make sure labels are defined before use

### Error: "VALUE OUT OF RANGE"

- Immediate values must be 8-bit: `LDA #$00` to `LDA #$FF`
- 16-bit addresses OK: `JMP $1234`
- Check for math errors: `LDA #256` won't work!

### Error: "PHASING ERROR"

This means the assembler made two passes and got different results.

Common causes:
- Forward references with wrong size
- ORG/OBJ mismatch
- Conditional assembly issues

Fix:
- Use explicit addressing: `JMP $1234` not `JMP 1234`
- Check ORG statements

### Crashes When Run

- Verify entry point address
- Check INIT routine exists and works
- Make sure language card code is copied correctly
- Test with simple "JSR INIT; RTS" first

### "16 RAM CARD NOT IN SLOT ONE!" Message

This is expected if no RAM card! It means code assembled correctly.

To test without RAM card:
- Comment out RAM test in source
- Or use emulator with RAM card support

## Advanced Topics

### Optimizing Assembly

Tips for smaller/faster code:

**Use zero page:**
```assembly
; Slower
LDA $1234
; Faster
LDA $12        ; Zero page access
```

**Inline short routines:**
```assembly
; Instead of JSR for one instruction
LDA #$00
; Just repeat it
```

**Use RTS tricks:**
```assembly
; LPRINT pushes return address, modifies it
; Very clever but hard to maintain!
```

### Relocatable Code

To make code position-independent:

```assembly
; Don't use absolute addresses
LDA LABEL       ; Assembler will fix this

; Use relative branches
BNE LOOP        ; Always relative

; For data, calculate offset
LDA TABLE,X     ; Base + offset
```

### Conditional Assembly

Some assemblers support:

```assembly
DEBUG EQU 1

 DO DEBUG
   JSR PRINT_DEBUG
 FIN
```

Only includes debug code if DEBUG=1.

### Macros

Advanced assemblers allow macros:

```assembly
 MAC PUSH_AXY
   PHA
   TXA
   PHA
   TYA
   PHA
 <<<

; Use it:
 PUSH_AXY
```

Expands to three PHA instructions.

## Creating Distribution Disks

### Master Disk Layout

```
Track 0: Boot sector
Track 1-2: DOS 3.3
Track 3: PMWC.OBJ, HELLO program, README
Track 4-34: Free for snapshots
```

### DOS 3.3 Boot Disk

```
]INIT HELLO
]BSAVE PMWC.OBJ,A$804A,L$1800
]SAVE HELLO
]CATALOG
```

### Manual Installation

Users can manually install:
```
LOAD HELLO
LIST
(shows how to load and run)
RUN
```

## Source Code Documentation

Consider adding:

### Header Comments

```assembly
**********************************************
* POOR MAN'S WILDCARD V2.5
* BY DAVID GALLOWAY
* COPYRIGHT 1984-85 SHOE-STRING ENTERPRISES
*
* ASSEMBLY NOTES:
* - Assemble with Merlin 8.0+
* - Origin: $804A
* - Requires: 16K RAM card in slot 1
**********************************************
```

### Section Markers

```assembly
**********************************************
* INITIALIZATION ROUTINE
**********************************************
INIT: ...

**********************************************
* NMI HANDLER
**********************************************
INTER: ...
```

### Inline Comments

```assembly
LDA #$00
STA ORGNL        ; Zero low byte
STA DESTL        ; of both pointers
```

## Version Control

For modern development:

```bash
git init
git add *.S
git commit -m "Initial commit - PMWC V2.5 source"
```

Tag releases:
```bash
git tag v2.5
```

## Further Reading

- `ARCHITECTURE.md` - System design
- `CODE_ANNOTATIONS/` - Annotated source
- `EMULATION_GUIDE.md` - Testing in emulators

## Build Tools Reference

### Merlin Assembler
- **Website:** Vintage software archives
- **Manual:** Merlin manual PDF (search archives)
- **Compatibility:** Apple II series

### Merlin32
- **Website:** https://www.brutaldeluxe.fr/
- **Platforms:** Windows, macOS, Linux
- **License:** Free

### CC65
- **Website:** https://cc65.github.io/
- **Platforms:** Windows, macOS, Linux
- **License:** Free, open source

---

**Happy assembling! May your builds be bug-free and your snapshots stable!**
