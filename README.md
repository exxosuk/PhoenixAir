# Phoenix Air programs

The Atari programs for the Phoenix Air, my WiFi module for the Atari ST. Programs only, no source code.

By exxos - [exxosforum.co.uk](https://www.exxosforum.co.uk)

## Read this first

**Most of these programs need the Phoenix Air module fitted.** Without it they say no board was found and do nothing more, or do not load at all. The table below says which ones work without it.

These go with Phoenix Air firmware 58. AIRUTIL shows the firmware your board has, and flashes a new one (F). The firmware itself is not in here yet.

**Use at your own risk.** They work for me, but they may not work for everyone. There is no warranty of any kind.

**Licence.** For private, non-commercial use only. Free to share unchanged, with the credit kept. Nothing to be sold. No reverse engineering. Anyone who changes or uses any part of it must publish the complete source under the same terms. The full terms are in [LICENSE.TXT](LICENSE.TXT).

## Setting up an ST

1. Download everything (the green Code button, then Download ZIP) and unpack it.
2. Copy the folder to the ST's hard disk. It is about 1.2MB, more than a floppy holds.
3. On the ST, open the folder and run AIRSETUP.TOS.

AIRSETUP puts each program where it goes on the drive the ST starts from, keeps any older versions it replaces in \AIR\OLD, then asks for your WiFi network and password, and the user name and password a PC must give to see the ST's drives. Press R at the end to restart. Everything it did is written to \AIR\AIRSETUP.LOG. Running it again later is safe: it only changes what differs.

You can also copy the files by hand: the "Goes in" column says where. The AUTO programs must be copied into C:\AUTO in the order listed, as TOS runs them in the order they were copied.

## The programs

| File | Version | Goes in | Needs the Phoenix Air | What it is |
|---|---|---|---|---|
| AUTO\AIRSTING.PRG | 06 | C:\AUTO, 1st | Yes | Network driver for STinG programs, such as the HighWire web browser |
| AUTO\AIRDRIVE.PRG | 0.14 | C:\AUTO, 2nd | Yes | Network drives: folders on your PC as N: and other drives (ST only, not the Falcon yet) |
| AUTO\AIRSERVH.PRG | 1.1 | C:\AUTO, 3rd | Yes | Needed by AIRSERVE.ACC for sharing the ST's drives |
| AUTO\AIRFLOP.PRG | 1.0 | C:\AUTO, 4th | Yes | Floppy disk images in A: and B:, picked with AIRDISK |
| AUTO\AIRTIME.PRG | 1.1 | C:\AUTO, 5th | Yes | Sets the clock from the internet at boot |
| AUTO\AIRSHOT.PRG | 1.0 | C:\AUTO, 6th | Yes | Alt-Help saves a screenshot |
| AUTOOPT\AIRFSEL.PRG | 1.0 | C:\AUTO, after the above, if wanted | No | File selector with drive buttons A to Z (TOS 1.04 to 3.06) |
| ACC\AIRSERVE.ACC | 1.6 | Root of the boot drive | Yes | Shares the ST's drives with your PC, as \\\\PHOENIXAIR\\ATARI |
| ACC\AIRDISK.ACC | 1.0 | Root of the boot drive | Yes | Picks the floppy images for A: and B: |
| ACC\AIRAMP.ACC | 1.16 alpha | Root of the boot drive | On a 68000 ST, yes | Music player: MP3, WAV and tracker modules (MOD, XM, S3M, IT and more). A Falcon, a TT or a faster machine can play some of them without the board (its README.TXT says which) |
| UTIL\AIRUTIL.TOS | 2.8 | Anywhere | Yes | Sets up and checks the board, WiFi, drives and Bluetooth, and flashes its firmware |
| UTIL\AIRSHARE.TOS | 2.7 | Anywhere | Yes | Sharing the ST's drives: on or off, which drives, user and password |
| UTIL\AIRDIAG.TOS | 1.3 | Anywhere, a floppy is fine | No (it says so if there is none) | Writes AIRDIAG.TXT with everything about the machine and the board. Run it after any problem and send me the file |
| UTIL\AIRZIP.PRG | 1.0 | Anywhere | Yes | ZIP and LZH archives, unpack and pack, and MSA to ST disk images and back |
| UTIL\AIRDISK.PRG | 1.0 | Anywhere | Yes | The same as AIRDISK.ACC, as a program |
| UTIL\AIRAMP.PRG | 1.16 alpha | Anywhere | As AIRAMP.ACC | The same as AIRAMP.ACC, as a program |
| UTIL\AIRSTAT.TOS | 10 | Anywhere | Yes | Timings of the board's web proxy |
| UTIL\CRASH.TOS | 02 | Anywhere | No | Shows what TOS saved about the last crash (the bombs). Run it before a reset |
| UTIL\AIRFLASH.PRG | 01 | Anywhere | Yes | The older firmware flasher (AIRUTIL's F does the same) |
| AIRSETUP.TOS | 1.0 | Run it from here | No | The installer above. AIRSETUP.INF is its list of files |
| MINT\AIRDRIVE.XFS | 0.1 | MiNT's own folder (the one with MINT.CNF) | Yes | Network drives under FreeMiNT: N: and the others set up with AIRSHARE (see below) |
| MINT\ALTHELP.SYS | 1 | MiNT's own folder (the one with MINT.CNF) | Yes | Alt-Help screenshots under FreeMiNT (see below) |

ACC\AIRAMP has AIRAMP's own notes (README.TXT).

## MiNT

Tested in an emulator with FreeMiNT 1.19 and XaAES, not yet on a real machine:

- Working: AIRSTING and STinG programs, network drives with AIRDRIVE.XFS, AIRTIME, AIRFLOP with AIRDISK, AIRZIP, AIRSERVE, AIRUTIL, AIRDIAG, AIRSTAT, CRASH and AIRAMP.PRG. Not tried yet under MiNT: AIRSETUP, AIRSHARE, AIRFSEL and AIRFLASH.
- AIRSHOT: MiNT takes Alt-Help for itself. Copy MINT\ALTHELP.SYS into MiNT's folder and Alt-Help saves a screenshot as it does under plain TOS.
- **AIRAMP.ACC is not MiNT compatible for now.** On a 4MB ST it stops XaAES starting its desktop. Run AIRAMP.PRG instead.
- Network drives: copy MINT\AIRDRIVE.XFS into MiNT's folder. AIRDRIVE.PRG can stay in C:\AUTO for plain TOS, it stands aside when MiNT runs. AIRUTIL shows whether AIRDRIVE.XFS has the drives. The drives set up with AIRSHARE are read when MiNT starts, so after a change restart the machine.

MagiC has not been tried.

## Falcon

AIRDRIVE is not for the Falcon yet: leave it out there (AIRSETUP does). AIRAMP on a Falcon without the board plays MP3s, WAVs and modules on the DSP.

## Thanks

AIRAMP uses libxmp-lite by Claudio Matsuoka and Hipolito Carraro Jr (MIT licence, the notice is in ACC\AIRAMP\LIBXMP.TXT), and the SoundTracker DSP routines by Simplet / ABSTRACT for modules on the Falcon.
