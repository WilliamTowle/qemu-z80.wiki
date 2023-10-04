qemu-z80

This repository forks https://repo.or.cz/w/qemu/z80.git and contains reimplementations of its Z80 CPU support against newer versions of QEmu. Support is present for both qemu-z80 (usermode) and qemu-system-z80 (system emulation) builds.

In usermode builds, it is possible to run simple binaries that end in a 'ret' instruction. These will be loaded at the start of RAM. The terminating 'ret' prompts QEmu to dump the CPU state and exit, permitting a simple program that exercises the CPU instructions to be run for testing purposes.

The system emulation builds have two key machines available:
- Zaphod 1, a machine with simple I/O based on Phil Brown's Amiga emulator as documented at http://cd.textfiles.com/amigama/amigama199703/Kolekcje/Ghost/SymulatorEprom/Z80/Z80Intro
- Zaphod 2, an RC2014-like machine capable of running the basic56.rom image at https://github.com/BleuLlama/z80-machine/tree/master/prg/ROMs

Installation of SDL is recommended so that interaction via VNC can be avoided.

In the later branches, the principal means of I/O for the Zaphod machines is via one or more serial consoles. This means the primary window is the QEmu monitor and use of window switching (CTRL-ALT-&lt;num&gt;) is required.


Further detail is available in articles at https://dunedlin.wordpress.com/