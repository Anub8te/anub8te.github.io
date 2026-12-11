+++
date = '2026-12-09T17:45:00+02:00'
draft = false
title = 'Static vs dynamic analysis: two ways to understand a binary'
description = 'How reading a binary without running it compares with watching it execute, when each approach fits, and a worked workflow on a harmless sample program.'
cover = 'images/covers/static-vs-dynamic-analysis.svg'
categories = ['Notes']
tags = ['Static Analysis', 'Dynamic Analysis', 'Reverse Engineering', 'Workflow', 'Binary Analysis']
+++

There are two basic ways to learn what a program does. You can *read* it: examine the file, its structure, its strings, and its machine code without ever executing it. Or you can *watch* it: run it under observation and record what happens. These are called **static** and **dynamic** analysis. Neither is complete alone, and the useful skill is knowing which to reach for and how to move between them.

> **Type of entry:** explainer with a reproducible workflow on a harmless sample. The sample program, `tokencheck`, is a toy written for this entry: it compares a command-line argument against a hidden string. It is not a real protection scheme, and it performs no network or file activity. The outputs shown were produced by compiling that source with GCC 13 on x86-64 Linux; addresses and offsets will differ on other toolchains.

## Why this matters

Reverse engineering and vulnerability research are both exercises in building an accurate mental model of code you did not write. Static analysis gives breadth and safety: every path in the code is visible, and nothing runs. Dynamic analysis gives truth about one concrete execution: real values, real inputs, real library behaviour. Choosing badly wastes time. Hand-decoding something the debugger would reveal in one command is slow, while running an unknown binary outside a lab is risky.

This entry builds directly on [ELF binaries]({{< relref "post/elf-binaries-understanding-the-linux-executable-format.md" >}}) (static triage) and [GDB for beginners]({{< relref "post/gdb-for-beginners-debugging-your-first-binary.md" >}}) (dynamic inspection).

## Technical background

### Static analysis

Static analysis inspects a program **without executing it**. Typical activities:

- Identifying the file type, architecture, and dependencies (`file`, `readelf`).
- Extracting printable strings and imported function names (`strings`, `readelf --dyn-syms`).
- Disassembling code and following control flow (`objdump -d`, Ghidra, and similar tools).
- Decompiling to approximate C, recognising library functions, and cross-referencing data.

Strengths: it is safe for untrusted samples, it can cover code paths that are hard to trigger, and it is repeatable. Weaknesses: it can be defeated or slowed by obfuscation, packing, and encrypted data; it struggles with behaviour that depends on runtime state; and indirect calls or computed jumps hide control flow.

### Dynamic analysis

Dynamic analysis **runs the program** and observes it:

- Stepping with a debugger, breaking on functions of interest, and reading registers and memory (`gdb`).
- Tracing system calls (`strace`) and library calls (`ltrace`).
- Monitoring files, processes, and network activity from outside the sample.
- Running instrumented builds with sanitizers, or fuzzing, as covered in [the fuzzing entry]({{< relref "post/introduction-to-fuzzing-finding-unexpected-program-behavior.md" >}}).

Strengths: it shows real values after decoding or decryption, resolves indirect calls, and confirms hypotheses. Weaknesses: it only observes the paths that are exercised; it requires a safe environment; and a program may behave differently under observation (anti-debugging checks, timing, environment detection).

### A side-by-side comparison

| Aspect | Static | Dynamic |
| --- | --- | --- |
| Executes the sample? | No | Yes |
| Code coverage | All code visible, reachability unknown | Only the paths executed |
| Reveals runtime values? | Only if computable by reading | Yes |
| Risk with untrusted files | Low | Needs isolation |
| Affected by obfuscation | Strongly | Less, until the program detects observation |
| Best for | Structure, imports, logic, patches | Behaviour, decoded data, confirming theories |

## Step-by-step: a workflow on a harmless sample

### The sample

Save as `tokencheck.c`:

```c
#include <stdio.h>
#include <string.h>

/* The expected token is stored XOR-encoded, so it does not appear
 * as a plain string in the binary. It is decoded at run time. */
static const unsigned char encoded[] = {
    0x31, 0x3b, 0x2e, 0x3b, 0x34, 0x3b, 0x77, 0x6e, 0x68
};
#define KEY 0x5a

static int verify(const char *input) {
    char expected[sizeof encoded + 1];
    for (size_t i = 0; i < sizeof encoded; i++)
        expected[i] = (char)(encoded[i] ^ KEY);
    expected[sizeof encoded] = '\0';
    return strcmp(input, expected) == 0;
}

int main(int argc, char **argv) {
    if (argc != 2) {
        fprintf(stderr, "usage: %s <token>\n", argv[0]);
        return 2;
    }
    if (verify(argv[1])) {
        puts("token accepted");
        return 0;
    }
    puts("token rejected");
    return 1;
}
```

Build it, and treat the resulting binary as if it were an unknown file whose source you do not have:

```bash
gcc -O0 -g -Wall -Wextra -o tokencheck tokencheck.c
cp tokencheck sample.bin
```

The exercise below uses only `sample.bin`. The goal: find out what token the program accepts.

### Phase 0: prepare a safe environment

Work in the lab VM from [the home lab entry]({{< relref "post/building-a-safe-home-lab.md" >}}). Take a snapshot, keep the network isolated, and do not run unknown files on a host machine. For this harmless sample the habit costs nothing, and it is the habit that matters for samples that are not harmless.

### Phase 1: static triage (no execution)

```bash
file sample.bin
readelf -h sample.bin | grep -E 'Type|Machine'
readelf --dyn-syms -W sample.bin
strings -n 6 sample.bin
```

What this reveals:

- It is a 64-bit x86-64 PIE, dynamically linked (from `file` and `readelf -h`).
- The imports include `strcmp`, `puts`, and `fprintf`, which suggests it compares a string and prints a message. `strcmp` is the most interesting import for a "what does it accept" question.
- `strings` shows the user-facing text: `usage: %s <token>`, `token accepted`, and `token rejected`. A plain-text secret does **not** appear, though a short odd sequence (`1;.;4;wn` followed by `h`) sits next to the text. That is a hint, not an answer yet.

Static triage has already produced a hypothesis: the input is compared with `strcmp` against something that is not a visible string.

### Phase 2: static disassembly

```bash
objdump -d -M intel --no-show-raw-insn sample.bin | sed -n '/<verify>:/,/ret/p'
```

The relevant lines of the output:

```text
 11d2:  lea    rdx,[rip+0xe2f]        # 2008 <encoded>
 11d9:  mov    rax,QWORD PTR [rbp-0x20]
 11dd:  add    rax,rdx
 11e0:  movzx  eax,BYTE PTR [rax]
 11e3:  xor    eax,0x5a
 ...
 11fa:  cmp    QWORD PTR [rbp-0x20],0x8
 11ff:  jbe    11d2 <verify+0x29>
 ...
 1213:  call   10a0 <strcmp@plt>
 1218:  test   eax,eax
 121a:  sete   al
```

Reading it with the techniques from [the assembly entry]({{< relref "post/reading-assembly-from-c-to-machine-instructions.md" >}}):

- A loop indexes bytes from a table at `0x2008`, XORs each with the constant `0x5a`, and stores the result in a local buffer. The loop bound `cmp ..., 0x8` with `jbe` runs nine iterations (0 through 8).
- It then calls `strcmp` and tests the result: `sete al` yields 1 when the strings are equal.

Dump the table's bytes. Because `.rodata` is mapped at offset `0x2000` in this build, the table starts eight bytes in:

```bash
objdump -s -j .rodata sample.bin
```

```text
 2000 01000200 00000000 313b2e3b 343b776e  ........1;.;4;wn
 2010 68757361 67653a20 2573203c 746f6b65  husage: %s <toke
```

The nine table bytes are `31 3b 2e 3b 34 3b 77 6e 68`. Applying the XOR key by hand or with a one-liner:

```bash
python3 -c "print(bytes(b ^ 0x5a for b in bytes.fromhex('313b2e3b343b776e68')).decode())"
```

```text
katana-42
```

A pure static pass has produced a candidate token without running the program. Stopping here would still leave a question: is the reading correct? That is what dynamic analysis answers.

### Phase 3: dynamic confirmation

First the simplest observation, with a wrong and then the candidate value:

```bash
./sample.bin test
./sample.bin katana-42
```

```text
token rejected
token accepted
```

The static reading is confirmed. A second, independent route reaches the same value without any decoding by hand. Under GDB, break where `strcmp` is called and read its two arguments, which the calling convention places in `rdi` and `rsi`:

```bash
gdb -q ./sample.bin
```

```text
(gdb) start test
(gdb) break strcmp
(gdb) continue
(gdb) x/s $rdi
(gdb) x/s $rsi
```

Here `start test` runs the program to `main` with `test` as `argv[1]`. At the `strcmp` stop, `x/s $rdi` shows the user-supplied string and `x/s $rsi` shows the freshly decoded `"katana-42"`. Note that on many glibc builds `strcmp` is selected at load time to an architecture-specific variant, so the stop line may show a name such as `__strcmp_avx2`; the argument registers are the same.

Two optional tracing tools give another view:

```bash
strace ./sample.bin test        # system calls: mostly the final write
ltrace ./sample.bin test        # library calls, including both strcmp operands
```

`ltrace` may not be installed by default (`sudo apt install ltrace` on Debian-based systems), and it may behave inconsistently with some hardened binaries. `strace` will show that the program only writes to the terminal and exits, which supports the claim that the sample is harmless.

### Phase 4: record the result

Stop and write down what each method contributed:

| Question | Static answer | Dynamic answer |
| --- | --- | --- |
| What does it accept? | `katana-42`, after reading the XOR loop and decoding the table | Same value read from `strcmp` arguments |
| How is it hidden? | XOR with `0x5a` | Not visible; the value only appears after decoding in memory |
| Is anything else happening? | Imports show only `puts`, `fprintf`, `strcmp` | `strace` shows only a write and exit |

## Analysis: choosing between the two

The sample was easy statically because the encoding is trivial. Consider how each approach changes if the program were harder:

- **If the key were derived from runtime state** (an environment variable, a file, the time), the static read would show the *algorithm* but not the value. Dynamic analysis, where the state exists, would recover it.
- **If the decoding were long and intricate**, reading it would be slow, while a breakpoint after the routine finishes would reveal the result immediately.
- **If the program detected debuggers**, dynamic analysis would need workarounds, while static analysis could still read the detection code itself.
- **If the sample were untrusted**, static analysis is the safe first step, and dynamic analysis happens only inside an isolated lab.

A reasonable default order is static triage, then targeted static reading to form hypotheses, then dynamic confirmation of the specific points that matter, then static again to understand what the dynamic run did not reach. The two approaches are loops, not stages.

## Common mistakes and misconceptions

- **"Static analysis is safe, so it needs no setup."** Opening a file in analysis tools can itself trigger bugs in parsers. Keep unknown samples in the lab.
- **"Dynamic analysis shows everything the program does."** It shows the paths you triggered. Missing a branch means missing behaviour.
- **"`strings` finds all strings."** Strings that are encoded, split, or built at run time do not appear, as the sample shows.
- **"Decompiler output is the source."** It is a reconstruction, and variable names, types, and structure may be wrong.
- **"A matching result from one method proves the other."** Cross-check; agreement from two independent routes is the strong signal.
- **"Running `ldd` or `file` on unknown binaries is always harmless."** `ldd` may execute code with some loaders; prefer `readelf -d`.

## Security implications

Both techniques are used on both sides. Defenders and incident responders use them to understand malware and to verify patches. Researchers use them to find vulnerabilities. Attackers use them to find weaknesses in software, which is why obfuscation and anti-debugging exist, though these slow analysis rather than prevent it. A secret that ships inside a binary, however encoded, should be considered recoverable by anyone who has the file: the sample's XOR "protection" falls to a ten-minute static read. Only analyse software you own, software you have permission to analyse, or purpose-made lab samples, and check the licence and local law before examining third-party binaries.

## Key takeaways

- Static analysis reads a program without running it; dynamic analysis observes it executing. Each has distinct strengths and blind spots.
- Start with safe static triage (`file`, `readelf`, `strings`, imports), form hypotheses, then confirm them dynamically.
- Agreement between independent methods is the strongest evidence.
- Hidden data stored in a binary is not secret; encoding it only delays the reader.
- Run unknown samples only in an isolated lab.

## Related articles

- Previous: [ELF binaries: understanding the Linux executable format]({{< relref "post/elf-binaries-understanding-the-linux-executable-format.md" >}})
- Next: [Introduction to fuzzing: finding unexpected program behavior]({{< relref "post/introduction-to-fuzzing-finding-unexpected-program-behavior.md" >}})
- Related: [GDB for beginners: debugging your first binary]({{< relref "post/gdb-for-beginners-debugging-your-first-binary.md" >}})

## References and further reading

- [Ghidra](https://ghidra-sre.org/), an open-source reverse engineering framework (source at [github.com/NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra))
- [GNU binutils documentation](https://sourceware.org/binutils/docs/) for `objdump`, `readelf`, `nm`, and `strings`
- [GDB documentation](https://sourceware.org/gdb/current/onlinedocs/gdb.html)
- [`strace(1)`](https://man7.org/linux/man-pages/man1/strace.1.html)
- [System V AMD64 psABI](https://gitlab.com/x86-psABIs/x86-64-ABI), for the argument-register convention used at the `strcmp` stop
