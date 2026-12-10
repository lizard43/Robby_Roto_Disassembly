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


## User-supplied archive audit

SHA-256 matches WB Degler audit for outer archive (9fb987ad876f9613e391e24fbeb5a8946106a457f8f0ff5f7ee00352305cdb5d), nested 2018 bundle (873687bba4a02560191494bed380171438758eeab81c0fdd136d27603f3d475d), 2024 snapshot (863cee711aacc2fa3ba6e2b84bb2a57c4b7bc95b326090cf15b41ad75d613264), ROTO.4th.txt (3f7dcf7d2e49ed41deb803b4cb1d723c3b8281a6d3882de109f793d73ac180f3) and repaired ASM (aebc1cc838fab7b6db9601d4863b11d741dca3c85d847aa4ca36d70abf2ad0bb). Uploaded August 25 2024 Turner RTF exactly matches outer ZIP member. No duplicate archive required; no original CPU ROM files in uploaded ZIP inventories.

Fresh raw hex-column scan of ROTO.4th.txt found nine exact 1024-byte initialized screens (2D 2D 3E followed by 1021 spaces): zero-based labels 0002,0004,0005,0006,0007,0008,0032,0033,0035. This is the same representation as seven D&D X16 screens and 152 Ms. Gorf disk screens. Count is limited to represented raw sections, not whole Roto disk.

## Additional uploaded references

Stephen A. Edwards, Reverse-Engineering Robby Roto: A 1980s Embedded System Masquerading as an Arcade Game, January 2005 (PDF SHA256 3ed6511b87474989a0c6c668ac686b37b87610092fb93a7d0e8d4c3cbc260eeb). Pages 1–2 describe six-board cage, multiplexed custom-chip bus, 1.7897725 MHz CPU, bitmap video and pattern board. Page 5 table 4 describes $78/$79 source, $7A mode, $7B skip/destination low, $7C destination high, $7D row length, $7E row count minus one and transfer trigger. Secondary reference; verify edge cases against hardware. Port $5B is explicitly unresolved in the paper, so do not adopt it as authoritative.

Original General Instructions, M051-00530-A012 (PDF SHA256 b22b2ecebeb04f8a2a2fcc444f0ef35ca181b643314955c249784ddf90653169), pp. 5–7: X1 ROM failure white/black stripes, X24 RAM failure red/black stripes; test 1 screen RAM, test 2 write-protect RAM, test 3 scratch/battery RAM, test 4 remaining ROMs, test 5 audio adjustment. ROM diagnostic letters B,C,D,E,F,G,H,J,K map respectively to X2–X10. This corroborates source diagnostic annotations and explains omitted I. These two PDFs were reviewed as user-supplied references; not copied into repo. No executable changes.

## Expanded cross-game rescan — 2026-12-09

Fresh ICEBOX robby.zip all ten 4096-byte members CRC verified; expanded opcode-independent scan yields longest weak candidate chain 3. No coherent named host dictionary qualified; original source/disk research remains separate.

Method: printable nonspace names 1–31, masks $7F/$1F (Ms. Gorf anchored $7F), any native entry byte, constant inferred predecessor displacement, strictly decreasing physical links. No cross-chip or damaged-name recovery, no native runtime tracing. Original media unchanged.
