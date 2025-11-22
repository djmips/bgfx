# Guide to Reading 6502 Assembly Code

## Introduction

This guide helps you understand the PMWC source code, even if you're new to 6502 assembly language.

## 6502 Basics

### The 6502 Processor

The Apple II uses the **MOS Technology 6502** CPU, an 8-bit processor with:

- **8-bit data bus** (processes one byte at a time)
- **16-bit address bus** (can address 64KB of memory)
- **1MHz clock speed** (on Apple II)
- **Simple instruction set** (~56 instructions)
- **Few registers** (just A, X, Y, and S)

### Registers

The 6502 has only **three** data registers:

```
A  (Accumulator)  - Primary data register
X  (X index)      - Index/counter register
Y  (Y index)      - Index/counter register
S  (Stack)        - Stack pointer (hardware-managed)
PC (Program Counter) - Current instruction address (hardware-managed)
P  (Processor Status) - Flags register (hardware-managed)
```

**Status flags in P register:**
```
N - Negative (bit 7 of result was 1)
V - Overflow (signed arithmetic overflow)
- - (unused)
B - Break (BRK instruction executed)
D - Decimal mode (BCD arithmetic)
I - Interrupt disable
Z - Zero (result was zero)
C - Carry (unsigned arithmetic carry)
```

## Reading Assembly Code

### Instruction Format

```assembly
LABEL  OPCODE OPERAND  ; Comment
```

Example:
```assembly
LOOP   LDA #$00        ; Load 0 into accumulator
```

- **LABEL:** Optional name for this line (for JMP/JSR targets)
- **OPCODE:** The instruction (LDA = Load Accumulator)
- **OPERAND:** What to operate on (#$00 = immediate value 0)
- **COMMENT:** Human-readable explanation

### Common Instructions

#### Load/Store

```assembly
LDA #$42      ; Load immediate value $42 into A
LDA $1234     ; Load from address $1234 into A
LDA $12       ; Load from zero page address $12 (faster)
LDA $1234,X   ; Load from $1234 + X into A
LDA $12,X     ; Load from $12 + X (zero page indexed)
LDA ($12),Y   ; Load from address in $12,$13, plus Y (indirect indexed)

STA $1234     ; Store A to address $1234
STX $1234     ; Store X to address $1234
STY $1234     ; Store Y to address $1234
```

#### Transfer

```assembly
TAX           ; Transfer A to X
TAY           ; Transfer A to Y
TXA           ; Transfer X to A
TYA           ; Transfer Y to A
TSX           ; Transfer Stack pointer to X
TXS           ; Transfer X to Stack pointer
```

#### Arithmetic

```assembly
ADC #$10      ; Add $10 + Carry to A
SBC #$10      ; Subtract $10 + Carry from A
INC $1234     ; Increment memory at $1234
DEC $1234     ; Decrement memory at $1234
INX           ; Increment X
INY           ; Increment Y
DEX           ; Decrement X
DEY           ; Decrement Y
```

#### Logic

```assembly
AND #$0F      ; Bitwise AND with A
ORA #$F0      ; Bitwise OR with A
EOR #$FF      ; Bitwise XOR with A
ASL           ; Arithmetic shift left (multiply by 2)
LSR           ; Logical shift right (divide by 2)
ROL           ; Rotate left through carry
ROR           ; Rotate right through carry
BIT $1234     ; Test bits (sets N and V flags)
```

#### Comparison

```assembly
CMP #$42      ; Compare A with $42 (sets flags)
CPX #$42      ; Compare X with $42
CPY #$42      ; Compare Y with $42
```

#### Branches (must be within ±128 bytes)

```assembly
BEQ LABEL     ; Branch if Equal (Z=1)
BNE LABEL     ; Branch if Not Equal (Z=0)
BCS LABEL     ; Branch if Carry Set (C=1)
BCC LABEL     ; Branch if Carry Clear (C=0)
BMI LABEL     ; Branch if Minus (N=1)
BPL LABEL     ; Branch if Plus (N=0)
BVS LABEL     ; Branch if Overflow Set (V=1)
BVC LABEL     ; Branch if Overflow Clear (V=0)
```

#### Jumps and Subroutines

```assembly
JMP $1234     ; Jump to $1234 (goto)
JSR $1234     ; Jump to subroutine (call function)
RTS           ; Return from subroutine
RTI           ; Return from interrupt
```

#### Stack

```assembly
PHA           ; Push A onto stack
PLA           ; Pull A from stack
PHP           ; Push Processor status (P) onto stack
PLP           ; Pull Processor status from stack
```

#### Other

```assembly
NOP           ; No operation (do nothing)
CLC           ; Clear carry flag
SEC           ; Set carry flag
CLI           ; Clear interrupt disable
SEI           ; Set interrupt disable
CLD           ; Clear decimal mode
SED           ; Set decimal mode
CLV           ; Clear overflow flag
```

## Addressing Modes

### Immediate: #$value
```assembly
LDA #$42      ; A = $42 (literal value)
```

### Absolute: $address
```assembly
LDA $1234     ; A = value at address $1234
```

### Zero Page: $ZP (address $00-$FF)
```assembly
LDA $12       ; A = value at address $0012 (faster, shorter)
```

### Indexed: $address,X or $address,Y
```assembly
LDA $1234,X   ; A = value at ($1234 + X)
LDA $12,Y     ; A = value at ($12 + Y) [zero page]
```

### Indirect: ($address)
```assembly
JMP ($1234)   ; Jump to address stored at $1234,$1235
```

### Indirect Indexed: ($ZP),Y
```assembly
LDA ($12),Y   ; A = value at (address in $12,$13) + Y
```
Very common in Apple II code!

### Indexed Indirect: ($ZP,X)
```assembly
LDA ($12,X)   ; A = value at address in ($12+X, $13+X)
```
Rarely used in PMWC.

## Number Formats

### Hexadecimal ($)
```assembly
LDA #$FF      ; Decimal 255
LDA #$10      ; Decimal 16 (NOT 10!)
```

Always use $ prefix for hex in 6502 assembly.

### Decimal
```assembly
LDA #100      ; Decimal 100 (assembler may require special syntax)
```

### Binary (%)
```assembly
LDA #%10101010  ; Binary literal (some assemblers)
```

### Character
```assembly
LDA #'A'      ; ASCII value of 'A' ($41)
```

## Annotated Example from PMWC

Let's analyze the start of the NMI handler:

```assembly
START STA ASAV      ; Save Accumulator to ASAV ($D803)
      STY YSAV      ; Save Y register to YSAV ($D804)
      STX XSAV      ; Save X register to XSAV ($D805)
```

**What's happening:**
1. NMI just occurred, CPU jumped here
2. A, X, Y contain interrupted program's values
3. We must save them before using these registers
4. Store each to dedicated memory location

```assembly
      PLA           ; Pull from stack
      STA ONE       ; Save to ONE ($D800)
      PLA           ; Pull from stack
      STA TWO       ; Save to TWO ($D801)
      PLA           ; Pull from stack
      STA THREE     ; Save to THREE ($D802)
```

**What's happening:**
1. Stack has: [bottom] P, PCL, PCH [top]
2. PLA pops PCH (program counter high byte)
3. PLA pops PCL (program counter low byte)
4. PLA pops P (processor status)
5. Now stack is back to pre-NMI state

```assembly
      TSX           ; Transfer Stack pointer to X
      STX SSAV      ; Save stack pointer to SSAV ($D806)
```

**What's happening:**
1. Get current stack pointer value
2. Save it (we'll need to restore it later)

```assembly
      LDX #$00      ; X = 0 (loop counter)
LDF2  LDA $00,X     ; Load from zero page + X
      STA $D000,X   ; Store to language card + X
      LDA $100,X    ; Load from stack page + X
      STA $D100,X   ; Store to language card + X
      INX           ; X = X + 1
      BNE LDF2      ; Loop until X wraps to 0 (256 iterations)
```

**What's happening:**
1. Loop 256 times (X goes 0→255, then wraps to 0)
2. Copy zero page ($00-$FF) to $D000-$D0FF
3. Copy stack ($100-$1FF) to $D100-$D1FF
4. This backs up critical memory before we use it

## Common Patterns in PMWC

### Pattern 1: 16-bit Addition

```assembly
CLC               ; Clear carry
LDA LOW           ; Get low byte
ADC #$01          ; Add 1
STA LOW           ; Store low byte
LDA HIGH          ; Get high byte
ADC #$00          ; Add carry (0 or 1)
STA HIGH          ; Store high byte
```

Adds 1 to 16-bit value in LOW,HIGH.

### Pattern 2: Indirect Pointer Use

```assembly
LDY #$00          ; Y = 0 (offset)
LDA (POINTER),Y   ; Load from address in POINTER
```

Loads from address stored in POINTER,POINTER+1.

### Pattern 3: RTS Address Trick (LPRINT)

```assembly
LPRINT LDA #$00
       STA ZL
       PLA          ; Pull return address low
       TAY          ; Use as offset
       PLA          ; Pull return address high
       STA ZH       ; Now ZL,ZH point to byte after JSR
       ; ... process string at ZL,ZH ...
       LDA ZH       ; Restore return address
       PHA
       TYA
       PHA
       RTS          ; Return to after string
```

This allows inline strings after JSR:
```assembly
JSR LPRINT
ASC "HELLO"
HEX 00
; Execution continues here
```

### Pattern 4: Jump Table

```assembly
SELECT LDX SELNUM         ; Get selection (8-13)
       LDA JTABH-8,X      ; Get high byte of address
       PHA                ; Push to stack
       LDA JTABL-8,X      ; Get low byte
       PHA                ; Push to stack
       RTS                ; "Return" to pushed address!

JTABL  DFB #SSCRN-1      ; Low bytes (subtract 1 for RTS)
       DFB #CONTIN-1
       DFB #BOOT-1
       ; ...
JTABH  DFB #/SSCRN-1     ; High bytes
       DFB #/CONTIN-1
       DFB #/BOOT-1
       ; ...
```

Uses RTS to jump to address from table. Clever!

## Debugging Tips

### Reading Unfamiliar Code

1. **Find the entry point** (ORG or first executable instruction)
2. **Identify major sections** (look for JSR calls)
3. **Trace the flow** (follow JMP, JSR, branches)
4. **Understand data structures** (find EQU and DFB sections)
5. **Map memory usage** (track what's where)

### Understanding Loops

```assembly
      LDX #$10      ; Counter = 16
LOOP  ...           ; Loop body
      DEX           ; Counter--
      BNE LOOP      ; Loop if counter != 0
```

This loops 16 times.

```assembly
      LDY #$00      ; Offset = 0
LOOP  LDA DATA,Y    ; Get byte
      ...           ; Process it
      INY           ; Next byte
      CPY #$10      ; Compare to 16
      BCC LOOP      ; Loop if Y < 16
```

This processes 16 bytes.

### Tracing Subroutines

```assembly
START JSR INIT      ; Call INIT
      JSR HOME      ; Call HOME
      JSR LPRINT    ; Call LPRINT
      RTS           ; Return to caller
```

1. Execution enters at START
2. Calls INIT (goes there, then comes back)
3. Calls HOME (goes there, then comes back)
4. Calls LPRINT (goes there, then comes back)
5. Returns to whoever called START

## Apple II-Specific

### Soft Switches

Memory-mapped I/O at $C000-$CFFF:

```assembly
BIT $C010     ; Clear keyboard strobe
LDA $C000     ; Read keyboard
STA $C0ED,X   ; Write to disk (X = slot * 16)
```

Reading or writing these addresses controls hardware!

### ROM Routines

```assembly
INIT   = $FB2F    ; Initialize text screen
HOME   = $FC58    ; Clear screen and home cursor
VTAB   = $FC22    ; Vertical tab (set cursor row)
CHOUT  = $FDF0    ; Output character in A
```

Apple II ROM has useful routines you can JSR to.

### Text Screen

$0400-$07FF is text memory:
```assembly
LDA #$C1      ; 'A' (inverse)
STA $0400     ; Top-left of screen
```

Characters $80-$FF are displayed (high bit set).

## Practice: Read This Code

Try to understand this snippet from PMWC:

```assembly
CONTIN JSR SETDISP
       JSR MOVE
       LDX #$00
STF2   LDA $D000,X
       STA $00,X
       LDA $D100,X
       STA $100,X
       INX
       BNE STF2

       LDX SSAV
       TXS
       LDA THREE
       PHA
       LDA TWO
       PHA
       LDA ONE
       PHA
       LDY YSAV
       LDX XSAV
       LDA ASAV
       JMP RESUME
```

**Answer:**

1. Set display mode
2. Swap screen back
3. Loop 256 times:
   - Copy $D000-$D0FF → $00-$FF (restore zero page)
   - Copy $D100-$D1FF → $100-$1FF (restore stack)
4. Restore stack pointer from saved value
5. Reconstruct interrupt stack frame (push THREE, TWO, ONE)
6. Restore Y, X, A registers
7. Jump to RESUME which does RTI to continue program

## Resources for Learning More

### Online Tutorials

- **6502.org:** Comprehensive 6502 resources
- **Easy6502:** Interactive 6502 tutorial
- **Skilldrick's 6502 Tutorial:** Web-based

### Books

- **Programming the 6502** by Rodnay Zaks
- **6502 Assembly Language Programming** by Lance Leventhal

### Tools

- **Emulators with debuggers:** AppleWin, MAME
- **Assemblers:** Merlin32, CC65
- **Disassemblers:** Interactive disassembly in emulators

## See Also

- `ARCHITECTURE.md` - System overview
- `NMI_HANDLER.md` - Detailed code analysis
- `BUILD_GUIDE.md` - Assembling the code

---

**With practice, 6502 assembly becomes readable! Keep at it!**
