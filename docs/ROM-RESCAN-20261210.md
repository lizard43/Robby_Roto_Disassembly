# Original MAME ROM audit — 2026-12-10

Canonical merged archive `roms/original/robby.zip`; archive SHA-1 `3e72a5002f06f26f9c16d1e3e3fbc28661236c32`. All 10 local ZIP members decompressed and CRC32/size verified. SHA-1 calculated from original decompressed bytes (not independently compared to MAME driver in this pass). Expanded printable dictionary scan with masks $7F/$1F, any entry opcode, constant predecessor displacement, decreasing physical offsets. No build/MAME execution. Original bytes preserved.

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
