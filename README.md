# Parrot OS in a browser tab

Open https://cuny-devharsh.github.io/parrot-in-browser/ and a 64-bit Parrot OS
command line starts inside the page. There is no account, no install and no
time limit. The machine runs on the visitor's own computer. No server takes
part after the files are downloaded.

This is an unofficial build for teaching. The Parrot project did not make it
and does not endorse it.

The machine is also listed with the other lab machines on the Cyber Labs
page, https://cuny-devharsh.github.io/cyber-labs/.

## What the machine is

- Parrot OS 7 (echo), 64-bit. The system starts from the official
  `parrotsec/core` Docker image and installs every package from Parrot's own
  archive, deb.parrot.sh.
- The Parrot kernel (`linux-image-amd64` from the same archive).
- QEMU 8.2.0 compiled to WebAssembly emulates the processor. The source is
  https://github.com/ktock/qemu-wasm plus the four patches in
  `browser-vm64/qemu/patches/`.
- 512 MB of memory for the machine. The tab that runs it holds about 1.1 GB after the start and about 1.5 GB after heavy work. The account is `user`, the password is `parrot`, and
  `sudo` does not ask for it.
- Tools: gdb, strace, ltrace, binutils, radare2, yara, readpe, upx, gcc, g++,
  Java (JDK), Python 3 with pandas, numpy, matplotlib and flask, nmap, tshark,
  tcpdump, OpenSSH, Apache, nftables, iptables, OpenSSL, GnuPG, John the
  Ripper, hydra, aircrack-ng, sqlmap, nikto, snort, freeradius and the
  wordlists package. Run `lab-info` in the machine for the list.
- The folder `~/labs` is shared with the page. The buttons Send a file, Get a
  file and Save my files work on that folder. Saved files stay in the browser
  on that computer.

## The network between tabs

This machine has a network card, and so have the two Kali machines of
[Cyber Labs](https://cuny-devharsh.github.io/cyber-labs/) that run in a tab.
All of them that are open in the same browser share one private network,
10.0.0.0/24, and can ping, scan and sign in to each other. The first machine
that opens is 10.0.0.1 (`machine1`), the second is 10.0.0.2 (`machine2`). The
line under the buttons shows the address of this machine and the other
machines that are open. Nothing leaves the computer, and there is no route to
the internet.

How it works: QEMU gives the machine a virtio network card whose other end is
a socket. Emscripten turns that socket into a WebSocket on the page, and the
page puts its own object (`TabLink` in `docs/vm64.js`) in the place of that
WebSocket. `TabLink` moves every Ethernet frame to a BroadcastChannel that the
tabs of this browser share, and back. The page sends the machine its number
when the tab opens, and `lab-start` gives the card its address. The README of
the Cyber Labs repository describes the whole network.

`lab-start` also adds a second route for the machine's own address on `lo`.
Without it a scan of the machine's own address by `sudo nmap` showed every
port as filtered and took minutes: nmap sends that scan through a socket tied
to `lo`, and Linux keeps the route for the address on the network card. This
was tried by hand in the published 64-bit Kali on December 19, 2026 (UTC). The
machine image with the changed `lab-start` is built by the workflow.

Tested on December 16, 2026 in Chrome 153 on Linux, against a local copy of
the sites and a local run of the last two build steps (disk image and saved
state). Two Parrot tabs passed 17 of 17 checks: ping by address and by name as
the normal user, `sudo nmap` and `curl` against `lab-targets` on the other
machine, one save for each tab, Start over. One tab of each kind of machine
passed 24 of 24 checks. A Parrot machine in a hidden tab answered 21 of 21
rounds of pings in 6 and a half minutes. On the published sites, on December
17, 2026 (UTC), after the workflow had built the machine: two Parrot tabs
passed 17 of 17 checks, and one tab of each kind of machine passed 24 of 24.
Browsers other than Chrome are not tested.

## The cyberchef command

The machine has a `cyberchef` command: the 506 operations of CyberChef 11.7.0 in its terminal, next to the Linux tools.

```
echo hello | cyberchef to-base64
to-base64 -s hello                      every operation is also a command of its own
cyberchef ops aes decrypt               find an operation
cyberchef unzip -i a.zip -x folder      files of the machine go in and out
cyberchef                               how it works
```

The machine cannot run CyberChef itself. The command hands each call to the page, and the page runs it with the code and the CyberChef of the [CTF Terminal](https://github.com/CUNY-devharsh/ctf-terminal), a site beside this one at the same web address. Nothing leaves the browser.

- The page loads one script from that site, `ctf-terminal/lab/lab-machine.js`: the last script tag of `docs/index.html`. CyberChef itself loads with the first call. The CTF Terminal site must be published under the same account. Without it the command says, after 20 seconds, that the page did not answer.
- The command is a Perl script in the image, `browser-vm64/rootfs/usr/local/bin/cyberchef`. It is a copy of `docs/lab/cyberchef` of the CTF Terminal, and the two must stay the same.
- Every operation has a link in `/usr/local/games`, the last folder of the search path, so a Linux program of the same name runs first: `gzip` is Linux, and `cyberchef gzip` is the operation.
- The calls travel through the folder `~/labs/.cyberchef`. Save my files and Get a file leave it out.
- `http-request` and `dns-over-https` are refused. The machine has no network, and a program inside it must not get one through its page.

One call takes two to three seconds, because every program start is slow in an emulated machine. The CTF Terminal answers at once and is the better place for long decoding work. The README of [cyber-labs](https://github.com/CUNY-devharsh/cyber-labs) says more about how the command is put together.

Tested on December 17, 2026 in Chrome 153 on Linux, against a local copy of the sites served from one address, with the machine built from the files of this repository: 21 of 21 checks in the terminal of the machine (pipes, files in and out, 20,000 random bytes there and back, 80 calls one after the other, six at once). The network between the three kinds of machine still passed 24 of 24 with the new script on every page.

Tested again on December 18, 2026, after the release, on the published site in Chrome 153 on Linux: 21 of 21 checks, and one call took 2.0 to 2.2 seconds. The command answered 24 seconds after the page was opened, on a test computer in a data center. Not tested: the network between this machine and the others after this change on the published sites.

Browsers, tested on December 19, 2026 on Linux: in Edge 159 the machine passed 19 of 19 checks of the short test in the second run. In the first run it stopped answering once, as it sometimes does in Chrome too. The machine was not run in Firefox or in WebKit, the engine of Safari, because the 64-bit Kali, which has the same emulator, has trouble there: in Firefox it ran at about half its speed and stopped once with the browser out of memory for the emulator's compiled modules, and in WebKit the memory of the browser grew by about 300 MB every ten seconds of work. So this machine is for Chrome and Edge, and its page now says so to a visitor who comes with Firefox or Safari. The README of [cyber-labs](https://github.com/CUNY-devharsh/cyber-labs) has the table for all the machines.

After this change was published, the short test passed again on the published site in Chrome: 19 of 19, and one call took 1.6 to 2.0 seconds. The note showed in Firefox and in WebKit, and not in Chrome.

## Processor and memory of the tab

Changed on December 23, 2026. Until then one tab of this machine kept more than one processor core busy when the machine did nothing, two cores when it worked, and held 1.8 GB of memory. Measured in Chrome on Linux on a two-core test computer, with the machine image of December 19 and the changed page and QEMU script laid over it:

| | Before | After |
| --- | --- | --- |
| Processor, machine idle | 110 % of one core | 8 % |
| Memory of the tab, half a minute after the start | 1,766 MB | 1,141 MB |
| Highest memory of the tab while it starts | 1,827 MB | 1,450 MB |
| Memory of the tab after eight typical tasks | not measured | 1,471 MB |
| Time for those eight tasks | not measured | 169 s |

What was changed, in short. The README of [cyber-labs](https://github.com/CUNY-devharsh/cyber-labs) has the full account, with the measurements on the 64-bit Kali, which has the same emulator:

- QEMU waits when it has nothing to do. It used to ask the page about 1,400 times a second whether anything was ready. `browser-vm64/tools/patch-glue.py` changes the script that Emscripten wrote for QEMU (`out.js`) in the copy that goes on the site, and explains each change. The QEMU build itself is untouched.
- The saved state, 250 MB unpacked, leaves the memory of the tab once the machine runs (`docs/vm64.js`).
- QEMU's buffer for translated code is 128 MB, not 500 (`LAB_TB_MB` in `browser-vm64/make-state.py`).
- The page keeps 64 unpacked disk pieces, not 320 (`docs/lab-disk.js`).

With these changes this machine, the 64-bit Kali and the CTF Terminal ran together in one browser on the test computer with 8 GB and passed the 15 network checks between them.

On the published site, after the workflow rebuilt the image on December 23, 2026 (image `e3a1185fe924538a`), in Chrome 159 on the same test computer: the machine ran 25 seconds after the page opened, the tab held 1,128 MB after the start and 1,386 MB after the eight tasks, the idle machine used 9 % of one core at first and 7 % later, and the eight tasks took 182 seconds. Parrot OS, the 64-bit Kali and the CTF Terminal in one browser passed 15 of 15 network checks.

A further change, made on December 23, 2026: the emulator compiles a block of the machine's code to WebAssembly after 8,000 runs in its interpreter, not after 1,500 (`browser-vm64/qemu/patches/0004-wasm-backend-compile-a-block-after-8000-runs.patch`). Measured on the 64-bit Kali machine of cyber-labs, which runs on the same emulator, with a copy of the published emulator in which only this number was changed: the eight tasks took about 100 seconds instead of 163. The same changed copy with the published Parrot OS image: 104 seconds, where the published emulator had needed 169 to 182. The README of cyber-labs has the table. On the published site, after the workflow had built the emulator with the patch (23 minutes 54 seconds), the eight tasks took 107 seconds, where they had taken 182 before, the tab held 1,475 MB after them, and the test with the 64-bit Kali on one network passed 15 of 15 checks.

## What it is not

- Not the Parrot desktop. There is no graphical screen, so tools that need
  one are left out. Metasploit and Burp Suite are left out too, because they
  need more memory and disk space than this machine has.
- No internet inside the machine. Tools that scan or attack work against the
  practice targets on the machine itself, or against another lab machine that
  is open in a tab of the same browser (see The network between tabs). Run
  `lab-targets` to start the targets.
- Not fast. The processor is emulated in software. A debugger or the Java
  compiler needs from half a minute to two minutes to start.
- Not always stable. During long, heavy work the machine can stop responding.
  Press Start over, and press Save my files often.
- systemd does not run. A small init starts the machine, and a shell script
  named `systemctl` starts, stops and reports on services such as `ssh` and
  `apache2`. The real program is kept as `/usr/bin/systemctl.systemd`.
- `python3` is a small client that hands the script to a Python that already
  has the data libraries loaded, so a script starts in about a second.
  `LAB_PY=cold python3` runs the plain interpreter.
- `hashcat` is a front end that runs the same attack with John the Ripper.
  The real hashcat needs a graphics card or a fast processor, and a tab has
  neither.

## Why there is no 32-bit machine

Parrot no longer publishes 32-bit packages. The i386 package index of Parrot 7
(echo) on deb.parrot.sh, in the release dated December 4, 2026, holds only
packages that are the same on every processor, and none built for i386. The
official Docker images are for amd64 and arm64 only. A 32-bit machine would have to be Debian
with Parrot's look, not Parrot OS.

## How the site is built

`.github/workflows/pages.yml` does all of it on GitHub:

1. Gets QEMU. It first looks for a build kept in this repository's releases,
   then for the same build in CUNY-devharsh/cyber-labs-kali64, which uses the
   same QEMU files. If neither exists it builds QEMU from source with
   `browser-vm64/qemu/build-qemu.sh`. That takes about half an hour.
2. Builds the system image from `browser-vm64/Dockerfile`.
3. Turns the image into one read-only disk and cuts it into 1 MB pieces. The
   page downloads a piece only when the machine reads it.
4. Starts the machine once, checks the tools, and saves the running state.
   The page loads that state, so a visitor never waits for a boot.
5. Publishes `docs/` together with the machine files as the Pages site.

The workflow runs on a push that changes `docs/`, `browser-vm64/` or the
workflow file. To rebuild with Parrot's newest packages, open Actions, choose
Publish Parrot in a tab, press Run workflow and tick Build the machine again.

One-time setup: Settings, Pages, Build and deployment, Source: GitHub Actions.

## Build it on your own computer

You need Docker, Node.js, Python 3 and `squashfs-tools` on Linux.

```
bash browser-vm64/build.sh site
cp docs/* site/
```

Then serve the `site` folder with a web server that sends these two headers,
or let the page's service worker add them:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

## Files

| Path | What it is |
| --- | --- |
| `docs/index.html`, `docs/vm64.js` | The page and the code that starts QEMU and connects the terminal |
| `docs/lab-disk.js` | Reads the disk in pieces while the machine runs |
| `docs/sw.js` | Service worker that adds the two headers GitHub Pages does not send |
| `browser-vm64/Dockerfile` | The Parrot system image |
| `browser-vm64/rootfs/` | The small init, the `systemctl` script and the helper commands |
| `browser-vm64/qemu/` | The QEMU build for the browser and its patches |
| `browser-vm64/build.sh` | Builds everything the page needs into a site folder |
| `browser-vm64/make-state.py` | Starts the machine once, checks it and saves its state |
| `LICENSE` | GNU General Public License, version 2 |
| `CITATION.cff` | How to cite this repository, and the work it builds on |
| `THIRD-PARTY-NOTICES.md` | Software by other people in the machine and on the site, with licenses |

## Credits

Parrot OS is made by the Parrot project (https://parrotsec.org). QEMU is free
software under the GNU General Public License, version 2. The browser port of
QEMU is by Kohei Tokunaga (ktock/qemu-wasm). The terminal is xterm.js with
xterm-pty. Unpacking uses fflate.

The full list, with the maker and the license of each piece, is in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## License

Copyright (C) 2026 Devharsh Trivedi

This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

The full text is in [LICENSE](LICENSE). The short name of this license is `GPL-2.0-or-later`.

This license covers the files written for this project. The machines and the published site also contain software by other people, under their own licenses. [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists it.

## How to cite

Press Cite this repository on the GitHub page of this repository. GitHub builds the citation from [CITATION.cff](CITATION.cff). That file also lists the work this project builds on.

In plain text:

Devharsh Trivedi. Parrot OS in a browser tab. 2026. https://github.com/CUNY-devharsh/parrot-in-browser
