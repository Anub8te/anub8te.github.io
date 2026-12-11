+++
date = '2026-12-09T16:30:00+02:00'
draft = false
title = 'What happens when a C program crashes?'
description = 'From an invalid pointer to SIGSEGV: how the CPU, kernel, and C runtime turn a memory error into a crash, and how to investigate one.'
cover = 'images/covers/c-program-crash.webp'
categories = ['Notes']
tags = ['C', 'Crashes', 'Segfault', 'Debugging', 'Sanitizers']
+++

A segmentation fault looks like a single event, but it is the end of a short chain: a program computes a bad address, the CPU refuses to use it, the kernel reacts, and the process dies. Every step in that chain leaves evidence. This entry follows the chain once, then shows how to collect the evidence.

> **Type of entry:** explainer with reproducible examples. Every program here is small, self-contained, and meant for a lab VM. The sample output shows the format of what you will see; addresses and process IDs will differ.

## Why this matters

Crashes are how many memory-safety bugs announce themselves, and they are the raw material of fuzzing and vulnerability research. But a crash is a *symptom*. Sometimes the faulting instruction is the bug. Sometimes the program corrupted memory long before it crashed, and the faulting instruction is merely the first place the damage became visible. Telling those cases apart is the core skill, and it is the subject of the final entry in this series, [from crash to root cause]({{< relref "post/from-crash-to-root-cause-a-practical-crash-analysis-workflow.md" >}}).

This entry assumes the vocabulary from [understanding memory]({{< relref "post/understanding-memory-stack-heap-registers.md" >}}).

## Technical background

### What a segmentation fault is

When a process accesses memory, the CPU translates the virtual address through page tables. If the translation fails, the CPU raises a **page fault** exception, and the kernel decides what to do. There are two broad outcomes:

- The fault is legitimate. The page exists but has not been loaded yet (demand paging), or it needs to be grown (the stack). The kernel fixes it and the program continues, unaware.
- The fault is an error. The address is unmapped, or the access violates the page's permissions (writing to read-only memory, executing non-executable memory). The kernel sends the process the signal `SIGSEGV`.

By default `SIGSEGV` terminates the process and may produce a core dump. Shells report this as exit status `128 + 11 = 139`, where 11 is the signal number on Linux. Programs may install their own handler, which is how crash reporters and sanitizers work. See `signal(7)`.

A related signal, `SIGBUS`, is raised for some alignment and file-mapping errors. `SIGABRT` is raised when the program itself gives up, for example when glibc detects heap corruption and calls `abort()`.

### Common causes

| Cause | What goes wrong |
| --- | --- |
| Null pointer dereference | The pointer is `NULL`, so the access targets the unmapped zero page |
| Dangling pointer | A pointer to a local variable or freed memory outlives the object |
| Use after free | Heap memory is accessed after `free` |
| Out-of-bounds read or write | An index or length exceeds the object's size |
| Uninitialised pointer | The pointer holds whatever bytes happened to be in memory |
| Stack exhaustion | Unbounded recursion or very large locals run past the stack limit |
| Corrupted control data | A saved return address or function pointer is overwritten |
| Double free | The allocator's bookkeeping is damaged |

### Undefined behaviour

In C, all of the cases above are **undefined behaviour**: the language standard places no requirements on what happens. "It crashed" is one possible outcome. Others include appearing to work, printing garbage, or silently corrupting unrelated data. This is why a program that "works on my machine" can still be broken, and why the absence of a crash proves nothing about memory safety.

## Step-by-step: reproducing and observing a crash

### A null pointer dereference

Save as `crash_null.c`:

```c
#include <stdio.h>

struct user {
    int  id;
    char name[16];
};

static struct user *find_user(int id) {
    (void)id;
    return NULL;                      /* the lookup always fails in this demo */
}

int main(void) {
    struct user *u = find_user(1);
    printf("id = %d\n", u->id);       /* BUG: u is NULL and is never checked */
    return 0;
}
```

Build with debug information and no optimisation, run it, and check the exit status:

```bash
gcc -g -O0 -Wall -Wextra -o crash_null crash_null.c
./crash_null
echo "exit status: $?"
```

```text
Segmentation fault
exit status: 139
```

The compiler is silent here. The bug is invisible to `-Wall` because nothing in the file proves the pointer is `NULL` at the dereference.

### Finding the faulting instruction

Disassemble `main` with Intel syntax:

```bash
objdump -d -M intel --no-show-raw-insn crash_null | sed -n '/<main>:/,/ret/p'
```

An excerpt of the sample output:

```text
 116c:  call   1149 <find_user>
 1171:  mov    QWORD PTR [rbp-0x8],rax
 1175:  mov    rax,QWORD PTR [rbp-0x8]
 1179:  mov    eax,DWORD PTR [rax]
 117b:  mov    esi,eax
```

The call returns its result in `rax`, which is stored into the local variable `u` at `[rbp-0x8]`. The instruction at `0x1179`, `mov eax, DWORD PTR [rax]`, reads four bytes from the address held in `rax`. Because `rax` is zero, the CPU faults there. [Reading assembly]({{< relref "post/reading-assembly-from-c-to-machine-instructions.md" >}}) covers how to decode lines like these.

### Using AddressSanitizer

AddressSanitizer (ASan) is a compiler instrumentation that checks memory accesses at run time and prints a structured report when one is invalid. It is available in GCC and Clang through a compile flag:

```bash
gcc -g -O0 -fsanitize=address -fno-omit-frame-pointer -o crash_null_asan crash_null.c
./crash_null_asan
```

Abridged sample output:

```text
==631==ERROR: AddressSanitizer: SEGV on unknown address 0x000000000000 (pc 0x557e792a1250 ...)
==631==The signal is caused by a READ memory access.
==631==Hint: address points to the zero page.
    #0 0x557e792a1250 in main /tmp/lab/crash_null.c:15
SUMMARY: AddressSanitizer: SEGV /tmp/lab/crash_null.c:15 in main
```

The report gives the access type (read), the faulting address (zero), and the source line (15). For a null dereference, that is nearly the whole investigation.

### A heap buffer overflow

Save as `oob.c`:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    char *buf = malloc(8);
    if (!buf) return 1;
    strcpy(buf, "ABCDEFGHIJ");   /* BUG: needs 11 bytes, only 8 allocated */
    printf("%s\n", buf);
    free(buf);
    return 0;
}
```

Compiled normally, this program may print the string and exit without any visible problem. Writing three bytes past a small heap chunk often lands in padding or in the allocator's own slack. That is the danger: *it can work.* GCC 13 also emits a `-Wstringop-overflow` warning at compile time, which is worth heeding.

With ASan:

```bash
gcc -g -O0 -fsanitize=address -o oob oob.c
./oob
```

Abridged sample output:

```text
==599==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x502000000018 ...
WRITE of size 11 at 0x502000000018 thread T0
    #1 0x55899ea4c26b in main /tmp/lab/oob.c:8
0x502000000018 is located 0 bytes after 8-byte region [0x502000000010,0x502000000018)
allocated by thread T0 here:
    #1 0x55899ea4c23e in main /tmp/lab/oob.c:6
```

This report is richer than a segfault. It identifies the bug class (heap buffer overflow), the access (a write of 11 bytes), the exact line, the size of the allocation, where the allocation was made, and how far past the end the write began.

### A use after free

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *p = malloc(sizeof *p);
    if (!p) return 1;
    *p = 1234;
    free(p);
    printf("%d\n", *p);   /* BUG: use after free */
    return 0;
}
```

Built without ASan, this usually prints `1234` or garbage and exits normally. With `-fsanitize=address`, ASan reports `heap-use-after-free`, lists the line of the invalid read, and also lists where the memory was freed. That second stack trace is often the key to understanding a lifetime bug.

### A dangling stack pointer

```c
#include <stdio.h>

static int *make_counter(void) {
    int count = 10;
    return &count;           /* BUG: address of a local escapes */
}

int main(void) {
    int *p = make_counter();
    printf("%d\n", *p);
    return 0;
}
```

GCC warns about this with `-Wall` (`-Wreturn-local-addr`). Whether it prints `10`, prints something else, or crashes depends on what the stack holds after `make_counter` returns. The behaviour is undefined, so treat every compiler warning of this kind as a defect, not as noise.

## Analysis: a systematic first response

When a C program crashes, a repeatable order of investigation saves time:

1. **Reproduce it** reliably, with the exact input and environment.
2. **Rebuild with symbols and without optimisation**: `-g -O0`. Optimised code can make the debugger's view misleading.
3. **Rebuild with a sanitizer** (`-fsanitize=address`, and separately `-fsanitize=undefined`). Many bugs that are silent in a normal build become precise reports.
4. **Get the crash location**: the signal, the faulting address, the instruction, and the call stack.
5. **Inspect state in a debugger**: registers, the pointer that failed, and the objects around it. The [GDB entry]({{< relref "post/gdb-for-beginners-debugging-your-first-binary.md" >}}) covers this.
6. **Ask whether the crash site is the cause.** Work backwards to where the bad value originated.

### Core dumps

A **core dump** is a snapshot of the process's memory and registers at the time of death. It lets you debug after the fact:

```bash
ulimit -c unlimited                 # allow core files in this shell
cat /proc/sys/kernel/core_pattern   # where cores go; may name a handler
./crash_null
gdb -q ./crash_null core            # only if a file named "core" was written
```

On many distributions `core_pattern` pipes dumps to a system handler such as `systemd-coredump` instead of writing a file; in that case `coredumpctl gdb` opens the most recent one. Check `core(5)` for the details on your system. Core dumps can contain secrets such as keys and passwords from process memory, so handle them like sensitive data.

### Other tools

- **Valgrind** (`valgrind ./prog`) detects many memory errors without recompiling, at the cost of speed.
- **`-fsanitize=undefined`** catches signed overflow, misaligned access, and similar undefined behaviour.
- **`dmesg`** or the system journal may contain a one-line record of the fault, including the instruction pointer and the library or binary involved.

## Common mistakes and misconceptions

- **"No crash means no bug."** Out-of-bounds writes often succeed silently. Sanitizers exist precisely for this.
- **"The crash location is the bug location."** It is where the error was *detected*. A corrupted pointer can crash far from where it was corrupted.
- **"A null dereference is always safe."** On typical Linux systems the zero page is unmapped, so it is a crash. But a null pointer plus a large offset can reach mapped memory, and kernels or embedded targets may behave differently. Do not assume it is merely a denial of service without analysis.
- **"Optimisation changes nothing."** Compilers may delete code that has undefined behaviour or reorder it, so a crash can move or disappear at `-O2`.
- **"Fixing the symptom fixes the bug."** Adding a null check where the crash occurred may hide an unchecked failure several calls earlier.

## Security implications

A crash caused by attacker-influenced input is a potential vulnerability, and the question that matters is *what the memory error gives the attacker*. A read of an unmapped address is typically a denial of service. A write whose value or location the input controls is far more serious, because it can corrupt data or control flow. Triage therefore starts by classifying the access (read, write, or execute), the address, and how much of it the input controls. CWE entries such as [CWE-476](https://cwe.mitre.org/data/definitions/476.html) (null pointer dereference), [CWE-787](https://cwe.mitre.org/data/definitions/787.html) (out-of-bounds write), and [CWE-416](https://cwe.mitre.org/data/definitions/416.html) (use after free) give shared names for these classes.

From a defensive viewpoint, the fixes are the same as the debugging tools: compile with warnings enabled, run tests under sanitizers, validate sizes before copying, and prefer bounded functions or memory-safe languages where practical.

## Key takeaways

- A segmentation fault is the kernel's response to an invalid memory access, delivered as `SIGSEGV`; the shell reports it as exit status 139.
- The crash site shows where a bad access was *detected*, not necessarily where the bug *is*.
- Undefined behaviour can fail silently, so rely on sanitizers and compiler warnings, not on observed crashes alone.
- Build with `-g -O0` and `-fsanitize=address` as the default debugging configuration.
- Classify every crash by access type, address, and input control before judging its impact.

## Related articles

- Previous: [Understanding memory: stack, heap, and registers]({{< relref "post/understanding-memory-stack-heap-registers.md" >}})
- Next: [Reading assembly: from C code to machine instructions]({{< relref "post/reading-assembly-from-c-to-machine-instructions.md" >}})
- Later: [Introduction to fuzzing]({{< relref "post/introduction-to-fuzzing-finding-unexpected-program-behavior.md" >}}), which generates crashes at scale

## References and further reading

- [`signal(7)`](https://man7.org/linux/man-pages/man7/signal.7.html) and [`core(5)`](https://man7.org/linux/man-pages/man5/core.5.html)
- [AddressSanitizer documentation (Clang)](https://clang.llvm.org/docs/AddressSanitizer.html) and the [GCC instrumentation options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html)
- [Valgrind User Manual](https://valgrind.org/docs/manual/manual.html)
- [CWE-476: NULL Pointer Dereference](https://cwe.mitre.org/data/definitions/476.html), [CWE-787: Out-of-bounds Write](https://cwe.mitre.org/data/definitions/787.html), [CWE-416: Use After Free](https://cwe.mitre.org/data/definitions/416.html)
- [Intel 64 and IA-32 Architectures Software Developer's Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html), volume 3, for page-fault semantics
