# Robby Roto Diagnostics

Original resident service code and the separate Midway Universal Tester module. Source: [rr_disassembly.asm](../../src/rr_disassembly.asm). The resident test is organized as a numbered TERSE sequence, with native routines performing the physical memory checks.

## Service Entry

At $0037 the cold-start code writes and compares a byte at $FEFF until it succeeds. At $0054 the code reads SW0 and tests the active-low SERVICE bit; the branch to $006B begins the service ROM check. $006E computes a 4 KB modulo-256 sum and increments it, consistent with an expected sum of $FF.

The main service thread starts at L0C99 ($0C99). The following table is based on its execution cells and inline operands, not just the inherited comments.

| Test | Operation | Source evidence |
| --- | --- | --- |
| 1 | Screen RAM $4000–$7FFF | $0A2A with both address and size $4000 |
| 2 | Protected RAM write and readback tests; attempted writes without enable; scratch comparison | $E37F, $E17F, $E400; WPZERO, WP!, ZERO |
| 3 | Static RAM test by region | $0A2A calls followed by $0C83 |
| 4 | Remaining 4 KB ROM checks | $0C11; address formed from loop index times $1000 |
| 5 | Sound register exercise | Table $0BA9; loop over eight registers beginning at $10 |
| 6 | Switch display | L0D75; ports $10–$13 and both-start check |
| 7 | Settings display/edit loop | L0D91 |
| 8 | Alignment grid | $09D4 horizontal, $09E8 vertical; waits for both starts |
| 9 | Color display | Programs horizontal color boundary and color values |

Native $0A03 writes one byte, compares with CPI and increments DE on mismatches; the surrounding TERSE $0A2A handler repeats the test with successively doubled pattern values. It sums mismatches across passes. Its parameter and stack contract still needs a separate runtime trace.

### Test 3 RAM Regions

| Diagnostic region | Base | Count |
| --- | ---: | ---: |
| X21 upper region | $E400 | $0400 |
| X22 | $E800 | $0800 |
| X23 | $F000 | $0800 |
| X24 | $F800 | $0700 |

The final region ends at $FEFF, leaving $FF00–$FFFF outside this sweep. These are the service thread's actual operands; socket labels are from the inherited source and should be checked against the board drawing. Unlike Gorf/Wizard of Wor, protected copies are exercised at $E17F/$E37F, not $D000. The tests intentionally write RAM and may change saved settings.

## Universal Tester

ROBBYR.716 is a 2,048-byte fixture ROM (SHA-256 `94b84d8c10b8dec5a1a10c64550dd46aa178cb1bbf9528da4e8502707cb95b3b`), preserved in the [original module archive](https://arcarc.xmission.com/Test%20Equipment/Bally%20Midway%20Universal%20Tester/Test%20Roms/). Its tester-side native initialization configures the fixture; it does not replace the game ROMs. The specific overlay, harness part numbers and pinout remain to be verified against original service documentation.

## Qualification

- Capture tests 1–9 in original ROM execution; note exact failure displays and transitions.
- Trace $0A03/$0A2A stack effects and ROM checksum failure routing.
- Compare protected RAM behavior with the board documentation and record socket identifiers.
- Record fixture kit provenance and disconnected, unpowered harness continuity before powered use.

Source analysis only; no measured physical or emulator results added.
