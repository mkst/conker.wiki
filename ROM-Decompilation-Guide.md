This page contains the notes I've been making during the start of decompiling CBFD.

# start

```
mkdir ~/conker
cd ~/conker
git init
```

# n64splat

Download:
```sh
mkdir tools
git submodule add https://github.com/ethteck/n64splat tools/n64splat
```
Create dummy Makefile
```
cp tools/n64splat/makefile_template.txt Makefile
```
Install pre-requisites (note: needs Python 3.7+)

```sh
sudo apt-get install python3-pip
pip3 install capstone pycparser #
```
Create example config
```
python3 tools/n64splat/create_config.py baserom.us.z64
```

Edit the file, add option:

```yaml
options:
  - "find-file-boundaries"
```

**Example start of n64splat yaml:**

```yaml
name: "Conker's Bad Fur Day (US)"
basename: conker
options:
  compiler: IDO
  cpp_args:
  - "-Iinclude"
  - "-Iinclude/2.0L"
  - "-D_LANGUAGE_C"
  extensions: "custom/n64splat"
  modes:
  - all
segments:
  - name:  header
    type:  header
    start: 0x00000000
  - name:  boot
    type:  bin
    start: 0x00000040
  - type:  code
    start: 0x00001000
    vram:  0x80001000
    files:
    - [0x1000, "asm"]
  - [0x20000, "bin"] ### just try to analyse a small chunk to begin with - until you determine where the code ends
  - [0x04000000]
```


## get vram offset

```sh
$ python3 tools/n64splat/util/rominfo.py conker.us.z64
Image name: CONKER BFD
Country code: E - North America
Libultra version: G
CRC1: 30C7AC50
CRC2: 7704072D
CIC: 6105 / 7105
RAM entry point: 0x80001000
```

python3 tools/n64splat/split.py baserom.us.z64 configs/conker.us.yaml .

# Tools

Take the following from an existing project; recomp builds are recommended over the original IDO versions:

- IDO 5.3 Compiler
- IDO 7.1 Compiler

# Makefile

Add `-I include` to `AS_FLAGS` and take `include/macros.inc` from sm64 decomp copy in as `macro.inc`


# First function

Pick a small asm, paste into [https://simonsoftware.se/other/mips_to_c.py](mips_to_c).

Add file as `src/func_name.c` and edit configuration, e.g.

```yaml
- [0x15550, "asm"]
- [0x17870, "asm"]
- [0x17AA0, "c", "code_17AA0"] # new function being added
- [0x17AF0, "asm"]
- [0x17DF0, "asm"]
```

Re-run

```
python3 tools/n64splat/split.py baserom.us.z64 configs/conker.us.yaml .
```

Compile:

```
make
```

It will that the file does not match:

```
build/conker.us.z64: FAILED
sha1sum: WARNING: 1 computed checksum did NOT match
make: *** [Makefile:87: verify] Error 1
```

Use the diff tool to highlight differences:

```
python3 tools/asm-differ/diff.py 0x17AA0

17aa0:    addiu   sp,sp,-0x28                     i 17aa0:    addiu   sp,sp,-0x20
17aa4:    sw      ra,0x14(sp)                       17aa4:    sw      ra,0x14(sp)
17aa8:    sw      a0,0x28(sp)                     s 17aa8:    sw      a0,0x20(sp)
17aac:    li      t6,0xf                            17aac:    li      t6,0xf
17ab0:    sh      t6,0x18(sp)                     s 17ab0:    sh      t6,0x1e(sp)
17ab4:    lw      a0,0x28(sp)                     s 17ab4:    lw      a0,0x20(sp)
17ab8:    addiu   a1,sp,0x18                      i 17ab8:    addiu   a1,sp,0x1e
17abc:    move    a2,zero                           17abc:    move    a2,zero
17ac0:    li      a3,2                              17ac0:    li      a3,2
17ac4:    jal     0x1c224                           17ac4:    jal     0x1c224
17ac8:    addiu   a0,a0,0x48                        17ac8:    addiu   a0,a0,0x48
17acc:    b       0x17ad4 ~>                        17acc:    b       0x17ad4 ~>
17ad0:    nop                                       17ad0:    nop
17ad4:    lw      ra,0x14(sp)                       17ad4:    lw      ra,0x14(sp)
17ad8:    addiu   sp,sp,0x28                      i 17ad8:    addiu   sp,sp,0x20
17adc:    jr      ra                                17adc:    jr      ra
17ae0:    nop                                       17ae0:    nop
17ae4:    nop                                       17ae4:    nop
```

So solve we need to add padding to the stack. This is trial-and-error. Eventually running make will give:

```
build/conker.us.z64: OK
```

# Finding other code sections

# Finding MP3s

# Finding compressed sections
