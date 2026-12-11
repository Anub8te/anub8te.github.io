+++
date = '2026-12-09T18:15:00+02:00'
draft = false
title = 'From crash to root cause: a practical crash analysis workflow'
description = 'A structured method for turning a crashing input into an understood root cause, a fix, a regression test, and a professional write-up, using a worked local example.'
cover = 'images/covers/crash-to-root-cause.svg'
categories = ['Notes']
tags = ['Crash Analysis', 'Root Cause', 'Triage', 'Methodology', 'Reporting']
+++

A crash is where an investigation starts, not where it ends. A saved crashing input says that *something* is wrong; it does not say what, why, how serious it is, or how to fix it. This entry lays out a repeatable workflow for getting from the first to the rest, applies it to the crash produced in [the fuzzing entry]({{< relref "post/introduction-to-fuzzing-finding-unexpected-program-behavior.md" >}}), and finishes with how to document the result so someone else can act on it.

> **Type of entry:** methodology with a worked local example. The target (`recparse`) is a toy program written for this series, and the analysis concerns a bug planted in it on purpose. Nothing here describes a vulnerability in real software. Addresses and process IDs in sample output differ on every run.

## Why this matters

Fuzzers produce crashes in bulk, and many are duplicates, so the bottleneck moves from *finding* to *understanding*. An analyst who stops at "it crashed in `memcpy`" has not found the bug; the crash site is where the damage was detected, a point made in [the earlier crash entry]({{< relref "post/what-happens-when-a-c-program-crashes.md" >}}). Root-cause analysis is the discipline that separates a symptom from a defect, and it is what makes a fix correct instead of cosmetic.

It draws on almost everything earlier in the series: [memory layout]({{< relref "post/understanding-memory-stack-heap-registers.md" >}}), [reading assembly]({{< relref "post/reading-assembly-from-c-to-machine-instructions.md" >}}), [GDB]({{< relref "post/gdb-for-beginners-debugging-your-first-binary.md" >}}), and [static and dynamic analysis]({{< relref "post/static-vs-dynamic-analysis-two-ways-to-understand-a-binary.md" >}}).

## Technical background

### Terms worth keeping apart

| Term | Meaning |
| --- | --- |
| **Symptom** | The observable failure: a signal, an abort, a sanitizer report |
| **Crash site** | The instruction or line where the failure was detected |
| **Root cause** | The defect that, if corrected, removes the failure: a missing check, a wrong assumption, a lifetime error |
| **Trigger** | The input or sequence that exercises the defect |
| **Impact** | What the defect permits: denial of service, data corruption, disclosure, or more |

For a simple bug the crash site and root cause are the same line. For corruption bugs they can be far apart in both code and time, and the work is to trace the bad value back to where it was created.

### The workflow at a glance

```text
 1. Preserve   ──► keep the input, binary, build flags, environment
 2. Reproduce  ──► get the same failure, every time
 3. Minimise   ──► shrink the input to what matters
 4. Observe    ──► sanitizer report, then debugger: registers, stack, memory
 5. Explain    ──► trace the bad state back to its origin: the root cause
 6. Classify   ──► access type, controllability, reachability, impact
 7. Fix + test ──► correct the cause, keep the input as a regression test
 8. Document   ──► write it up so another person can reproduce and verify
```

The steps are a loop in practice. A hypothesis at step 5 often sends you back to step 4 for another observation.

## The worked example

The crash comes from the toy parser in the fuzzing entry. The relevant function, with line numbers, is:

```c
10  static int parse_record(const unsigned char *data, size_t size) {
11      if (size < 5 || memcmp(data, "REC1", 4) != 0)
12          return -1;                         /* not our format */
13
14      size_t len = data[4];
15      if (len > size - 5)
16          return -1;                         /* length exceeds the input */
17
18      char *name = malloc(16);               /* fixed-size buffer */
19      if (!name) return -1;
20      memcpy(name, data + 5, len);           /* BUG: len is never checked against 16 */
21      name[len < 16 ? len : 15] = '\0';
22
23      printf("record name: %s\n", name);
24      free(name);
25      return 0;
26  }
```

The line numbers are for reference; the root cause is deliberately not stated here. The steps below arrive at it from the evidence, the way an analyst who had only the crash and the code would.

### Step 1: preserve

Before changing anything, record the environment. A crash report that cannot be re-created is hard to act on.

```bash
mkdir -p case-001 && cp crashes/crash-001.bin case-001/
cp recparse recparse.c case-001/
gcc --version | head -1 > case-001/ENVIRONMENT.txt
uname -srm >> case-001/ENVIRONMENT.txt
echo 'build: gcc -g -O0 -fsanitize=address,undefined -fno-omit-frame-pointer' >> case-001/ENVIRONMENT.txt
sha256sum case-001/crash-001.bin >> case-001/ENVIRONMENT.txt
```

The hash identifies the exact input in later notes.

### Step 2: reproduce

```bash
./recparse case-001/crash-001.bin; echo "exit status: $?"
```

The sanitizer report should appear, and the exit status should be non-zero, on every run. Run it several times. If it is *intermittent*, record the frequency and look for sources of non-determinism (uninitialised memory, threads, timing, ASLR) before going further. Disabling ASLR for a debugging session (`setarch -R ./recparse ...`) is a common way to rule out address-dependent behaviour.

### Step 3: minimise

Fuzzers produce inputs with a lot of irrelevant bytes. The saved input is 29 bytes; the cause may need far fewer. Minimise by hand or with a tool.

By hand, reasoning from the format (`REC1`, length byte, payload), try the smallest input that passes the validation and exceeds 16:

```bash
printf 'REC1\x11AAAAAAAAAAAAAAAAA' > case-001/min.bin    # length 17, 17 payload bytes
./recparse case-001/min.bin
```

The sanitizer still reports a heap buffer overflow, now from a 22-byte input. Test the boundary on the other side as well:

```bash
printf 'REC1\x10AAAAAAAAAAAAAAAA' > case-001/boundary16.bin    # length 16
./recparse case-001/boundary16.bin
```

```text
record name: AAAAAAAAAAAAAAA
```

Length 16 runs cleanly and length 17 fails. That is strong evidence: the buffer holds exactly 16 bytes, and the defect depends on the length field exceeding it. A boundary between pass and fail is one of the most useful pieces of evidence a minimisation can produce.

Dedicated tools automate this: AFL++ provides `afl-tmin`, and libFuzzer can minimise with `-minimize_crash=1`.

### Step 4: observe

#### The sanitizer report

```bash
./recparse case-001/min.bin 2>&1 | head -20
```

The key lines (addresses vary):

```text
==NNNN==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x502000000020 at pc ...
WRITE of size 17 at 0x502000000020 thread T0
    #0 ... in memcpy ...
    #1 ... in parse_record recparse.c:20
    #2 ... in main recparse.c:40
0x502000000020 is located 0 bytes after 16-byte region [0x502000000010,0x502000000020)
allocated by thread T0 here:
    #0 ... in malloc ...
    #1 ... in parse_record recparse.c:18
```

Read it as a set of facts:

- **Bug class:** heap buffer overflow.
- **Access type:** a **write**, not a read.
- **Size:** 17 bytes.
- **Location:** immediately after a 16-byte allocation made at `recparse.c:18`.
- **Where detected:** `memcpy`, called from `recparse.c:20`.

The write of 17 into a region of 16 and the origin of the allocation at line 18 already narrow the cause to the relationship between lines 14, 18, and 20.

#### The debugger

The sanitizer report is usually enough for a simple case, but confirming it in a debugger builds the skill for cases where there is no sanitizer. Use a build without ASan, so the debugger sees the program directly (it may still run without crashing, which is itself informative):

```bash
gcc -g -O0 -o recparse_dbg recparse.c
gdb -q --args ./recparse_dbg case-001/min.bin
```

```text
(gdb) break recparse.c:20
(gdb) run
(gdb) print len
(gdb) print size
(gdb) print/x data[4]
(gdb) info registers rdi rsi rdx
(gdb) x/24xb data
```

At the breakpoint before the `memcpy`, you should see `len` equal to 17 (`0x11`), matching `data[4]`. The registers show the `memcpy` arguments, in order: the destination (`rdi`, the 16-byte heap buffer), the source (`rsi`, `data + 5`), and the count (`rdx`, 17). The count exceeds the destination size, which was set one line earlier by a constant. This observation is independent of the sanitizer, and it agrees with it.

Useful commands when the crash is a genuine fault and not a sanitizer abort:

```text
(gdb) backtrace                # call chain at the fault
(gdb) frame 1                  # select the caller's frame
(gdb) info locals              # local variables in that frame
(gdb) x/8gx $rsp               # raw stack contents
(gdb) x/i $rip                 # the faulting instruction
(gdb) info proc mappings       # is the faulting address mapped at all?
```

### Step 5: explain (find the root cause)

Collect the evidence and state the explanation in one chain:

1. The input's fifth byte, `len`, is controlled by whoever supplies the file.
2. Line 15 validates `len` only against the *input size*, so a 17-byte payload in a 22-byte file passes.
3. Line 18 allocates a fixed 16 bytes, independent of `len`.
4. Line 20 copies `len` bytes into that 16-byte buffer.
5. Nothing relates `len` to the buffer size, so any `len` above 16 writes past the end of the allocation.

The **root cause** is a missing relationship check: the copy length is validated against the wrong bound. The `memcpy` is only the place where the missing check has an effect. This is the central distinction of the whole workflow. If one "fixed" this crash by catching the fault in `memcpy`, adding a bigger buffer for this one input, or wrapping the call in an error handler, the underlying fault would remain.

Test the explanation with a **prediction**: if the cause is exactly "`len > 16` with a long enough input", then `len` 17, 18, 100 should all fail, `len` 0 through 16 should all pass, and a `len` greater than the input size should be rejected early by line 15. These are easy to check:

```bash
for n in 0 1 15 16 17 40; do
  python3 -c "import sys; sys.stdout.buffer.write(b'REC1' + bytes([$n]) + b'A'*$n)" > t.bin
  printf 'len=%-3s -> ' "$n"; ./recparse t.bin >/dev/null 2>&1; echo "exit $?"
done
```

The expected pattern is exit status `0` for lengths 0, 1, 15, and 16 and non-zero for 17 and 40. A hypothesis that predicts the result of tests you have not yet run, and survives them, is much stronger than one that merely fits the first crash.

### Step 6: classify

State the facts that determine impact. For this toy:

| Question | Answer |
| --- | --- |
| Access type | Write (out-of-bounds) |
| Overflow size | Attacker-chosen, up to 255 bytes in a 16-byte buffer |
| Controlled data | The overflowing bytes come directly from the input |
| Reachability | Any code path that parses an untrusted record |
| Mitigations | ASan detects it in test builds; a production build with no sanitizer may not fail visibly |
| Reasonable severity statement | Memory corruption reachable from input: treat as a security-relevant bug |

For a real target, impact assessment also asks what lies after the buffer on the heap, which depends on the allocator and the program's state. That analysis should be done only within the scope of an authorised assessment, and it is not needed for the report to be useful: classifying the bug class, the controlled size and data, and the reachability is enough to prioritise a fix.

### Step 7: fix and add a regression test

The smallest correct fix ties the copy length to the buffer size, which also removes the cause for every input and not just this one:

```c
#define NAME_MAX_LEN 16

    size_t len = data[4];
    if (len > size - 5 || len >= NAME_MAX_LEN)
        return -1;                      /* length exceeds the input or the buffer */

    char *name = malloc(NAME_MAX_LEN);
```

Apply it to a copy named `recparse_fixed.c`. (Using `>=` reserves room for the terminating NUL and makes the later `name[len] = '\0'` safe. A cleaner design would size the allocation from the validated length.) Rebuild with sanitizers and replay the saved inputs:

```bash
gcc -g -O0 -fsanitize=address,undefined -o recparse_fixed recparse_fixed.c
for f in case-001/crash-001.bin case-001/min.bin case-001/boundary16.bin; do
  ./recparse_fixed "$f"; echo "$f -> exit $?"
done
```

The two over-long inputs should now be rejected cleanly with a non-zero exit status and *no* sanitizer report. Then **keep the minimised input as a regression test**, for instance in a `tests/regress/` directory that your test runner replays under a sanitizer build. A fix that is not backed by a test is easy to undo by accident.

Resist the urge to stop at the first fix that silences the report. Ask whether the same defect pattern exists elsewhere: search for other uses of a length field in a `memcpy`, other fixed buffers filled from input, and other places that validate against the wrong bound.

### Step 8: document

Write the result so that a reader who was not there can reproduce and verify it. A template:

```markdown
# Crash analysis: recparse heap buffer overflow in parse_record

## Summary
One or two sentences: what fails, under what input, and the bug class.

## Environment
- Source revision / file hash
- Compiler and flags (include sanitizer options)
- OS and kernel
- Tool versions (gdb, AFL++, etc.)

## Reproduction
1. Build command
2. Input file (attached; SHA-256 included)
3. Run command
4. Expected vs observed result

## Evidence
- Sanitizer report (trimmed to the key lines)
- Debugger observations (values of len, size, and the memcpy arguments)
- Minimised input and the pass/fail boundary (len 16 passes, 17 fails)

## Root cause
The defect and why it occurs, in terms of specific lines and the missing
check. Distinguish the root cause from the crash site.

## Impact
Access type, attacker control, reachability, and mitigations present.
State what is known and what was not assessed.

## Fix
The change made or proposed, and the regression test added.

## Timeline and disclosure
Dates, who was told, and the agreed disclosure date (for third-party software).
```

Writing guidelines that make such a report credible:

- **Separate observation from inference.** "The sanitizer reports a 17-byte write after a 16-byte region" is an observation. "The length is never checked against the buffer" is an inference, supported by the observation.
- **Be exact about scope.** Say which build, which flags, which input. Claim no more than was tested.
- **Do not overstate impact.** Describe what was demonstrated, not what might be possible.
- **Attach the evidence.** The input file and the commands let the reader verify the claim in minutes.
- **Keep it neutral and factual.** The tone of a good report is that of a lab notebook.

## Common mistakes and misconceptions

- **Fixing the crash site.** Adding a check next to the crash may hide the symptom while leaving the cause.
- **Skipping minimisation.** A 29-byte input hides which bytes matter; a 22-byte one and a pass/fail boundary reveal the cause quickly.
- **Debugging only an optimised build.** Use `-O0 -g` for understanding, then confirm on the production configuration.
- **Trusting one tool.** Cross-check the sanitizer against the debugger and against a prediction test.
- **Declaring a root cause without a falsifiable test.** If the explanation predicts nothing, it is not yet an explanation.
- **Forgetting duplicates.** Several crashing inputs may share one root cause; deduplicate by stack trace and cause, not by file.
- **Treating "no sanitizer report" as "fixed".** Rerun the full corpus and the regression inputs.

## Security implications

The same analysis that guides a defender's fix tells an attacker what a bug permits, which is why disclosure handling matters. Keep crash material private until a fix exists, share the minimum necessary with maintainers, and follow the project's disclosure process; the [CERT Guide to Coordinated Vulnerability Disclosure](https://vuls.cert.org/confluence/display/CVD) is a good baseline. Classify findings with a common vocabulary such as [CWE-787](https://cwe.mitre.org/data/definitions/787.html) (out-of-bounds write), which helps maintainers and downstream users understand the issue quickly. For the work in this series, keep to your own code, lab targets, and authorised assessments.

## Key takeaways

- A crash site is where a failure was *detected*; the root cause is the defect that makes it possible. They can be far apart.
- Follow the loop: preserve, reproduce, minimise, observe, explain, classify, fix, document.
- A pass/fail boundary from minimisation is some of the strongest evidence you can collect.
- Test your explanation with predictions you have not yet checked.
- Fix the cause, add the minimised input as a regression test, and search for the same pattern elsewhere.
- Write the report as a reproducible lab notebook: environment, steps, evidence, cause, impact, fix.

## Related articles

- Previous: [Introduction to fuzzing: finding unexpected program behavior]({{< relref "post/introduction-to-fuzzing-finding-unexpected-program-behavior.md" >}})
- Related: [What happens when a C program crashes?]({{< relref "post/what-happens-when-a-c-program-crashes.md" >}})
- Related: [GDB for beginners: debugging your first binary]({{< relref "post/gdb-for-beginners-debugging-your-first-binary.md" >}})
- Start of the series: [Why exploit development?]({{< relref "post/why-exploit-development.md" >}})

## References and further reading

- [AddressSanitizer documentation](https://clang.llvm.org/docs/AddressSanitizer.html)
- [GDB documentation](https://sourceware.org/gdb/current/onlinedocs/gdb.html)
- [AFL++ project](https://github.com/AFLplusplus/AFLplusplus), including `afl-tmin`
- [libFuzzer documentation](https://llvm.org/docs/LibFuzzer.html), including crash minimisation
- [CWE-787: Out-of-bounds Write](https://cwe.mitre.org/data/definitions/787.html) and [CWE-122: Heap-based Buffer Overflow](https://cwe.mitre.org/data/definitions/122.html)
- [CERT Guide to Coordinated Vulnerability Disclosure](https://vuls.cert.org/confluence/display/CVD)
- [Application Security Testing Handbook (Trail of Bits)](https://appsec.guide/)
