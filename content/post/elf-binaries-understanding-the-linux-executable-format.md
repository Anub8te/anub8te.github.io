+++
date = '2026-12-09T17:30:00+02:00'
draft = false
title = 'ELF binaries: understanding the Linux executable format'
description = 'A guided tour of the ELF format: headers, sections, segments, symbols, and dynamic linking, using readelf, nm, and objdump on a tiny program.'
cover = 'images/covers/elf-binaries.svg'
categories = ['Notes']
tags = ['ELF', 'Binary Analysis', 'Linux', 'Dynamic Linking', 'readelf']
+++

Every program a Linux system runs from disk is, at the file level, a structured container. Before any reverse engineering tool can show functions or strings, something has to parse that container, and before the kernel can start a process, it parses the same container. The format is **ELF**, the Executable and Linkable Format. Knowing how it is organised turns the output of `readelf`, a disassembler, or a loader error from a wall of text into a readable map.

> **Type of entry:** explainer with reproducible commands. The target is a four-line C program you compile yourself. The sample outputs were produced with GCC 13 and binutils on x86-64 Ubuntu and are trimmed for length; offsets and sizes will differ with your toolchain.

## Why this matters

Binary analysis starts with questions the ELF structure answers directly. Which architecture is this? Is it position-independent? Which libraries does it need, and which functions does it import? Where do code and data live, and with what permissions? Which mitigations were compiled in? The [previous entry's mitigation checks]({{< relref "post/buffer-overflow-explained-through-a-controlled-lab.md" >}}) were all ELF queries, and the [memory layout]({{< relref "post/understanding-memory-stack-heap-registers.md" >}}) is what the loader builds from the ELF segments.

## Technical background

### Two views of one file

An ELF file serves two consumers, and it contains two parallel tables to match:

- The **linker** and analysis tools think in **sections**: `.text`, `.data`, `.symtab`, and so on. Sections are described by the *section header table*.
- The **kernel and dynamic loader** think in **segments**: contiguous ranges to map into memory with particular permissions. Segments are described by the *program header table*.

Several sections typically belong to one segment. Sections can be stripped from a finished binary without affecting execution; the program headers cannot, since they are what the loader uses.

```text
 ELF file                                   Process memory
 +----------------------+
 | ELF header           |
 +----------------------+
 | Program header table |  ---- describes ---->  segments to map
 +----------------------+
 | .interp, .dynsym ... |  \
 | .text, .plt          |   > grouped into LOAD segments
 | .rodata              |   > with R, RX, or RW permissions
 | .data, .bss, .got    |  /
 +----------------------+
 | .symtab, .strtab ... |  (not loaded; for tools and debuggers)
 +----------------------+
 | Section header table |  ---- used by linkers, readelf, objdump
 +----------------------+
```

### The ELF header

The header sits at the start of the file and identifies the format. It begins with the four magic bytes `7f 45 4c 46`, which are `0x7f` followed by the ASCII for `ELF`. It records the word size (32 or 64-bit), byte order, target machine, file type, the **entry point**, and the offsets and sizes of the two header tables.

### Common file types

| Type | Meaning |
| --- | --- |
| `REL` | Relocatable object (`.o`), the input to the linker |
| `EXEC` | Executable linked at a fixed address |
| `DYN` | Shared object (`.so`) or a position-independent executable (PIE) |
| `CORE` | Core dump |

Modern distributions build executables as `DYN` so that ASLR can also randomise the program's own code.

## Step-by-step: inspecting a binary

### The sample program

```c
#include <stdio.h>

int main(void) {
    puts("hello, ELF");
    return 0;
}
```

```bash
gcc -O0 -o hello hello.c
./hello
```

### First look: `file`

```bash
file hello
```

```text
hello: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked,
interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=..., for GNU/Linux 3.2.0
```

In one line: 64-bit, little-endian (`LSB`), PIE, x86-64, dynamically linked, and it names its **interpreter**, the dynamic loader that must run first.

### The ELF header: `readelf -h`

```bash
readelf -h hello
```

```text
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
  Class:                             ELF64
  Data:                              2's complement, little endian
  OS/ABI:                            UNIX - System V
  Type:                              DYN (Position-Independent Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Entry point address:               0x1060
  Start of program headers:          64 (bytes into file)
  Start of section headers:          13976 (bytes into file)
  Number of program headers:         13
  Number of section headers:         31
```

- The magic's fifth byte, `02`, is the class (`ELF64`); the sixth, `01`, is little-endian.
- The **entry point** is `0x1060`. For a PIE this is an offset that the loader will add to the load base. Note that it is *not* `main`: it is `_start`, which the C runtime provides, and `_start` eventually calls `main`. `nm hello | grep -E ' (main|_start)$'` confirms that `_start` is at `0x1060` and `main` at `0x1149`.

### Segments: `readelf -lW`

```bash
readelf -lW hello
```

An abridged result:

```text
Program Headers:
  Type      Offset   VirtAddr           FileSiz  MemSiz   Flg Align
  PHDR      0x000040 0x0000000000000040 0x0002d8 0x0002d8 R   0x8
  INTERP    0x000318 0x0000000000000318 0x00001c 0x00001c R   0x1
      [Requesting program interpreter: /lib64/ld-linux-x86-64.so.2]
  LOAD      0x000000 0x0000000000000000 0x000628 0x000628 R   0x1000
  LOAD      0x001000 0x0000000000001000 0x000175 0x000175 R E 0x1000
  LOAD      0x002000 0x0000000000002000 0x0000f4 0x0000f4 R   0x1000
  LOAD      0x002db8 0x0000000000003db8 0x000258 0x000260 RW  0x1000
  DYNAMIC   0x002dc8 0x0000000000003dc8 0x0001f0 0x0001f0 RW  0x8
  GNU_STACK 0x000000 0x0000000000000000 0x000000 0x000000 RW  0x10
  GNU_RELRO 0x002db8 0x0000000000003db8 0x000248 0x000248 R   0x1

 Section to Segment mapping:
   03     .init .plt .plt.got .plt.sec .text .fini
   04     .rodata .eh_frame_hdr .eh_frame
   05     .init_array .fini_array .dynamic .got .data .bss
```

The pieces that matter:

- **`LOAD`** segments are what the kernel maps. There are four, with different permissions: `R` (headers and dynamic metadata), `R E` (code), `R` (read-only data), and `RW` (writable data). No segment is both writable and executable (`RWE`), which is the page-permission discipline that NX relies on.
- In the `RW` segment, `FileSiz` is `0x258` but `MemSiz` is `0x260`. The difference is `.bss`: bytes that exist in memory (zero-filled) but not in the file.
- **`INTERP`** names the dynamic loader.
- **`GNU_STACK`** with `RW` and no `E` means the stack is non-executable.
- **`GNU_RELRO`** marks a range that the loader makes read-only after relocation.

### Sections: `readelf -SW`

```bash
readelf -SW hello
```

Abridged:

```text
  [Nr] Name         Type      Address          Off    Size   Flg
  [ 1] .interp      PROGBITS  0000000000000318 000318 00001c A
  [ 6] .dynsym      DYNSYM    00000000000003d8 0003d8 0000a8 A
  [ 7] .dynstr      STRTAB    0000000000000480 000480 00008d A
  [10] .rela.dyn    RELA      0000000000000550 000550 0000c0 A
  [11] .rela.plt    RELA      0000000000000610 000610 000018 AI
  [13] .plt         PROGBITS  0000000000001020 001020 000020 AX
  [15] .plt.sec     PROGBITS  0000000000001050 001050 000010 AX
  [16] .text        PROGBITS  0000000000001060 001060 000107 AX
  [18] .rodata      PROGBITS  0000000000002000 002000 00000f A
  [24] .got         PROGBITS  0000000000003fb8 002fb8 000048 WA
  [25] .data        PROGBITS  0000000000004000 003000 000010 WA
  [26] .bss         NOBITS    0000000000004010 003010 000008 WA
  [28] .symtab      SYMTAB    0000000000000000 003040 000360
  [29] .strtab      STRTAB    0000000000000000 0033a0 0001db
```

The flags column links this view to the segments: `A` means allocated at run time, `X` executable, `W` writable. Reading them off:

| Section | Purpose |
| --- | --- |
| `.text` | Program code; `AX` |
| `.rodata` | Constants such as the string `"hello, ELF"`; `A` only |
| `.data` | Initialised writable globals |
| `.bss` | Zero-initialised globals; `NOBITS`, takes no file space |
| `.got` | Global Offset Table: slots holding resolved addresses |
| `.plt`, `.plt.sec` | Procedure Linkage Table stubs for calls into shared libraries |
| `.dynsym`, `.dynstr` | Symbols needed for dynamic linking, and their names |
| `.symtab`, `.strtab` | Full symbol table, not loaded; removed by `strip` |

`.symtab` and `.strtab` have address `0` and no `A` flag: they exist for tools, not for the loader. Running `strip hello` removes them, which is why stripped binaries show no function names for the program's own code (the dynamic symbols remain, because the loader needs them).

### Symbols: `nm` and `readelf --dyn-syms`

```bash
nm hello | grep -E ' (main|_start)$'
readelf --dyn-syms -W hello
```

```text
0000000000001060 T _start
0000000000001149 T main

Symbol table '.dynsym' contains 7 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     1: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND __libc_start_main@GLIBC_2.34 (2)
     3: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.2.5 (3)
     6: 0000000000000000     0 FUNC    WEAK   DEFAULT  UND __cxa_finalize@GLIBC_2.2.5 (3)
```

`T` in `nm` output means a symbol in the text (code) section. In the dynamic symbol table, `UND` (undefined) means *imported*: the program uses `puts` and `__libc_start_main` but does not define them, and the loader must find them in a shared library. This is the quickest way to see what a binary calls out to: an import list is a summary of its behaviour.

## Dynamic linking in practice

The program needs `puts`, which lives in libc. The mechanism has several parts that appear in the output above:

1. The kernel maps the `LOAD` segments and notices `INTERP`. It starts the named loader (`ld-linux-x86-64.so.2`) first.
2. The loader reads the `DYNAMIC` segment. The entry `NEEDED  libc.so.6` (visible with `readelf -d hello`) tells it which libraries to map. `ldd hello` shows the resolved list.
3. The loader applies **relocations** listed in `.rela.dyn` and `.rela.plt`. A relocation such as `R_X86_64_GLOB_DAT` for `__libc_start_main` fills a `.got` slot with the symbol's real address.
4. The program's call to `puts` goes to a stub in the PLT. In the sample, `.plt.sec` contains:

   ```text
   0000000000001050 <puts@plt>:
       1050: endbr64
       1054: jmp    QWORD PTR [rip+0x2f76]        # 3fd0 <puts@GLIBC_2.2.5>
   ```

   The stub does an indirect jump through the GOT slot at `0x3fd0`, which holds the address of `puts` in libc.

Historically the slot was filled lazily on the first call. On this build the dynamic flags include `BIND_NOW` (visible as `FLAGS  BIND_NOW` in `readelf -dW`), so the loader resolves everything at start-up. That allows the loader to make the GOT read-only afterwards, which is what the `GNU_RELRO` segment records. It is also why the [RELRO check]({{< relref "post/buffer-overflow-explained-through-a-controlled-lab.md" >}}) in the previous entry looks at both `GNU_RELRO` and `BIND_NOW`.

### Useful commands, collected

```bash
file ./bin                          # quick identification
readelf -h ./bin                    # ELF header
readelf -lW ./bin                   # segments (program headers)
readelf -SW ./bin                   # sections
readelf -d ./bin                    # dynamic section: NEEDED, FLAGS, RPATH
readelf -rW ./bin                   # relocations
readelf --dyn-syms -W ./bin         # imports and exports
nm ./bin                            # symbols (if not stripped)
objdump -d -M intel ./bin           # disassemble code sections
objdump -s -j .rodata ./bin         # hex dump of a section
ldd ./bin                           # shared library dependencies
readelf -p .comment ./bin           # compiler identification string
```

One caution about `ldd`: for some implementations it works by running the program under the loader, so do not use it on untrusted binaries. Use `readelf -d ./bin | grep NEEDED` instead for those.

## Analysis: what a triage pass tells you

Applying these commands to an unknown binary in a lab quickly answers a set of triage questions:

| Question | Where to look |
| --- | --- |
| Architecture and bitness? | `readelf -h`: `Class`, `Machine` |
| PIE? | `readelf -h`: `Type` is `DYN` |
| Stripped? | `file` says "stripped"; `.symtab` absent from `readelf -SW` |
| Which libraries and imports? | `readelf -d` (`NEEDED`), `readelf --dyn-syms` |
| Executable stack? | `GNU_STACK` flags |
| Full RELRO? | `GNU_RELRO` plus `BIND_NOW` |
| Compiler and toolchain? | `readelf -p .comment` |
| Where does execution start? | Entry point, then follow `_start` to `main` |

This pass is the front half of the workflow described in [static vs dynamic analysis]({{< relref "post/static-vs-dynamic-analysis-two-ways-to-understand-a-binary.md" >}}).

## Common mistakes and misconceptions

- **Confusing sections and segments.** Sections are for linking and inspection; segments are for loading. Stripping can remove sections, not segments.
- **Assuming the entry point is `main`.** It is `_start`, which sets up the C runtime.
- **Trusting section names.** Names are arbitrary labels in a table that a packer or malicious author can rewrite or drop. The program headers describe what actually runs.
- **Believing "stripped" means "protected".** Stripping removes names, not behaviour. The code is all still there.
- **Reading addresses in a PIE as absolute.** They are offsets relative to a randomly chosen base at run time.
- **Using `ldd` on untrusted files.** See the caution above.

## Security implications

The ELF structure is a source of both defences and attack surface. Defences such as NX (`GNU_STACK`), RELRO, PIE, and canaries are recorded in or implied by the file, and auditing them is a standard hardening check. On the other side, parsers for ELF (in loaders, antivirus engines, and analysis tools) have historically been a source of bugs when handling malformed headers, which is one reason analysts open unknown binaries only inside an isolated lab such as the one from [the home lab entry]({{< relref "post/building-a-safe-home-lab.md" >}}). Malformed or unusual ELF files are also a useful fuzzing target, a topic for [the fuzzing entry]({{< relref "post/introduction-to-fuzzing-finding-unexpected-program-behavior.md" >}}).

## Key takeaways

- ELF has two views: sections (for linking and tools) and segments (for the loader), tied together by flags and the section-to-segment mapping.
- The ELF header names the architecture, type, and entry point; the entry point is `_start`, not `main`.
- `LOAD` segments carry the permissions the process memory map will show; `GNU_STACK`, `GNU_RELRO`, and `DYN` type reveal NX, RELRO, and PIE.
- Dynamic linking uses `INTERP`, `DYNAMIC`, relocations, the GOT, and PLT stubs; undefined dynamic symbols are a binary's import list.
- `readelf`, `nm`, `objdump`, and `file` answer most triage questions in under a minute.

## Related articles

- Previous: [Buffer overflow explained through a controlled lab]({{< relref "post/buffer-overflow-explained-through-a-controlled-lab.md" >}})
- Next: [Static vs dynamic analysis: two ways to understand a binary]({{< relref "post/static-vs-dynamic-analysis-two-ways-to-understand-a-binary.md" >}})
- Related: [Understanding memory: stack, heap, and registers]({{< relref "post/understanding-memory-stack-heap-registers.md" >}})

## References and further reading

- [`elf(5)`](https://man7.org/linux/man-pages/man5/elf.5.html), the Linux manual page for the format
- [Tool Interface Standard (TIS) Executable and Linking Format Specification, version 1.2](https://refspecs.linuxfoundation.org/elf/elf.pdf)
- [`ld.so(8)`](https://man7.org/linux/man-pages/man8/ld.so.8.html), the dynamic loader
- [GNU binutils documentation](https://sourceware.org/binutils/docs/), including `readelf`, `objdump`, and `nm`
- Ulrich Drepper, [How To Write Shared Libraries](https://www.akkadia.org/drepper/dsohowto.pdf)
- [System V AMD64 psABI](https://gitlab.com/x86-psABIs/x86-64-ABI), for the x86-64 relocation types and PLT conventions
