+++
date = '2026-12-09T16:15:00+02:00'
draft = false
title = 'Understanding memory: stack, heap, and registers'
description = 'How a Linux process lays out its memory, what the stack, heap, and CPU registers each do, and why every crash investigation starts here.'
cover = 'images/covers/memory-stack-heap.webp'
categories = ['Notes']
tags = ['Memory', 'Stack', 'Heap', 'x86-64', 'Fundamentals']
+++

Almost every memory-corruption bug comes down to one question: *which bytes did the program think it was touching, and which bytes did it actually touch?* Answering that requires a working picture of where things live inside a process and how the CPU reaches them. This entry builds that picture for x86-64 Linux.

> **Type of entry:** explainer with reproducible examples. The programs below are meant to be compiled and run locally. Sample output is shown to illustrate the format; addresses will differ on every machine and on every run.

## Why this matters

A debugger shows addresses, registers, and raw bytes. A crash report shows a faulting address and a register dump. A sanitizer report names a stack, a heap, or a global region. None of that is readable until the vocabulary is clear. The later entries on [crashes]({{< relref "post/what-happens-when-a-c-program-crashes.md" >}}), [assembly]({{< relref "post/reading-assembly-from-c-to-machine-instructions.md" >}}), and [GDB]({{< relref "post/gdb-for-beginners-debugging-your-first-binary.md" >}}) all assume it.

This entry also follows the setup from [building a safe home lab]({{< relref "post/building-a-safe-home-lab.md" >}}): run everything below inside the lab VM.

## Technical background

### Virtual memory

A process does not see physical RAM. It sees a **virtual address space**, a private map from virtual addresses to physical pages that the kernel and the CPU's memory management unit maintain together. Two consequences matter for security research:

- Each process has its own address space, so one process cannot name another process's memory by address.
- Every page carries permissions: readable, writable, executable. Touching a page in a way its permissions forbid, or touching an address that has no mapping at all, raises a fault. On Linux that fault usually reaches the program as `SIGSEGV`.

On current x86-64 Linux, user-space addresses are 48-bit values in the lower half of the canonical range (roughly `0x0000000000000000` to `0x00007fffffffffff`). The kernel occupies the upper half.

### The layout of a process

A simplified view of a dynamically linked, position-independent executable:

```text
high addresses
  +-----------------------------+
  |  kernel space               |  not accessible from user mode
  +-----------------------------+
  |  stack                      |  grows toward lower addresses
  |  (environment, argv above)  |
  +-----------------------------+
  |  memory-mapped region       |  shared libraries (libc.so.6),
  |                             |  the dynamic loader, large allocations
  +-----------------------------+
  |  heap                       |  grows toward higher addresses
  +-----------------------------+
  |  .bss   (zero-initialised)  |
  |  .data  (initialised)       |
  |  .rodata (constants)        |
  |  .text  (machine code)      |
  +-----------------------------+
low addresses
```

The exact arrangement varies with the kernel, the loader, and the build flags. Treat the picture as a map of *regions*, not a promise about specific addresses.

### Code, data, and read-only data

- **`.text`** holds machine code. It is mapped readable and executable, not writable.
- **`.rodata`** holds constants such as string literals. Read-only.
- **`.data`** holds global and static variables with a non-zero initial value. Readable and writable.
- **`.bss`** holds global and static variables that start as zero. It takes no space in the file, only in memory.

The entry on [ELF binaries]({{< relref "post/elf-binaries-understanding-the-linux-executable-format.md" >}}) explains how the file describes these regions to the loader.

### The stack

The stack stores the working state of function calls: return addresses, saved registers, function arguments that do not fit in registers, and local variables. On x86-64 it grows toward **lower** addresses: a `push` decrements the stack pointer, a `pop` increments it.

Each active function owns a region called a **stack frame**. A typical frame under the System V AMD64 calling convention at `-O0` looks like this:

```text
higher addresses
  +--------------------------+
  |  caller's frame          |
  +--------------------------+
  |  return address          |  pushed by the CALL instruction
  +--------------------------+  <- rbp points here after the prologue
  |  saved rbp               |
  +--------------------------+
  |  local variables         |
  |  (and padding)           |
  +--------------------------+  <- rsp points at the lowest used byte
lower addresses
```

Allocation and release are essentially free: moving `rsp` is all it takes. The price is that lifetimes are rigid. A local variable ceases to exist when its function returns, even if a pointer to it still exists.

> At higher optimisation levels the compiler may omit the frame pointer (`rbp`) and keep locals in registers. The picture above is the unoptimised case, which is the clearest to learn from.

### The heap

The heap holds memory whose lifetime the program controls through `malloc`, `calloc`, `realloc`, and `free` in C. The allocator (glibc's `ptmalloc` on most Linux systems) obtains large regions from the kernel with `brk` or `mmap`, then carves them into chunks. Each chunk is preceded by metadata that the allocator uses to track sizes and free lists.

Two properties make the heap a frequent source of bugs:

- **Lifetime is manual.** Freeing too early produces a dangling pointer. Freeing twice corrupts allocator state. Never freeing leaks memory.
- **Metadata lives next to user data.** An out-of-bounds write can damage the bookkeeping, not just a neighbouring variable.

Large allocations (above a threshold that defaults to 128 KiB in glibc) are usually served directly by `mmap` and appear as separate mappings, not inside the `[heap]` region.

### Registers

Registers are the CPU's fastest storage. On x86-64 there are sixteen 64-bit general-purpose registers plus the instruction pointer and the flags register.

| Register | Common role |
| --- | --- |
| `rip` | Address of the next instruction to execute |
| `rsp` | Stack pointer: lowest address currently in use on the stack |
| `rbp` | Frame pointer: base of the current frame (when the compiler uses one) |
| `rax` | Return value of a function; also used by arithmetic |
| `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9` | First six integer or pointer arguments, in that order |
| `rbx`, `r12`–`r15` | Callee-saved: a function must restore them before returning |
| `rflags` | Status flags such as zero, carry, and sign |

The lower portions are addressable by name: `eax` is the low 32 bits of `rax`, `ax` the low 16, `al` the low 8. Writing to a 32-bit register such as `eax` zero-extends into the full 64-bit register, which surprises people reading disassembly for the first time.

Registers matter for crash analysis because they preserve the state at the moment of the fault. `rip` says *where*, `rsp` says *how deep*, and the argument registers often hold the pointer that went wrong.

## Step-by-step: seeing the regions

### Printing addresses from a program

Save this as `where.c`:

```c
#include <stdio.h>
#include <stdlib.h>

int global_counter = 42;           /* .data   */
static char banner[] = "ANUB8X";  /* .data   */
const char label[] = "read-only"; /* .rodata */

int main(void) {
    int local = 7;                 /* stack */
    char *heap = malloc(32);       /* heap  */

    printf("code   (main)   : %p\n", (void *)main);
    printf("rodata (label)  : %p\n", (const void *)label);
    printf("data   (global) : %p\n", (void *)&global_counter);
    printf("heap   (malloc) : %p\n", (void *)heap);
    printf("stack  (local)  : %p\n", (void *)&local);
    printf("banner          : %p\n", (void *)banner);

    free(heap);
    return 0;
}
```

Compile and run it:

```bash
gcc -Wall -Wextra -g -o where where.c
./where
```

Sample output from one run on x86-64 Linux:

```text
code   (main)   : 0x56198bec01a9
rodata (label)  : 0x56198bec1008
data   (global) : 0x56198bec3010
heap   (malloc) : 0x5619916092a0
stack  (local)  : 0x7ffed9299acc
banner          : 0x56198bec3014
```

Reading the output:

- The code, read-only data, and writable data addresses sit close together near `0x5619...`. They belong to the executable's own mappings.
- The heap address is at a different, random-looking offset from the same `0x5619...` neighbourhood.
- The stack address starts with `0x7ffe...`, far above everything else, as the layout diagram predicts.
- Run it again and every address changes. That is address space layout randomisation, covered in the [buffer overflow entry]({{< relref "post/buffer-overflow-explained-through-a-controlled-lab.md" >}}).

### Reading the kernel's view

The kernel publishes each process's mappings in `/proc/<pid>/maps`. A process can read its own through `/proc/self/maps`:

```c
#include <stdio.h>

int main(void) {
    FILE *f = fopen("/proc/self/maps", "r");
    if (!f) { perror("fopen"); return 1; }

    char line[256];
    while (fgets(line, sizeof line, f)) fputs(line, stdout);

    fclose(f);
    return 0;
}
```

```bash
gcc -Wall -Wextra -o maps maps.c
./maps
```

Trimmed sample output:

```text
55d9925a2000-55d9925a3000 r--p 00000000 fe:00 450629    /tmp/lab/maps
55d9925a3000-55d9925a4000 r-xp 00001000 fe:00 450629    /tmp/lab/maps
55d9925a6000-55d9925a7000 rw-p 00003000 fe:00 450629    /tmp/lab/maps
55d9c6dfc000-55d9c6e1d000 rw-p 00000000 00:00 0         [heap]
7f5b76028000-7f5b761b1000 r-xp 00028000 fe:00 43        /usr/lib/x86_64-linux-gnu/libc.so.6
7f5b7626a000-7f5b7626c000 r-xp 00000000 00:00 0         [vdso]
7ffd2c8ec000-7ffd2c90d000 rw-p 00000000 00:00 0         [stack]
```

Each line is one mapping: address range, permissions (`r`, `w`, `x`, and `p` for private), file offset, device, inode, and path. The page-permission model is visible here directly:

- The executable's code segment is `r-xp`: readable and executable, not writable.
- Its data segment is `rw-p`: writable, not executable.
- `[heap]` and `[stack]` are `rw-p`: data, not code.

The `[vdso]` mapping is a small shared object the kernel injects to speed up some system calls. It is normal and appears in every process. See `proc(5)` for the full field description.

### Watching registers move

Compile with `-g`, start the program under GDB, and print the registers at a breakpoint. The [GDB entry]({{< relref "post/gdb-for-beginners-debugging-your-first-binary.md" >}}) walks through this in detail. The short version:

```bash
gdb -q ./where
```

```text
(gdb) break main
(gdb) run
(gdb) info registers rip rsp rbp
(gdb) x/4gx $rsp
```

Compare `rsp` with the stack address the program printed. They should be close, because `local` lives in `main`'s frame.

## Analysis: tying it to vulnerability research

| Observation | Why it matters |
| --- | --- |
| Locals sit next to the saved frame pointer and return address | An overflow of a stack buffer can reach control data |
| Heap chunks sit next to allocator metadata | An overflow or double free can corrupt allocator state |
| Code is `r-x`, data is `rw-` | Executing injected data requires defeating the page permissions |
| Library addresses change on every run | Hard-coding an address does not survive ASLR |
| `rip` and `rsp` are in every fault report | They are the starting point of every crash investigation |

None of these facts is exotic. They are the reason that a one-byte error in a bounds check can matter.

## Common mistakes and misconceptions

- **"The stack grows up."** It grows toward *lower* addresses on x86-64, but arrays within a frame are indexed toward *higher* addresses. The two directions are why an overrun of a local array walks toward the return address, not away from it.
- **"The heap and the stack are the same kind of memory."** They share page permissions, but their allocation rules, lifetimes, and failure modes differ completely.
- **"A pointer is just a number, so any number is a valid pointer."** It is only valid if the page it names is mapped with the required permission. Everything else faults.
- **"Registers hold the same values the source code shows."** At `-O0` a variable usually lives in memory. At `-O2` it may live only in a register, or nowhere.
- **"Addresses from one run are valid for the next."** Not with ASLR enabled.

## Security implications

Memory layout is what turns a software defect into a security question. The same off-by-one error is harmless in one location and serious in another, depending on what lies next to it. Defensive measures such as stack canaries, non-executable stacks, and address randomisation exist because that adjacency exists. Knowing the layout also explains why mitigations are *probabilistic or partial*: they raise the cost of exploitation without removing the underlying bug.

Use these techniques only on programs you wrote, on lab targets, or on software you have explicit permission to examine.

## Key takeaways

- A process sees virtual memory divided into regions with page-level permissions: code, read-only data, writable data, heap, mappings, and stack.
- The stack holds frames, with return addresses and locals; it grows toward lower addresses.
- The heap is manually managed and stores allocator metadata beside user data.
- `rip`, `rsp`, and the argument registers are the first things to read in any crash.
- `/proc/<pid>/maps` shows the kernel's real view of a process.

## Related articles

- Setup: [Building a safe home lab]({{< relref "post/building-a-safe-home-lab.md" >}}) and the [Kali Linux survival guide]({{< relref "post/kali-linux-survival-guide.md" >}})
- Motivation: [Why exploit development?]({{< relref "post/why-exploit-development.md" >}})
- Next: [What happens when a C program crashes?]({{< relref "post/what-happens-when-a-c-program-crashes.md" >}})
- Later: [Reading assembly: from C code to machine instructions]({{< relref "post/reading-assembly-from-c-to-machine-instructions.md" >}})

## References and further reading

- [`proc(5)`: the `/proc` filesystem](https://man7.org/linux/man-pages/man5/proc.5.html)
- [`malloc(3)`](https://man7.org/linux/man-pages/man3/malloc.3.html) and [`mmap(2)`](https://man7.org/linux/man-pages/man2/mmap.2.html)
- [System V AMD64 psABI](https://gitlab.com/x86-psABIs/x86-64-ABI), the calling convention and stack-frame rules
- [Intel 64 and IA-32 Architectures Software Developer's Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- [Linux kernel documentation: `randomize_va_space`](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html)
- Aleph One, [Smashing the Stack for Fun and Profit](http://phrack.org/issues/49/14.html), Phrack 49 (1996). Historically important; read it with the knowledge that modern mitigations change the practical picture.
