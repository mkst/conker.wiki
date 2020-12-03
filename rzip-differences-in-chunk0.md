# Overview

File sizes differ (new vs original)

```
-rwxrwxrwx 1 mark mark 2826 Dec  3 22:45 0018.gz*   -rwxrwxrwx 1 mark mark 2828 Dec  3 22:35 0018.gz*
-rwxrwxrwx 1 mark mark 2606 Dec  3 22:45 0063.gz*   -rwxrwxrwx 1 mark mark 2608 Dec  3 22:35 0063.gz*
-rwxrwxrwx 1 mark mark 2778 Dec  3 22:45 0066.gz*   -rwxrwxrwx 1 mark mark 2776 Dec  3 22:35 0066.gz*
```

New file is therefore **2 bytes** shorter overall.

Due to differences in the files themselves, the padding also differs on a handful of files.

```sh
$ diff chunk0/build/split/ rzip/chunk0 | grep Bin
Binary files chunk0/build/split/0013.gz and rzip/chunk0/0013.gz differ
Binary files chunk0/build/split/0018.gz and rzip/chunk0/0018.gz differ
Binary files chunk0/build/split/0019.gz and rzip/chunk0/0019.gz differ
Binary files chunk0/build/split/0023.gz and rzip/chunk0/0023.gz differ
Binary files chunk0/build/split/0026.gz and rzip/chunk0/0026.gz differ
Binary files chunk0/build/split/0040.gz and rzip/chunk0/0040.gz differ
Binary files chunk0/build/split/0063.gz and rzip/chunk0/0063.gz differ
Binary files chunk0/build/split/0066.gz and rzip/chunk0/0066.gz differ
Binary files chunk0/build/split/0067.gz and rzip/chunk0/0067.gz differ
Binary files chunk0/build/split/0076.gz and rzip/chunk0/0076.gz differ
Binary files chunk0/build/split/0079.gz and rzip/chunk0/0079.gz differ
Binary files chunk0/build/split/0168.gz and rzip/chunk0/0168.gz differ
Binary files chunk0/build/split/0181.gz and rzip/chunk0/0181.gz differ
Binary files chunk0/build/split/0236.gz and rzip/chunk0/0236.gz differ
Binary files chunk0/build/split/0240.gz and rzip/chunk0/0240.gz differ
Binary files chunk0/build/split/0255.gz and rzip/chunk0/0255.gz differ
Binary files chunk0/build/split/0261.gz and rzip/chunk0/0261.gz differ
Binary files chunk0/build/split/0262.gz and rzip/chunk0/0262.gz differ
Binary files chunk0/build/split/0263.gz and rzip/chunk0/0263.gz differ
Binary files chunk0/build/split/0265.gz and rzip/chunk0/0265.gz differ
Binary files chunk0/build/split/0267.gz and rzip/chunk0/0267.gz differ
Binary files chunk0/build/split/0354.gz and rzip/chunk0/0354.gz differ
Binary files chunk0/build/split/0358.gz and rzip/chunk0/0358.gz differ
Binary files chunk0/build/split/0363.gz and rzip/chunk0/0363.gz differ
Binary files chunk0/build/split/0449.gz and rzip/chunk0/0449.gz differ
Binary files chunk0/build/split/0474.gz and rzip/chunk0/0474.gz differ
```


# Comparison via binwalk

Comparison made via binwalk, i.e.

```
binwalk -W joined/0013.gz ../rzip/chunk0/0013.gz
```


## Binary files joined/0013.gz and ../rzip/chunk0/0013.gz differ

Final 5 bytes differ

```
0x00000720  F9 FC 30 E3 3A 7F FF 01 F9 3E FD 6A 0E 15 FF EB |..0.:....>.j....| \ F9 FC 30 E3 3A 7F FF 01 F9 3E FD 6A 0E 15 FF EB |..0.:....>.j....|
0x00000730  9D 2A 63 47 61 1F F1 BF B5 DE 20 99 C7 F3 AA 4B |.*cGa..........K| / 9D 2A 63 47 61 1F F1 BF B5 DE 20 99 C7 F3 AA 4B |.*cGa..........K|
0x00000740  EE A7 FF 02 3F XX XX XX XX XX XX XX XX XX XX XX |....?...........| \ F2 F7 BF 3F XX XX XX XX XX XX XX XX XX XX XX XX |...?............|
```

## Binary files joined/0018.gz and ../rzip/chunk0/0018.gz differ

Only a few sections match

## Binary files joined/0040.gz and ../rzip/chunk0/0040.gz differ

2 bytes differ in final few bytes
```
0x000009E0  38 72 1E 7C 70 68 A3 9D F3 71 E4 7C 09 39 BF 91 |8r.|ph...q.|.9..| \ 38 72 1E 7C 70 68 A3 9D F3 71 E4 7C 09 39 BF 91 |8r.|ph...q.|.9..|
0x000009F0  6A 71 6F E0 DE C0 BD 0F F7 3E FE B6 EB 7F 4C 39 |jqo......>....L9| / 6A 71 6F E0 DE C0 BD 0F F7 3E FE B6 EB 7F 4C 39 |jqo......>....L9|
0x00000A00  A3 BC 47 7E CE 73 DA 14 08 72 9D B1 EF FF 07 F1 |..G~.s...r......| \ A3 BC 47 7E CE 73 DA 14 08 72 9D 71 E4 FF 07 F1 |..G~.s...r.q....|
```

## Binary files joined/0063.gz and ../rzip/chunk0/0063.gz differ

4 bytes differ at end of file
```
0x00000A00  B2 86 B5 F3 30 6B 47 9F B9 40 1C AB B4 E6 AE C8 |....0kG..@......| \ B2 86 B5 F3 30 6B 47 9F B9 40 1C AB B4 E6 AE C8 |....0kG..@......|
0x00000A10  41 79 0F 11 1B 25 C0 3B F4 F9 DD 66 DD 2C 73 3A |Ay...%.;...f.,s:| / 41 79 0F 11 1B 25 C0 3B F4 F9 DD 66 DD 2C 73 3A |Ay...%.;...f.,s:|
0x00000A20  48 1F 4F DA 93 B2 7F C3 AB A8 13 BB FF 03 6C XX |H.O...........l.| \ 48 1F 4F DA 93 B2 7F C3 AB A8 93 B7 F5 FF 00 6C |H.O............l|
```
## Binary files joined/0066.gz and ../rzip/chunk0/0066.gz differ
File differs completely

## Binary files joined/0168.gz and ../rzip/chunk0/0168.gz differ

50:50 chunks that match vs those that do not.

## Binary files joined/0181.gz and ../rzip/chunk0/0181.gz differ

Final 4 bytes before padding differ.

```
0x00000990  03 26 6D EF A7 ED 3F A5 ED 4F D3 F6 67 68 F7 00 |.&m...?..O..gh..| / 03 26 6D EF A7 ED 3F A5 ED 4F D3 F6 67 68 F7 00 |.&m...?..O..gh..|
0x000009A0  FD B2 5B 70 37 FB 56 F7 BF 0C 50 1B 61 CF CD 5E |..[p7.V...P.a..^| \ FD B2 5B 70 37 FB 56 F7 BF 0C 50 1B 61 CF CD 5E |..[p7.V...P.a..^|
0x000009B0  24 97 61 CF 2A EA 6B 88 B1 1C 5E 8B E5 BF 01 FD |$.a.*.k...^.....| / 24 97 61 CF 2A EA 6B 88 B1 1C 5E FB DF F0 6F FD |$.a.*.k...^...o.|
```
## Binary files joined/0236.gz and ../rzip/chunk0/0236.gz differ

File differs completely

## Binary files joined/0240.gz and ../rzip/chunk0/0240.gz differ

3 bytes at end
```
0x000009D0  A7 AE AD 3D 70 DD DA 3B 03 2B F7 A2 5C 4F AC E4 |...=p..;.+..\O..| / A7 AE AD 3D 70 DD DA 3B 03 2B F7 A2 5C 4F AC E4 |...=p..;.+..\O..|
0x000009E0  9D 5D 53 D5 72 42 DE 87 EB 24 47 C9 79 F9 AB 09 |.]S.rB...$G.y...| \ 9D 5D 53 D5 72 42 DE 87 EB 24 47 C9 79 F9 AB 09 |.]S.rB...$G.y...|
0x000009F0  54 BE 95 E3 7F 01 XX XX XX XX XX XX XX XX XX XX |T...............| / 54 BE 95 0F FF 05 XX XX XX XX XX XX XX XX XX XX |T...............|
```

## Binary files joined/0255.gz and ../rzip/chunk0/0255.gz differ

3 bytes at end
```
0x00000B00  44 30 6B 2B FB BA F5 A1 05 1E 27 EB 69 01 1F E0 |D0k+......'.i...| \ 44 30 6B 2B FB BA F5 A1 05 1E 27 EB 69 01 1F E0 |D0k+......'.i...|
0x00000B10  7B 52 F3 F5 AA 89 7F 21 B4 71 F1 4B CD C7 38 BF |{R.....!.q.K..8.| / 7B 52 F3 F5 AA 89 7F 21 B4 71 F1 4B CD C7 38 BF |{R.....!.q.K..8.|
0x00000B20  2E 6D FE 0F XX XX XX XX XX XX XX XX XX XX XX XX |.m..............| \ 2E F3 E4 FF XX XX XX XX XX XX XX XX XX XX XX XX |................|
```
## Binary files joined/0261.gz and ../rzip/chunk0/0261.gz differ

After first 0x150 bytes, files differ completely

## Binary files joined/0267.gz and ../rzip/chunk0/0267.gz differ

Approximately 50:50 matching

## Binary files joined/0354.gz and ../rzip/chunk0/0354.gz differ

3 bytes at end
```
0x00000850  B3 B6 75 B9 EB 6A 1F 61 DD 50 63 5D EE FF 03 E5 |..u..j.a.Pc]....| / B3 B6 75 B9 EB 6A 1F 61 DD 50 63 5D EE FF 03 E5 |..u..j.a.Pc]....|
0x00000860  BD 2D F1 D8 DA A9 8F B0 F6 8D A6 87 D0 57 1A 3E |.-...........W.>| \ BD 2D F1 D8 DA A9 8F B0 F6 8D A6 87 D0 57 1A 3E |.-...........W.>|
0x00000870  42 9F BD 90 49 9A 11 6F DF 2E EB 21 39 3F 26 3D |B...I..o...!9?&=| / 42 9F BD 90 49 9A 11 6F DF 2E EB 21 39 3F 26 3D |B...I..o...!9?&=|
0x00000880  85 1E 7C 41 7A 82 7C 9F 95 FE EB 78 6E A1 26 FF |..|Az.|....xn.&.| \ 85 1E 7C 41 7A 82 7C 9F 95 FE EB 78 6E A1 26 7D |..|Az.|....xn.&}|
0x00000890  FB 0F XX XX XX XX XX XX XX XX XX XX XX XX XX XX |................| / E2 3F XX XX XX XX XX XX XX XX XX XX XX XX XX XX |.?..............|
```
## Binary files joined/0358.gz and ../rzip/chunk0/0358.gz differ

1 byte at end
```
0x00000A60  2B EA 8D D0 9A 82 E6 64 B9 DE 82 7E C4 8A FA 41 |+......d...~...A| \ 2B EA 8D D0 9A 82 E6 64 B9 DE 82 7E C4 8A FA 41 |+......d...~...A|
0x00000A70  DF 0A 7D 2F E2 7F B3 81 3E 4B 8D 0B 7B 3A D6 9C |..}/....>K..{:..| / DF 0A 7D 2F E2 7F B3 81 3E 4B 8D 0B 7B 3A D6 9C |..}/....>K..{:..|
0x00000A80  A6 8E 89 38 DC BD 80 EB 3F 6C XX XX XX XX XX XX |...8....?l......| \ A6 8E 89 38 DC BD 80 F7 3F 6C XX XX XX XX XX XX |...8....?l......|

```
## Binary files joined/0363.gz and ../rzip/chunk0/0363.gz differ

Apart from a few chunks, file differs completely

## Binary files joined/0449.gz and ../rzip/chunk0/0449.gz differ

5 bytes differ at end
```
0x00000A50  35 35 D4 A8 A9 61 62 1B 4E F6 A3 85 B5 34 C0 5A |55...ab.N....4.Z| / 35 35 D4 A8 A9 61 62 1B 4E F6 A3 85 B5 34 C0 5A |55...ab.N....4.Z|
0x00000A60  7A 57 F1 04 D7 32 5E 5F 6A 55 7F A4 EC E8 D7 64 |zW...2^_jU.....d| \ 7A 57 F1 04 D7 32 5E 5F 6A 55 7F A4 EC E8 D7 E4 |zW...2^_jU......|
0x00000A70  DD BF 01 XX XX XX XX XX XX XX XX XX XX XX XX XX |................| / FF F9 BF 01 XX XX XX XX XX XX XX XX XX XX XX XX |................|
```
## Binary files joined/0474.gz and ../rzip/chunk0/0474.gz differ

2 bytes differ at end
```
0x00000B00  F5 95 38 C1 72 1C 95 71 5A 9C 38 D5 FD F8 4A 9C |..8.r..qZ.8...J.| \ F5 95 38 C1 72 1C 95 71 5A 9C 38 D5 FD F8 4A 9C |..8.r..qZ.8...J.|
0x00000B10  E6 72 9C 6D 8C A3 3B 71 94 FD D6 57 E2 68 E5 38 |.r.m..;q...W.h.8| / E6 72 9C 6D 8C A3 3B 71 94 FD D6 57 E2 68 E5 38 |.r.m..;q...W.h.8|
0x00000B20  7E 62 9B 60 4D 35 6A 55 90 35 6D 93 B5 FD 1F B3 |~b.`M5jU.5m.....| \ 7E 62 9B 60 4D 35 6A 55 90 35 6D 93 1C FB 1F B3 |~b.`M5jU.5m.....|
```
