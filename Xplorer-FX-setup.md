# Xplorer FX setup

![Setup](https://raw.githubusercontent.com/wiki/simias/psx-rs/images/xplorer-setup.jpg)

## Introduction

This document will attempt to document the process of setting up a Playstation console with an Xplorer module connected to a computer using a parallel cable. Using this setup it's possible to run custom code on the console and write emulator tests, homebrew, dumping memory cards etc...

## Shopping list

![Shopping list](https://raw.githubusercontent.com/wiki/simias/psx-rs/images/xplorer-shoppinglist.jpg)

* An early "fat" playstation with a parallel port (later fat models and PSOnes don't have the parallel port and can't be used for our purpose),
* An Xplorer-FX. The FX is important, there are other versions out there which are significantly different. Maybe they work, maybe they don't, I can only vouch for the FX version.
* A PC running Windows (tested with Windows 7, should work with earlier versions). We'll only need windows for the initial flash, after that we'll be able to use the module from linux.
* The PC must have a *real* parallel port to connect to the Xplorer FX module. Either on the motherboard or a PCI/PCIe daughterboard. The cheap printer-to-USB dongles won't work, unfortunately (apparently they don't truly emulate a real parallel port, only the printer protocol or something like that). I'm using a "LogiLink PC-0013" card connected on a PCI slot. Linux recognizes it as `Parallel controller: MosChip Semiconductor Technology Ltd. PCI 9865 Multi-I/O Controller`.
* A parallel cable with DB25 connectors to connect the Xplorer FX module.