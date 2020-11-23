As with every page in the wiki, this is a work-in-progress and will be updated as more information is understood about the ROM.

# Header

The header is pretty straightforward. The one thing of interest is the suggestion that this uses `libultra 2.0G` (Revision: 0x14 => 20, 0x47-> "G").
```s
.section .header, "a"

.word 0x80371240              /* PI PSD Domain 1 register */
.word 0x0000000F              /* Clockrate setting */
.word 0x80001000              /* Entrypoint address */
.word 0x00001447              /* Revision */
.word 0x30C7AC50              /* Checksum 1 */
.word 0x7704072D              /* Checksum 2 */
.word 0x00000000              /* Unknown 1 */
.word 0x00000000              /* Unknown 2 */
.ascii "CONKER BFD          " /* Internal ROM name */
.word 0x00000000              /* Unknown 3 */
.word 0x0000004E              /* Cartridge */
.ascii "FU"                   /* Cartridge ID */
.ascii "E"                    /* Country code */
.byte 00                      /* Version */
```
# Boot

TBD; has not yet been looked at.

# Code

Three sections of code have been discovered so far:
 - 0x00001000 to 0x000290D0; appears to be initialisation code and libultra
 - 0x00042C50 to 0x00186b50; aka "chunk0", compressed with gzip, appears to be the game code
 - 0x0019EA88 to 0x001A2190; tbd but includes some libultra code

## 0x8000000

## 0x8500000

## 0x8600000

# Assets

The rest of the ROM contains a mixture of compressed and uncompressed sections. 

## compressedXX

Immediately after the last code section are 7 compressed chunks. These differ from the later chunks as they do not appear to have a corresponding section in the ROM that gives their offsets.

These sections can be decompressed with the `extract_compressed.py` script and corresponding config yaml. See the [README](https://github.com/mkst/conker/blob/master/config/README.md) for more information.

### compressed00

Contains 1011 files.

### compressed01

Contains 2 files.

### compressed02

Contains 436 files.

### compressed03

Contains 255 files.

### compressed04

Contains 933 files.

### compressed05

Contains 1945 files.

### compressed06

Contains 3169 files.

## assetsXX

After the 7 compressed chunks is an offsets table that gives the starts of 20 (0x00 thru 0x1C) additional compressed sections. Each of these compressed sections contains a header with the offsets of the compressed sections within it.

### assets00

### assets01

### assets02

### assets03

### assets04

### assets05

### assets06

Contains dialogue text

```sh
mkdir -p text
python3 tools/extract_compressed.py config/assets06.yaml rzip/assets06/assets06.bin text/
```

### assets07

### assets08

### assets09

### assets0A

### assets0B

### assets0C

### assets0D

### assets0E

### assets0F

### assets10

### assets11

### assets12

### assets13

### assets14

### assets15

### assets16
These are all the mp3s used in the game; sound effects and speech

### assets17

This is all the music used in the game:

 - 0000; gzip'd data; TBD
 - 0001; 420KB; TBD
 - 0002; 21MB; Sound Bank. Extract from the baserom via N64 Midi Tool into [DLS](https://en.wikipedia.org/wiki/DLS_format) format. Use [Vienna](http://www.synthfont.com/Downloads.html) to convert the .dls into .sf2.
 - 0003; 2800KB; Contain offsets table followed by all 149 (format TBD) music files, 
 - 0004; 140 bytes; appears to contain offsets into 0006?
 - 0005; TBD
 - 0006; TBD

#### assets17/0003 breakdown

```
00000000: 5331 0095 0000 04ac 0000 0061 0000 0510  S1.........a....
00000010: 0000 76fe 0000 7c10 0000 07b2 0000 83c4  ..v...|.........
00000020: 0000 0870 0000 8c34 0000 20ea 0000 ad20  ...p...4.. .... 
00000030: 0000 0b5f 0000 b880 0000 10ca 0000 c94c  ..._...........L
00000040: 0000 0700 0000 d04c 0000 0075 0000 d0c4  .......L...u....
```

- `0x5331` - 21297; magic?
- `0x0095` - 149; number of offsets
- `0x000004ac - 1196; offset 1
- `0x00000061 - 97; length 1
- `0x00000510 - 1296; offset 2
- `0x000076fe - 30462; length 2
- .. etc

### assets18

### assets19

### assets1A

### assets1B

### assets1C

Contains a bunch of text including:
 - Level names
 - Cheat codes (and swear words)
 - Credits

```sh
mkdir -p text/
python3 tools/extract_compressed.py config/assets1C.yaml rzip/assets1C/assets1C.bin text/
```

#### Cheats
```q
q)flip 34 cut (19*34)#1548 _ first read0 `:c:/tmp/00000020.bin
"VM INFO            "
"CHOCOLATESTARFISH  "
"BEELZEBUBSBUM      "
"SPUNKJOCKEY        "
"EASTEREGGSRUS      "
"WELLYTOP           "
"CHINDITVICTORY     "
"EATBOX             "
"BEEFCURTAINS       "
"BOVRILBULLETHOLE   "
"DRACULASTEABAGS    "
"DUTCHOVENS         "
"SPANIELSEARS       "
"XFYHIJERPWAL IELWZS"
"MONKEYSCHIN        "
"WELDERSBENCH       "
"RUSTYSHERIFFSBADGE "
"BILLYMILLROUNDABOUT"
"SKIP CUTSCENES     "
"SPEEDY MOVE        "
"ALL GOOD CHEATS    "
"INFO               "
"EASY               "
"VERYEASY           "
"ANCHOVYBAY         "
"PRINCEALBERT       "
"CLAMPIRATE         "
"*HEAT TWENTY SIGHT "
"*HEAT TWENTY EINE  "
"*HEAT THIRTY N     "
"*HEAT THIRTY ONE   "
"*HEAT THIRTY TWO   "
"\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000"
"\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000\000"
```