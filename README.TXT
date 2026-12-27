PHOENIX AIR PROGRAMS
By exxos - www.exxosforum.co.uk

The Atari programs for the Phoenix Air, my WiFi module for the
Atari ST.

READ THIS FIRST
Most of these programs need the Phoenix Air module fitted. Without it
they say no board was found and do nothing more, or do not load at
all. The list below says which ones work without it.
These go with Phoenix Air firmware 58. AIRUTIL shows the firmware your
board has, and flashes a new one (F). The firmware itself is not in
here yet.
Use at your own risk. They work for me, but they may not work for
everyone. There is no warranty of any kind.

Licence: for private, non-commercial use only. Free to share
unchanged, with the credit kept. Nothing to be sold. No reverse
engineering. Anyone who changes or uses any part of it must publish
the complete source under the same terms. The full terms are in
LICENSE.TXT.

SETTING UP AN ST
Copy this folder to the ST's hard disk (about 1.2MB, more than a
floppy holds), open it and run AIRSETUP.TOS. It puts each program
where it goes on the drive the ST starts from, keeps any older
versions it replaces in \AIR\OLD, then asks for your WiFi network and
password, and the user name and password a PC must give to see the
ST's drives. Press R at the end to restart. Everything it did is in
\AIR\AIRSETUP.LOG. Running it again later is safe.

THE PROGRAMS  (* = needs the Phoenix Air)

AUTO\       Into C:\AUTO, in this order:
  AIRSTING.PRG  06    * network driver for STinG programs (HighWire)
  AIRDRIVE.PRG  0.14  * network drives, N: and others (not Falcon)
  AIRSERVH.PRG  1.1   * needed by AIRSERVE.ACC
  AIRFLOP.PRG   1.0   * floppy images in A: and B: (AIRDISK)
  AIRTIME.PRG   1.1   * the clock from the internet at boot
  AIRSHOT.PRG   1.0   * Alt-Help screenshots
AUTOOPT\    Into C:\AUTO after the above, only if wanted:
  AIRFSEL.PRG   1.0     file selector with drive buttons A to Z
ACC\        To the root of the boot drive:
  AIRSERVE.ACC  1.6   * shares the ST's drives with your PC
  AIRDISK.ACC   1.0   * picks the floppy images for A: and B:
  AIRAMP.ACC    1.16  * music player (a Falcon, a TT or faster can
                        play some files without the board: see
                        ACC\AIRAMP\README.TXT)
UTIL\       Anywhere:
  AIRUTIL.TOS   2.8   * set up and check the board, flash firmware
  AIRSHARE.TOS  2.7   * sharing on/off, drives, user, password
  AIRDIAG.TOS   1.3     writes AIRDIAG.TXT: run it after any problem
  AIRZIP.PRG    1.0   * ZIP/LZH unpack and pack, MSA <> ST
  AIRDISK.PRG   1.0   * AIRDISK as a program
  AIRAMP.PRG    1.16  * AIRAMP as a program
  AIRSTAT.TOS   10    * web proxy timings
  CRASH.TOS     02      what TOS saved about the last crash
  AIRFLASH.PRG  01    * the older firmware flasher
MINT\ (both go in MiNT's own folder, the one with MINT.CNF)
  AIRDRIVE.XFS  0.1   * network drives (N: and others) under MiNT
  ALTHELP.SYS   1     * Alt-Help screenshots under FreeMiNT

MINT (tested in an emulator, FreeMiNT 1.19 with XaAES)
- AIRAMP.ACC is not MiNT compatible for now: on a 4MB ST it stops
  XaAES starting its desktop. Run AIRAMP.PRG instead.
- Network drives: copy MINT\AIRDRIVE.XFS into MiNT's folder.
  AIRDRIVE.PRG can stay in AUTO, it stands aside under MiNT.
- Most of the rest works: see README.md.

FALCON
AIRDRIVE is not for the Falcon yet: leave it out (AIRSETUP does).

THANKS
AIRAMP uses libxmp-lite by Claudio Matsuoka and Hipolito Carraro Jr
(MIT licence: ACC\AIRAMP\LIBXMP.TXT) and the SoundTracker DSP routines
by Simplet / ABSTRACT.
