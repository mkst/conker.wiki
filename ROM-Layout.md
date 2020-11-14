As with every page in the wiki, this is a work-in-progress and will be updated as more information is understood about the ROM.

# Header

The header is pretty straightforward. The one thing of interest is the suggestion that this uses libultra 2.0G (0x14 => 20, 0x47-> "G").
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

TBD

# Code

Three sections of code have been discovered so far:
 - 0x00001000 to 0x000290D0; appears to be initialisation code and libultra
 - 0x00042C50 to 0x00186b50; "chunk0", compressed with gzip, appears to be the game code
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

### compressed01

### compressed02

### compressed03

### compressed04

### compressed05

### compressed06

## assetsXX

After the 7 compressed chunks is an offsets table that gives the starts of 20 additional compressed sections. Each of these compressed sections contains a header describing the offsets of the compressed sections within it.

### assets00
### assets01
### assets02
### assets03
### assets04
### assets05
### assets06
### assets07
### assets08
### assets09
### assets10
### assets10
### assets10
### assets10
### assets10