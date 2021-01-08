# Introduction

**NOTE:** 
The following assumes you've already run through the [Quickstart](https://github.com/mkst/conker/wiki/Quickstart) and are able to get `build/chunk0.bin: OK` when compiling `chunk0`. 

We are working with `chunk0` as this is the game logic and is the most accessible place to begin.

# Overview

The general steps are as follows, and these will make up headings for the rest of this section

1. Identify a **file** you wish to work on
2. Identify a **function** within the file to start with (either the first one, or the smallest is a good place to begin)
3. Update `n64splat` configuration and re-extract if required (if the file does not exist in `src/`)
4. Run `mips2c` locally (or [online](https://simonsoftware.se/other/mips_to_c.py)) to generate some `c` code
5. Replace the `GLOBAL_ASM("asm/nonmatching/code_123/func_1234")` with the `c` code
6. Run `asm-differ` to check for differences
7. Modify C code until it matches
8. Update `unknown_syms.txt` with any new variable offsets
9. Run `make` and ensure you get `build/chunk0.bin: OK`

## Identify a file you wish to work on

There are two scenarios:
- You are working on a function in existing C file
- You are working on a function in a file that does not have a C file associated with it

For this example, let's assume we want to work on a file that is yet to be migrated to C  - `asm/code_40D90.s`

## Identify a function within the file to start with

There are three scenarios:
- You are looking at a function in assembly (.s)
- You are looking at a `#pragma GLOBAL_ASM(...` line
- You are looking at a partially-decompiled function

For this example, we are looking at `asm/code_40D90.s`, and we will work with the first function `func_15040D90` which looks like this:

```
glabel func_15040D90
/* 40D90 15040D90 AFA40000 */  sw         $a0, ($sp)
/* 40D94 15040D94 03E00008 */  jr         $ra
/* 40D98 15040D98 00000000 */   nop       
```

**NOTE:** This is almost the simplest function you'll encounter - most function's aren't going to be this easy!

## Update n64splat configuration and re-extract if required

If your function is defined in an existing C file, there's no splat configuration to change and you can skip the next section.

If there is no C file, then you will need to update the splat configuration and re-run the split command.

### Updating n64splat configuration and extracting again

We've decided that we wish to work on `func_15040D90` within `asm/code_40D90.s`.Let's assume a snippet of our `chunk0.us.yaml` looks like 

```yaml
    - [0x40350, "c"]
    - [0x40D90, "asm"] # our function is in this section of the ROM
    - [0x412C0, "asm"]
    - [0x42D50, "c"]
```

We know that there is no C file associated with this function for two reasons:

1. The function was found within `asm/code_40D90.s` (rather than `nonmatching/code_40D90/func_15040D90.s`)
2. The yaml configuration for the parent file, `0x40D90`, has its type set to `"asm"` rather than `"c"`

We need to modify the configuration - simply changing `"asm"` to `"c"`:

```yaml
    - [0x40350, "c"]
    - [0x40D90, "c"] # we changed this line
    - [0x412C0, "asm"]
    - [0x42D50, "c"]
```

Then when we run `make extract` again, it will tell us that it has created a C file for us:

```sh
$ make extract
game.us.bin: OK
python3 ../tools/n64splat/split.py game.us.bin chunk0.us.yaml .
Wrote code_40D90 to ./src/code_40D90.c
....
Split 2 MB (100.00%) in defined segments
                code:     2 MB (100.00%) 2 split, 0 cached
             unknown:      0 B (0.00%) from unknown bin files
```

If we take a look at that file, we can see that it has a number of `GLOBAL_ASM` lines; these are used to include the raw assembly file within the C file.

```c
#include <ultra64.h>
#include "functions.h"
#include "variables.h"


#pragma GLOBAL_ASM("asm/nonmatchings/code_40D90/func_15040D90.s")

#pragma GLOBAL_ASM("asm/nonmatchings/code_40D90/func_15040D9C.s")

#pragma GLOBAL_ASM("asm/nonmatchings/code_40D90/func_15040FCC.s")

#pragma GLOBAL_ASM("asm/nonmatchings/code_40D90/func_1504129C.s")
```

**NOTE:**
All functions in the original assembly file `asm/code_40D90.s` are now split out into `asm/nonmatchings/code_40D90/`!

We should run `make` here to confirm that we can still build a matching ROM

```sh
$ make
<snip..>

build/chunk0.bin: OK
```

Now that we have confirmed the code matches, we need to take a copy of the build directory to be used as a 'golden source' to compare against as we try to decompile:

```sh
mkdir -p expected
cp -r build expected/
```

We are now ready to start decompiling the function.

## Run mips2c on the assembly file

For simplicity, we will use mips2c [online](https://simonsoftware.se/other/mips_to_c.py). Paste the function into the `MIPS assembly:` section, and click `Decompile`. You should get the following output on screen:

```c
void func_15040D90(s32 arg0) {

}
```

## Replace the GLOBAL_ASM with C code

This is as easy as replacing the `GLOBAL_ASM` line with the code (tip: comment out the `#pragma` in case you cannot get things to match!):

```c
#include <ultra64.h>
#include "functions.h"
#include "variables.h"


// #pragma GLOBAL_ASM("asm/nonmatchings/code_40D90/func_15040D90.s")
void func_15040D90(s32 arg0) {

}

#pragma GLOBAL_ASM("asm/nonmatchings/code_40D90/func_15040D9C.s")

#pragma GLOBAL_ASM("asm/nonmatchings/code_40D90/func_15040FCC.s")

#pragma GLOBAL_ASM("asm/nonmatchings/code_40D90/func_1504129C.s")
```

## Run asm-differ to check for differences

The `asm-differ` tool can take a few different arguments, we will be using `-mwo3` which basically means "watch for changes and automatically recompile, only work on the affected function rather than whole project, and show the previous diff".

in order to run `asm-differ` against `func_15040D90` we run:

```sh
python3 ../tools/asm-differ/diff.py -mwo3 func_15040D90
```

If it complains `Please ensure an OK .o file exists at "expected/build/src/code_40D90.o".` be sure you copied `build` into `expected/`. 

You should be greeted with the following:

```
TARGET                                              CURRENT                                           PREVIOUS
0:    sw      a0,0(sp)                              0:    sw      a0,0(sp)
4:    jr      ra                                    4:    jr      ra
8:    nop                                           8:    nop
c:    addiu   sp,sp,-8                              c:    addiu   sp,sp,-8
10:    lui     t1,0x800c                            10:    lui     t1,0x800c
14:    lui     t2,0x8003                            14:    lui     t2,0x8003
18:    addiu   t2,t2,-0x5518                        18:    addiu   t2,t2,-0x5518
1c:    addiu   t1,t1,-0x1640                        1c:    addiu   t1,t1,-0x1640
20:    sw      s0,4(sp)                             20:    sw      s0,4(sp)
```

There are no differences! 

## Modify C code until it matches

This section is a stub.

## Update unknown_syms.txt

This section is a stub.

## Run make to get the OK

If you believe you have gotten everything matching in your C file, run `make` to ensure you didn't break anything else via your changes. you should get an `OK`:

```sh
$ make
build/chunk0.bin: OK
```

And you can move on to the next function (and/or raise a PR to commit your changes to the repo!)
