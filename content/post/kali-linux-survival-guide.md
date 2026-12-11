+++
date = '2026-12-09T14:00:00+02:00'
draft = false
title = 'Kali Linux survival guide: setup, commands, root, and fixing the usual problems'
description = 'A practical guide to using Kali Linux: first steps, essential commands, enabling the root account, and fixes for the most common errors.'
cover = "images/kali-linux-survival.webp"
categories = ['Notes']
<<<<<<< HEAD
=======
series = ['Security from A to Z']
series_order = 2
>>>>>>> 0bf2e35 (Initial commit)
tags = ['Kali', 'Linux', 'Guide']
+++

Most Kali problems come from a handful of causes: outdated packages, a broken repository key, a VM that is missing guest tools, or a missing driver. This guide covers how to use Kali day to day, the commands you will use constantly, how to enable the root account, and how to fix the errors people hit most.

> Only test systems you own or have written permission to test. Kali is a toolbox, not a license.

## 1. First things to do after installing

Update everything before you install anything else:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```

Use `full-upgrade`, not just `upgrade`. Kali is a rolling release, and `upgrade` can leave packages "kept back" when dependencies change.

Useful extras:

```bash
# Install the full tool collection (large download)
sudo apt install -y kali-linux-large

# Or install tools by category
sudo apt install -y kali-tools-top10
sudo apt install -y kali-tools-web
sudo apt install -y kali-tools-wireless

# See which categories exist
apt search kali-tools-
```

If you run Kali in a VM, take a **snapshot** right after a clean install and update. It is the fastest way to recover from a mistake.

## 2. Essential commands

### Navigation and files

```bash
pwd                      # where am I
ls -la                   # list everything, with permissions
cd /path/to/dir          # change directory
cd ~                     # go home
cp -r src dst            # copy (recursive)
mv old new               # move or rename
rm file                  # delete a file
rm -r dir                # delete a directory (be careful)
mkdir -p a/b/c           # create nested directories
cat file                 # print a file
less file                # scroll through a file (q to quit)
head -n 20 file          # first 20 lines
tail -f file             # follow a log live
find / -name "*.conf" 2>/dev/null
grep -rn "password" .    # search text recursively
```

### Permissions

```bash
chmod +x script.sh       # make executable
chmod 600 id_rsa         # owner read/write only
chown user:group file    # change owner
```

### Processes and system

```bash
ps aux | grep name       # find a process
top                      # live process view (htop is nicer)
kill PID                 # stop a process
kill -9 PID              # force stop
df -h                    # disk space
free -h                  # memory
uname -a                 # kernel info
```

### Network

```bash
ip a                     # interfaces and IP addresses
ip route                 # routing table
ping -c 4 1.1.1.1        # test connectivity
ss -tulpn                # listening ports
nmcli device status      # NetworkManager devices
nmcli device wifi list   # nearby Wi-Fi networks
```

### Packages

```bash
sudo apt update
sudo apt install package
sudo apt remove package
sudo apt autoremove
sudo apt clean
apt search keyword
apt show package
dpkg -l | grep package   # is it installed?
```

### Services

```bash
sudo systemctl status ssh
sudo systemctl start ssh
sudo systemctl enable --now ssh   # start now and at every boot
sudo systemctl restart NetworkManager
```

### Handy shortcuts

- `Ctrl+C` stops the current command, `Ctrl+L` clears the screen.
- `Tab` autocompletes, and the up arrow brings back previous commands.
- `sudo !!` re-runs the previous command with sudo.
- `man command` or `command --help` shows how a tool works.

## 3. The root account

Since Kali 2020.1, the default is a regular user with `sudo` rights, and **root has no password set**. That is why you cannot log in as root straight after installing. This is deliberate, and most tools work fine through `sudo`.

### Option A: log in as root from the login screen (the full steps)

Install the login package, set a root password, then log in as root:

```bash
sudo apt update
sudo apt -y install kali-root-login
sudo passwd root
```

Log out, then log in with username `root` and the password you just set.

The `kali-root-login` package changes the login configuration so GNOME and KDE allow the root account. It is not needed on other desktop environments such as XFCE. Setting the password is required either way, because root has no password by default.

### Option B: just become root in a terminal

```bash
sudo -i
```

This gives you a root shell without enabling the account at all, which is the safest choice for everyday work.

### Option C: set a root password only

```bash
sudo passwd root
```

After this, `su -` works and root can log in on a text console.

### Option D: root over SSH

Set a root password first, then edit the SSH config:

```bash
sudo nano /etc/ssh/sshd_config
# change or add:
PermitRootLogin yes

sudo systemctl restart ssh
```

Only do this on a network you trust, and use a strong password. SSH key authentication is safer than password login for root.

### Turning it back off

```bash
sudo passwd -l root
```

This locks the root password again.

### Why not stay in root all the time?

One typo as root can wreck the system, and any browser or tool you run as root has full control of the machine. Use `sudo` for the specific commands that need it. For example, Nmap's SYN scan (`-sS`) needs root, so run `sudo nmap -sS target`.

## 4. The most common problems and their fixes

### `apt update` fails with NO_PUBKEY or EXPKEYSIG

Typical message:

```text
The following signatures couldn't be verified because the public key is not available: NO_PUBKEY ED65462EC8D5E4C5
```

Kali rotates its repository signing key every few years. If your keyring package is old, apt stops trusting the repository. Fetch the current keyring from the official archive:

```bash
sudo wget https://archive.kali.org/archive-keyring.gpg -O /usr/share/keyrings/kali-archive-keyring.gpg
sudo apt update
```

To prevent this, keep the system updated regularly so `kali-archive-keyring` stays current.

### "Packages have been kept back"

```bash
sudo apt update
sudo apt full-upgrade -y
```

### "Could not get lock /var/lib/dpkg/lock-frontend"

Another package manager (or a background update) is still running. Wait a few minutes first. Check what holds it:

```bash
ps aux | grep -E "apt|dpkg"
```

Only if nothing is actually running, remove the stale lock files and repair:

```bash
sudo rm /var/lib/dpkg/lock-frontend /var/lib/dpkg/lock
sudo dpkg --configure -a
```

### Broken or half-installed packages

```bash
sudo apt --fix-broken install
sudo dpkg --configure -a
sudo apt update && sudo apt full-upgrade
```

### pip says "externally-managed-environment"

Kali protects the system Python. Do not force it with `--break-system-packages`. Use one of these instead:

```bash
# for command-line Python tools
sudo apt install -y pipx
pipx ensurepath
pipx install tool-name

# for project dependencies
python3 -m venv venv
source venv/bin/activate
pip install package
```

### No internet or DNS errors ("Temporary failure in name resolution")

```bash
ip a                              # do you have an IP?
ping -c 2 1.1.1.1                 # internet reachable?
ping -c 2 google.com              # DNS working?
sudo systemctl restart NetworkManager
```

If the IP ping works but names do not resolve, DNS is the problem. Check your VM network mode (NAT or Bridged), or set a DNS server in your connection settings.

### Wi-Fi adapter not showing up

```bash
lsusb                  # is the USB adapter detected?
iw dev                 # does Linux see a wireless interface?
sudo dmesg | tail -30  # driver messages
```

A VM cannot use your laptop's built-in Wi-Fi card directly. You need an external USB adapter, passed through to the VM. For monitor mode and injection, choose an adapter whose chipset is known to work on Linux, and check the chipset before you buy.

### VM: screen will not resize, clipboard does not work

```bash
# VMware
sudo apt install -y open-vm-tools-desktop fuse3
sudo reboot

# VirtualBox
sudo apt install -y virtualbox-guest-x11
sudo reboot
```

### Black screen or login loop after an update

1. Press `Ctrl+Alt+F3` to reach a text console and log in.
2. Check disk space: `df -h`. A full disk is a very common cause.
3. Free space: `sudo apt autoremove -y && sudo apt clean`
4. Fix ownership of your home directory: `sudo chown -R $USER:$USER ~`
5. Finish any interrupted update: `sudo apt update && sudo apt full-upgrade`, then `sudo reboot`.

### Command not found

```bash
which toolname
apt search toolname
sudo apt install toolname
```

Some tools install into a different path or a pipx environment. Run `pipx ensurepath` and open a new terminal.

### Metasploit database is not connected

```bash
sudo msfdb init
msfconsole
# then inside msfconsole:
db_status
```

### SSH connection refused

```bash
sudo systemctl enable --now ssh
sudo ss -tulpn | grep :22
```

### Wrong keyboard layout or wrong time

```bash
sudo dpkg-reconfigure keyboard-configuration
timedatectl
sudo timedatectl set-timezone Africa/Cairo
```

Replace the timezone with yours. A wrong clock also breaks HTTPS and apt signature checks, so fix it early.

### Forgot your password (on your own machine)

1. At the GRUB menu, press `e` on the Kali entry.
2. On the line starting with `linux`, add `rw init=/bin/bash` at the end.
3. Press `Ctrl+X` to boot.
4. Run `passwd your-username`, then `exec /sbin/init`.

This only works with physical or console access and without disk encryption, which is exactly why disk encryption is worth using.

## 5. Habits that prevent most problems

- Run `sudo apt update && sudo apt full-upgrade` regularly, not once a year.
- Snapshot your VM before big changes.
- Do not mix random repositories into `sources.list`. Kali supports `kali-rolling` and that is all you need.
- Read the error message. The last few lines usually name the exact cause.
- When something fails, search the exact error text plus "Kali".
- The official documentation at kali.org/docs is accurate and kept current.

## Closing

Kali feels hostile at first mostly because every error looks like a wall of text. It stops being scary once you know that nearly all of it reduces to: update the system, check the network, check the disk, and read the last lines of the error.

*Question every assumption, including this guide's. If a command here fails on your version, tell me.*
