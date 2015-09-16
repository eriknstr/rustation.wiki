# Xplorer FX setup

![Setup](https://raw.githubusercontent.com/wiki/simias/psx-rs/images/xplorer-setup.jpg)

## Introduction

This document will attempt to document the process of setting up a
Playstation console with an Xplorer module connected to a computer
using a parallel cable. Using this setup it's possible to run custom
code on the console and write emulator tests, homebrew, dumping memory
cards etc...

## Shopping list

![Shopping list](https://raw.githubusercontent.com/wiki/simias/psx-rs/images/xplorer-shoppinglist.jpg)

* Compatible Playstation

You need an early "fat" Playstation with a `PARALLEL I/O` port
available at the back. The region shouldn't matter (the caetla
firmware can handle both PAL and NTSC video output).

Wikipedia has [a list of playstation models with a parallel connector]
(https://en.wikipedia.org/wiki/PlayStation_models#Comparison_of_models). 

The parallel connector was removed from newer fat Playstation models
(starting with SCPH-900X apparently) and from the PSone so those can't
be used.

Any console model up to and including SCPH-750X should do the trick.

Here are two of my consoles featuring a parallel I/O port: a PAL
SCPH-1002 and a PAL SCPH-7502 stacked on top with the Xplorer FX
module connected.

![Parallel I/O connector](https://raw.githubusercontent.com/wiki/simias/psx-rs/images/psx-parallel-connectors.jpg)

Note that there's a little screw in lone hole at the back of the
Xplorer module that can be used to secure it to the console instead of
putting stress on the connector itself.

* Xplorer-FX module

The "FX" part is important, there are other versions out there which
are significantly different. Maybe they work, maybe they don't, I can
only vouch for the FX version.

Also not all other versions have a parallel port to connect a PC which
make them useless for our purposes.

Of course those modules are no longer being produced but they're not
difficult to find online in my experience.

* PC running Windows

I tested with Windows 7 but it should work with earlier versions.

We'll only need windows for the initial flash of the caetla firmware,
after that we'll be able to do everything from linux.

* Parallel port

The PC must have a *real* parallel port to connect to the Xplorer FX
module. Either on the motherboard or a PCI/PCIe daughterboard.

The cheap printer-to-USB dongles won't work, unfortunately. Apparently
they don't truly emulate a real parallel port, only the
printer-specific protocol or something like that. They're recognized
as a printer interface and not a parallel port both on Windows and
linux. Maybe they could be abused to communicate with an Xplorer-FX
module but it definitely won't work out of the box.

I'm using a "LogiLink PC-0013" card connected on a PCI slot. Linux
recognizes it as:

`Parallel controller: MosChip Semiconductor Technology Ltd. PCI 9865 Multi-I/O Controller`

* Parallel cable with DB25 connectors

Obviously. Make sure you get the right connectors, if you look for
parallel cables online you'll often find ones with "connectics"/micro
ribbon connectors popular with old printers while the Xplorer FX uses
DB25.
