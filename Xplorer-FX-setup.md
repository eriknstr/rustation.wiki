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

* A compatible Playstation

You need an early "fat" Playstation with a `PARALLEL I/O` port
available at the back. The region (EU/PAL, NA/NTSC or JP/NTSC)
shouldn't matter. The connector was removed from newer fat
Playstations as well as the PSOnes so they can't be used.

Wikipedia has [a list of playstation models with a parallel connector]
(https://en.wikipedia.org/wiki/PlayStation_models#Comparison_of_models). 

Here are two of my consoles featuring a parallel I/O port: a PAL
SCPH-1002 at the bottom and over it a PAL SCPH-7502 with the Xplorer
FX module connected.

![Parallel I/O connector](https://raw.githubusercontent.com/wiki/simias/psx-rs/images/psx-parallel-connectors.jpg)

Note that there's a little screw in lone hole at the back of the
Xplorer module that can be used to secure the module to the console
instead of putting stress on the connector inself.

* An Xplorer-FX. The FX is important, there are other versions out there which are significantly different. Maybe they work, maybe they don't, I can only vouch for the FX version. Also not all other versions have a parallel port to connect a PC which make them useless for our purposes.
* A PC running Windows (tested with Windows 7, should work with earlier versions). We'll only need windows for the initial flash, after that we'll be able to use the module from linux.
* The PC must have a *real* parallel port to connect to the Xplorer FX module. Either on the motherboard or a PCI/PCIe daughterboard. The cheap printer-to-USB dongles won't work, unfortunately (apparently they don't truly emulate a real parallel port, only the printer protocol or something like that). I'm using a "LogiLink PC-0013" card connected on a PCI slot. Linux recognizes it as `Parallel controller: MosChip Semiconductor Technology Ltd. PCI 9865 Multi-I/O Controller`.
* A parallel cable with DB25 connectors to connect the Xplorer FX module.