# Z80 Based NAVTEX Receiver

This is an old project from the 1990s, which I have now published following
a request for details of the firmware.

## Hardware

![NAVTEX Front Panel](Images/navtex_front.jpg)

The components of the receiver are:

* A multi-stage tuned RF receiver using lots of now unobtainable Toko coils.
  The multiple stages were necessary to reject annoyingly powerful transmissions
  on adjacent frequencies. I don't claim this is a good design, I am not an
  RF engineer.

* A beat-frequency oscilator implemented using a home-brew phase-locked loop.
  A simple sine-wave oscillator tuned by a varicap diode is phase locked to
  a crystal to give a BFO output frequency of (13 / 82) * 3.2768 MHz = 519.493 KHz.

* RF mixer combining the NAVTEX signal with the BFO output to give an audio
  signal at a frequency of 1493 &plusmn; 85 Hz.

* A multi-stage audio band-pass filter. Design taken from Elector magazine.

* FSK decode based upon an XR2211 chip.

* A simple Z80 computer with 48KB static RAM and 16K ROM. RAM is actually provided
  by two 32KB chips, but only 48KB is addressable.

The curcuit diagrams are hand drawn. At that time I did not use KiCad.

The circuits were assembled on home etched PCBs. Layouts were produced on my
MTX 512 running CP/M using software of my own design (essentially a monochrome
paint program).

During development, the output from the audio filter was recorded to tape so
that it could subsequently be played back through the FSK decoder without having
to wait for a NAVTEX transmission.

![Lid off showing Z80 board](Images/navtex_cased.jpg)

## Software

At the time the source code was assembled using a Z80 assembler (ZASM) that
I wrote for the MTX running CP/M. It should all assemble using the
[Z80Asm](https://github.com/Memotech-Bill/Z80Asm) assembler I wrote in Python.

There are two versions of the decoder software.

### Development version

This version ran on my MTX 512, and uses the parallel printer port to connect to
the output of the FSK detector. The CTC chip in the MTX was used to generate
interrupts to drive the synchronous serial decoder.

There are three source files for this version:

* navtex.z80 - The NAVTEX decoder
* screen.z80 - MTX screen output routines
* bdos.z80 - CP/M defines

### Production version

The software uses a non-maskable interrupt to receive the NAVTEX data and four
cooperative multi-tasking routines to process the data and implement the user
interface:

* The non-maskable interrupt routine triggered at 600Hz reads the NAVTEX data from
  the FSK detector and places it in a circular buffer.

* The first task also runs 600 times per second, and:
  + Updates the clock
  + Debounces button presses
  + Decodes NAVTEX data bits
  + Stores decoded characters in another circular buffer
  + Scrolls decoded characters across LCD display

* The second task is responsible for message storage:
  + Allocates memory for new messages
  + Checks and updates repeated messages
  + Deletes oldest messages if new memory required

* The third task is responsible for the user interface:
  + Display clock and top-level button functions
  + Select stations and message types to store
  + Page through display of stored past messages
  + Queue messages for printing

* The fourth task is responsible for printing:
  + Fetch message pointer from print queue
  + Spool message to printer
  + Pause printing if message being received (to reduce interference)

There are five source files for this version:

* navtex00.z80 - Setup and NMI routine
* navtex01.z80 - Task 1
* navtex02.z80 - Task 2
* navtex03.z80 - Task 3
* navtex04.z80 - Task 4

