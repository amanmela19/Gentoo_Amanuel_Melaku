# Gentoo_Amanuel_Melaku

Gentoo Linux Installation on Oracle VM VirtualBox
A comprehensive guide and documentation for deploying Gentoo Linux (AMD64)
within a virtualized environment. This repository contains the installation workflow,
system configuration details, and technical insights into source-based Linux distributions.

📌 Project Overview
The goal of this project is to demonstrate the manual bootstrapping of a Gentoo Linux system. Unlike binary distributions, Gentoo requires compiling the system from source, providing deep insights into kernel configuration, dependency management, and hardware abstraction.
Key Features:
Source-Based Optimization: Tailored binaries using specific USE flags.
Virtualized Environment: Optimized for Oracle VM VirtualBox.
Kernel Management: Utilization of the Gentoo distribution kernel with specific virtualization drivers.
Filesystem: Implementation of the Ext4 journaling filesystem for reliability.


🛠 Installation Workflow

1. Environment Preparation
Create a New VM in VirtualBox (Type: Linux, Version: Gentoo 64-bit).
Enable EFI (optional) and PAE/NX.
Mount the gentoo-livegui-amd64.iso.

3. Disk Partitioning
Using fdisk or parted to establish the GPT structure:
/dev/sda1: Boot/EFI (512MB)
/dev/sda2: Swap (4GB)
/dev/sda3: Root (Remainder)

5. Stage 3 Tarball & Chroot
Download the latest Stage 3 OpenRC or Systemd tarball.
Mount filesystems and chroot into the new environment:
Bash
mount /dev/sda3 /mnt/gentoo
cp --dereference /etc/resolv.conf /mnt/gentoo/etc/
chroot /mnt/gentoo /bin/bash

6. System Configuration
Portage Synchronization: emerge-webrsync
Profile Selection: Setting a desktop profile for GUI support.
Kernel: Installing sys-kernel/gentoo-kernel-bin for initial stability.

⚠️ Known Issues & Troubleshooting
Issue: Network failure inside chroot.
Solution: Ensure /etc/resolv.conf is copied correctly from the Live environment before chrooting.
Issue: Long compilation times.
Solution: Optimize MAKEOPTS="-jX" in /etc/portage/make.conf where X is your core count + 1.

📜 License
This project is for educational purposes under the MIT License.

Author: [Amanuel Melaku]
Course: Operating Systems & System Programming



