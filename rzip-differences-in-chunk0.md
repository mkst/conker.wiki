# Overview

There is currently only 1 difference when compressing the chunk0 section:

```sh
$ make verify
build/chunk0.code.gz.bin: OK
build/chunk0.data.gz.bin: FAILED
sha1sum: WARNING: 1 computed checksum did NOT match
make: *** [Makefile:116: verify] Error 1
```

`5D` at `0x144AC` should be `1D`, so technically a 1-bit difference.
```sh
0x00014460  F6 8E F2 73 93 C7 4A 7B 2A C8 6B 31 8F A4 BD A4 |...s..J{*.k1....| \ F6 8E F2 73 93 C7 4A 7B 2A C8 6B 31 8F A4 BD A4 |...s..J{*.k1....|
0x00014470  28 5A 97 94 E7 93 83 8E 18 9E 9C 3A E1 F0 A4 BC |(Z.........:....| / 28 5A 97 94 E7 93 83 8E 18 9E 9C 3A E1 F0 A4 BC |(Z.........:....|
0x00014480  2E 75 EE F0 A3 24 86 94 64 FB 3E B7 21 7B DA A2 |.u...$..d.>.!{..| \ 2E 75 EE F0 A3 24 86 94 64 FB 3E B7 21 7B DA A2 |.u...$..d.>.!{..|
0x00014490  E3 24 AE F6 CA CE FB E3 8F 9A CC 15 2B 2A E4 76 |.$..........+*.v| / E3 24 AE F6 CA CE FB E3 8F 9A CC 15 2B 2A E4 76 |.$..........+*.v|
0x000144A0  52 1D 57 E7 E5 39 75 BC 42 1E 0F 1D E4 FF 01 00 |R.W..9u.B.......| \ 52 1D 57 E7 E5 39 75 BC 42 1E 0F 5D E4 FF 01 00 |R.W..9u.B..]....|
```