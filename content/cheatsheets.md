---
title: Cheatsheets
layout: cheatsheet
description: The commands I reach for constantly, on one page. Every block has a copy button.
---

Use these only on machines you own or have written permission to test.

## Linux shell

### Moving around

| Command | What it does |
| --- | --- |
| `pwd` | Print the current directory |
| `ls -la` | List everything, including hidden files, with permissions |
| `cd -` | Jump back to the previous directory |
| `tree -L 2` | Show the folder structure two levels deep |

### Files and text

| Command | What it does |
| --- | --- |
| `cat file` / `less file` | Print a file / page through it (`q` to quit) |
| `head -n 20 file` / `tail -f log` | First 20 lines / follow a log live |
| `grep -rn "text" .` | Search recursively, with line numbers |
| `find / -name "*.conf" 2>/dev/null` | Find files by name, hiding permission errors |
| `cp -r src dst` / `mv a b` / `rm -r dir` | Copy, move, delete |
| `file binary` | Identify what a file actually is |
| `strings binary \| less` | Pull readable text out of a binary |

### Permissions and users

| Command | What it does |
| --- | --- |
| `chmod +x script.sh` | Make a file executable |
| `chmod 600 key` | Owner can read and write, nobody else |
| `chown user:group file` | Change the owner |
| `sudo -l` | List what you may run as root |
| `id` / `whoami` | Who you are and which groups you're in |

### Processes and system

| Command | What it does |
| --- | --- |
| `ps aux \| grep name` | Find a running process |
| `top` / `htop` | Live process view |
| `kill PID` / `kill -9 PID` | Ask a process to stop / force it |
| `uname -a` | Kernel and architecture |
| `df -h` / `free -h` | Disk space / memory |

### Networking

| Command | What it does |
| --- | --- |
| `ip a` | Interfaces and IP addresses |
| `ip r` | Routing table and default gateway |
| `ss -tulpn` | Listening ports and the process behind each |
| `ping -c 4 host` | Is it reachable? |
| `curl -I https://site` | Fetch only the response headers |

### Packages (Debian, Kali, Ubuntu)

```bash
sudo apt update && sudo apt full-upgrade -y
apt search name
sudo apt install name
sudo apt remove name && sudo apt autoremove
```

## Wireshark display filters

Type these in the filter bar at the top. The bar turns green when the filter is valid.

| Filter | Shows |
| --- | --- |
| `ip.addr == 10.0.0.5` | Traffic to or from one host |
| `ip.src == 10.0.0.5` | Traffic from one host only |
| `tcp.port == 443` | One TCP port, either direction |
| `udp.port == 53` | One UDP port |
| `dns` | DNS queries and answers |
| `http.request` | HTTP requests only |
| `http.request.method == "POST"` | Form submissions and API writes |
| `tls.handshake.type == 1` | TLS Client Hello, useful to see server names |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | New connection attempts (port scans stand out here) |
| `tcp.analysis.retransmission` | Packets that had to be resent |
| `frame contains "password"` | Any packet with that text in it |
| `!(arp or dns)` | Hide the background noise |

Combine with `&&` (and), `||` (or), and `!` (not). Right-click any field in a packet and choose **Apply as Filter** to build one without typing.

## GDB

Start with Intel syntax, which matches most write-ups:

```bash
gdb -q ./program
(gdb) set disassembly-flavor intel
```

### Running and stopping

| Command | What it does |
| --- | --- |
| `run` / `r` | Start the program (`r arg1 arg2` passes arguments) |
| `r < input.txt` | Feed a file to stdin |
| `break main` / `b *0x401136` | Break at a function / at an exact address |
| `info breakpoints` / `delete 1` | List / remove breakpoints |
| `continue` / `c` | Run until the next breakpoint |
| `ni` / `si` | Next instruction, stepping over / into calls |
| `finish` | Run until the current function returns |

### Looking around

| Command | What it does |
| --- | --- |
| `disassemble main` | Show a function's instructions |
| `info registers` / `i r rip` | All registers / one register |
| `x/20gx $rsp` | 20 8-byte words from the stack pointer, in hex |
| `x/s 0x402004` | Read a string at an address |
| `x/5i $rip` | The next 5 instructions |
| `bt` | Backtrace: who called whom |
| `info frame` | Saved return address and frame details |
| `info proc mappings` | Memory map: binary, heap, libraries, stack |
| `p/x $rsp` | Print a value in hex |

Add-ons like **GEF** or **pwndbg** show registers, stack, and code on every step, which makes exploit work much faster.
