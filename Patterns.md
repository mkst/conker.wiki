**b/nop**

```
348:    bne     t8,at,380 ~>                      i 348:    bne     t8,at,378 ~>
34c:    nop                                         34c:    nop
350:    b       358 ~>                            <
354:    nop                                       <
358: ~> li      t9,0x20                             350:    li      t9,0x20
35c:    sh      t9,0x1c(sp)                         354:    sh      t9,0x1c(sp)
360:    lw      t0,0x2c(sp)                         358:    lw      t0,0x2c(sp)
```

This occurs when there is an `if(0) {}` statement with `-g`.

**'arg0 + 0x10' when arg0 is a struct**

```c
func_8001C770(arg0 + 0x10);
```
becomes
```c
func_8001C770(&arg0->unk10);
```