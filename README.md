# CC373 Operating Systems Final Project: xv6

| | |
|---|---|
| **Course** | CC373: Operating Systems |
| **Program** | Computer and Communication Engineering |
| **Faculty** | Faculty of Engineering, Alexandria University |
| **Semester** | Fall 2026 |

## Team Members

| Name | ID |
|------|----|
| Adham Shaaban | 9322 |
| Galal Taman | 9453 |
| Mazen Elkashlan | 9445 |
| Mohamed Hassan | 9646 |

## Contents

- [Overview](#overview)
- [Project Parts](#project-parts)
- [Prerequisites](#prerequisites)
- [Setup on Windows](#setup-on-windows)
- [Setup on Linux](#setup-on-linux)
- [Get the Code](#get-the-code)
- [Build and Run](#build-and-run)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)

## Overview

xv6 is a small Unix-like operating system written for teaching. It runs on a
RISC-V computer simulated by QEMU. In this project we extend its kernel in two
areas: virtual memory (page tables) and, as a bonus, the file system.

Each part lives on its own branch and is built and tested separately. The
`main` branch holds only this README.

## Project Parts

| Part | Branch | Description |
|------|--------|-------------|
| **1. Page tables** | `pgtbl` | Work with process page tables |
| Task 1 | `pgtbl` | Inspect a process's memory mappings and their permissions |
| Task 2 | `pgtbl` | Share each process's PID through a read-only page, so `ugetpid()` can read it without a system call |
| Task 3 | `pgtbl` | Print the page-table tree with `vmprint()` |
| **2. Large files (bonus)** | `fs` | Raise the maximum file size from 268 to 65,803 blocks using doubly-indirect addressing |

## Prerequisites

| Tool | Used for |
|------|----------|
| Git | Getting the code and switching branches |
| Make | Building the project |
| GCC | Building the tool that creates the xv6 disk image |
| RISC-V GCC and binutils | Compiling xv6 |
| QEMU with RISC-V support, **7.2 or newer** | Running xv6 |
| Python 3 | Running the grading script |
| Perl and bc | Used by the build |
| gdb-multiarch (optional) | Debugging |

**Recommended system:** Ubuntu 24.04. The QEMU package in Ubuntu 22.04 is older
than 7.2, so it will not work.

## Setup on Windows

xv6 needs a Linux environment. The simplest one on Windows is WSL 2 (Windows
Subsystem for Linux), which needs Windows 11 or a recent version of Windows 10.

1. Open **PowerShell as administrator** and install Ubuntu:

   ```powershell
   wsl --install -d Ubuntu-24.04
   ```

2. Restart the computer if asked.
3. Open **Ubuntu 24.04** from the Start menu, then create a username and
   password.
4. In the Ubuntu window, follow [Setup on Linux](#setup-on-linux).

Keep the project inside the Linux home folder (`~`), not under `/mnt/c`. Builds
are faster there, and it avoids problems with Windows line endings.

**Alternative:** install Ubuntu 24.04 in a virtual machine such as VMware or
VirtualBox, then follow the Linux steps inside it.

## Setup on Linux

These commands are for Ubuntu and other Debian-based systems.

1. Install the tools:

   ```bash
   sudo apt update
   sudo apt install git build-essential python3 perl bc \
     gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu \
     qemu-system-misc gdb-multiarch
   ```

2. Check that QEMU is 7.2 or newer:

   ```bash
   qemu-system-riscv64 --version
   ```

   If the command is not found, your version of Ubuntu may keep it in a separate
   package:

   ```bash
   sudo apt install qemu-system-riscv
   ```

3. Check the RISC-V compiler:

   ```bash
   riscv64-linux-gnu-gcc --version
   ```

## Get the Code

The repository is private, so you need access to it and an SSH key added to your
GitHub account.

```bash
git clone git@github.com:mazenelkashlan99/OS-Final-Project-Fall-2026.git
cd OS-Final-Project-Fall-2026
```

## Build and Run

Choose a branch, then build and start xv6:

```bash
git switch pgtbl    # Part 1, or: git switch fs   for the bonus
make clean
make qemu
```

xv6 is ready when you see the `$` prompt.

**On newer Ubuntu versions** (seen on 26.04), xv6 may stop on a blank screen. Use
this command instead of `make qemu`:

```bash
make CC="riscv64-linux-gnu-gcc -march=rv64gc" qemu
```

**To exit xv6,** press `Ctrl+A`, release both keys, then press `X`.

Before switching branches, exit xv6, commit your work and run `make clean`.

## Testing

| Branch | Inside xv6 | In the Linux terminal |
|--------|------------|-----------------------|
| `pgtbl` | `pgtbltest`, then `usertests -q` | `make grade` |
| `fs` | `bigfile`, then `usertests -q` | `make grade` |

- `usertests -q` takes a few minutes and must end with `ALL TESTS PASSED`.
- It also prints many `unexpected scause` lines. These are normal: the tests
  access forbidden memory on purpose to check that the kernel stops them.
- Exit xv6 before running `make grade`.
- If you needed the longer build command above, use it for grading too:

  ```bash
  make CC="riscv64-linux-gnu-gcc -march=rv64gc" grade
  ```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Blank screen after `make qemu` | Exit, run `make clean`, then build with `CC="riscv64-linux-gnu-gcc -march=rv64gc"` |
| xv6 does not respond | In a second terminal, run `pkill -f qemu-system-riscv64` |
| `qemu-system-riscv64: not found` | Install `qemu-system-misc` or `qemu-system-riscv` |
| `Need qemu version >= 7.2` | Use Ubuntu 24.04 or newer |
| `Failed to get "write" lock` | xv6 is still running in another terminal. Close it first. |
| `No rule to make target 'qemu'` | You are on `main`. Switch to `pgtbl` or `fs`. |
| `dpkg was interrupted` | Run `sudo dpkg --configure -a`, then install again |

## Credits

- [xv6](https://github.com/mit-pdos/xv6-riscv) by Russ Cox, Frans Kaashoek and
  Robert Morris
- Labs adapted from [MIT 6.1810](https://pdos.csail.mit.edu/6.1810/)
- Course starter code: [Armaritto/xv6](https://github.com/Armaritto/xv6)