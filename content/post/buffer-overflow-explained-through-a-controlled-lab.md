+++
date = '2026-12-09T17:15:00+02:00'
draft = false
title = 'Buffer overflow explained through a controlled lab'
description = 'What a buffer overflow is, why it corrupts neighbouring data, and how stack canaries, NX, ASLR, PIE, and FORTIFY_SOURCE respond, using a small local lab.'
cover = 'images/covers/buffer-overflow-lab.webp'
categories = ['Notes']
tags = ['Buffer Overflow', 'Mitigations', 'ASLR', 'Stack Canary', 'Lab']
+++

A buffer overflow is among the oldest memory-safety bugs and still one of the most instructive. It is also easy to explain badly, either as a mystery or as a recipe. This entry takes a middle path: a deliberately flawed program, a controlled demonstration of *what the overflow corrupts*, and a tour of the defences that exist because the bug class exists. It contains no shellcode, no payload construction, and no technique for hijacking control flow; the aim is understanding and prevention.

> **Type of entry:** explainer with a reproducible lab. The program, build commands, and results below can be run in your own lab VM (see [building a safe home lab]({{< relref "post/building-a-safe-home-lab.md" >}})). The sample results were produced with GCC 13 on x86-64 Ubuntu; exact behaviour depends on the compiler and distribution. Run it only on your own machine.

## Why this matters

Memory-safety errors, with out-of-bounds writes among the most prominent, remain a leading cause of serious vulnerabilities in software written in C and C++. [CWE-787](https://cwe.mitre.org/data/definitions/787.html) (out-of-bounds write) and [CWE-121](https://cwe.mitre.org/data/definitions/121.html) (stack-based buffer overflow) are standard names for the class. Understanding the mechanism makes the compiler and operating-system mitigations understandable too, and it explains why those mitigations are layered rather than singular.

This entry builds on [the memory layout]({{< relref "post/understanding-memory-stack-heap-registers.md" >}}), [crash analysis]({{< relref "post/what-happens-when-a-c-program-crashes.md" >}}), and [GDB basics]({{< relref "post/gdb-for-beginners-debugging-your-first-binary.md" >}}).

## Technical background

### The core idea

C arrays carry no length at run time. A function such as `strcpy` copies bytes until it reaches a NUL terminator, with no knowledge of how much room the destination has. If the source is longer than the destination, the extra bytes are written to whatever lies *after* the destination in memory.

On the stack, what lies after a local buffer depends on the compiler's layout. Candidates include other local variables, saved registers, the saved frame pointer, and the return address. Each of these has a different consequence when overwritten:

| Overwritten data | Consequence |
| --- | --- |
| A neighbouring variable | Program logic changes, for example a flag or a length |
| A saved frame pointer | The caller's frame is misinterpreted after return |
| The saved return address | The function returns to an unintended location |
| A stack canary | The overflow is detected, and the program aborts |

The first row is the cleanest to demonstrate, and in practice it is a serious bug on its own: it requires no control-flow tricks. It is the subject of the lab below.

### Why a struct

Compilers are free to reorder local variables, so a lab that relies on two separate locals being adjacent is fragile. Placing the buffer and the flag in a `struct` makes their relative position deterministic: members are laid out in declaration order. The flag follows the 16-byte buffer, at offset 16 (with no padding in between, since `char` and `int` alignment allow it).

## The lab

### The vulnerable program

Save as `overflow.c`:

```c
#include <stdio.h>
#include <string.h>

struct session {
    char name[16];
    int  is_admin;
};

int main(int argc, char **argv) {
    struct session s;
    s.is_admin = 0;

    if (argc != 2) {
        fprintf(stderr, "usage: %s <name>\n", argv[0]);
        return 2;
    }

    strcpy(s.name, argv[1]);                     /* BUG: no length check */

    printf("name     : %s\n", s.name);
    printf("is_admin : %d\n", s.is_admin);
    if (s.is_admin)
        puts("access level: ADMIN (this should be unreachable)");
    else
        puts("access level: user");
    return 0;
}
```

Nothing in the program ever sets `is_admin` to a non-zero value. Any path that reaches the "ADMIN" branch is therefore a bug.

### Build a deliberately weakened version

For the purpose of observing the raw behaviour, disable the stack protector and position independence. Modern distributions enable these by default, which is the point of the comparison that follows.

```bash
gcc -O0 -g -Wall -Wextra -fno-stack-protector -no-pie -o overflow_lab overflow.c
```

GCC may warn about the unbounded copy depending on version and flags. Treat such warnings as signals worth acting on.

### Run it with inputs of increasing length

```bash
./overflow_lab anub8x
./overflow_lab AAAAAAAAAAAAAAAA        # 16 characters
./overflow_lab AAAAAAAAAAAAAAAAA       # 17 characters
```

Observed results:

```text
name     : anub8x
is_admin : 0
access level: user

name     : AAAAAAAAAAAAAAAA
is_admin : 0
access level: user

name     : AAAAAAAAAAAAAAAAA
is_admin : 65
access level: ADMIN (this should be unreachable)
```

The explanation is arithmetic:

- 16 characters plus the terminating NUL is 17 bytes. The buffer holds 16, so the NUL lands in the first byte of `is_admin`. That byte is already `0`, so nothing visibly changes.
- 17 characters plus NUL is 18 bytes. The 17th character, `A` (0x41 = 65), overwrites the first byte of `is_admin`, and the NUL goes into its second byte. The flag becomes 65, which is non-zero, so the program takes the branch it should never take.

No instruction pointer was hijacked and no code was injected. A single extra byte changed program behaviour. This is why bounds checks matter even when no crash occurs.

### A longer input

```bash
./overflow_lab $(python3 -c "print('A'*40)")
echo "exit status: $?"
```

On the sample build, the process ends with a segmentation fault (status 139). A 40-byte input extends well beyond the 20 bytes of the struct and damages other data in `main`'s frame. Confirming exactly what was overwritten is a worthwhile exercise in the debugger:

```bash
gdb -q ./overflow_lab
```

```text
(gdb) break main
(gdb) run AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
(gdb) x/4gx $rbp             # saved rbp and return address, before the copy
(gdb) next
(gdb) next
(gdb) x/4gx $rbp             # the same memory, after the copy
(gdb) info frame
```

Compare the two `x/4gx` dumps, which show the saved frame pointer and return address, and note which bytes changed to `0x41`. The point of the exercise is to *see* that the same unchecked copy that flipped a flag can also reach control data, which is why this bug class is so severe.

### Compare with a default build

Now build the same source with the compiler's default flags on a typical modern distribution:

```bash
gcc -O0 -g -o overflow_default overflow.c
./overflow_default AAAAAAAAAAAAAAAAA        # 17 characters
./overflow_default $(python3 -c "print('A'*40)")
echo "exit status: $?"
```

Observed results:

```text
name     : AAAAAAAAAAAAAAAAA
is_admin : 65
access level: ADMIN (this should be unreachable)

*** stack smashing detected ***: terminated
exit status: 134
```

This is an instructive pair of results:

- The **40-byte** input is caught. The compiler placed a stack canary, a random value checked before the function returns, and the long overflow corrupted it. The runtime aborts with `SIGABRT` (status 134 = 128 + 6) instead of returning through a damaged frame.
- The **17-byte** input is *not* caught. The overflow stayed within the struct, between two fields of the same object, and never reached the canary. The canary protects control data at the end of the frame; it does not make data inside the frame safe.

The second result is the key lesson: mitigations reduce the damage of memory-safety bugs but do not remove them.

### Compile-time checks with FORTIFY_SOURCE

Some distributions enable `_FORTIFY_SOURCE` by default, and it can be requested explicitly. It requires optimisation to be on:

```bash
gcc -O2 -D_FORTIFY_SOURCE=2 -o overflow_fort overflow.c
./overflow_fort AAAAAAAAAAAAAAAAA
```

On the sample system this terminated with `*** buffer overflow detected ***`. FORTIFY replaces certain library calls with checked versions when the destination size is known at compile time. It cannot help when the size is unknown, and whether it covers an overflow inside a struct varies by compiler version and configuration, so do not rely on it as the only defence.

## The mitigations, explained

| Mitigation | What it does | What it does not do |
| --- | --- | --- |
| **Stack canary** (`-fstack-protector-strong`) | Places a secret value before the return address and verifies it before returning | Protect data inside the frame; defend against leaks of the canary value |
| **NX / DEP** (non-executable stack, `-z noexecstack`) | Marks stack and heap pages non-executable, so injected bytes cannot be run directly | Stop reuse of existing code; fix the overflow itself |
| **ASLR** (kernel feature) | Randomises the base addresses of stack, heap, and libraries on each run | Hide addresses from an information leak; randomise a non-PIE executable's own code |
| **PIE** (`-fPIE -pie`) | Lets the executable itself load at a random address, extending ASLR to its code | Do anything if the address is leaked |
| **RELRO** (`-Wl,-z,relro,-z,now`) | Makes relocation tables such as the GOT read-only after start-up | Prevent corruption of other writable data |
| **FORTIFY_SOURCE** | Adds bounds checks to selected libc functions | Cover cases where sizes are not known at compile time |

### Checking what a binary has

All of these are observable with standard tools.

```bash
# ASLR level in the kernel: 0 = off, 1 = partial, 2 = full
cat /proc/sys/kernel/randomize_va_space

# PIE: "DYN" means position-independent; "EXEC" means a fixed address
readelf -h ./overflow_default | grep Type

# NX: GNU_STACK should be RW, not RWE
readelf -lW ./overflow_default | grep GNU_STACK

# RELRO and BIND_NOW (full RELRO)
readelf -lW ./overflow_default | grep GNU_RELRO
readelf -dW ./overflow_default | grep -E 'BIND_NOW|FLAGS'

# Stack canary: the binary references the check function
nm -D ./overflow_default | grep stack_chk
```

Sample output for the two builds:

```text
== overflow_lab (weakened)
  Type:   EXEC (Executable file)
  GNU_STACK ... RW
  GNU_RELRO ... R
  (no BIND_NOW)
  (no __stack_chk_fail)

== overflow_default
  Type:   DYN (Position-Independent Executable file)
  GNU_STACK ... RW
  GNU_RELRO ... R
  FLAGS   BIND_NOW        FLAGS_1  NOW PIE
  __stack_chk_fail present
```

Note that both builds have `GNU_STACK` set to `RW`: NX was not disabled in the lab build. Only the canary, PIE, and full RELRO were removed.

## Common mistakes and misconceptions

- **"Mitigations make overflows harmless."** They raise the cost of exploitation and catch some cases. The 17-byte result above shows a bug passing straight through them.
- **"A buffer overflow always crashes."** Often it does not, and the silent cases are the most dangerous.
- **"`strncpy` is the safe replacement for `strcpy`."** It does not guarantee NUL termination and pads with zeros, so it brings its own bugs. Prefer `snprintf`, explicit length checks, or `strlcpy` where available.
- **"ASLR means addresses cannot be known."** ASLR is defeated by information leaks, and some mappings may remain predictable.
- **"The bug is the crash."** The bug is the missing bounds check; the crash is one possible symptom.

## Defensive guidance

The fix for the lab program is small:

```c
if (strlen(argv[1]) >= sizeof s.name) {
    fprintf(stderr, "name too long (max %zu characters)\n", sizeof s.name - 1);
    return 2;
}
snprintf(s.name, sizeof s.name, "%s", argv[1]);
```

Beyond individual fixes, a defensible build and process looks like this:

- Compile with `-Wall -Wextra` and treat warnings about bounds as defects.
- Keep the distribution defaults for `-fstack-protector-strong`, PIE, and `-D_FORTIFY_SOURCE`, and use `-Wl,-z,relro,-z,now` and `-Wl,-z,noexecstack` where they are not already on.
- Test under `-fsanitize=address,undefined`.
- Fuzz input-handling code (see [the fuzzing entry]({{< relref "post/introduction-to-fuzzing-finding-unexpected-program-behavior.md" >}})).
- Use memory-safe languages for new components where the project allows it.

## Security implications

An out-of-bounds write whose size or content derives from untrusted input is a vulnerability, and its severity depends on what lies beside the buffer. The lab shows the mildest form (a flag flip) and points at the most serious (control data). Real-world assessment asks: what can be overwritten, how much of it the input controls, and which mitigations stand in the way. Responsible practice means performing this analysis only on your own code or lab targets and reporting issues found in other people's software through their disclosure process. The [CERT Guide to Coordinated Vulnerability Disclosure](https://vuls.cert.org/confluence/display/CVD) is a good starting reference.

## Key takeaways

- A buffer overflow is an unchecked write past the end of an object; its impact depends on what is adjacent.
- Even a one-byte overflow into a neighbouring variable can change program logic without any crash.
- Stack canaries, NX, ASLR, PIE, RELRO, and FORTIFY each defend against a specific part of the problem, and none of them fixes the bug.
- `readelf`, `nm`, and `/proc/sys/kernel/randomize_va_space` show which mitigations a build and system actually have.
- The durable fix is bounds checking, plus testing with sanitizers and fuzzing.

## Related articles

- Previous: [GDB for beginners: debugging your first binary]({{< relref "post/gdb-for-beginners-debugging-your-first-binary.md" >}})
- Next: [ELF binaries: understanding the Linux executable format]({{< relref "post/elf-binaries-understanding-the-linux-executable-format.md" >}})
- Related: [What happens when a C program crashes?]({{< relref "post/what-happens-when-a-c-program-crashes.md" >}})

## References and further reading

- [CWE-787: Out-of-bounds Write](https://cwe.mitre.org/data/definitions/787.html) and [CWE-121: Stack-based Buffer Overflow](https://cwe.mitre.org/data/definitions/121.html)
- [GCC instrumentation options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html), covering `-fstack-protector-strong` and sanitizers
- [Linux kernel documentation: `randomize_va_space`](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html)
- [`readelf`](https://sourceware.org/binutils/docs/binutils/readelf.html) in GNU binutils
- Aleph One, [Smashing the Stack for Fun and Profit](http://phrack.org/issues/49/14.html), Phrack 49, for historical context
- [Application Security Testing Handbook (Trail of Bits)](https://appsec.guide/)
