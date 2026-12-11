+++
date = '2026-12-09T17:00:00+02:00'
draft = false
title = 'GDB for beginners: debugging your first binary'
description = 'A hands-on introduction to the GNU Debugger: breakpoints, stepping, registers, memory examination, and backtraces on a small local program.'
cover = 'images/covers/gdb-debugging.webp'
categories = ['Notes']
tags = ['GDB', 'Debugging', 'Reverse Engineering', 'Tooling']
+++

A debugger lets you stop a running program, look at its state, and move it forward one step at a time. For exploit development and reverse engineering it is the primary instrument: it turns the abstract picture of registers, stack, and heap into values you can read. This entry introduces GDB with one small program and a handful of commands that cover most day-to-day use.

> **Type of entry:** tutorial with a reproducible local example. The C program is yours to compile and run. The *values* of `total` at each loop iteration are computed from the code and will match what you see. Memory **addresses** in the sample sessions are placeholders in the right format; yours will differ, so compare structure and values, not addresses.

## Why this matters

Reading source or assembly tells you what a program *should* do. A debugger shows what it *does*, with real inputs. It also answers the questions that come out of the earlier entries in this series: where exactly did the crash from [the previous entry on crashes]({{< relref "post/what-happens-when-a-c-program-crashes.md" >}}) occur, what did the registers hold, and what does the [assembly]({{< relref "post/reading-assembly-from-c-to-machine-instructions.md" >}}) correspond to at run time?

## Technical background

### What GDB does

GDB controls another process through the kernel's `ptrace` facility. It can start a program or attach to a running one, insert **breakpoints** (by temporarily replacing an instruction with a trap instruction), single-step the CPU, and read or write the process's registers and memory.

Two practical points:

- **Symbols.** If a binary is compiled with `-g`, GDB can map addresses to source lines, variable names, and types. Without `-g`, you still see registers, memory, and disassembly, but not source.
- **ASLR.** By default GDB disables address space layout randomisation for the program it launches (`set disable-randomization on`). Addresses therefore stay the same between runs under GDB, even though they would change outside it. This is convenient for learning but is a difference from real execution that is worth remembering.

### The target program

Save as `checksum.c`:

```c
#include <stdio.h>

static int checksum(const unsigned char *data, int len) {
    int total = 0;
    for (int i = 0; i < len; i++) {
        total = total * 31 + data[i];
    }
    return total;
}

int main(void) {
    unsigned char msg[] = "ANUB8X";
    int result = checksum(msg, 6);
    printf("checksum = %d\n", result);
    return 0;
}
```

Build it with debug information and no optimisation, and run it once normally:

```bash
gcc -g -O0 -Wall -Wextra -o checksum checksum.c
./checksum
```

```text
checksum = 1935526938
```

This is a simple rolling hash: each byte multiplies the running total by 31 and adds the byte. The expected value of `total` after each iteration, which you can verify in the debugger, is:

| After iteration | Byte | `total` |
| --- | --- | --- |
| 0 | `A` (0x41) | 65 |
| 1 | `N` (0x4e) | 2093 |
| 2 | `U` (0x55) | 64968 |
| 3 | `B` (0x42) | 2014074 |
| 4 | `8` (0x38) | 62436350 |
| 5 | `X` (0x58) | 1935526938 |

## Step-by-step

### Start GDB

```bash
gdb -q ./checksum
```

The `-q` flag suppresses the start-up banner. GDB reads the symbols and shows a `(gdb)` prompt. The program has not started yet.

### Breakpoints and running

Stop at the start of `checksum`, then run:

```text
(gdb) break checksum
(gdb) run
```

GDB reports the stop in this format (addresses are placeholders):

```text
Breakpoint 1, checksum (data=0x7fffffffe0f9 "ANUB8X", len=6) at checksum.c:4
4	    int total = 0;
```

This single line already carries information: the function, its arguments with values, and the source line about to execute. Useful variants:

```text
(gdb) break checksum.c:6      # break on a source line
(gdb) tbreak main             # temporary breakpoint, removed after it hits
(gdb) info breakpoints        # list breakpoints and hit counts
(gdb) delete 1                # remove breakpoint 1
```

### Stepping

```text
(gdb) next        # run one source line, stepping over calls
(gdb) step        # run one source line, stepping into calls
(gdb) finish      # run until the current function returns
(gdb) continue    # run until the next breakpoint or exit
(gdb) stepi       # run exactly one machine instruction, entering calls
(gdb) nexti       # one machine instruction, stepping over calls
```

Press Enter on an empty line to repeat the previous command.

### Looking at variables

```text
(gdb) next
(gdb) info locals
(gdb) print total
(gdb) print data[0]
(gdb) print/x data[0]
(gdb) display total
```

`display` re-prints an expression after every stop, which is a convenient way to watch a variable change as you step. After the first pass through the loop body you should see `total = 65`, then `2093`, and so on, matching the table above.

To stop only when a value changes, use a **watchpoint**:

```text
(gdb) watch total
(gdb) continue
```

GDB stops each time `total` changes and prints the old and new value. Hardware watchpoints are cheap; software ones can be slow.

### The call stack

```text
(gdb) backtrace
(gdb) frame 1
(gdb) info frame
```

Sample `backtrace` output while inside `checksum`:

```text
#0  checksum (data=0x7fffffffe0f9 "ANUB8X", len=6) at checksum.c:6
#1  0x0000555555555198 in main () at checksum.c:13
```

Frame `#0` is the function currently executing, and frame `#1` is its caller. The address on frame `#1` is the *return address*: where execution resumes in `main` after `checksum` returns. This is the value stored on the stack in the frame layout from [the memory entry]({{< relref "post/understanding-memory-stack-heap-registers.md" >}}). `frame 1` lets you inspect `main`'s locals, and `finish` runs until the return and prints the returned value:

```text
Run till exit from #0  checksum (data=0x7fffffffe0f9 "ANUB8X", len=6) at checksum.c:6
...
Value returned is $1 = 1935526938
```

### Registers

```text
(gdb) info registers
(gdb) info registers rip rsp rdi rsi
(gdb) print $rsp
(gdb) print/x $rdi
```

At the breakpoint at the start of `checksum`, the System V calling convention says that `rdi` holds the first argument (the pointer) and `esi` the second (the length). Confirm it:

```text
(gdb) print/x $rdi
(gdb) print $esi
```

`$esi` should print `6`, and `$rdi` should equal the `data` pointer GDB showed at the breakpoint. That match is how the register tables in the [assembly entry]({{< relref "post/reading-assembly-from-c-to-machine-instructions.md" >}}) become observable facts.

### Examining memory

The `x` command prints memory. Its format is `x/<count><format><size> <address>`:

| Format letter | Meaning |
| --- | --- |
| `x` | hexadecimal |
| `d` | signed decimal |
| `s` | NUL-terminated string |
| `i` | machine instruction |

| Size letter | Meaning |
| --- | --- |
| `b` | byte |
| `h` | halfword (2 bytes) |
| `w` | word (4 bytes) |
| `g` | giant word (8 bytes) |

Try these with the breakpoint still active in `checksum`:

```text
(gdb) x/7xb $rdi         # the 7 bytes of "ANUB8X" including the NUL
(gdb) x/s $rdi           # the same memory as a string
(gdb) x/4gx $rsp         # four 8-byte values at the top of the stack
(gdb) x/5i $rip          # the next five instructions
```

The first command should show the bytes `0x41 0x4e 0x55 0x42 0x38 0x58 0x00`, the ASCII for `ANUB8X` followed by the terminating NUL. That seventh byte explains why a 6-character string occupies 7 bytes of memory.

### Disassembly

```text
(gdb) set disassembly-flavor intel
(gdb) disassemble
(gdb) disassemble /s checksum
```

`/s` interleaves source lines with instructions, which is the fastest way to learn how C maps to assembly. The `set disassembly-flavor intel` setting can be placed in `~/.gdbinit` to apply to every session.

## Analysis: interpreting what you see

A good habit is to ask three questions at every stop:

1. **Where am I?** Function, source line, and `rip`.
2. **What are the inputs?** Arguments in registers, locals in memory.
3. **What is about to happen?** The next instruction and which memory it touches.

Applied to a crash, the same questions identify the faulting instruction, the register holding the bad pointer, and the call chain that led there. The [final entry]({{< relref "post/from-crash-to-root-cause-a-practical-crash-analysis-workflow.md" >}}) turns this into a full workflow.

## Common mistakes and misconceptions

- **Debugging an optimised build.** Variables may be "optimised out", lines may execute out of order, and `step` may seem to jump around. Use `-O0 -g` while learning.
- **Forgetting `-g`.** Without debug information there are no source lines or variable names, and `break checksum` may still work but `info locals` will not.
- **Mixing up `next` and `step`.** `next` treats a call as one step; `step` enters it. Stepping into library code without symbols is rarely useful.
- **Trusting addresses between runs.** Under GDB ASLR is off by default; outside it, addresses change.
- **Confusing the stack direction.** `x/4gx $rsp` prints toward *higher* addresses even though the stack grows toward lower ones.
- **Assuming the debugger is invisible.** Programs can detect debuggers, and timing changes under a debugger can hide or reveal bugs.

## Security implications

Debuggers are dual-use. Defensively, they are how crashes are triaged and patches verified. Offensively, the same commands are used to study memory corruption, which is why the practice must stay on programs you own or have permission to analyse. Some environments restrict `ptrace` (for example through Yama's `ptrace_scope` setting) specifically to limit one process from inspecting another; if you see a permission error when attaching to a running process, that is the likely reason, and attaching to your own freshly launched program is the safe route.

## Key takeaways

- Compile with `-g -O0` when learning; GDB then maps addresses to source.
- `break`, `run`, `next`, `step`, `finish`, and `continue` control execution; `backtrace` shows the call chain.
- `print`, `info locals`, and `info registers` show values; `x/<n><fmt><size>` examines raw memory.
- The calling convention is observable: arguments arrive in `rdi`, `rsi`, and so on.
- GDB runs the target without ASLR by default, so addresses are stable only inside the debugger.

## Related articles

- Previous: [Reading assembly: from C code to machine instructions]({{< relref "post/reading-assembly-from-c-to-machine-instructions.md" >}})
- Next: [Buffer overflow explained through a controlled lab]({{< relref "post/buffer-overflow-explained-through-a-controlled-lab.md" >}})
- Related: [Static vs dynamic analysis]({{< relref "post/static-vs-dynamic-analysis-two-ways-to-understand-a-binary.md" >}})

## References and further reading

- [GDB documentation (Sourceware)](https://sourceware.org/gdb/current/onlinedocs/gdb.html), the official manual
- [`ptrace(2)`](https://man7.org/linux/man-pages/man2/ptrace.2.html)
- [Yama `ptrace_scope` in the Linux kernel documentation](https://www.kernel.org/doc/html/latest/admin-guide/LSM/Yama.html)
- [System V AMD64 psABI](https://gitlab.com/x86-psABIs/x86-64-ABI)
- [GCC debugging options (`-g`)](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html)
