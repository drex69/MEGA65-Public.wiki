To use the 32bit addressing mode, you have to use the Z register.

The example below, will store the colour 'White' into colour memory.

As the start of colour memory is in the top right corner, you should see
the first character turn to white.

    ; colour memory address = $0ff80000

    lda #$00          ; setup, the 32bit address
    sta $40
    lda #$00
    sta $41
    lda #$f8
    sta $42
    lda #$0f
    sta $43

    ldz #$00          ; index 0
    lda #$01          ; colour white
    sta [$40],z       ; this is ACME assembler syntax,
                      ; other assemblers may differ.

    rts