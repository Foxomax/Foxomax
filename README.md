<h1 align="center">Hi, I'm Foxomax</h1>
<h3 align="center">I love the open source and low level programming</h3>

```
; Commodore 64 (MOS 6510, 6502 compatible)
.org $C000              ; free RAM, run with SYS 49152

START:
    LDX #$00            ; X = character index
PRINT:
    LDA DEV_ID,X        ; load next screen code
    BEQ HANG            ; 0 marks the end
    STA $0400,X         ; write to Screen RAM
    LDA #$01            ; white
    STA $D800,X         ; write to Color RAM
    INX
    BNE PRINT
HANG:
    JMP HANG            ; infinite loop

DEV_ID:                 ; "FOXOMAX" in screen codes
    .byte $06,$0F,$18,$0F,$0D,$01,$18,$00
```

