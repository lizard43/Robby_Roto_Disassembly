# Robby Roto — Development Remnants

v20261209-0001

## Scope

Partial source-level checkpoint in the DNA TERSE ROM rescan. The current repository contains sc01a.bin but not the ten original CPU ROMs. Await original robby.zip. No fresh production-ROM binary scan, independent hash validation, build or emulator test performed.

The CPU sockets are 4 KiB each at $0000,$1000,$2000,$3000,$8000,$9000,$A000,$B000,$C000,$D000. Do not treat the intervening video RAM as ROM.

## Source findings

src/rr_disassembly.asm identifies the native checksum routine at $006B: HL=$0000, BC=$1000, XOR A, ADD A,(HL), CPI, JP PE back, INC A. Correct sum $FF rolls to zero. This establishes the expected diagnostic sum, not freshly measured per-device sums.

Candidate checksum bytes: $125A ($03, INC BC encoding), $2226 ($6A), $8924 ($95), $9939 ($51, LD D,C encoding), CKA ($9E, SBC A,(HL) encoding), $DBBF ($6D). $BC44 contains FF FF and remains unresolved. Original source annotations explicitly reserve DATA CK8 0 B, and HEX DATA CKA 0 B,. Validate all candidates against original ROMs and control flow; not all loose bytes necessarily serve checksums.

## Fixed target bindings

| Address | Bytes | Association |
|---|---|---|
| $3FF6 | 23 AB | FLSHT |
| $3FF8 | 92 8C | PATTY |
| $3FFA | 1F BC | ROTO |
| $3FFC | 08 C9 | BN^ |
| $3FFE | D3 D2 | CT^ |

Original source annotations include ' FLSHT 3FF6 U!, ' PATTY 3FF8 U!, ' ROTO 3FFA U!. These are deliberate target bindings rather than host-memory residue. Literal consumers occur in the assembly. A further six-cell table at $DFF4 contains $3F67,$DCDA,$DD8B,$DD8B,$05FF,$8203; individual meanings require qualification.

## Degler development material

WB research/robby-recovery/degler-2018 preserves the later Bally Alley archive and seven working text/header files. The existing WB audit establishes that all 43 numbered Garbage.txt sections correspond to seven-bit textual views of surviving disk screens: 13 allocation headers, 13 allocated data screens, 17 other screens. This is not an independent complete disk capture.

Notable original screen labels: 9 saved-system boot; 52 Houston/Epson printer routine; 58 conditional development maze; 81/83 object-distance routine; 152 EDIBLE VGER 08/24/81 loader; 247 connectivity diagnostic; 255/257 alternative joystick monitors; 267–281 loader phases, including XCSTAT and explicit stops; 289–299 clipping/windowing/line graphics. The archive retains comments SUPER FAST <hopefully> LINE DRAWING ROUTINE and MORE FAST LINE SNORTS. Presence on disk does not prove emission into production ROM.

ROTO.4th.txt contains saved host bytes and damaged screens. Existing audit confirms same surviving gaps; do not confuse reconstructed WB disks with original evidence. See https://github.com/lizard43/dnaTERSE-WB/blob/main/docs/ROBBY-DEGLER-ARCHIVE-REVIEW.md.

## Resume

Obtain original robby.zip, verify each CPU device against MAME hashes, scan ASCII and high-bit text, linked headers, isolated threaded structures, compare original archive bytes and named assets, qualify checksum candidates and fixed bindings, determine whether excluded source routines were emitted. No executable changes.
