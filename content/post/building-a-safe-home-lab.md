+++
date = '2026-12-09T16:00:00+02:00'
draft = false
title = 'Building a safe home lab: VMs, snapshots, and isolated networking'
description = 'How to set up a security lab you can break on purpose without risking your real machine or network.'
<<<<<<< HEAD
categories = ['Notes']
=======
cover = "images/home-lab-isolation.webp"
categories = ['Notes']
series = ['Security from A to Z']
series_order = 3
>>>>>>> 0bf2e35 (Initial commit)
tags = ['Lab', 'Virtualization', 'Setup']
+++

Everything later in this logbook involves running vulnerable software on purpose: buggy C programs, old operating systems, intentionally broken web apps. That is only safe if the lab is built so a mistake cannot reach my real files or my home network. This post is the setup I'm building the rest of the series on.

## The goals

1. **Isolation.** Vulnerable machines must not be reachable from the internet or from other devices on my home network.
2. **Reversibility.** If I break something, I roll back in seconds, not hours.
3. **Reproducibility.** I can rebuild the whole lab from a list of steps.

## What you need

- A computer with at least **16 GB of RAM** (8 GB works for two small VMs, but it gets tight) and 100 GB of free disk.
- CPU virtualization enabled in BIOS/UEFI (called VT-x, AMD-V, or SVM).
- A hypervisor. Pick one:
  - **VirtualBox**: free and open source, works on Windows, Linux, and Intel Macs.
  - **VMware Workstation or Fusion**: free for personal use at the time of writing, but check the current license terms.
  - **UTM** (Apple Silicon Macs) or **QEMU/KVM** (Linux).

Note for Apple Silicon: ARM VMs run ARM guests. Many exploit-development exercises assume x86-64, so check what architecture your target needs before you choose.

## The layout

```text
                  Internet
                     |
                   [NAT]            <- Kali only, for updates
                     |
     +------------[ Kali ]-----------+
                     |
              (lab network)          <- isolated, no internet
              /              \
     [ Linux target ]    [ Windows target ]
```

Kali gets **two network adapters**:

- **Adapter 1: NAT.** Gives Kali internet access for updates and downloads.
- **Adapter 2: Host-only or Internal network.** This is the private lab network.

The target machines get **only the lab adapter**. They have no route to the internet, and nothing outside the lab can reach them.

## Network modes, in plain words

| Mode | VM can reach internet | LAN can reach VM | Use for |
|---|---|---|---|
| NAT | yes | no | Kali updates |
| Host-only | no | only your host | lab network (easy) |
| Internal | no | no, not even the host | strictest lab network |
| Bridged | yes | **yes** | avoid for anything vulnerable |

The rule I'm following: **never put a deliberately vulnerable machine on a Bridged adapter.** Bridged puts it on your home network as a normal device.

## Step by step

### 1. Install Kali

Download the VM image or installer from the official Kali site and verify the checksum. Install it, then update:

```bash
sudo apt update
sudo apt full-upgrade -y
```

Install guest tools so the screen resizes and the clipboard works:

```bash
# VirtualBox
sudo apt install -y virtualbox-guest-x11
# VMware
sudo apt install -y open-vm-tools-desktop fuse3
sudo reboot
```

### 2. Add the lab network

In the hypervisor settings for Kali, enable a second adapter set to Host-only or Internal Network (name it `lab`). Use the same network for every target.

On an internal network there may be no DHCP server, so give each machine a static IP. On Kali:

```bash
nmcli connection show
sudo nmcli connection modify "Wired connection 2" \
  ipv4.addresses 10.10.10.10/24 ipv4.method manual
sudo nmcli connection up "Wired connection 2"
ip a
```

Use the connection name that `nmcli connection show` prints on your machine. Give targets other addresses in the same range, like `10.10.10.20` and `10.10.10.30`.

### 3. Add targets

Start with targets that are designed to be attacked:

- **A Linux VM** for binary exploitation practice, such as a plain Debian or Ubuntu install where I compile my own vulnerable C programs.
- **A Windows evaluation VM.** Microsoft publishes time-limited evaluation versions of Windows for testing. Use the official source only.
- **Intentionally vulnerable practice systems** from known projects, such as Metasploitable or VulnHub machines. Download them from the project's own site.
- **OWASP Juice Shop** for web practice. Running it in Docker keeps it contained:

```bash
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

The `127.0.0.1:` part matters: it binds the app to localhost only, so it is not exposed to other machines. Then open `http://127.0.0.1:3000` in Kali's browser.

### 4. Lock down the targets

For every vulnerable VM:

- Remove shared folders and clipboard sharing.
- Disable drag and drop.
- Attach it to the lab network only.
- Never store real accounts, passwords, or personal files on it.

### 5. Verify the isolation

This is the step most people skip. Prove it, don't assume it.

From Kali:

```bash
ping -c 2 10.10.10.20       # target reachable: should work
ping -c 2 1.1.1.1           # internet via NAT: should work
```

From a target machine:

```bash
ping -c 2 1.1.1.1           # should FAIL
ping -c 2 192.168.1.1       # your home router: should FAIL
```

If the target can reach the internet or your router, stop and fix the network settings before doing anything else.

### 6. Snapshot everything

Once each VM is installed, updated, and verified, take a snapshot named `clean-baseline`. Before each experiment, take another named after the task. When something breaks, roll back.

Naming I'm using:

```text
clean-baseline
before-stack-overflow
before-fuzzing-run
```

## Keep the host safe too

- Keep the hypervisor and the host OS updated. VM escapes are rare, but they are fixed by updates.
- Do not run lab VMs while connected to a work or school network.
- Pause or shut down vulnerable VMs when you are not using them.
- Never run unknown malware samples in this lab until I've written the separate post on building a proper malware-analysis setup. That needs stricter isolation than this.

## The checklist

- [ ] Virtualization enabled, hypervisor installed
- [ ] Kali installed, updated, guest tools working
- [ ] Kali has NAT plus a lab adapter
- [ ] Targets are on the lab network only
- [ ] Isolation verified with ping tests
- [ ] `clean-baseline` snapshot on every VM

## The mistake to avoid

The easy path is to leave everything on one network and "deal with security later." That is exactly how a practice target ends up exposed to a home network. The ping tests in step 5 are a thirty-second habit that prevents it.

## Next

Post 4 covers the Linux command line for security work: the commands that make everything else in this series faster.

*Curiosity has no end. Neither does the cleanup.*
