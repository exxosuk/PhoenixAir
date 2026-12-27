AIRAMP 1.16 ALPHA - MP3, MODULE AND WAV PLAYER FOR THE PHOENIX AIR, THE FALCON, TT AND FASTER MACHINES (24 December 2026)

This is an alpha test build. It replaces the earlier alphas and the
XMPTEST test builds.

New in 1.16:

- Falcon, FALCON DSP mode: XM, S3M and IT modules, and MODs with more
  than 8 channels, are now mixed by the DSP while the 68030 runs the
  player. MODs of 10 to 16 channels go to the DSP replay, which now takes
  up to 16 channels (a 16-channel MOD took about 30% of an emulated
  16 MHz Falcon). WAV files are played through the DSP too, and MP3s
  take a little less of the 68030.
- Fixed: in the FALCON DSP mode, MP3s at 24 kHz or less could fail to
  start.
- ST with the Phoenix Air, YM output: the sound is much cleaner; it used
  to sound wobbly or "modulated". Plain TOS on a 68000 for now.
- Two meters at the right of the display. A is the Phoenix Air's ESP,
  C is how much of the ST the music takes. Green up to half, then yellow,
  then red near the limit. When C is red, the display slows down and the
  mouse can miss clicks: press R for a lower YM rate.
- Error messages are shown in red.
- Fixed: a track the board refuses (for example a module over 4 MB) no
  longer leaves the play button lit; the window says why and stops.
- The About box has a KEYS button listing the keys (R steps the YM rate).
- Use it with Phoenix Air firmware 57: Startrekker modules (FLT4, FLT8)
  play, MP3s on the YM are about as loud as modules, and MP3s under 6 MB on a
  network drive no longer give ESP OUT OF MEMORY.

YM RATE ON AN 8 MHZ ST

The YM output can play at 8, 10, 12, 16, 20 or 24 kHz (R, or click the
second line of the display). Higher rates sound better but take more of
the ST: in the emulator the music took 41% of an 8 MHz ST at 8 kHz and
81% at 16 kHz. At the higher rates the display slows down and the mouse
can miss clicks (EQ or PL may need pressing more than once). If that
happens, press R for a lower rate. If the ST cannot keep up at all in a
track's first 10 seconds, AIRAMP drops to 8 kHz by itself.

New in 1.15:

- On a Falcon in the FALCON DSP mode, MOD files with 4, 6 or 8 channels
  are now played by the DSP, in stereo, using Simplet / ABSTRACT's DSP
  SoundTracker replay. On an emulated 16 MHz Falcon a 4-channel MOD takes
  6 to 8% of the CPU (it was too slow for the CPU before), 8 channels about
  12%. The display shows the length of the song.
- XM, S3M and IT modules, and MODs with more than 8 channels, are still
  played by the CPU as before.
- Fixed: modules with 16-bit samples (many XM, S3M and IT files) played
  as noise since 1.11.

New in 1.14:

- AIRAMP now loads into TT-RAM when TOS has some (for example a DFB1X
  with TTRAM.PRG). Before, its own code always ran from ST-RAM, which held
  a fast CPU back. AIRDSP.LOG says where the program is.

New in 1.13:

- The busy bee pointer shows while a track is loading.

New in 1.12:

- Fixed: MP3 files longer than about 26 seconds that carry a LAME or Xing
  header showed a length far too short (one 3:48 track showed 0:12), so
  the time stopped and the seek bar ran to the end. 1.11 made this worse.
- The eject button now plays the file you pick straight away. Before, while
  a track was playing it was only added to the end of the playlist.
- With no Phoenix Air, the track is paused while the file selector is open
  (it could distort) and carries on if you cancel.
- The About box has a margin on the right.

New in 1.11:

- Tracker modules (MOD, XM, S3M and IT) now play without the Phoenix Air,
  on machines fast enough for it (see LIMITS: a 68060, or a TT).
- WAV files play without the Phoenix Air: 8 or 16 bit, mono or stereo,
  any sample rate.
- An About box: press the small i button beside EQ, or the Help key.
- Fixed: the length shown for MP3 files under about 26 seconds with a LAME
  or Xing header (longer ones were only put right in 1.12).


WHAT IT IS

AIRAMP is a background music player for the GEM desktop, made for the
Phoenix Air board. With no Phoenix Air fitted, it can play on its own in
several ways, depending on what the machine has:

  FALCON DSP          the 68030 and the Falcon's DSP share the work (MP3)
  CPU, 16-BIT DMA     the CPU does all the work, out of the Falcon's sound
  CPU, 8-BIT DMA      the CPU does all the work, out of the STE/TT DMA sound
  CPU, YM             the CPU does all the work, out of the YM sound chip

The CPU modes need a 68020 or better (an 060 Falcon, a TT, an accelerated
machine, a fast emulator). A plain 68000 machine has no CPU modes: it needs
the Phoenix Air. All the modes play in mono, except MOD files in the
FALCON DSP mode, which are in stereo.

In the FALCON DSP mode, MOD files with 4, 6 or 8 channels are mixed by the
DSP. Other modules and WAV files are played by the CPU, out of the
Falcon's 16-bit sound.

If a Phoenix Air board is fitted, AIRAMP uses the board.


THE PLAY MODE PANEL AND THE TEST

The button beside the balance slider (DSP, CPU or YM) opens the PLAY MODE
panel. It lists every mode your machine has, with a tick box and the
result of a speed test for each.

The first time AIRAMP starts, it runs the test by itself. It plays a short
built-in MP3 clip silently in each mode, about 1.6 seconds a try, and
measures how much of the CPU each one needs. If a mode cannot keep up, it
tries again with less work: one channel instead of two, then half the
sample rate, then a quarter. The panel then shows, for each mode:

  66%                  it keeps up at full quality, using 66% of the CPU
  1 CH 70%             it keeps up decoding one channel
  HALF 70%, QTR 70%    it keeps up at half or a quarter of the sample rate
  TOO SLOW 225%        it cannot keep up even at a quarter rate

AIRAMP ticks the best one and marks it BEST: the one that keeps up at the
best quality, and of those the one that uses the least CPU. The results
and your choice are kept in AIRAMP.INF, so the test does not run again
unless you press TEST.

You can tick any other mode, even one the test says is too slow. AIRAMP
then says THE TEST SAYS TOO SLOW HERE: YOUR CHOICE, and plays it anyway.
If it stutters, that is what the test predicted.

As an accessory, AIRAMP takes its memory when the machine starts, so a new
choice of mode is saved and used after the next restart. AIRAMP says so.

The test clip is a 44.1 kHz, 320k stereo MP3, which is about the heaviest
kind of MP3 there is. Files with a lower sample rate need far less CPU: an
11 kHz MP3 needs about a quarter of the work of a 44.1 kHz one. The test
is for MP3s only: modules and WAV files start at full quality and are
stepped down while they play if the machine cannot keep up.


INSTALLING

- As an accessory: copy AIRAMP.ACC and AIRAMP.INF to the root of your boot
  drive (for example C:\) and reboot. AIRAMP is then in the Desk menu.
- As a program: copy the AIRAMP folder anywhere and run AIRAMP.PRG.
- The eject button opens the file selector: pick an MP3, a module or a
  WAV file to play it.


WHAT WORKS

- MP3 files (MPEG audio layer III, including the lower sample rates).
- Modules: MOD (the usual M.K. kind, and the 6, 8 and more channel xCHN
  and xxCH kinds), XM, S3M and IT. AIRAMP goes by what is in the file, not
  by its name.
- WAV files: plain PCM, 8 or 16 bit, mono or stereo, any sample rate.
- From floppy, hard disk or any drive, with long file names where your
  file selector gives them.
- Play, pause, stop, seek, next track, volume, balance and the playlist.
- TT-RAM is used for the file buffer if TOS knows about it.


WHAT DOES NOT WORK WITHOUT THE PHOENIX AIR

- Web addresses and internet radio (URL), network drives and the
  equaliser (EQ). AIRAMP says NEEDS THE PHOENIX AIR if you try them.
- MOD files with other markers (FLT4, FLT8, CD81, FA08 and the like),
  compressed WAV files and 24-bit WAV files: CANNOT PLAY THIS FORMAT. In
  the FALCON DSP mode the DSP player does take FLT4, FLT6, FLT8, OCTA and
  FA04 to FA08 MODs, but I have no such files to test with yet.
- The output is mono only, except MOD files in the FALCON DSP mode.


LIMITS

- Modules need a lot of CPU. On the emulated machines I have tested so
  far (Hatari), a 4-channel MOD:
    TT, 32 MHz 68030 with its 68882   plays at half rate, 55% of the CPU
    Falcon, 16 MHz 68030              too slow, even with an FPU fitted
    68060 at 32 MHz, no FPU           full rate, 60% of the CPU
  An 8-channel XM played at half rate on the TT (85%) and on the 32 MHz
  060 (88% at full rate, so it stepped down). A 32-channel IT was too much
  for the 32 MHz 060. A real CT60 runs at 66 to 100 MHz, so should do far
  better: please tell me how it goes.
- AIRAMP uses the FPU for modules if the machine has one (a TT always
  does). Without one it does the same sums in software, which is slower.
- On a Falcon in the FALCON DSP mode, MOD files (4, 6 or 8 channels) are
  mixed by the DSP at 49 kHz in stereo, so the CPU only runs the patterns
  and sends the samples. On an emulated 16 MHz Falcon: 4 channels 6 to 8%
  of the CPU, 6 channels 9 to 11%, 8 channels 11 to 13%. The emulator does
  not time the DSP and its link to the CPU exactly, so real figures are
  welcome. The DSP player needs room for the module plus about twice its
  sample data and 95 KB more; if that does not fit, the module goes to the
  CPU player as before.
- A module is loaded whole into the file buffer, together with what AIRAMP
  works out from it. A small 4-channel MOD needs about 200 KB. If it does
  not fit, AIRAMP says MODULE TOO BIG FOR THE RING (D RING). The buffer is
  256 KB on a machine with under 6 MB of ST-RAM and no TT-RAM, 1 MB with
  more ST-RAM, 2 MB or 16 MB with TT-RAM. To set it yourself, add a line
  such as D RING 2048 (in KB) to AIRAMP.INF; an accessory takes it at the
  next restart.
- WAV files are light work: on an emulated 16 MHz Falcon, a 44.1 kHz
  stereo WAV played at half rate using 58% of the CPU. At full rate AIRAMP
  uses the same high quality resampler as for MP3, which needs a 68060
  (49% at 32 MHz); a TT steps down to half rate (34%).
- In the emulator, a 44.1 or 48 kHz WAV at full quality on the 060 once in
  each run played about a hundredth of a second twice. What AIRAMP itself
  produced was checked and is exactly right, but I have not yet found
  whether the repeat comes from AIRAMP's output buffer or the emulator. If
  you hear a short stutter or repeat in a WAV file, please say where.
- In every mode the CPU time the playing takes is not available to
  anything else, so the desktop feels slower while a heavy file plays.
- While a track plays, AIRAMP measures itself every 2 seconds. If the CPU
  cannot keep up, it steps down (one channel, half rate, quarter rate) for
  the rest of that track and says so, for example
  CPU AT 95%: DOWN-RATED TO HALF RATE.
- 8-bit DMA and the YM are rougher than 16-bit sound. The YM especially:
  it was never meant to play samples.
- FALCON DSP mode: as in 1.8, AIRAMP holds the DSP and the sound system
  while a track plays (DSP IN USE BY ANOTHER PROGRAM if another program has
  them first). The 16-bit CPU mode holds the sound system the same way.
- STE/TT DMA sound and the YM have no way for programs to share them, so
  do not play other sound at the same time.

MP3 speed figures so far, from the test on emulated machines (Hatari),
with the 44.1 kHz 320k test clip:

  Falcon, 16 MHz 68030    FALCON DSP 66%; the CPU modes are too slow
  TT, 32 MHz 68030        the CPU modes are too slow for that clip

On the emulated TT, an 11 kHz MP3 played in the 8-bit DMA mode at half rate
using 76% of the CPU. Emulators do not time a 68060 accurately, so I have
no real 060 figures yet: that is what I would most like to see from people
with a CT60 or CT63. This build avoids the instructions the 68060 lacks.


HELP TEST IT

AIRAMP.INF in this zip has a line reading D LOG. With it, every time a
track stops or ends, AIRAMP adds the CPU figures to AIRDSP.LOG beside
AIRAMP.INF (one line for each 2 second check). Please post on the forum:

- your machine: CPU and speed, accelerator, FPU or not, TT-RAM or not,
  TOS version;
- what the PLAY MODE panel shows after the test (or the lines starting
  with M and B in AIRAMP.INF);
- which files you played (for MP3: bit rate, sample rate, stereo or joint
  stereo; for modules: the kind and how many channels), in which mode, and
  how they sounded;
- the AIRDSP.LOG file.

AIRAMP keeps its playlist in AIRAMP.INF, and it keeps the D LOG line when
it saves it. Remove that line to stop the logging.


CREDITS

MOD files in the FALCON DSP mode are played by Simplet / ABSTRACT's DSP
SoundTracker replay (June 1994), adapted for AIRAMP. Its READ-ME says it
can be used in any code as long as Simplet is in the credits: thank you.

Other modules are played by libxmp-lite 4.7.4 (the Extended Module Player
library), Copyright (C) 1996-2026 Claudio Matsuoka and Hipolito Carraro Jr,
used under the MIT licence: see LIBXMP.TXT in this folder.
