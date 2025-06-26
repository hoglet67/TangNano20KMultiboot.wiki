## Introduction

This project is a build system for a Acorn 8-bit multiboot image for the Tang Nano 20K that includes:
* Core 0 - BeebFpga (Master)
* Core 1 - BeebFpga (Beeb)
* Core 2 - ElectronFpga
* Core 3 - AtomFPGA

In the [releases](/hoglet67/TangNano20KMultiboot/releases) section you will find a set of pre-built images.

## Switching cores

The boot button on the Tang Nano 20K is used to switch between cores:
* a long press will switch to the next core
* a short press will switch to the default core

## Jumpers

The jumpers are used as follows:

Config-0 and Config-1 set the default core on power up, or when btn1 is pressed:

| Config-0 | Config-1 | Core                       |
| -------- | -------- | -------------------------- |
| on       | on       | Core 0 - BeebFpga (master) |
| off      | on       | Core 1 - BeebFpga (beeb)   |
| on       | off      | Core 2 - ElectronFpga      |
| off      | off      | Core 3 - AtomFPGA          |

Config-0 and Config-1 set the co processor type:

| Config-2 | Config-3 | Coprocessor     |
| -------- | -------- | --------------- |
| off      | off      | Disabled        |
| off      | on       | Disabled        |
| on       | off      | Internal 6502   |
| on       | on       | External PiTube |

Internal vs External is currently only supported on the BeebFpga cores.

Config-4 and Config-5 set the display type:

| Config-4 | Config-5 | Display type |
| -------- | -------- | ------------ |
| off      | off      | HDMI - auto  |
| off      | on       | HDMI - 16:9  |
| on       | off      | HDMI - 4:3   |
| on       | on       | DVI          |

Note: the Atom and Electron cores don't currently support aspect ration signalling.



