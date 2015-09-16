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

* Xplorer FX module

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
linux. Maybe they could be abused to communicate with an Xplorer FX
module but it definitely won't work out of the box.

I'm using a "LogiLink PC-0013" card connected on a PCI slot. Linux
recognizes it as:

`Parallel controller: MosChip Semiconductor Technology Ltd. PCI 9865 Multi-I/O Controller`

* Parallel cable with DB25 connectors

Obviously. Make sure you get the right connectors, if you look for
parallel cables online you'll often find ones with "connectics"/micro
ribbon connectors popular with old printers while the Xplorer FX uses
DB25.

## Assembly

After inserting the Xplorer FX module in the console's `PARALLEL I/O`
port and making sure switch on the top of the module is `ON` you can
turn the console on and you should see the original Xplorer FX ROM's
menu displayed on the console's video output:

![Xplorer FX original ROM](https://raw.githubusercontent.com/wiki/simias/psx-rs/images/xplorer-original-rom.png)

This default ROM is probably very nice if you want to cheat at
videogames but it's not great for developping and running code. For
this reason we'll reflash it with the (much less colorful) caetla-0.34
ROM that we'll be able to control easily from the linux command line.

If instead the console boots up normally make sure the Xplorer-FX is
plugged correctly and that its switch is in the `ON` position. You may
have to cleanup the console's port with a spray duster or something
similar: most people never used the parallel port on their console and
it can get pretty dusty after a decade or two.

If it still doesn't work the worst case scenario is that the module is
broken or has a bad firmware (the Playstation BIOS looks for a special
"Licensed by Sony Computer Entertainment Inc." at the beginning of the
module's ROM before it attempts to run its code, if the ROM is bad the
BIOS will ignore it and continue as usual).

If you can't get the Xplorer-FX to work on your console you should try
on an other one to make sure the module's the problem. If it really
turns out that the module's bricked you could probably try to salvage
it by continuing this procedure and attempting to flash a new
firmware.

Don't attempt a "blind" flash if you're not sure the Xplorer is
actually broken: if the flash doesn't complete succesfully you risk
ending up with a nice Xplorer-themed paperweight.

For this reason it can be a good idea to screw the module in the
console once you made sure that it works properly, this way you don't
risk unplugging it by mistake (and that's quite easy to do when the
big Parallel cable is plugged in the module).
