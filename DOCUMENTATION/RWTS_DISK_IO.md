# RWTS - Read/Write Track/Sector Disk I/O

## Overview

**RWTS** stands for **Read/Write Track/Sector** - the low-level disk I/O subsystem used by Apple DOS 3.3 and adopted by Poor Man's Wildcard.

PMWC includes its own RWTS implementation that:
- Bypasses DOS file system overhead
- Provides direct track/sector access
- Handles GCR encoding/decoding
- Manages disk controller hardware

This allows PMWC to save/load memory snapshots quickly and reliably.

## Apple II Disk Format Basics

### Physical Disk Structure

A 5.25" floppy disk on the Apple II:
- **35 tracks** (numbered 0-34)
- **16 sectors per track** (numbered 0-15)
- **256 bytes per sector**
- **Total capacity:** 35 × 16 × 256 = 143,360 bytes (140KB)

### Track Organization

```
Track 0: Boot sector and disk parameters
Track 1-2: DOS 3.3 code and buffers
Track 3-34: File data or free space
```

PMWC uses tracks 3-34 for snapshot storage.

### Sector Interleaving

Sectors are NOT written sequentially on the disk. DOS 3.3 uses 10-sector interleaving:

```
Physical order on disk:
  0, 7, 14, 6, 13, 5, 12, 4, 11, 3, 10, 2, 9, 1, 8, 15

Logical order:
  0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
```

This allows the 6502 enough time to process data between sector reads without waiting for a full disk rotation.

## GCR Encoding

### The Problem: Disk Hardware Limitations

The Apple II disk controller can only reliably write certain bit patterns. Raw binary data might contain sequences the hardware can't handle.

**Prohibited patterns:**
- More than two consecutive zero bits
- Sequences that look like synchronization bytes

### The Solution: Group Code Recording (GCR)

GCR encodes 8-bit bytes into special "nibbles" that are safe for the hardware.

#### 6-and-2 Encoding

DOS 3.3 uses "6-and-2" encoding:
- Each 8-bit byte → 2 "nibbles" (disk bytes)
- Three 8-bit bytes → Four nibbles
- 256 bytes → 342 nibbles

**Encoding table** (from PMWC V2-5.S, line 813):
```assembly
HBA29:  ; Byte → Nibble translation
  HEX 96979A9B9D9E9FA6A7ABACADAEAFB2B3
  HEX B4B5B6B7B9BABBBC BDBEBFCBCDCECFD3
  HEX D6D7D9DADBDCDDDE DFE5E6E7E9EAEBEC
  HEX EDEEEFF2F3F4F5F6 F7F9FAFBFCFDFEFF
```

All these nibbles have the property: **no more than 2 consecutive zero bits**.

#### Decoding Table (ARMDEL table)

To decode, PMWC uses the inverse table:
```assembly
; This table maps nibbles back to bytes
; Located in ROM or calculated at runtime
```

### Nibble Encoding Process (PRENIB)

From PMWC V2-5.S, lines 552-573:

```assembly
PRENIB:
  LDX #$00
  LDY #$02
HB804:
  DEY
  LDA ($3E),Y       ; Get source byte
  LSR               ; Extract 2 high bits
  ROL HBC00,X       ; Store in buffer
  LSR               ; Extract 2 more bits
  ROL HBC00,X
  STA HBB00,Y       ; Store remaining 6 bits
  INX
  CPX #$56          ; 86 iterations (256 bytes → 342 nibbles)
  BCC HB804
  LDX #$00
  TYA
  BNE HB804

  ; Mask the high-order checksum bytes
  LDX #$55
HB81E:
  LDA HBC00,X
  AND #$3F          ; Keep only 6 bits
  STA HBC00,X
  DEX
  BPL HB81E
  RTS
```

**How it works:**
1. Take 256 bytes of data
2. Split each byte into 6 + 2 bits
3. Group the 2-bit portions separately
4. XOR consecutive bytes for checksum
5. Translate all bytes through GCR table

### Nibble Decoding Process (HB8C2)

From PMWC V2-5.S, lines 644-657:

```assembly
HB8C2:
  LDY #$00
HB8C4:
  LDX #$56
HB8C6:
  DEX
  BMI HB8C4
  LDA HBB00,Y       ; Get 6-bit portion
  LSR HBC00,X       ; Get 2-bit portion
  ROL               ; Combine
  LSR HBC00,X
  ROL
  STA ($3E),Y       ; Store decoded byte
  INY
  CPY $26           ; Byte count
  BNE HB8C6
  RTS
```

Reverses the encoding process.

## Sector Format on Disk

Each sector consists of:

### 1. Address Field

```
D5 AA 96          ; Address prologue
VV VV             ; Volume number (GCR encoded, twice)
TT TT             ; Track number (GCR encoded, twice)
SS SS             ; Sector number (GCR encoded, twice)
CC CC             ; Checksum (GCR encoded, twice)
DE AA EB          ; Address epilogue
```

### 2. Data Field

```
D5 AA AD          ; Data prologue
[342 bytes]       ; Nibblized data (encodes 256 bytes)
CC                ; Data checksum
DE AA EB          ; Data epilogue
```

### 3. Gap

Self-sync bytes (usually $FF) to give the drive time to process.

## RWTS Parameter Block

PMWC uses a parameter block at $DFB8 to pass information to RWTS:

```assembly
PARM = $DFB8
  +$00: Slot * 16         ; Disk controller slot (usually $60 for slot 6)
  +$01: Drive             ; Drive number (1 or 2)
  +$02: Volume            ; Volume number (0 = any)
  +$03: Track             ; Track number (0-34)
  +$04: Sector            ; Sector number (0-15)
  +$05: DCT pointer low   ; Device Characteristics Table (usually $DFCB)
  +$06: DCT pointer high
  +$07: Not used
  +$08: Buffer pointer low ; Where to read/write data
  +$09: Buffer pointer high
  +$0A: Not used
  +$0B: Byte count        ; Always $00 (256 bytes)
  +$0C: Command           ; 1=read, 2=write
  +$0D: Error code        ; Returned error (0=success)
```

### Example: Read Track 10, Sector 5 to $4000

```assembly
LDA #$60
STA PARM+$00      ; Slot 6
LDA #$01
STA PARM+$01      ; Drive 1
LDA #$00
STA PARM+$02      ; Any volume
LDA #$0A
STA PARM+$03      ; Track 10
LDA #$05
STA PARM+$04      ; Sector 5
LDA #$CB
STA PARM+$05      ; DCT at $DFCB
LDA #$DF
STA PARM+$06
LDA #$00
STA PARM+$08      ; Buffer at $4000
LDA #$40
STA PARM+$09
LDA #$00
STA PARM+$0B      ; 256 bytes
LDA #$01
STA PARM+$0C      ; Read command

LDY #<PARM
LDA #>PARM
JSR RWTS          ; Call RWTS
BCS ERROR         ; Carry set = error
; Data now in $4000-$40FF
```

## RWTS Entry Point

From PMWC V2-5.S, line 842:

```assembly
RWTS:
  STY $48         ; Save parameter block pointer
  STA $49
  LDY #$02
  STY H06F8       ; Retry counter = 2
  LDY #$04
  STY H04F8       ; Sector retry counter = 4
  ...
```

The main RWTS entry point:
1. Saves parameter pointer
2. Initializes retry counters
3. Seeks to the requested track
4. Reads or writes the sector
5. Returns with carry clear (success) or set (error)

## Disk Controller Hardware

The Apple II disk controller is at $C0E0-$C0EF for slot 6:

### Key Soft Switches

```assembly
$C0E0,X  ; Phase 0 off
$C0E1,X  ; Phase 0 on
$C0E2,X  ; Phase 1 off
$C0E3,X  ; Phase 1 on
$C0E4,X  ; Phase 2 off
$C0E5,X  ; Phase 2 on
$C0E6,X  ; Phase 3 off
$C0E7,X  ; Phase 3 on
$C0E8,X  ; Motor off
$C0E9,X  ; Motor on
$C0EA,X  ; Drive 1 select
$C0EB,X  ; Drive 2 select
$C0EC,X  ; Q6 low (read mode)
$C0ED,X  ; Q6 high (write mode)
$C0EE,X  ; Q7 low (load mode)
$C0EF,X  ; Q7 high (shift mode)
```

Where X = slot * 16 (so slot 6 = $60, making addresses $C0E0-$C0EF)

### Reading Data

To read a byte from disk:

```assembly
LDA $C0EC,X      ; Q6 low, Q7 low = read mode
WAIT:
  LDA $C0EC,X    ; Read data register
  BPL WAIT       ; Wait for high bit (data ready)
; A now contains the byte from disk
```

### Writing Data

To write a byte to disk:

```assembly
LDA #$FF
STA $C0EF,X      ; Q7 high = write mode
LDA data_byte
STA $C0ED,X      ; Q6 high, write data
LDA $C0EC,X      ; Q6 low, latch data
```

## Seek Algorithm (SEEKABS)

From PMWC V2-5.S, lines 753-796:

```assembly
SEEKABS:
  STX $2B         ; Save slot
  STA $2A         ; Save target track
  CMP H0478       ; Compare to current track
  BEQ HB9FC       ; Already there? Done.

  ; Calculate direction and distance
  LDA H0478       ; Current track
  SEC
  SBC $2A         ; Subtract target
  BCS HB9C0       ; Branch if positive (move inward)

  ; Moving outward (higher track number)
  EOR #$FF
  INC H0478
  BCC HB9C5

HB9C0:
  ; Moving inward (lower track number)
  ADC #$FE
  DEC H0478

HB9C5:
  ; Step the drive head
  ...
  JSR ARMDEL      ; Delay for stepper motor
  ...
```

### Stepper Motor Control

The disk drive head is moved using a stepper motor with 4 phases:

```
Phase 0: Between tracks 0-1
Phase 1: Between tracks 1-2
Phase 2: Between tracks 2-3
Phase 3: Between tracks 3-4 (then repeat)
```

To move one track:
1. Turn on next phase
2. Wait for motor to settle
3. Turn off previous phase
4. Update track counter

The ARMDEL routine provides the necessary delay for the mechanical head movement.

## PMWC Save/Load Implementation

### Save Memory Snapshot (SAVED)

From PMWC 2.5 MAIN.S, lines 196-202:

```assembly
SAVED:
  LDA #$02        ; Command = write
  JSR RORW        ; Read or write routine
  JMP BEGIN       ; Back to menu
```

### Load Memory Snapshot (LOADD)

```assembly
LOADD:
  LDA #$01        ; Command = read
  JSR RORW
  JMP BEGIN
```

### The RORW (Read Or Write) Routine

From PMWC 2.5 MAIN.S, lines 204-232:

```assembly
RORW:
  STA COMND       ; Set command (1=read, 2=write)
  LDA #$03
  STA TRACK       ; Start at track 3
  LDA #$00
  STA BUFF        ; Buffer at $0800
  LDA #$08
  STA BUFF+1

RWLOOP:
  LDA #$0F
  STA SECTOR      ; Start at sector 15 (backwards)

RWLOOP1:
  LDY #<PARM
  LDA #>PARM
  JSR RWTS        ; Read or write sector
  BCS DSKERR      ; Error? Beep and return.

INCAG:
  INC BUFF+1      ; Next page of memory
  LDA BUFF+1
  CMP #$D9        ; Reached $D900?
  BEQ DNRW        ; Done.

  AND #$F0
  CMP #$C0        ; Skip $C000-$CFFF (I/O space)
  BEQ INCAG

  DEC SECTOR      ; Previous sector
  BPL RWLOOP1

  INC TRACK       ; Next track
  BNE RWLOOP

DNRW:
  RTS             ; Done

DSKERR:
  JSR BELL        ; Beep twice on error
  JSR BELL
  RTS
```

**How it works:**

1. **Start position:** Track 3, Sector 15, Buffer $0800
2. **Write loop:**
   - Write current buffer page to current sector
   - Increment buffer pointer
   - Skip $C000-$CFFF (I/O space, can't save)
   - Decrement sector (15, 14, 13, ... 0)
   - When sector wraps, increment track
   - Continue until buffer reaches $D900

3. **Memory coverage:**
   - $0800-$BFFF: Main program memory
   - $C000-$CFFF: Skipped (I/O)
   - $D000-$D8FF: Some language card areas

4. **Disk usage:**
   - Approximately 209 pages × 256 bytes/page = 53,504 bytes
   - 53,504 ÷ 256 bytes/sector = 209 sectors
   - 209 sectors ÷ 16 sectors/track = 13.06 tracks
   - So tracks 3-16 are used (about 14 tracks)

## Error Handling

RWTS can return various error codes in PARM+$0D:

```
$00: No error
$10: Write error
$20: Volume mismatch
$40: Drive error (timeout)
```

PMWC's error handling is minimal:
- On disk error during save/load: Beep twice, return to menu
- On NMI during disk I/O: Undefined behavior (probably crash)

## Performance Analysis

### Read Performance

Typical sector read time:
```
Seek time: 200ms (worst case, track 0 to 34)
Rotation: 200ms (worst case, just missed sector)
Read: 60ms (actual data transfer)
Total worst case: 460ms per sector
```

For a full snapshot:
```
209 sectors × 60ms (already on track) = 12.5 seconds (ideal)
209 sectors × 260ms (average) = 54 seconds (realistic)
```

### Write Performance

Similar to read, but write requires:
1. Seek to track
2. Wait for sector
3. Write address field
4. Write data field
5. Verify (optional)

PMWC doesn't verify writes, so write time ≈ read time.

**Typical save/load time: 45-60 seconds**

## Comparison to DOS File I/O

| Feature | PMWC RWTS | DOS 3.3 Files |
|---------|-----------|---------------|
| Overhead | Minimal | File catalog, track map |
| Speed | Fast (~55s for 53KB) | Slow (~90s for same) |
| Fragmentation | None | Can fragment |
| Directory | No | Yes |
| Random access | Yes | Yes |
| File names | No | Yes |

PMWC trades file management features for speed and simplicity.

## Limitations and Caveats

1. **No Verify** - PMWC doesn't verify writes, so disk errors could corrupt snapshots
2. **No Bad Sector Handling** - Assumes all sectors are good
3. **Fixed Location** - Always uses tracks 3+, could conflict with other data
4. **No Write Protection** - Doesn't check if disk is write-protected first
5. **Single Drive** - Uses same drive for all operations

## Advanced Topics

### Custom RWTS Modifications

You could modify PMWC's RWTS to:
- Add verify-after-write
- Implement bad sector skipping
- Use different track allocation
- Compress data before writing
- Add encryption

### Disk Copy Protection

Many commercial programs used custom RWTS to implement copy protection:
- Non-standard sector counts
- Intentional read errors
- Custom GCR encoding
- Half-tracks

PMWC's standard RWTS can't handle these, which is fine since it's saving its own data format.

## References

- **Beneath Apple DOS:** By Don Worth and Pieter Lechner (the bible of DOS internals)
- **Understanding the Apple II:** By Jim Sather (hardware details)
- **The DOS Manual:** Apple Computer, Inc. (RWTS specification)

## See Also

- `ARCHITECTURE.md` - System overview
- `NMI_HANDLER.md` - Snapshot mechanism
- `DISK_FORMAT.md` - Detailed disk format specification
- `CODE_ANNOTATIONS/RWTS_ANNOTATED.S` - Annotated RWTS source
