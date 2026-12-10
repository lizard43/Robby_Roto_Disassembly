# Original MAME ROM audit — 2026-12-10

Canonical standalone archive `roms/original/robby.zip`; archive SHA-1 `3e72a5002f06f26f9c16d1e3e3fbc28661236c32`. All 10 local ZIP members decompressed and CRC32/size verified. SHA-1 calculated from original decompressed bytes; subsequent comparison against the MAME 0.289 driver verifies all ten CRC32 and SHA-1 values. Expanded printable dictionary scan with masks $7F/$1F, any entry opcode, constant predecessor displacement, decreasing physical offsets. No build/MAME execution. Original bytes preserved.

| Member | CRC32 | SHA-1 | Sum mod 256 | Longest candidate chain |
|---|---|---|---|---:|
| rotox1.bin | a431b85a | 3478da56addba1cdd98cbef7a15b17fca9aed2cd | ff | 3 |
| rotox10.bin | e762cbda | 48c274a859963097a90f80c48366250301eddb5f | ff | 3 |
| rotox2.bin | 33cdda83 | ccbc741a2fc0b7385ca42afe5b377432249b44cb | ff | 0 |
| rotox3.bin | dbf97491 | 11574baf04af02b38ae147be8409de7c34e87611 | ff | 3 |
| rotox4.bin | a3b90ac8 | 8c585d26011c9ea047895a0388835ff2bb80e1ff | ff | 3 |
| rotox5.bin | 46ae8a94 | 218edcc5257c9cc58c5e667fff64767b313daaab | ff | 0 |
| rotox6.bin | 7916b730 | c5166625a404da4a93a1a7ae21d01fdb6e78680e | ff | 3 |
| rotox7.bin | 276dc4a5 | d740b30c28f6a94ee2348291e80d57af5c2e2d99 | ff | 0 |
| rotox8.bin | 1ef13457 | 4dc1ee9ce2a28c4ba75e630fbfe4659cd68d3a66 | ff | 0 |
| rotox9.bin | 370352bf | 72cd35b4306b46de3d2a3e4e46fa4917ed9d18cb | ff | 3 |

## Scan details

```json
[
  {
    "name": "rotox1.bin",
    "sha1": "3478da56addba1cdd98cbef7a15b17fca9aed2cd",
    "crc": "a431b85a",
    "sum": "ff",
    "chain": {
      "mask": 31,
      "base": "cf97",
      "len": 3,
      "names": [
        "!",
        "x",
        "}"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "rotox10.bin",
    "sha1": "48c274a859963097a90f80c48366250301eddb5f",
    "crc": "e762cbda",
    "sum": "ff",
    "chain": {
      "mask": 31,
      "base": "f30b",
      "len": 3,
      "names": [
        "\"Q",
        "2",
        "!"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": [
      [
        "03ab",
        "PROUDLY PRESENTS ITS>J"
      ],
      [
        "03e0",
        "BALLY/MIDWAY MFG. CO."
      ]
    ]
  },
  {
    "name": "rotox2.bin",
    "sha1": "ccbc741a2fc0b7385ca42afe5b377432249b44cb",
    "crc": "33cdda83",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "rotox3.bin",
    "sha1": "11574baf04af02b38ae147be8409de7c34e87611",
    "crc": "dbf97491",
    "sum": "ff",
    "chain": {
      "mask": 127,
      "base": "214d",
      "len": 3,
      "names": [
        "@",
        "7$",
        "T"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "rotox4.bin",
    "sha1": "8c585d26011c9ea047895a0388835ff2bb80e1ff",
    "crc": "a3b90ac8",
    "sum": "ff",
    "chain": {
      "mask": 31,
      "base": "fc42",
      "len": 3,
      "names": [
        "1",
        "4Z",
        "#"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "rotox5.bin",
    "sha1": "218edcc5257c9cc58c5e667fff64767b313daaab",
    "crc": "46ae8a94",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "rotox6.bin",
    "sha1": "c5166625a404da4a93a1a7ae21d01fdb6e78680e",
    "crc": "7916b730",
    "sum": "ff",
    "chain": {
      "mask": 31,
      "base": "5db4",
      "len": 3,
      "names": [
        "V#z",
        "V#z",
        "V#z"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "rotox7.bin",
    "sha1": "d740b30c28f6a94ee2348291e80d57af5c2e2d99",
    "crc": "276dc4a5",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": []
  },
  {
    "name": "rotox8.bin",
    "sha1": "4dc1ee9ce2a28c4ba75e630fbfe4659cd68d3a66",
    "crc": "1ef13457",
    "sum": "ff",
    "chain": {
      "len": 0
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": [
      [
        "0d54",
        "MCMLXXXI BALLY/MIDWAY MFG. CO."
      ]
    ]
  },
  {
    "name": "rotox9.bin",
    "sha1": "72cd35b4306b46de3d2a3e4e46fa4917ed9d18cb",
    "crc": "370352bf",
    "sum": "ff",
    "chain": {
      "mask": 31,
      "base": "430c",
      "len": 3,
      "names": [
        "X",
        "G",
        "Z"
      ]
    },
    "markers": [],
    "footers": [],
    "fills": [],
    "texts": [
      [
        "03d6",
        "MAXIMUM HOSTAGES"
      ],
      [
        "03e7",
        "SAVED IN ONE TRIP ="
      ],
      [
        "03fb",
        "TREASURES RECOVERED"
      ],
      [
        "0449",
        "RESCUE MISSION     COMPLETED"
      ],
      [
        "0994",
        "1. RUNS THROUGH MONSTERS"
      ],
      [
        "09ad",
        "2. GOES THROUGH A LOCKED DOOR"
      ],
      [
        "09cb",
        "3. TOUCHES THE DREADED     AND"
      ],
      [
        "09ea",
        "   REMOVES IT FROM THE MAZE"
      ],
      [
        "0a06",
        "ONE MAGIC PER MAZE"
      ],
      [
        "0a19",
        "MAGIC CAN BE SAVED UNTIL NEEDED$MAXIMUM HOSTAGES REMOVED IN 1 TRIP ="
      ],
      [
        "0a5e",
        "PRESS 1 PLAYER BUTTON"
      ],
      [
        "0a77",
        "PRESS 2 PLAYER BUTTON"
      ],
      [
        "0a8d",
        "DEPOSIT COINS FOR 2 PLAYER GAME"
      ]
    ]
  }
]
```

## Original ROTO.4th.txt binary comparison

All ten standalone ROM members freshly CRC/size verified; earlier calculated SHA-1 values match MAME 0.289 driver. Parsed 76 labelled original hex sections, 36 complete 1024-byte sections. Scan each complete section independently, exact 16-byte seeds with >=5 distinct bytes, all seed occurrences extended, omit left-extendable duplicates, report unique covered ROM bytes. No reconstructed WB images used. Results:
```json
[
  {
    "name": "rotox1.bin",
    "covered": 0,
    "matches": 0,
    "top": [],
    "sum": 255
  },
  {
    "name": "rotox10.bin",
    "covered": 0,
    "matches": 0,
    "top": [],
    "sum": 255
  },
  {
    "name": "rotox2.bin",
    "covered": 0,
    "matches": 0,
    "top": [],
    "sum": 255
  },
  {
    "name": "rotox3.bin",
    "covered": 0,
    "matches": 0,
    "top": [],
    "sum": 255
  },
  {
    "name": "rotox4.bin",
    "covered": 0,
    "matches": 0,
    "top": [],
    "sum": 255
  },
  {
    "name": "rotox5.bin",
    "covered": 0,
    "matches": 0,
    "top": [],
    "sum": 255
  },
  {
    "name": "rotox6.bin",
    "covered": 0,
    "matches": 0,
    "top": [],
    "sum": 255
  },
  {
    "name": "rotox7.bin",
    "covered": 0,
    "matches": 0,
    "top": [],
    "sum": 255
  },
  {
    "name": "rotox8.bin",
    "covered": 0,
    "matches": 0,
    "top": [],
    "sum": 255
  },
  {
    "name": "rotox9.bin",
    "covered": 0,
    "matches": 0,
    "top": [],
    "sum": 255
  }
]
```
Fixed bindings $3FF6 raw 0023 00ab 0092 008c 001f 00bc 0008 00c9 00d3 00d2; $DFF4 raw 0067 003f 00da 00dc 008b 00dd 008b 00dd 00ff 0005 0003 0082. All ten byte sums FF. No runtime or build modifications.

## Garbage.txt native signature qualification

Manually translated distinctive original assembler sequences from blocks 77,206,289–299 to Z80 opcode patterns. Wildcards cover addresses, branch offsets and unknown vector field offsets. Search all positions in mapped contiguous ROM regions $0000–$3FFF and $8000–$DFFF, never across the video gap. All ten ROM members decompressed and CRC verified. This is a signature test, not a full original XC assembly or proof of routine absence; near matches are raw best scores including wildcard positions, not independently qualified implementations. MAGIC port assumed $0C (verify against original binding); NEXT assumed FD E9. Results:
```json
[
  {
    "name": "SB@",
    "pat": "d9 e1 6e 7d 17 3e 00 de 00 67 e5 d9 fd e9",
    "hits": [],
    "best": 4,
    "total": 14,
    "near": [
      {
        "addr": "f8",
        "bytes": "e9 dd 6e 00 dd 23 dd 66 00 dd 23 e5 fd e9"
      },
      {
        "addr": "105",
        "bytes": "e9 e1 dd 2b dd 74 00 dd 2b dd 75 00 fd e9"
      },
      {
        "addr": "12d",
        "bytes": "e9 e1 d1 73 fd e9 e1 36 00 23 36 00 fd e9"
      },
      {
        "addr": "194",
        "bytes": "d1 e1 af ed 52 21 00 00 20 01 23 e5 fd e9"
      },
      {
        "addr": "1a2",
        "bytes": "d1 e1 af ed 52 21 00 00 28 01 23 e5 fd e9"
      }
    ]
  },
  {
    "name": "INVER",
    "pat": "3a ?? ?? a7 c8 7a 2f 57 7b 2f 5f 13 7c 2f 67 7d 2f 6f 23 79 ee c0 4f c9",
    "hits": [],
    "best": 11,
    "total": 24,
    "near": [
      {
        "addr": "544",
        "bytes": "6f 23 f1 c9 f5 7a 2f 57 7b 2f 5f 13 f1 c9 f5 78 2f 47 79 2f 4f 03 f1 c9"
      }
    ]
  },
  {
    "name": "code clipping start",
    "pat": "e5 af cb 7a 20 ?? fd 66 ?? fd 6e ?? ed 52 38 ?? 28 ??",
    "hits": [],
    "best": 10,
    "total": 18,
    "near": [
      {
        "addr": "1fd0",
        "bytes": "cb 19 cb 28 cb 19 fd 66 1f fd 6e 1e e5 b7 ed 42 cd 69"
      }
    ]
  },
  {
    "name": "bigr",
    "pat": "eb cb 7c 20 ?? 60 69 ed 52 38 ?? 60 69 c9 cb 7a 20 ?? 62 6b c9 21 00 00 c9",
    "hits": [],
    "best": 7,
    "total": 25,
    "near": [
      {
        "addr": "63b",
        "bytes": "73 e1 11 50 00 37 3f ed 52 d1 15 20 e6 1e 01 c9 93 0e 5d bc 00 00 00 00 00"
      },
      {
        "addr": "866",
        "bytes": "2a 7f e3 11 0f f0 b7 ed 52 c2 d6 08 db 10 21 00 00 d9 01 00 02 21 00 e2 11"
      },
      {
        "addr": "1c6b",
        "bytes": "eb d5 c5 d1 06 00 04 cb 2c cb 1d e5 ed 52 e1 28 02 30 f3 d1 e5 21 00 00 23"
      },
      {
        "addr": "2936",
        "bytes": "00 40 80 20 00 00 40 00 20 00 00 20 00 00 00 00 20 09 01 05 0c 25 00 00 05"
      },
      {
        "addr": "2976",
        "bytes": "00 40 80 20 00 00 40 00 20 00 00 20 00 00 00 00 20 0a 01 05 0c 00 00 00 01"
      }
    ]
  },
  {
    "name": "clip start",
    "pat": "cd ?? ?? 47 eb d9 eb d9 cd ?? ?? 4f b0 c8 79 a0 c0 08 78 32 ?? ?? 32 ?? ??",
    "hits": [],
    "best": 12,
    "total": 25,
    "near": [
      {
        "addr": "20cf",
        "bytes": "11 00 00 d9 eb d9 eb d9 d9 b7 ed 52 d9 ed 52 3e 2d fd 77 00 fd 23 11 98 20"
      }
    ]
  },
  {
    "name": "sbabsh",
    "pat": "a7 ed 52 f5 30 ?? 7c 2f 67 7d 2f 6f 23 af 29 17 29 17 6c 67 f1 c9",
    "hits": [],
    "best": 8,
    "total": 22,
    "near": [
      {
        "addr": "32e",
        "bytes": "4f 03 cb 7c 28 07 7c 2f 67 7d 2f 6f 23 3e 01 11 00 00 cb 78 20 08"
      },
      {
        "addr": "361",
        "bytes": "03 f1 cb 7f 28 0e 7c 2f 67 7d 2f 6f 23 7a 2f 57 7b 2f 5f 13 e5 d5"
      },
      {
        "addr": "539",
        "bytes": "fd e9 fb fd e9 f5 7c 2f 67 7d 2f 6f 23 f1 c9 f5 7a 2f 57 7b 2f 5f"
      },
      {
        "addr": "857d",
        "bytes": "85 e5 d5 d9 fd e9 7c 2f 67 7d 2f 6f 23 c9 c5 a7 ed 42 38 05 cd 68"
      }
    ]
  },
  {
    "name": "slop",
    "pat": "38 ?? 08 30 ?? 01 ?? ?? c9 08 30 ?? 01 ?? ?? c9",
    "hits": [],
    "best": 10,
    "total": 16,
    "near": [
      {
        "addr": "89a",
        "bytes": "00 ed 52 30 2c 01 ff 01 11 00 00 21 01 e0 d9 11"
      },
      {
        "addr": "a53f",
        "bytes": "45 a5 f5 04 3b 01 c5 00 0c 08 04 be 01 cd 03 59"
      },
      {
        "addr": "a78f",
        "bytes": "c5 00 12 30 07 20 01 f7 04 08 04 6b 01 41 01 c5"
      },
      {
        "addr": "a87d",
        "bytes": "01 41 01 30 07 20 01 f7 04 08 04 6b 01 41 01 c5"
      },
      {
        "addr": "dceb",
        "bytes": "00 01 22 30 30 00 00 13 32 71 30 00 01 21 05 31"
      }
    ]
  },
  {
    "name": "init",
    "pat": "d5 29 e5 a7 ed 52 e5 a7 ed 52 eb e1 c1 d9 e1 23 fd 7e ?? 0f 0f 57 08 5f fd 7e ?? e6 30 08 c9",
    "hits": [],
    "best": 7,
    "total": 31,
    "near": [
      {
        "addr": "1352",
        "bytes": "0d db 08 a7 28 08 fd cb 12 ce fd cb 10 ee 18 04 fd cb 24 8e c9 cd 2b 13 fd 7e 12 a7 20 08 fd"
      },
      {
        "addr": "16cd",
        "bytes": "d9 c9 af e5 ed 52 08 e1 ed 42 30 05 08 30 08 18 05 08 38 03 28 01 c9 3c fd cb 12 d6 c9 08 e5"
      },
      {
        "addr": "ae08",
        "bytes": "2a 79 f1 ed 53 79 f1 a7 ed 52 28 04 eb cd 8c 91 fd 5e 40 16 00 21 13 87 19 7e fd 77 3b c9 cd"
      }
    ]
  },
  {
    "name": "snorty",
    "pat": "7b 08 b3 d3 0c e6 30 08 dd 72 00 d9 cb 7c 20 ?? 3c fe 04 38 ?? af dd 23 19 18 ?? 09 d9 5f dd 09 2b 7c b5 20 ?? c9",
    "hits": [],
    "best": 9,
    "total": 38,
    "near": [
      {
        "addr": "b3f2",
        "bytes": "11 fe b3 21 e8 fe 73 23 72 c3 7f 14 21 91 e7 7e 3c fe 03 38 01 af 77 a7 fd 21 2d f1 20 05 cd 26 ae 18 08 3d 20 05"
      }
    ]
  },
  {
    "name": "snortx",
    "pat": "7b 08 b3 d3 0c e6 30 08 dd 72 00 d9 cb 7c 20 ?? d9 dd 09 d9 19 18 ?? 09 d9 3c fe 04 38 ?? dd 23 af 5f 2b 7c b5 20 ?? c9",
    "hits": [],
    "best": 8,
    "total": 40,
    "near": [
      {
        "addr": "36e",
        "bytes": "7a 2f 57 7b 2f 5f 13 e5 d5 d9 fd e9 e1 7c dd 5e 00 dd 56 01 19 dd 75 00 dd 74 01 dd 5e 02 dd 56 03 b7 ed 52 f5 e1 cb 7f"
      },
      {
        "addr": "5cc",
        "bytes": "7e 05 79 d3 0c dd e5 c1 cb 7f 20 36 cb 77 28 19 d5 e5 0a 77 2b 77 2b 03 1d 20 f7 73 2b 73 e1 11 50 00 19 d1 15 20 e9 18"
      },
      {
        "addr": "8b4",
        "bytes": "4d 44 e1 7e 2b ed b9 28 03 d9 13 d9 d9 ed a1 d9 ea ac 08 d9 eb 18 03 21 00 00 11 04 00 b7 ed 52 30 24 db 10 01 00 04 21"
      },
      {
        "addr": "8f2",
        "bytes": "43 08 cd f9 07 c3 66 08 db 10 db 13 cb 4f 20 03 cd f9 07 3a ff e3 b7 20 14 21 fc e3 7e 3c 5f fe 03 20 07 e5 cd 43 08 1e"
      },
      {
        "addr": "2069",
        "bytes": "eb 73 23 72 23 d1 73 23 72 fd e9 d1 d9 d1 d9 e1 d9 e1 d9 d9 19 d9 ed 5a d9 e5 d9 e5 fd e9 d1 d9 d1 d9 e1 d9 e1 d9 d9 b7"
      }
    ]
  },
  {
    "name": "ONE-LINE prologue",
    "pat": "c5 fd e5 fd 2a ?? ?? fd 66 ?? fd 6e ?? fd 56 ?? fd 5e ?? d9 fd 66 ?? fd 6e ?? fd 56 ?? fd 5e ?? d9 fd 7e ?? cb 7f 28 ??",
    "hits": [],
    "best": 24,
    "total": 40,
    "near": [
      {
        "addr": "1cb8",
        "bytes": "c5 d5 c1 fd 2a e6 fe fd 66 34 fd 6e 33 fd 56 32 fd 5e 31 cd 45 1c c1 fd e1 fd e9 d1 cd 77 1a e1 d5 cd c5 1a d1 c5 d9 c1"
      },
      {
        "addr": "85c3",
        "bytes": "fe fd 46 1d fd 4e 1c fd 66 32 fd 6e 31 fd 56 0f fd 5e 0e d5 cd 8b 85 fd 74 1d fd 75 1c fd 72 27 fd 73 26 fd 46 1f fd 4e"
      }
    ]
  },
  {
    "name": "ONE-LINE coordinate prep",
    "pat": "7d e6 c0 6f 7b e6 c0 5f e5 cd ?? ?? e3 d9 08",
    "hits": [],
    "best": 6,
    "total": 15,
    "near": [
      {
        "addr": "99df",
        "bytes": "0f e6 0f 57 7b e6 0f 5f cd a6 99 fd 6e f1 fd"
      }
    ]
  },
  {
    "name": "ONE-LINE tail",
    "pat": "d1 e1 e5 a7 ed 52 e1 38 ?? eb cd ?? ?? cd ?? ?? 18 ?? cd ?? ?? cd ?? ?? dd e1 fd e1 c1 fd e9",
    "hits": [],
    "best": 16,
    "total": 31,
    "near": [
      {
        "addr": "1db5",
        "bytes": "cd b5 1a d5 fd e9 fd e5 c5 dd e5 fd 2a e6 fe cd 91 19 cd 0d 13 cd 73 19 dd e1 c1 fd e1 fd e9"
      },
      {
        "addr": "1ddd",
        "bytes": "fd 56 1d fd 5e 1c fd 66 1f fd 6e 1e cd df 11 cd 91 19 cd dd 12 cd 73 19 dd e1 c1 fd e1 fd e9"
      },
      {
        "addr": "1e05",
        "bytes": "fd 56 1d fd 5e 1c fd 66 1f fd 6e 1e cd df 11 cd 91 19 cd 2b 13 cd 73 19 dd e1 c1 fd e1 fd e9"
      },
      {
        "addr": "211f",
        "bytes": "19 0d c2 f1 20 c9 d9 c1 d1 e1 d9 e1 c5 dd e5 fd e5 d9 d5 fd e1 cd c4 20 fd e1 dd e1 c1 fd e9"
      },
      {
        "addr": "96f7",
        "bytes": "d1 c1 04 78 fe 04 38 ae c1 c9 c5 fd e5 fd 2a e6 fe fd 5e 3f fd 56 3e cd 82 96 fd e1 c1 fd e9"
      }
    ]
  }
]
```

## Original disk dictionary survey

WB disks/robby.dnaimg is the original 316416-byte image identified by prior Degler audit SHA256 009438a6b29f33420b7e0a7b6ae324db710e986127907e3b9b5f48a38287ea5a (prior audit, not recalculated here). Garbage.txt 43 projected screen matches: 13 allocation headers, 13 allocated data, 17 other; line graphics blocks 289–299 unallocated. Source disk origin rather than production ROM extraction. Prior text extraction undercounted rows; use original disk directly. Scan printable nonspace names 1–31, $7F length mask, unrestricted entry byte, inferred constant link displacement, strictly backward links, longest chain per zero-based 1KB block, >=5 records. Adjacent block groups summarized; counts are local records, not unique vocabulary, and may omit cross-block records. No global address mapping or proof of active vocabulary. 43 qualifying block chains; 1311 candidate records.
```json
[
  {
    "blocks": "1",
    "base": "2c00",
    "records": 9,
    "adjacentVerified": 8,
    "first": "PDSECT",
    "last": "BOOTTRK",
    "selected": []
  },
  {
    "blocks": "11-16",
    "base": "eda4",
    "records": 194,
    "adjacentVerified": 192,
    "first": ".eot",
    "last": "BOOTTRK",
    "selected": [
      "LINELOAD",
      "LINE",
      "XC?",
      "LINELOAD"
    ]
  },
  {
    "blocks": "17-26",
    "base": "fc00",
    "records": 361,
    "adjacentVerified": 358,
    "first": "comvir",
    "last": "conmod",
    "selected": [
      "XCHG,",
      "cline",
      "aline",
      "getline",
      "overline",
      "linetype",
      "newline"
    ]
  },
  {
    "blocks": "28",
    "base": "fc00",
    "records": 45,
    "adjacentVerified": 44,
    "first": "$BC",
    "last": "Q",
    "selected": [
      "XCNT"
    ]
  },
  {
    "blocks": "29",
    "base": "a400",
    "records": 15,
    "adjacentVerified": 14,
    "first": "C/L*",
    "last": "ELSE",
    "selected": [
      "LINELOAD"
    ]
  },
  {
    "blocks": "30",
    "base": "b000",
    "records": 45,
    "adjacentVerified": 44,
    "first": "FORGET",
    "last": "LOAD",
    "selected": []
  },
  {
    "blocks": "31",
    "base": "ac00",
    "records": 27,
    "adjacentVerified": 26,
    "first": "CHAIN",
    "last": ".hou",
    "selected": []
  },
  {
    "blocks": "36-42",
    "base": "7000",
    "records": 274,
    "adjacentVerified": 272,
    "first": ".NEXT.",
    "last": "sign-on",
    "selected": []
  },
  {
    "blocks": "65",
    "base": "8000",
    "records": 34,
    "adjacentVerified": 33,
    "first": "setmvmrnoiy",
    "last": "XADJ",
    "selected": []
  },
  {
    "blocks": "123",
    "base": "9800",
    "records": 11,
    "adjacentVerified": 10,
    "first": "blow4sub",
    "last": "string-post",
    "selected": []
  },
  {
    "blocks": "135",
    "base": "8800",
    "records": 39,
    "adjacentVerified": 38,
    "first": "XOR-ON",
    "last": "TT",
    "selected": [
      "SLEEP?",
      "TASK-MASTER"
    ]
  },
  {
    "blocks": "145",
    "base": "6400",
    "records": 65,
    "adjacentVerified": 64,
    "first": "THEWRA",
    "last": "MEMDIST",
    "selected": [
      "STARTEXCITE"
    ]
  },
  {
    "blocks": "160",
    "base": "fd20",
    "records": 5,
    "adjacentVerified": 4,
    "first": "writep",
    "last": "transition",
    "selected": []
  },
  {
    "blocks": "179",
    "base": "ec00",
    "records": 33,
    "adjacentVerified": 32,
    "first": "MUNCH-S",
    "last": "EYEBALLS-PAT",
    "selected": [
      "CHECK:VECTOR:LIST"
    ]
  },
  {
    "blocks": "188",
    "base": "3ce0",
    "records": 37,
    "adjacentVerified": 36,
    "first": ".BLK#",
    "last": ".HOPS",
    "selected": [
      "LINELOAD",
      "FSLD"
    ]
  },
  {
    "blocks": "200-202",
    "base": "6800",
    "records": 35,
    "adjacentVerified": 34,
    "first": "XSUM2",
    "last": "WAIT",
    "selected": [
      "task-master",
      "TASK-MASTER",
      ";TASK:",
      "SLEEP",
      "WAKEUP",
      "vect",
      "timer-chk",
      "anim-calc",
      "limit-chk",
      "angvect"
    ]
  },
  {
    "blocks": "207",
    "base": "a800",
    "records": 8,
    "adjacentVerified": 7,
    "first": "h-f",
    "last": "GAMELP",
    "selected": []
  },
  {
    "blocks": "213",
    "base": "3c00",
    "records": 35,
    "adjacentVerified": 34,
    "first": "angvect",
    "last": "FILL",
    "selected": [
      "angvect",
      "PBLINES"
    ]
  },
  {
    "blocks": "216",
    "base": "7c00",
    "records": 15,
    "adjacentVerified": 14,
    "first": "HOTFLIP",
    "last": "EXP",
    "selected": [
      "MONSTER-TASK"
    ]
  },
  {
    "blocks": "234",
    "base": "3400",
    "records": 13,
    "adjacentVerified": 12,
    "first": "MIS-INT",
    "last": "EXP",
    "selected": [
      "MONSTER-TASK"
    ]
  },
  {
    "blocks": "238",
    "base": "2400",
    "records": 11,
    "adjacentVerified": 10,
    "first": "VISMONWRITE",
    "last": "EXP",
    "selected": [
      "MONSTER-TASK"
    ]
  }
]
```

## Final research checkpoint

The December rescan is complete at the agreed research stopping point. Original ROMs, disk bytes, executable assembly and build scripts remain unchanged by the comparison passes. No fresh assembly or emulator run claimed.

### Evidence inventory

| Artifact | Result |
| --- | --- |
| [DEVELOPMENT-REMNANTS.md](DEVELOPMENT-REMNANTS.md) | Original disk and Degler archive provenance, source inventory |
| [ROTO-DISK-DICTIONARY-CHAINS.json](ROTO-DISK-DICTIONARY-CHAINS.json) | 959 records, 898 distinct case-sensitive spellings, 11 selected longest linked chains; wider per-block survey 1311 candidate records in 43 chains |
| [ROTO-TENPIN-VGER-BODY-COMPARISON.json](ROTO-TENPIN-VGER-BODY-COMPARISON.json) | 42 bounded body comparisons, 34 distinct spellings, including conserved vect, timer-chk and cosines payload; anim-calc variant |
| [ROTO-VGER-PRODUCTION-COMPARISON.json](ROTO-VGER-PRODUCTION-COMPARISON.json) | 30 host records evaluated; hook native payload exact 10 bytes at $16C5; other production candidates not certified entry points |
| [ROTO-MONSTER-DEVELOPMENT-VARIANTS.json](ROTO-MONSTER-DEVELOPMENT-VARIANTS.json) | 3 saved states, 30 pairwise comparisons, MONVEL and BLUEFILL identical; block 238 contains VSCR and larger MONSTERMASH |
| This document | Production archive, expanded ROM scan, Garbage.txt signatures and disk survey |

### Findings and boundaries

- All ten original 4096-byte CPU members agree with MAME 0.289 manifest CRC32/SHA-1, all sums $FF. The manifest was reopened at finalization and agrees with the table above. No coherent named host dictionary was qualified in production ROMs (longest weak chain 3).
- Original WB disk `disks/robby.dnaimg` is 309 screens / 316416 bytes; saved loader date 2/25/82. Garbage.txt is a seven-bit projection of 43 disk screens, not ROM extraction. Earlier partial raw-text parser undercounted complete rows; its no-match result applies only to its selected subset and is not a whole-disk comparison.
- Garbage.txt blocks 289–299 preserve original clipping and line graphics. Manually translated 13 signatures found no exact matches in commercial ROMs; no proof of exclusion or native XC assembly.
- The selected dictionary chains contain 898 distinct spellings, not 898 proven unique semantic words. Same spelling may denote distinct vocabularies. Region offsets are inferred local mappings, not a single disk-wide address map.
- VGER vect has same length (78 bytes including 5-byte wrapper) and matching instruction structure with displaced vector fields; timer-chk 41 bytes differs in four address operands; cosines has identical 65-byte payload. Larger animation variants require further instruction qualification. Ten Pin X8 reconstructed from byte-preserving DEFB source, not freshly hashed in that comparison.
- Production comparison is seed-based and fixed alignment; absolute/relative branch substitutions or inserted instructions can shift candidates. Only hook exact native body match is claimed; other locations are candidates. The WB packed ROM reference was checksum-checked but SHA-256 not freshly recomputed in these passes.
- Fixed $3FF6–$3FFE five target bindings verified. MAZELST points to $DFF4; MAKE:MAZE source indexes first three entries under normal nonnegative game-state inputs. Remaining cells unresolved. Five checksum candidate bytes verified; designation as reserved checksum bytes not established.
- Three monster dictionary states preserve structural variants; disk position does not establish chronology; speculative 16-bit cell deltas may include inline byte operands.

### Console '82 follow-on research

Use original DNA source and target XC first. Prioritize comparing vect, timer-chk, task scheduling, animation flags and vector field layouts against original July 1982 console vocabulary; qualify exact ABI rather than copying arcade binaries. Preserve Garbage.txt LINE / ONE-LINE and clipping source as library research, not a requirement for Mission Attack. Cross-reference Ten Pin X8 and Ms. Gorf source; retain hardware synchronization under game-facing vocabulary. No Workbench change authorized or made by this checkpoint.

### Deferred

Full opcode-level production entry mapping, whole-disk exact match coverage, all disconnected dictionary fragments, native compilation of unused graphics source, checksum placement proof and complete chronological reconstruction of saved development states. These are optional follow-on investigations, not blockers to closing the rescan. 
