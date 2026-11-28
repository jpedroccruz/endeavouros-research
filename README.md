# EndeavourOS Research

Final work of the Operating Systems subject at college.

Installation and analysis of the EndeavourOS operating system — an Arch Linux–based distribution — performed as part of the Operating Systems course at Instituto Federal do Espírito Santo (IFES), Bachelor of Information Systems.

## About this project

This repository contains a research paper (in Portuguese) that documents the installation of EndeavourOS in a virtual machine and analyzes its main operating-system mechanisms, relating them to the theoretical concepts of the course:

- History, creators, and installed version (EndeavourOS, rolling release, ISO "Titan")
- Installation process with the Calamares graphical installer
- Native filesystems and data structures (ext4: inodes, extents, HTrees; Btrfs: B-trees)
- Multiprogramming and process scheduling (CFS, EEVDF since kernel 6.6)
- Synchronization and threads support (sleeping locks, local locks, spinning locks)
- Main memory and virtual memory management (paging, MMU, OOM Killer, page cache)
- Input/output device management (/dev, udev, I/O scheduling)
- User interface (desktop environments: KDE Plasma, GNOME, Xfce4, and others)

## Test environment

The system was installed and analyzed in a VirtualBox virtual machine with:

- **Memory:** 8 GB RAM
- **CPUs:** 4 cores
- **Disk:** 30 GB
- **Bootloader:** GRUB
- **Filesystem:** ext4
- **Swap:** file-based swap
- **Desktop environment:** GNOME (online installation)

## Repository contents

| File                        | Description                                |
| --------------------------- | ------------------------------------------ |
| `ENDEAVOUR OS RESEARCH.pdf` | Full research paper (Portuguese + English) |
| `initial_research.md`       | Preliminary research notes                 |
| `README.md`                 | This file                                  |
| `instructions.pdf`          | Instructions for the work                  |

## Author

João Pedro Chaves Cruz — IFES, Bacharelado em Sistemas de Informação, 2026.

## References

The work is based on the official EndeavourOS documentation, Linux kernel documentation, and standard operating-systems references (Tanenbaum & Bos; Cormen et al.). See the references section of the paper for full details.
