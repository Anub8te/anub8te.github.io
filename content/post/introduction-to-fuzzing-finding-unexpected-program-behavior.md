+++
date = '2026-12-09T18:00:00+02:00'
draft = false
title = 'Introduction to fuzzing: finding unexpected program behavior'
description = 'What fuzzing is, how inputs, mutations, crashes, and reproducibility fit together, and a safe local example with a hand-written fuzzer and a deliberately buggy parser.'
cover = 'images/covers/introduction-to-fuzzing.svg'
categories = ['Notes']
tags = ['Fuzzing', 'AFL++', 'libFuzzer', 'Sanitizers', 'Vulnerability Research']
+++

Most programmers test with inputs they expect. Fuzzing tests with inputs nobody expected: it feeds a program large numbers of malformed, mutated, or random inputs and watches for failure. It is cheap, automatable, and has found a large share of the memory-safety bugs reported in widely used software. This entry explains how it works, builds a minimal fuzzer from scratch against a deliberately flawed local target, and then maps that toy onto real tools.

> **Type of entry:** explainer with a reproducible local example. The target program and the fuzzer are written for this entry and run only on your own machine. Nothing here describes a vulnerability found in real software. Where a run count or timing is mentioned, it comes from a reference run of the exact code shown and is *not* a benchmark: results depend on the Python version, the machine, and the random seed.

## Why this matters

Reading code finds bugs that reviewers think to look for. Fuzzing finds the ones nobody thought of, and it does so with machine patience. It also connects the earlier entries in this series: a fuzzer is a machine for producing the crashes studied in [what happens when a C program crashes]({{< relref "post/what-happens-when-a-c-program-crashes.md" >}}), and sanitizers make those crashes precise enough to analyse. The next entry, [from crash to root cause]({{< relref "post/from-crash-to-root-cause-a-practical-crash-analysis-workflow.md" >}}), takes the crash produced here and works it through to an explanation.

The history is old and simple. In 1990, Miller and colleagues fed random input to Unix utilities and found that a surprising fraction crashed or hung. See [the University of Wisconsin fuzz project page](https://pages.cs.wisc.edu/~bart/fuzz/) for the original study and its later follow-ups.

## Technical background

### The moving parts

A fuzzing workflow has a small number of components:

```text
   seed inputs ──► [ mutator ] ──► candidate input ──► [ target program ]
        ▲                                                     │
        │                                         ┌───────────┴───────────┐
        │                                      normal                  failure
        │                                         │                 (crash, hang,
        └──── keep if interesting ◄───────────────┘                 sanitizer report)
                                                                          │
                                                                  save input + log
```

- **Inputs and seeds.** A seed is a valid, representative input. Starting from valid inputs gets past the parser's early checks and into deeper code.
- **Mutations.** Small random changes: flip a bit, replace a byte, insert, delete, duplicate or splice chunks. Small changes keep most of the structure, so most candidates are still "almost valid".
- **An oracle.** Something that decides whether a run failed. A raw crash signal is one oracle. Sanitizers extend it to silent errors such as out-of-bounds writes that would otherwise go unnoticed.
- **Feedback (optional).** Coverage-guided fuzzers instrument the target and keep inputs that reach *new code*. This turns blind mutation into a guided search.
- **Reproducibility.** Every failure must be saved with its input so that it can be re-run, minimised, and analysed. A crash you cannot reproduce is not a finding.

### Blind vs coverage-guided fuzzing

| | Blind (dumb) | Coverage-guided |
| --- | --- | --- |
| Needs instrumentation | No | Yes |
| Learns from the target | No | Yes, keeps inputs that reach new code |
| Typical examples | A script like the one below | AFL++, libFuzzer, Honggfuzz |
| Best for | Learning, quick checks | Real targets |

### Why sanitizers belong in the loop

Without a sanitizer, the overflow in the example below often does not crash: a small write past a heap chunk lands in allocator slack. A fuzzer watching only for crashes would miss it. Building the target with AddressSanitizer turns that silent corruption into an immediate, labelled failure. This is why "fuzz a sanitizer build" is the standard advice.

## Step-by-step: a safe local lab

### Step 1: a target with a known flaw

The target reads a file in a toy record format: a 4-byte magic `REC1`, a length byte `N`, then `N` bytes of payload. It has a deliberate bug: it copies `N` bytes into a 16-byte buffer without checking that `N <= 16`. Save as `recparse.c`:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* Toy record format:
 *   bytes 0-3 : magic "REC1"
 *   byte  4   : payload length N
 *   bytes 5.. : N bytes of payload (a name)
 */
static int parse_record(const unsigned char *data, size_t size) {
    if (size < 5 || memcmp(data, "REC1", 4) != 0)
        return -1;                         /* not our format */

    size_t len = data[4];
    if (len > size - 5)
        return -1;                         /* length exceeds the input */

    char *name = malloc(16);               /* fixed-size buffer */
    if (!name) return -1;
    memcpy(name, data + 5, len);           /* BUG: len is never checked against 16 */
    name[len < 16 ? len : 15] = '\0';

    printf("record name: %s\n", name);
    free(name);
    return 0;
}

int main(int argc, char **argv) {
    if (argc != 2) {
        fprintf(stderr, "usage: %s <file>\n", argv[0]);
        return 2;
    }
    FILE *f = fopen(argv[1], "rb");
    if (!f) { perror("fopen"); return 2; }

    unsigned char buf[4096];
    size_t n = fread(buf, 1, sizeof buf, f);
    fclose(f);

    return parse_record(buf, n) == 0 ? 0 : 1;
}
```

The program checks that the declared length fits in the *input* but not in the *buffer*. That is a realistic pattern: validation that is almost right.

### Step 2: build it with sanitizers and try a valid input

```bash
gcc -g -O0 -Wall -Wextra -fsanitize=address,undefined -fno-omit-frame-pointer \
    -o recparse recparse.c
printf 'REC1\x05hello' > seed.bin
./recparse seed.bin
```

```text
record name: hello
```

The seed is valid: magic, length 5, five bytes of payload.

### Step 3: a minimal mutation fuzzer

The fuzzer below is deliberately small so that every part is visible. It mutates a seed, runs the target, and saves any input that produces a sanitizer report or a fatal signal. Save as `fuzz.py`:

```python
#!/usr/bin/env python3
"""Minimal mutation fuzzer for a file-reading target. Lab use only."""
import os, random, subprocess, sys

TARGET = "./recparse"
SEED_FILE = "seed.bin"
OUT_DIR = "crashes"
ITERATIONS = 15000

def mutate(data: bytes, rng: random.Random) -> bytes:
    buf = bytearray(data)
    for _ in range(rng.choice([1, 1, 2, 3])):
        op = rng.choice(["flip", "set", "insert", "delete", "append"])
        if op == "flip" and buf:
            buf[rng.randrange(len(buf))] ^= 1 << rng.randrange(8)
        elif op == "set" and buf:
            buf[rng.randrange(len(buf))] = rng.randrange(256)
        elif op == "insert":
            buf.insert(rng.randrange(len(buf) + 1), rng.randrange(256))
        elif op == "delete" and len(buf) > 1:
            del buf[rng.randrange(len(buf))]
        elif op == "append":
            buf.extend(rng.randrange(256) for _ in range(rng.randrange(1, 8)))
    return bytes(buf)

def run_target(path: str):
    try:
        p = subprocess.run([TARGET, path], capture_output=True, timeout=5)
    except subprocess.TimeoutExpired:
        return "timeout", b""
    crashed = p.returncode < 0 or b"AddressSanitizer" in p.stderr or b"runtime error" in p.stderr
    return ("crash" if crashed else "ok"), p.stderr

def main():
    rng = random.Random(1234)            # fixed seed: reproducible run
    os.makedirs(OUT_DIR, exist_ok=True)
    corpus = [open(SEED_FILE, "rb").read()]
    seen = set()
    for i in range(1, ITERATIONS + 1):
        candidate = mutate(rng.choice(corpus), rng)
        with open("current.bin", "wb") as f:
            f.write(candidate)
        status, stderr = run_target("current.bin")
        if status == "crash":
            lines = [l for l in stderr.decode(errors="replace").splitlines() if "ERROR:" in l or "runtime error" in l]
            key = lines[0].split("ERROR: ", 1)[-1].split(" on address")[0] if lines else "unknown"
            if key not in seen:
                seen.add(key)
                name = f"{OUT_DIR}/crash-{len(seen):03d}.bin"
                with open(name, "wb") as f:
                    f.write(candidate)
                print(f"[iter {i}] new crash class: {key}\n           saved {name} ({len(candidate)} bytes)")
        elif status == "ok" and len(corpus) < 200 and rng.random() < 0.05:
            corpus.append(candidate)
    print(f"done: {ITERATIONS} runs, {len(seen)} distinct crash class(es)")

if __name__ == "__main__":
    sys.exit(main())
```

How it maps onto the components above:

| Component | In the script |
| --- | --- |
| Seed | `seed.bin`, loaded into `corpus` |
| Mutator | `mutate()`: bit flip, byte set, insert, delete, append |
| Oracle | `run_target()`: negative return code, or `AddressSanitizer` / `runtime error` in `stderr` |
| Feedback | None. It only keeps some passing inputs to vary the starting point; it does **not** measure coverage |
| Reproducibility | Fixed random seed (`1234`) and every crashing input saved under `crashes/` |
| Deduplication | A crude key from the first error line, so the same bug class is not saved repeatedly |

### Step 4: run it

```bash
python3 fuzz.py
```

In a reference run with the fixed seed, output of this form appeared:

```text
[iter 11687] new crash class: AddressSanitizer: heap-buffer-overflow
           saved crashes/crash-001.bin (29 bytes)
done: 15000 runs, 1 distinct crash class(es)
```

Your iteration number may differ, since Python's random generator and the sanitizer runtime can differ between versions. The reason it takes thousands of runs is instructive: to trigger the bug, the mutation must raise the length byte above 16 *and* lengthen the file enough that the length check still passes. Blind mutation has to stumble onto both. A coverage-guided fuzzer solves this far faster, because it keeps each partial step that reaches new code.

### Step 5: look at the saved input and replay it

```bash
xxd crashes/crash-001.bin
./recparse crashes/crash-001.bin
```

The `xxd` dump begins with `REC1`, then a length byte larger than 16, then payload bytes. Replaying the file prints an AddressSanitizer report. The first lines identify the bug class, the access, and the size, along these lines (addresses vary):

```text
==NNNN==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x502000000020 ...
WRITE of size 21 at 0x502000000020 thread T0
    #1 ... in parse_record recparse.c:20
0x502000000020 is located 0 bytes after 16-byte region [0x502000000010,0x502000000020)
```

Because the input is saved, the failure replays identically every time. That property is what makes it analysable. The [next entry]({{< relref "post/from-crash-to-root-cause-a-practical-crash-analysis-workflow.md" >}}) works through this exact crash.

## From the toy to real tools

### libFuzzer (in-process, coverage-guided)

libFuzzer ships with LLVM/Clang. You write a *harness*: a function that receives bytes and calls the code under test. The toy parser can be wrapped like this (`harness.c`):

```c
#include <stddef.h>
#include <stdint.h>

#define main recparse_main      /* keep the original main() out of the way */
#include "recparse.c"

int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size) {
    parse_record(data, size);
    return 0;
}
```

Build and run it with Clang:

```bash
clang -g -O1 -fsanitize=fuzzer,address,undefined -o harness harness.c
mkdir -p corpus && cp seed.bin corpus/
./harness corpus/
```

libFuzzer runs inside one process, which avoids the cost of starting a program for each input and makes it much faster than the script above. It stops on the first failure and writes a `crash-<hash>` file. See [the libFuzzer documentation](https://llvm.org/docs/LibFuzzer.html).

### AFL++ (coverage-guided, file or stdin)

AFL++ instruments the target at compile time and drives it as a separate process:

```bash
AFL_USE_ASAN=1 afl-clang-fast -g -o recparse_afl recparse.c
mkdir -p in && cp seed.bin in/
afl-fuzz -i in -o out -- ./recparse_afl @@
```

The `@@` placeholder is replaced by the path of each generated file. Crashing inputs are saved under `out/default/crashes/`. See [the AFL++ repository](https://github.com/AFLplusplus/AFLplusplus) for installation and tuning.

Neither tool was run for this entry; the commands follow each project's documented usage and may need adjustments for your installed versions.

## Analysis: what makes a fuzzing campaign effective

- **Good seeds.** A small corpus of valid, varied inputs beats an empty one.
- **A fast target.** Executions per second matter. In-process harnesses and small inputs help.
- **A precise oracle.** Sanitizers convert silent corruption into failures. Add UBSan for undefined behaviour.
- **A harness at the right level.** Fuzz the function that parses untrusted data, not the whole application with its start-up costs.
- **Dictionaries.** Magic strings and keywords (such as `REC1`) can be supplied so that mutators do not need to rediscover them.
- **Triage.** Many crashes are duplicates of a few bugs. Deduplicate by stack trace, then minimise each input.

## Limitations

Fuzzing is a powerful tool with real limits, and it is worth being honest about them:

- **Absence of crashes is not absence of bugs.** A fuzzer proves nothing about code it never reached.
- **Magic values and checksums** can block progress. If an input needs a valid checksum, random mutation almost never produces one; the harness may need to bypass or recompute it.
- **Deep state.** Bugs that need a long, specific sequence of operations are hard to reach.
- **Only the oracle's definition of failure is found.** Logic errors, authorisation flaws, and information leaks do not crash, so a fuzzer will not report them unless the harness checks for them.
- **Resources.** Long campaigns need CPU time, and results improve with a good corpus and continued runs.
- **Flaky crashes.** Non-deterministic failures are difficult to reproduce and analyse; capture the input, environment, and sanitizer options.

## Common mistakes and misconceptions

- **Fuzzing a release build without sanitizers.** Many bugs will not fail visibly.
- **Starting with no seeds or with huge ones.** Both slow progress.
- **Treating every crash as a vulnerability.** Classification comes first; see the discussion of access type and control in [the crashes entry]({{< relref "post/what-happens-when-a-c-program-crashes.md" >}}).
- **Fuzzing systems you do not own.** Sending malformed input to a live service can crash it, corrupt data, or break the law.
- **Discarding the crash input.** Without the exact bytes, the finding cannot be reproduced.

## Security implications and responsible practice

Fuzzing finds vulnerabilities, so how the results are handled matters.

- **Fuzz only your own software, lab targets, or software you are explicitly authorised to test.** Open-source projects often welcome fuzzing, but check their security policy first.
- **Use an isolated environment.** A fuzzer runs buggy code millions of times, and with real targets that can mean unexpected file writes or resource exhaustion. See [the home lab entry]({{< relref "post/building-a-safe-home-lab.md" >}}).
- **Report responsibly.** If a campaign finds a bug in someone else's software, report it privately to the maintainers using their disclosure process, and allow time to fix it before publishing details. The [CERT Guide to Coordinated Vulnerability Disclosure](https://vuls.cert.org/confluence/display/CVD) is a useful reference.
- **Do not publish working exploits for unpatched bugs.** Minimised crashing inputs for fixed issues can be shared as regression tests, which is how projects such as [OSS-Fuzz](https://google.github.io/oss-fuzz/) keep fixed bugs fixed.

## Key takeaways

- Fuzzing automates the search for inputs that make a program fail, using seeds, mutations, an oracle, and a way to save and replay failures.
- Sanitizers are what let a fuzzer see silent memory errors; always fuzz a sanitizer build.
- A blind fuzzer can find simple bugs but needs many runs; coverage guidance (AFL++, libFuzzer) is far more efficient.
- Reproducibility is the core requirement: the saved input must replay the failure.
- Fuzzing has limits and ethical constraints: it cannot prove safety, and it must be pointed only at authorised targets.

## Related articles

- Previous: [Static vs dynamic analysis: two ways to understand a binary]({{< relref "post/static-vs-dynamic-analysis-two-ways-to-understand-a-binary.md" >}})
- Next: [From crash to root cause: a practical crash analysis workflow]({{< relref "post/from-crash-to-root-cause-a-practical-crash-analysis-workflow.md" >}})
- Related: [What happens when a C program crashes?]({{< relref "post/what-happens-when-a-c-program-crashes.md" >}})

## References and further reading

- [libFuzzer documentation (LLVM)](https://llvm.org/docs/LibFuzzer.html)
- [AFL++ project](https://github.com/AFLplusplus/AFLplusplus)
- [OSS-Fuzz documentation](https://google.github.io/oss-fuzz/)
- [AddressSanitizer documentation](https://clang.llvm.org/docs/AddressSanitizer.html)
- [Application Security Testing Handbook (Trail of Bits)](https://appsec.guide/), which includes fuzzing guidance
- B. P. Miller et al., ["An Empirical Study of the Reliability of UNIX Utilities"](https://pages.cs.wisc.edu/~bart/fuzz/), Communications of the ACM, 1990, and the project's later studies
