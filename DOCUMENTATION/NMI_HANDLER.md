# NMI Handler Mechanism - Technical Deep Dive

## What is NMI?

**NMI** stands for **Non-Maskable Interrupt** - a hardware interrupt that cannot be disabled by software.

### 6502 Interrupt Comparison

| Feature | IRQ (Interrupt Request) | NMI (Non-Maskable Interrupt) |
|---------|------------------------|------------------------------|
| Can be disabled | Yes (SEI instruction) | **No** |
| Vector location | $FFFE-$FFFF | **$FFFA-$FFFB** |
| Priority | Low | **High** |
| Typical use | Keyboard, timers | **Reset button, debugging** |
| Break flag | Set on BRK | **Clear** |

On the Apple II, NMI was rarely used in commercial software, making it perfect for a debugging/snapshot tool.

## Hardware: The NMI Button

To use Poor Man's Wildcard, you need an **NMI button** - a physical switch that:

1. Connects to the NMI pin on the 6502 CPU
2. When pressed, pulls the NMI line low (active low signal)
3. CPU finishes current instruction, then:
   - Pushes PC (program counter) to stack
   - Pushes P (processor status) to stack
   - Sets I flag (interrupt disable)
   - Loads PC from vector at $FFFA-$FFFB
   - Jumps to that address

### NMI Button Circuit (Typical)

```
                  +5V
                   |
                  [R]  (pull-up resistor, ~10K)
                   |
    Button         |
      [  ] --------+----> NMI pin (CPU pin 6)
       |
      GND
```

When button is pressed:
- NMI pin is pulled to ground
- CPU recognizes falling edge
- Interrupt sequence begins

## PMWC NMI Installation

### Step 1: Modify the NMI Vector

The 6502 expects the NMI handler address at $FFFA-$FFFB. On the Apple II, this is in ROM, so it can't be changed directly.

**PMWC's solution:** Modify the DESTINATION of the ROM vector.

Default Apple II NMI vector:
```
$FFFA: CD FE    ($FECD)
```

Points to $FECD, which in F8 ROM contains:
```
$FECD: 40       RTI    ; Just return from interrupt (does nothing)
```

This is part of the cassette tape I/O routine that was rarely used.

### Step 2: Patch the Target Location

PMWC replaces the code starting at $FECD with its own handler:

From **PMWC 2.5 LOADER.S** (lines 126-130, 207-221):

```assembly
LDX #LMOD             ; LMOD = 26 (length of modification)
STINT:
  LDA MONMOD,X
  STA INTER,X         ; INTER = $FECD
  DEX
  BPL STINT

...

MONMOD:               ; This code gets copied to $FECD
  RTI                 ; $FECD: Still RTI for compatibility
  BIT $C09B           ; $FECE: Enable RAM card, write mode
  BIT $C09B           ; $FED0: (need to hit twice)
  DEC NMIL            ; $FED2: Decrement NMI vector low byte
  JMP START           ; $FED5: Jump to snapshot code

BOOT1:                ; Also copied (for later use)
  LDA #>ROMB
  PHA
  LDA #<ROMB
  PHA
  PHA

RESUME:               ; Exit handler
  INC NMIL            ; $FEE1: Re-increment NMI vector
  BIT $C090           ; $FEE3: Turn off RAM card
EMOD:
  RTI                 ; $FEE6: Return from interrupt
```

### Step 3: Point NMI Vector to New Code

```assembly
LDA #<INTER+1         ; INTER+1 = $FECE (skip the RTI)
STA NMIL              ; NMIL = $FFFA
LDA #>INTER+1
STA NMIH              ; NMIH = $FFFB
```

Now when NMI occurs, the CPU will jump to $FECE, not $FECD.

## The Brilliant "Decrement Trick"

Notice this line:
```assembly
DEC NMIL              ; $FED2: Decrement NMI vector low byte
```

**Why decrement the NMI vector?**

This is a self-disarming mechanism:

1. **Initial state:**
   - NMIL ($FFFA) = $CE (low byte of $FECE)
   - NMIH ($FFFB) = $FE (high byte of $FECE)

2. **First NMI:**
   - CPU jumps to $FECE
   - Code executes: `DEC NMIL`
   - NMIL ($FFFA) now = $CD
   - Next NMI would jump to $FECD (the RTI!)

3. **If NMI happens again while in snapshot:**
   - CPU jumps to $FECD
   - Executes RTI immediately
   - Returns without causing chaos

4. **On resume:**
   ```assembly
   INC NMIL              ; Re-arm the handler
   ```

This prevents **re-entrant NMI calls** which would corrupt the stack and crash.

## Complete NMI Sequence

### Cycle-by-Cycle Analysis

Let's trace what happens when you press the NMI button while playing a game:

```
TIME: 0ms - User presses NMI button
  Hardware: NMI pin goes low

TIME: ~1μs - CPU detects NMI on next instruction boundary
  6502 internal: Finish current instruction

TIME: ~3μs - Interrupt sequence begins
  Cycle 1: Push PC high byte → stack
  Cycle 2: Push PC low byte → stack
  Cycle 3: Push P (status) → stack
  Cycle 4: Set I flag (disable IRQ)
  Cycle 5: Load $FFFA → PC low
  Cycle 6: Load $FFFB → PC high
  Cycle 7: Jump to $FECE

TIME: ~8μs - Executing PMWC NMI handler
  $FECE: BIT $C09B     ; Enable language card (cycle 8-11)
  $FED0: BIT $C09B     ; Confirm enable (cycle 12-15)
  $FED2: DEC NMIL      ; Disarm NMI (cycle 16-21)
  $FED5: JMP START     ; Jump to snapshot code (cycle 22-24)

TIME: ~25μs - In START routine (PMWC 2.5 MAIN.S, line 63)
  START: STA ASAV      ; Save accumulator
         STY YSAV      ; Save Y register
         STX XSAV      ; Save X register
         PLA
         STA ONE       ; Save P register
         PLA
         STA TWO       ; Save PC high
         PLA
         STA THREE     ; Save PC low
         TSX
         STX SSAV      ; Save stack pointer

TIME: ~50μs - Zero page and stack backup
  Loop 256 times:
    LDA $00,X
    STA $D000,X      ; Zero page → language card
    LDA $100,X
    STA $D100,X      ; Stack → language card
    INX

TIME: ~1ms - Screen swap and menu display
  JSR MOVE           ; Swap text screen
  JSR TITLE          ; Display menu
  JSR FLIPLINE       ; Highlight default option

TIME: ~2ms - Waiting for user input
  KEYIN: LDA $C000   ; Wait for keypress
         BPL KEYIN
```

**Total snapshot time:** Approximately 2 milliseconds from button press to menu display!

## Stack Frame Analysis

When NMI occurs, the stack looks like this:

### Before NMI (example: playing game)

```
Stack Pointer (S) = $FA

$01FB: ??              (unused)
$01FA: ??              (unused)
$01F9: ??              (game data)
$01F8: ??              (game data)
...
```

### Immediately After Hardware NMI Sequence

```
Stack Pointer (S) = $F7

$01FA: $12             (PC high - where game was executing)
$01F9: $34             (PC low)
$01F8: $30             (P register - status flags)
$01F7: ??              (next stack position)
```

### After START Saves State

The PLA instructions in START remove these from stack:

```assembly
PLA        ; Pull $30 (P register)
STA ONE    ; Save to ONE ($D800)

PLA        ; Pull $34 (PC low)
STA TWO    ; Save to TWO ($D801)

PLA        ; Pull $12 (PC high)
STA THREE  ; Save to THREE ($D802)
```

Now stack is back to $FA, and the interrupt frame is saved safely.

### On Resume (CONTIN → RESUME)

PMWC reconstructs the stack frame:

```assembly
LDX SSAV       ; Get original stack pointer ($FA)
TXS            ; Restore stack pointer

LDA THREE      ; Get PC high ($12)
PHA            ; Push to stack → $01FA

LDA TWO        ; Get PC low ($34)
PHA            ; Push to stack → $01F9

LDA ONE        ; Get P register ($30)
PHA            ; Push to stack → $01F8

; Now S = $F7, stack frame is rebuilt

LDY YSAV       ; Restore Y
LDX XSAV       ; Restore X
LDA ASAV       ; Restore A

JMP RESUME
```

At RESUME:
```assembly
RESUME:
  INC NMIL       ; Re-arm NMI ($FFFA: $CD → $CE)
  BIT $C090      ; Turn off language card
  RTI            ; Return to game!
```

The RTI instruction:
1. Pulls P from stack (→ $30)
2. Pulls PC low from stack (→ $34)
3. Pulls PC high from stack (→ $12)
4. Jumps to $1234
5. Stack pointer is now $FA (same as before NMI!)

**The game continues exactly where it left off, none the wiser!**

## Memory Protection During NMI

### Problem: Stack Overflow

If the game's stack was already near the bottom ($01xx getting close to $100), the PMWC code could overflow it.

**PMWC's solution:** It immediately backs up the ENTIRE stack to $D100, so even if PMWC uses stack space, the original stack frame is safe.

### Problem: Zero Page Conflicts

PMWC uses zero page addresses like $00, $01, $02, $03. What if the game was using those?

**PMWC's solution:** First thing after saving registers is to backup ALL of zero page to $D000:

```assembly
LDX #$00
LDF2:
  LDA $00,X
  STA $D000,X      ; Backup zero page
  LDA $100,X
  STA $D100,X      ; Backup stack
  INX
  BNE LDF2
```

Now PMWC can safely use any zero page address!

### Problem: Text Screen Corruption

PMWC needs to show a menu, but the game might have text or graphics on screen.

**PMWC's solution:** The MOVE/TEXTEX routines swap the screen with a backup area:

```assembly
MOVE:
  LDA #$02
  STA ORGNH        ; Source: $0200
  LDA #$D2
  STA DESTH        ; Dest: $D200 (in language card)
  LDX #$06         ; 6 pages ($0600 bytes = 1536 bytes)
TEXCH:
  LDA (ORGNL),Y    ; Get byte from screen
  PHA              ; Save it
  LDA (DESTL),Y    ; Get byte from backup
  STA (ORGNL),Y    ; Write to screen
  PLA
  STA (DESTL),Y    ; Write old screen to backup
  INY
  BNE TEXCH
  INC DESTH
  INC ORGNH
  DEX
  BNE TEXCH
  RTS
```

This swaps $0200-$07FF ↔ $D200-$D7FF.

When resuming, it swaps again, restoring the original screen.

## Why This Design is Genius

1. **Minimal Invasiveness**
   - Only patches a few bytes of unused ROM space
   - Doesn't modify DOS or BASIC
   - Works with almost any software

2. **Self-Protection**
   - Disarms itself immediately (DEC NMIL)
   - Can't be re-entered accidentally
   - Re-arms only on clean exit

3. **Complete State Capture**
   - All CPU registers
   - Entire zero page
   - Entire stack
   - Screen contents
   - Display mode

4. **Fast**
   - Snapshot in ~2ms
   - Resume in ~1ms
   - Disk save in ~30 seconds (era-appropriate)

5. **Transparent**
   - Games have no idea they were interrupted
   - No hooks or modifications needed
   - Works with copy-protected software

## Modern Equivalent

In modern terms, this is like:
- **VMware/VirtualBox snapshot** - but for real hardware
- **Docker container checkpoint** - but in 6KB of code
- **Video game save state** - but implemented in 1985

The sophistication of this design is remarkable considering:
- Written in assembly language
- Fits in 6KB
- No development tools beyond an assembler
- Debugged on real hardware (no emulators existed!)
- Written by a teenager!

## Common Issues and Solutions

### Issue: NMI Doesn't Work

**Possible causes:**
1. NMI button not connected properly
2. Language card not in slot 1
3. Vector not set correctly
4. ROM conflict (language card not switching properly)

**Debug steps:**
```assembly
; Add at start of START:
LDA #$07        ; BELL
JSR $FBDD       ; Should beep if NMI is working
```

### Issue: Crash on Resume

**Possible causes:**
1. Stack pointer not restored correctly
2. Zero page corrupted
3. Language card not switched off

**Debug steps:**
- Check SSAV value before TXS
- Verify zero page restore
- Single-step through RESUME in monitor

### Issue: Screen Corrupted

**Possible causes:**
1. MOVE routine not swapping correctly
2. Display mode not restored
3. Wrong memory addresses

**Debug steps:**
- Verify DESTH/ORGNH values
- Check page count (should be 6)
- Test SETDISP routine

## Assembly Language Details

### Language Card Soft Switches

The Apple II language card uses soft switches at $C080-$C08F:

```
$C080,X: Read RAM bank 2, write disabled
$C081,X: Write RAM bank 2
$C082,X: Read ROM, write disabled
$C083,X: Write RAM bank 2
$C088,X: Read RAM bank 1, write disabled
$C089,X: Write RAM bank 1
$C08A,X: Read ROM, write disabled
$C08B,X: Write RAM bank 1
```

Where X = slot number * 16 (so slot 1 = $10)

PMWC uses:
```assembly
BIT $C09B       ; $C08B + $10 = Write RAM bank 1, slot 1
BIT $C09B       ; Hit twice to enable write
```

**Why hit twice?** The language card requires two sequential accesses to prevent accidental writes.

### 6502 Stack Behavior

The 6502 stack:
- Grows downward from $01FF
- S register points to next FREE location
- PUSH: S→, write to $0100+S, S--
- PULL: S++, read from $0100+S, ←S

When NMI occurs with S=$FA:
```
Before: S=$FA
Push PC high: [$01FA]=$12, S=$F9
Push PC low:  [$01F9]=$34, S=$F8
Push P:       [$01F8]=$30, S=$F7
After: S=$F7
```

RTI does the reverse:
```
Before: S=$F7
Pull P:      S=$F8, P←[$01F8]
Pull PC low: S=$F9, PCL←[$01F9]
Pull PC high: S=$FA, PCH←[$01FA]
After: S=$FA
```

## References

- **6502 Datasheet:** http://www.6502.org/documents/datasheets/mos/
- **Apple II Reference Manual:** Chapter on interrupts and memory
- **Understanding the Apple II:** By Jim Sather (definitive hardware reference)
- **Beneath Apple DOS:** By Don Worth and Pieter Lechner (DOS internals)

## See Also

- `ARCHITECTURE.md` - Overall system design
- `RWTS_PROTOCOL.md` - Disk save/load mechanism
- `CODE_ANNOTATIONS/PMWC_V2-5_ANNOTATED.S` - Fully commented source
