+++
date = '2026-12-10T09:30:00+02:00'
draft = false
title = "Causing a controlled stack crash: overwriting the return address"
description = "Taking the GDB reading from the last entry and acting on it: a deliberately vulnerable program, an oversized input, and a crash I can explain byte for byte."
cover = "images/segfault.webp"
categories = ['Notes']
series = ['Security from A to Z']
series_order = 8
tags = ['Stack', 'Buffer Overflow', 'GDB', 'Exploit Development']
+++

Two entries ago I measured the exact distance between a stack buffer and the saved return address. Today I use that number on purpose: a program with a real bug, an input long enough to reach past its buffer, and a crash I can account for completely, down to which bytes landed where. This is a crash, not a working exploit. Redirecting execution somewhere useful is further down the series.

> Lab VM only, on a program I wrote to be broken.

## The bug

```c
#include <stdio.h>
#include <string.h>

void greet(const char *input) {
    char buf[16];
    strcpy(buf, input);          // no length check: this is the bug
    printf("hi %s\n", buf);
}

int main(int argc, char **argv) {
    if (argc < 2) {
        printf("usage: %s <text>\n", argv[0]);
        return 1;
    }
    greet(argv[1]);
    printf("back in main, about to return normally\n");
    return 0;
}
```

`strcpy` copies until it hits a null byte in the source, no matter how big the destination is. `buf` holds 16 bytes; nothing stops a longer input from writing past it.

```bash
gcc -g -O0 -fno-stack-protector -no-pie -o vuln vuln.c
```

Same three flags as the last entry, for the same reason: a visible, unprotected frame to learn from. `-fno-stack-protector` specifically removes the canary that would normally catch this exact bug, which is why it gets its own entry later.

## Lining the input up with the frame

From the GDB entry, `buf` sits 24 bytes before the return address: 16 bytes of buffer, then 8 bytes of saved `rbp`. So an input built as:

- 16 bytes to fill `buf`
- 8 bytes to land exactly on the saved `rbp` slot
- 8 more bytes to land exactly on the return address slot

should let me see precisely where my input went.

```bash
python3 -c "print('A'*16 + 'B'*8 + 'ZYXWVUTS', end='')" > payload.txt
./vuln "$(cat payload.txt)"
echo "exit code: $?"
```

```text
Segmentation fault
exit code: 139
```

139 is 128 + 11: the shell's way of saying the program died from signal 11, `SIGSEGV`. The crash is real and reproducible.

## Watching it happen in GDB

```bash
gdb -q ./vuln
(gdb) set disassembly-flavor intel
(gdb) run "$(cat payload.txt)"
```

```text
Program received signal SIGSEGV, Segmentation fault.
0x00000000004011b6 in greet (input=0x7fffffffebd3 'A' <repeats 16 times>, "BBBBBBBBZYXWVUTS") at vuln.c:8
8	}
```

GDB stops right where the crash happened, and the input itself confirms the overflow reached both slots I was targeting.

### What's actually sitting on the stack

Breaking just after `strcpy` runs (`break 7`, the `printf` line) and reading the frame shows it directly:

```text
(gdb) x/4gx $rbp
0x7fffffffe7b0:  0x4242424242424242   0x535455565758595a
```

- The first value is exactly my 8 `B`s: the saved `rbp` slot, overwritten.
- The second is my marker, byte-reversed the way little-endian memory always prints: that's the return address slot, also overwritten, with exactly the 8 bytes I chose.

### Why the crash lands on ret, not somewhere else

Disassembling the end of `greet` shows the two instructions a function uses to hand control back:

```text
   0x00000000004011b5 <+63>:  leave
=> 0x00000000004011b6 <+64>:  ret
```

`leave` does `mov rsp, rbp` then `pop rbp`. The CPU's `rbp` register still holds a valid stack address at that point, so this step just reads my `B`s off the stack into the `rbp` register. Nothing is dereferenced yet, so nothing faults.

`ret` is where it breaks: it pops the next 8 bytes, which are my `ZYXWVUTS` marker, and tries to set `rip` to that value. `0x5a59585756555453` (`ZYXWVUTS` reversed) isn't a mapped address, so the jump can't complete. GDB attributes the fault to `ret` itself, because the instruction never finished.

That single detail is the whole mechanism: the processor will jump anywhere those 8 bytes point to, mapped or not, valid code or not. Here it's garbage, so the program dies. If it were the address of something worth running, it wouldn't be a crash anymore. That is the actual exploit, and it's the next thing I want to build toward.

## Checking the boundary

One useful sanity check: an input that fills `buf` and the saved `rbp` slot exactly, with nothing left over, shouldn't touch the return address at all.

```bash
python3 -c "print('A'*24, end='')" > boundary.txt
./vuln "$(cat boundary.txt)"
```

This one still corrupts `rbp` (so `greet` still crashes on `leave`'s `pop`, now reading from an `rbp`-turned-garbage value instead of a real stack address), which is a useful reminder that 24 bytes is already past safe, even before the return address is involved.

## Takeaways

- `strcpy` into a fixed buffer is unsafe whenever the input length isn't controlled; this is the textbook case, not an edge case.
- The saved `rbp` slot gets overwritten before the return address does, because it sits closer to the buffer.
- `leave` doesn't fault on a corrupted `rbp` by itself; the fault comes from the next instruction that actually dereferences the bad value.
- `ret` faults the moment it tries to jump to an address that isn't mapped, and GDB reports the fault at `ret`, not at the invalid target.
- I can now place arbitrary bytes at the exact offset that becomes the instruction pointer. Turning that into something other than a crash is the next entry.
