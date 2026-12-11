+++
date = '2026-12-09T16:45:00+02:00'
draft = false
title = 'Reading assembly: from C code to machine instructions'
description = 'How x86-64 Linux assembly maps back to C: registers, instructions, stack frames, calls, and loops, read from real compiler output.'
cover = 'images/covers/reading-assembly.webp'
categories = ['Notes']
tags = ['Assembly', 'x86-64', 'Disassembly', 'Calling Convention', 'C']
+++

Source code is what the programmer meant. Assembly is what the processor is told to do. Vulnerability research lives in the gap between the two, so reading assembly is a core skill, not an optional extra. The goal here is modest: become fluent enough with small x86-64 functions that a debugger or disassembler stops looking like noise.

> **Type of entry:** explainer with reproducible examples. All disassembly below was produced by compiling the shown C code with GCC 13 on x86-64 Linux; your compiler version may produce slightly different instructions. Nothing here reports original research.

## Why this matters

A crash report gives a faulting instruction. A binary without source gives only instructions. A compiler can transform code in ways that change what a bug looks like. In each case the investigation proceeds through assembly. It also makes the previous entries concrete: the [stack frame and registers]({{< relref "post/understanding-memory-stack-heap-registers.md" >}}) and the [faulting instruction in a null dereference]({{< relref "post/what-happens-when-a-c-program-crashes.md" >}}) are both things you now learn to read.

## Technical background

### Syntax: Intel and AT&T

x86 assembly has two common notations. This series uses **Intel syntax**, where the destination comes first:

```nasm
mov rax, rbx        ; Intel: copy rbx into rax
```

The same instruction in **AT&T syntax**, the GNU default, reverses the operands and decorates registers with `%`:

```gas
movq %rbx, %rax     # AT&T: copy rbx into rax
```

Tools can switch between them: `objdump -M intel` and `gcc -masm=intel` select Intel syntax, and GDB uses `set disassembly-flavor intel`.

### The instructions you meet constantly

| Instruction | Meaning |
| --- | --- |
| `mov dst, src` | Copy a value. Memory operands are written in brackets: `[rbp-0x4]` |
| `lea dst, [expr]` | Compute an address without reading memory ("load effective address") |
| `add`, `sub`, `imul`, `xor`, `and`, `or` | Arithmetic and logic; results update the flags |
| `cmp a, b` / `test a, b` | Compare or AND two values, setting flags but discarding the result |
| `jmp`, `je`, `jne`, `jl`, `jle`, `jg`, `jge` | Unconditional and conditional jumps |
| `push x` / `pop x` | Decrement `rsp` and store, or load and increment `rsp` |
| `call f` / `ret` | Push the return address and jump; or pop it into `rip` |
| `leave` | Shorthand for `mov rsp, rbp` then `pop rbp` |

Operand sizes show up as `BYTE PTR`, `WORD PTR`, `DWORD PTR` (4 bytes), and `QWORD PTR` (8 bytes). Register names also encode size: `rax` is 64-bit, `eax` is 32-bit, `ax` 16-bit, `al` 8-bit.

### The System V AMD64 calling convention

On Linux, function calls follow the System V AMD64 ABI:

- Integer and pointer arguments go in `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`, in that order. Further arguments go on the stack.
- The return value goes in `rax`.
- `rbx`, `rbp`, and `r12`–`r15` are **callee-saved**: a function that uses them must restore them.
- `rax`, `rcx`, `rdx`, `rsi`, `rdi`, and `r8`–`r11` are **caller-saved**: a call may overwrite them.
- The stack must be 16-byte aligned at the point of a `call`.

Knowing this lets you identify a function's arguments by looking at what is loaded into `rdi` and `rsi` just before the `call`.

## Step-by-step: a function, line by line

### The C source

Save as `add.c`:

```c
#include <stdio.h>

int add(int a, int b) {
    int sum = a + b;
    return sum;
}

int main(void) {
    int r = add(2, 3);
    printf("r = %d\n", r);
    return 0;
}
```

### Compile and disassemble

The extra flags below simplify the output for learning: they disable position-independent code and Intel's control-flow instrumentation so that fewer unfamiliar instructions appear. Normal builds will have a few more lines.

```bash
gcc -g -O0 -fno-pie -no-pie -fcf-protection=none -o add add.c
./add
objdump -d -M intel --no-show-raw-insn add
```

The relevant part of the output:

```text
0000000000401126 <add>:
  401126:  push   rbp
  401127:  mov    rbp,rsp
  40112a:  mov    DWORD PTR [rbp-0x14],edi
  40112d:  mov    DWORD PTR [rbp-0x18],esi
  401130:  mov    edx,DWORD PTR [rbp-0x14]
  401133:  mov    eax,DWORD PTR [rbp-0x18]
  401136:  add    eax,edx
  401138:  mov    DWORD PTR [rbp-0x4],eax
  40113b:  mov    eax,DWORD PTR [rbp-0x4]
  40113e:  pop    rbp
  40113f:  ret
```

### Reading it

**Prologue (`push rbp`, `mov rbp, rsp`).** Save the caller's frame pointer and establish a new one. After these two instructions, `[rbp]` holds the saved `rbp` and `[rbp+8]` holds the return address.

**Spilling arguments (`mov [rbp-0x14], edi`, `mov [rbp-0x18], esi`).** The arguments `a` and `b` arrived in `edi` and `esi`, as the convention says. At `-O0` the compiler immediately stores them into stack slots so that each variable has a home in memory. This is why an unoptimised function looks wasteful.

**The addition.** `b` is loaded into `eax`, `a` into `edx`, and `add eax, edx` computes `a + b` in `eax`. The result is stored into `sum` at `[rbp-0x4]`.

**Returning `sum`.** The value is reloaded into `eax`, because `eax` is the return register. The reload is redundant, and again typical of `-O0`.

**Epilogue (`pop rbp`, `ret`).** Restore the caller's frame pointer, then `ret` pops the return address into `rip`.

One detail worth noticing: `add` never executes `sub rsp, N` to reserve space, yet it writes below `rbp`. It is a leaf function (it calls nothing), and the System V ABI allows leaf functions to use the 128 bytes below `rsp`, the **red zone**, without adjusting `rsp`. This is a common source of confusion when reading frame layouts.

### The call site

```text
0000000000401140 <main>:
  401140:  push   rbp
  401141:  mov    rbp,rsp
  401144:  sub    rsp,0x10
  401148:  mov    esi,0x3
  40114d:  mov    edi,0x2
  401152:  call   401126 <add>
  401157:  mov    DWORD PTR [rbp-0x4],eax
  40115a:  mov    eax,DWORD PTR [rbp-0x4]
  40115d:  mov    esi,eax
  40115f:  mov    edi,0x402004
  401164:  mov    eax,0x0
  401169:  call   401030 <printf@plt>
  40116e:  mov    eax,0x0
  401173:  leave
  401174:  ret
```

- `main` calls other functions, so it reserves 16 bytes with `sub rsp, 0x10`.
- `esi = 3` and `edi = 2` set up `add(2, 3)`: the first argument is in `edi`, the second in `esi`.
- After `call`, the result in `eax` is stored in `r` at `[rbp-0x4]`.
- For `printf`, `edi` holds the address of the format string (`0x402004`, in `.rodata`) and `esi` holds the value of `r`. The `mov eax, 0x0` before a variadic call tells the callee that no vector registers carry arguments.
- `printf@plt` is a stub in the procedure linkage table, which jumps to the real `printf` in libc through the dynamic linker. The [ELF entry]({{< relref "post/elf-binaries-understanding-the-linux-executable-format.md" >}}) explains the mechanism.
- `leave; ret` tears down the frame and returns to the caller.

### Mapping a loop

Control flow becomes jumps. Consider:

```c
long sum_to(long n) {
    long total = 0;
    for (long i = 1; i <= n; i++) {
        total += i;
    }
    return total;
}
```

At `-O0` (compile with `gcc -O0 -c -fcf-protection=none -fno-pie loop.c`, then `objdump -d -M intel --no-show-raw-insn loop.o`):

```text
   0:  push   rbp
   1:  mov    rbp,rsp
   4:  mov    QWORD PTR [rbp-0x18],rdi      ; n
   8:  mov    QWORD PTR [rbp-0x10],0x0      ; total = 0
  10:  mov    QWORD PTR [rbp-0x8],0x1       ; i = 1
  18:  jmp    27                            ; go to the loop test
  1a:  mov    rax,QWORD PTR [rbp-0x8]       ; loop body: rax = i
  1e:  add    QWORD PTR [rbp-0x10],rax      ; total += i
  22:  add    QWORD PTR [rbp-0x8],0x1       ; i++
  27:  mov    rax,QWORD PTR [rbp-0x8]       ; loop test: rax = i
  2b:  cmp    rax,QWORD PTR [rbp-0x18]      ; compare i with n
  2f:  jle    1a                            ; if i <= n, repeat
  31:  mov    rax,QWORD PTR [rbp-0x10]      ; return total
  35:  pop    rbp
  36:  ret
```

The shape is the standard one: initialise, jump to the test, body, increment, test, conditional jump back. Recognising this shape lets you spot loops in code that has no source.

Compiling the same function with `-O2` produces something very different: the compiler removes the stack slots, keeps values in registers, and unrolls the loop. The listing is shorter in places but harder to map to the source line by line. This is not a defect. It is the reason that analysts often build with `-O0 -g` for learning and must also learn to read optimised code for real targets.

## Analysis: a reading method

For an unfamiliar function, a reliable order is:

1. **Find the boundaries.** Locate the prologue and the `ret`.
2. **Identify the inputs.** Look for reads of `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9` before they are overwritten.
3. **Find the calls.** Note each `call` and the argument registers set just before it.
4. **Find the branches.** Pair each `cmp`/`test` with the jump that consumes the flags.
5. **Find memory accesses.** `[reg+offset]` forms reveal struct fields and array indexing. `lea` often computes addresses or arithmetic.
6. **Find the output.** What ends up in `rax`, or in memory reached through a pointer argument?

Compiler Explorer ([godbolt.org](https://godbolt.org/)) is useful for seeing, side by side, how small changes in C change the assembly.

## Common mistakes and misconceptions

- **Reading AT&T and Intel syntax as if they were the same.** Operand order is reversed; check the syntax before interpreting a `mov`.
- **Assuming `lea` reads memory.** It computes an address and never dereferences it.
- **Forgetting operand sizes.** Writing `eax` zeroes the upper half of `rax`, but writing `ax` or `al` does not.
- **Treating the disassembly as ground truth for variables.** Names and types are gone; only offsets and sizes remain. Tools can recover some of it with debug symbols.
- **Assuming `-O0` output is representative.** Real binaries are usually optimised and look different.
- **Ignoring the red zone** and misjudging frame sizes in leaf functions.

## Security implications

Several vulnerability classes become visible only in assembly: a compiler removing a security check because of undefined behaviour, an integer width mismatch between a length check and a copy, or a missing bounds check on an index. Reading assembly also lets researchers examine closed-source software and patches. Use this skill only on software you own, on lab material, or where you have permission to analyse it.

## Key takeaways

- Intel syntax puts the destination first; AT&T syntax puts it last.
- Under the System V ABI, the first six integer arguments are in `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`, and the result is in `rax`.
- A function has a recognisable shape: prologue, body, epilogue; calls and loops follow regular patterns.
- `-O0` output is verbose but readable; optimised output is compact and harder to map to source.
- Always read the instruction in context: which registers were set, and what consumes the result.

## Related articles

- Previous: [What happens when a C program crashes?]({{< relref "post/what-happens-when-a-c-program-crashes.md" >}})
- Next: [GDB for beginners: debugging your first binary]({{< relref "post/gdb-for-beginners-debugging-your-first-binary.md" >}})
- Related: [Understanding memory: stack, heap, and registers]({{< relref "post/understanding-memory-stack-heap-registers.md" >}})

## References and further reading

- [System V AMD64 psABI](https://gitlab.com/x86-psABIs/x86-64-ABI), calling convention, register usage, and the red zone
- [Intel 64 and IA-32 Architectures Software Developer's Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html), the instruction set reference
- [GNU binutils: `objdump`](https://sourceware.org/binutils/docs/binutils/objdump.html)
- [GCC optimisation options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
- [Compiler Explorer](https://godbolt.org/)
