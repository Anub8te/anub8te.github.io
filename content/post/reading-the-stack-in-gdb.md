+++
date = '2026-12-10T09:00:00+02:00'
draft = false
title = 'Reading the stack in GDB: frames, saved registers, and the return address'
description = 'Stepping through one function call in GDB to see exactly where locals, the saved frame pointer, and the return address sit on the stack.'
cover = "images/reading-assembly.webp"
categories = ['Notes']
series = ['Security from A to Z']
series_order = 7
tags = ['GDB', 'Stack', 'Assembly', 'Exploit Development']
+++

In the last entry I said the stack keeps a function's local variables right next to the address it will return to. That sentence is the whole reason stack overflows work, so I don't want to take it on faith. In this entry I stop a program mid-call in GDB and find each of those pieces by hand.

> Lab VM only. The [GDB section of the cheatsheets](/cheatsheets/#gdb) has every command used here.

## The test program

Save this as `frames.c`:

```c
#include <stdio.h>

void greet(const char *name) {
    char buf[16];
    snprintf(buf, sizeof buf, "%s", name);
    printf("hi %s\n", buf);
}

int main(void) {
    greet("anub8x");
    return 0;
}
```

Nothing here is vulnerable: `snprintf` never writes more than 16 bytes. I only want a function with a small buffer so there is something to look at.

Compile it with a few options that make the stack easier to read while learning:

```bash
gcc -g -O0 -fno-stack-protector -no-pie -o frames frames.c
```

- `-g` keeps debug info, so GDB knows variable names like `buf`.
- `-O0` turns off optimization, so the code follows the source line by line.
- `-fno-stack-protector` removes the stack canary, an extra value the compiler would place in the frame. It's a real protection and gets its own entry later; today it would only add noise.
- `-no-pie` loads the program at a fixed address, so the code addresses stay the same between runs.

## What a call does to the stack

On x86-64, three things happen around a call:

1. **`call greet`** in `main` pushes the address of the *next* instruction in `main` onto the stack. That's the **return address**.
2. **The prologue** at the start of `greet` saves the caller's frame pointer (`push rbp`), points `rbp` at the new frame (`mov rbp, rsp`), and moves `rsp` down to make room for locals (`sub rsp, ...`).
3. **`leave` and `ret`** at the end undo the frame and pop the return address into `rip`, so execution continues in `main`.

So inside `greet`, reading upward from the frame pointer, the layout should be:

```text
higher addresses
  [rbp + 8]   return address   -> back into main
  [rbp]       saved rbp        -> main's frame pointer
  [rbp - ...] locals, including buf[16]
lower addresses  <- rsp
```

Now let's check that against the real program.

## Stopping inside greet

```bash
gdb -q ./frames
(gdb) set disassembly-flavor intel
(gdb) break greet
(gdb) run
```

GDB stops after `greet`'s prologue has already run, at the first line of the function body. Look at the prologue anyway:

```bash
(gdb) disassemble greet
```

You'll see the instructions described above: `push rbp`, `mov rbp,rsp`, and a `sub rsp,0x...`. On recent systems there may be an `endbr64` before them; that's a control-flow protection marker and doesn't touch the stack. The exact amount subtracted depends on the compiler, because it rounds the frame size to keep `rsp` aligned.

## Finding the return address

GDB can summarize the current frame:

```bash
(gdb) info frame
```

Look for the line **`saved rip = 0x...`**. That's the return address GDB found on the stack. Now read the two 8-byte values starting at `rbp` yourself:

```bash
(gdb) x/2gx $rbp
```

The first value is the saved `rbp` (an address up in the `0x7ff...` stack range). The second value, at `rbp + 8`, should be exactly the `saved rip` from `info frame`.

To prove where it points, disassemble `main`:

```bash
(gdb) disassemble main
```

Find the `call` to `greet`. The address of the instruction right after it is the return address you just read. That's where the CPU will go when `greet` returns.

## Where buf sits

Ask GDB for the address of the buffer:

```bash
(gdb) print &buf
```

It is below `rbp`, inside the frame. Now measure how far the buffer's first byte is from the saved return address:

```bash
(gdb) print (long)$rbp + 8 - (long)&buf
```

That number is the distance, in bytes, between the start of `buf` and the return address. It's larger than 16: the buffer itself, any padding the compiler added, plus the 8 bytes of saved `rbp`. In my build it was 24: 16 bytes of `buf` and 8 bytes of saved `rbp`, with no padding in between. Write your number down. It's exactly the number an attacker would need if this program copied input without checking its length.

## Watching the return happen

Step to the end of the function and through `ret`:

```bash
(gdb) finish
```

`finish` runs until `greet` returns and stops back in `main`, right at the instruction after the call. Check `rip`:

```bash
(gdb) print $rip
```

It matches the return address you read from the stack. The CPU didn't "remember" where to go back to; it simply trusted whatever 8 bytes were sitting at `rbp + 8`.

## Takeaways

- `call` pushes the return address, the prologue saves `rbp`, and locals sit below that.
- In GDB, `info frame` shows the saved `rip`, and `x/2gx $rbp` shows saved `rbp` and the return address side by side.
- The distance from a local buffer to the return address is something you can measure exactly.
- On `ret`, the CPU jumps to whatever value is stored there. If something overwrote it, the program goes wherever that value points.

Next entry: making that happen on purpose, with a deliberately vulnerable copy of this program and the first controlled crash.
