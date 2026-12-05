# Third-party software

The files written for this project are under the GNU General Public License, version 2 or later. See [LICENSE](LICENSE).

The machine this repository builds, and the site it publishes, also contain software by other people. This file names that software, who made it, and its license. Each entry was checked against the project's own license file or website on December 4, 2026.

## What the site hands to a visitor

| Software | Used for | By | License | Source |
| --- | --- | --- | --- | --- |
| QEMU 8.2.0 in its WebAssembly port, QEMU Wasm (commit `0ef7b4e`), with the patches in `browser-vm64/qemu/patches/` | Emulator of the 64-bit machine | Fabrice Bellard and the QEMU team. WebAssembly port by Kohei Tokunaga | GPL version 2. Some files carry other licenses that are compatible with it | https://github.com/ktock/qemu-wasm and https://www.qemu.org/ |
| GLib 2.75.0 | Library built into QEMU | The GNOME project | LGPL version 2.1 or later | https://gitlab.gnome.org/GNOME/glib |
| pixman 0.42.2 | Library built into QEMU | The pixman project. Its COPYING file lists the copyright holders | MIT | https://gitlab.freedesktop.org/pixman/pixman |
| zlib 1.3.1 | Library built into QEMU | Jean-loup Gailly and Mark Adler | zlib license | https://github.com/madler/zlib |
| libffi (commit `adbcf2b`) | Library built into QEMU | Anthony Green, Red Hat, Inc and others | MIT | https://github.com/libffi/libffi |
| Emscripten 3.1.50 | Compiler. Its runtime is part of the QEMU build | The Emscripten authors | MIT and University of Illinois/NCSA | https://github.com/emscripten-core/emscripten |
| Firmware files that come with QEMU: `bios-256k.bin` (SeaBIOS), `vgabios-stdvga.bin` (VGA BIOS), `kvmvapic.bin` and `linuxboot_dma.bin` (QEMU option ROMs) | Firmware of the 64-bit machine | The SeaBIOS project, the VGA BIOS project, Red Hat, Inc. | SeaBIOS: LGPL version 3. VGA BIOS: LGPL. Option ROMs: GPL version 2 or later | https://www.seabios.org/ and https://www.qemu.org/ |
| xterm.js 6.0.0 and its fit addon 0.11.0 | Terminal on the machine page | The xterm.js authors, SourceLair Private Company, Christopher Jeffrey | MIT | https://github.com/xtermjs/xterm.js |
| xterm-pty 0.10.1 | Connects the terminal to QEMU | Yusuke Endoh | MIT | https://github.com/mame/xterm-pty |
| fflate 0.8.3 | Unpacks the downloaded machine files | Arjun Barrett | MIT | https://github.com/101arrowz/fflate |

The site serves the license texts beside the programs: `qemu/LICENSE-qemu.txt`, `xterm/LICENSE-xterm.txt`, `xterm-pty/LICENSE-xterm-pty.txt` and `fflate/LICENSE-fflate.txt`. The file `qemu/SOURCE.txt` names the exact QEMU source that was built.

## The QEMU patches

The three patches in `browser-vm64/qemu/patches/` change QEMU source files. The lines a patch quotes from QEMU stay under the license of the file they come from: `hw/9pfs/9p-local.c` is under GPL version 2, `hw/9pfs/9p-util.h` is under GPL version 2 or later, and `tcg/wasm32/tcg-target.c.inc` is under the MIT license.

## Software inside the machine

The machine holds Parrot OS 7 (echo) packages, installed from the official image and package archive of Parrot OS (https://parrotsec.org/). The build removes some files to save space and adds the helper scripts in `browser-vm64/rootfs/`. A few of those scripts stand in for a packaged command. Each package keeps its own license. Inside the machine the license of a package is in `/usr/share/doc/PACKAGE/copyright`. The source of every package is in the same archive.

The Java kit in `/opt/lab-jdk` is a reduced copy of the OpenJDK package of the same system, made with OpenJDK's own `jlink` tool. OpenJDK is under GPL version 2 with the Classpath Exception. Its license files are in `/opt/lab-jdk/legal/`.

The machine runs the Parrot kernel. The Linux kernel is under GPL version 2.

## Names

Parrot OS is a project of Parrot Security. QEMU is a trademark of Fabrice Bellard. This is an unofficial build for teaching. Parrot Security and the QEMU project did not make it and do not endorse it.
