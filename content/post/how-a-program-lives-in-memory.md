+++
date = '2026-12-10T08:00:00+02:00'
draft = false
title = 'How a program lives in memory: text, data, bss, heap, and stack'
description = 'Where your code and variables actually sit when a program runs, and why that layout is the map for everything in exploit development.'
cover = "images/memory-layout.webp"
categories = ['Notes']
series = ['Security from A to Z']
series_order = 6
tags = ['Memory', 'C', 'Linux', 'Exploit Development']
+++

Every memory bug I want to understand later (buffer overflows, use-after-free, format strings) is really a question about *where* something lives. Before I touch any of those, I need a clear picture of how a running program is laid out. This entry is that picture, built from a small C program and checked against what Linux reports.

> All of this runs in my lab VM. Nothing here touches anyone else's system.

## One program, five regions

When Linux starts a program, it gives the process its own virtual address space and places the pieces of the program into separate regions:

| Region | What lives there | Permissions |
| --- | --- | --- |
| **text** | The compiled machine code | read + execute |
| **rodata** | Constants, like string literals | read only |
| **data** | Global and static variables that start with a value | read + write |
| **bss** | Global and static variables that start at zero | read + write |
| **heap** | Memory you ask for at runtime with `malloc` | read + write |
| **stack** | Local variables, function arguments, return addresses | read + write |

Shared libraries such as libc get their own regions too, usually between the heap and the stack.

The permissions matter as much as the location. The code is executable but not writable, and the stack is writable but (on modern systems) not executable. A lot of exploit development history is the story of working around exactly those two rules.

## Seeing it for yourself

Save this as `layout.c`:

```c
#include <stdio.h>
#include <stdlib.h>

int initialized = 42;   // data
int uninitialized;      // bss
const char *msg = "hi"; // the pointer is in data, the text "hi" is in rodata

int main(void) {
    int local = 7;                          // stack
    int *dynamic = malloc(sizeof(int));     // the pointer is on the stack,
                                            // the int it points to is on the heap

    printf("text   main()          %p\n", (void *)main);
    printf("rodata \"hi\"            %p\n", (void *)msg);
    printf("data   initialized     %p\n", (void *)&initialized);
    printf("bss    uninitialized   %p\n", (void *)&uninitialized);
    printf("heap   *dynamic        %p\n", (void *)dynamic);
    printf("stack  local           %p\n", (void *)&local);

    free(dynamic);
    return 0;
}
```

Compile and run it:

```bash
gcc -o layout layout.c
./layout
```

On my x86-64 Kali VM the output looks like this. Your numbers will be different, and that is expected:

```text
text   main()          0x55d0c4a6a169
rodata "hi"            0x55d0c4a6b004
data   initialized     0x55d0c4a6d010
bss    uninitialized   0x55d0c4a6d01c
heap   *dynamic        0x55d0c5e9b2a0
stack  local           0x7ffe3b1c6a4c
```

Three things stand out:

1. **text, rodata, data, and bss are close together.** They all come from the program file, loaded side by side starting around `0x55...`.
2. **The heap starts a little after them.** It sits above the program and grows upward as you `malloc` more.
3. **The stack is far away, near the top** at `0x7ff...`. It grows downward, toward the heap.

## Checking against the real map

Linux shows the full map of any process in `/proc/<pid>/maps`. The quickest way to look is to read the map of `cat` itself:

```bash
cat /proc/self/maps
```

Each line is one region: its address range, its permissions (`r-xp` means read and execute, `rw-p` means read and write), and what file it came from. You'll see the binary's regions, `[heap]`, the libraries, and `[stack]` at the bottom of the list. Inside GDB, `info proc mappings` shows the same thing for the program you're debugging.

You can also see how big each section of the file is without running it:

```bash
size layout
```

`text`, `data`, and `bss` are reported separately. The bss number costs nothing on disk; the loader just reserves that much zeroed memory.

## Why the numbers keep changing

Run `./layout` twice and every address moves. That's **ASLR** (Address Space Layout Randomization): the kernel picks new base addresses each run so an attacker can't hard-code where things are. It's one of the protections I'll have to understand properly later.

For learning, it helps to switch it off for a single command so the addresses stay still:

```bash
setarch "$(uname -m)" -R ./layout
```

That only affects the command you run, not the whole system, which is how I want it in the lab.

## Why this matters for exploits

The stack is where this gets interesting. When a function is called, the stack holds its local variables *and* the address the CPU should return to when the function ends, right next to each other. If a program copies more data into a local buffer than the buffer can hold, the extra bytes spill into whatever sits beside it, and eventually into that saved return address.

Control the return address, and you control where the program goes next. That single idea is the start of classic exploitation, and it only makes sense once the layout above feels obvious.

## Takeaways

- A running program is split into regions: text, rodata, data, bss, heap, and stack, plus shared libraries.
- Each region has its own permissions, and those permissions are what many protections rely on.
- The heap grows up, the stack grows down, and ASLR moves everything on each run.
- `/proc/<pid>/maps`, `size`, and GDB's `info proc mappings` let you check all of it yourself.

Next up in the series: reading the stack one frame at a time in GDB, and watching a return address get saved and used.
