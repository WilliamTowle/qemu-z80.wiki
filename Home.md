# qemu-z80


## Overview

This repository forks https://repo.or.cz/w/qemu/z80.git and contains reimplementations of its Z80 CPU support against newer versions of QEmu. Support is present for both qemu-z80 (usermode) and qemu-system-z80 (system emulation) builds.


### Usermode builds

In usermode builds, it is possible to run simple binaries that end in a 'ret' instruction. These will be loaded at the start of RAM. The terminating 'ret' prompts QEmu to dump the CPU state and exit, permitting a simple program that exercises the CPU instructions to be run for testing purposes.


### System Emulation builds

The system emulation builds have two key machines available:
- Zaphod 1, a machine with simple I/O based on Phil Brown's Amiga emulator as documented at http://cd.textfiles.com/amigama/amigama199703/Kolekcje/Ghost/SymulatorEprom/Z80/Z80Intro
- Zaphod 2, an RC2014-like machine capable of running the basic56.rom image at https://github.com/BleuLlama/z80-machine/tree/master/prg/ROMs


### Companion Tools

Reference materials for building Zaphod kernels (for qemu-system-z80) and "BBLBRX" programs (for qemu-z80) is available at https://github.com/WilliamTowle/qemu-z80-sidekick-toolkit.

Further explanatory detail is available in articles at https://dunedlin.wordpress.com/:

* [Retrocomputing With QEmu (1/3)](https://dunedlin.wordpress.com/2019/01/26/retrocomputing-with-qemu/) [Introduction]
* [Retrocomputing with QEmu (2/3): Adding Hardware Support](https://dunedlin.wordpress.com/2019/02/23/retrocomputing-with-qemu-adding-hardware-support/)
* [Retrocomputing with QEmu (3/3): Emulating Real Hardware](https://dunedlin.wordpress.com/articles/dunedlin.wordpress.com/2019/03/23/retrocomputing-with-qemu-emulating-real-hardware/)
* [Updating the qemu-z80 CPU: Introducing QOM](https://dunedlin.wordpress.com/2022/04/02/updating-the-qemu-z80-cpu-introducing-qom/)
* [Updating qemu-z80: Devices and QOM](https://dunedlin.wordpress.com/2022/07/06/updating-qemu-z80-devices-and-qom/)
* [qemu-z80: Revisiting the z80-softmmu Devices](https://dunedlin.wordpress.com/2023/09/04/qemu-z80-revisiting-the-z80-softmmu-devices/)
* [qemu-z80: Adding Command Line Configuration](https://dunedlin.wordpress.com/2023/10/04/qemu-z80-adding-command-line-configuration/)


## General Information

Installation of SDL is recommended so that interaction via VNC can be avoided.

In the later branches, the principal means of I/O for the Zaphod machines is via one or more serial consoles. This means the primary window is the QEmu monitor and use of window switching (CTRL-ALT-&lt;num&gt;) is required.



# Upstream Version and Other Forks

The qemu-z80 repository at https://repo.or.cz/w/qemu/z80.git but this became unavailable the UK as a result of the UK Online Safety Act 2023.

Extant forks including David Given's (at https://github.com/davidgiven/qemu-z80/) also have the original changes, and in some cases (https://github.com/legumbre/qemu-z80/ [Leonardo Etcheverry], https://github.com/b-s-a/qemu-z80/ [Sergey Belyashov]) have additional fixes.