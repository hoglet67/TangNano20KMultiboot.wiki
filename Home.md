Welcome to the TangNano20KMultiboot wiki!

This project is a build system for a Acorn 8-bit multiboot image for the Tang Nano 20K that includes:
* Core 0 - BeebFpga (Master)
* Core 1 - BeebFpga (Beeb)
* Core 2 - ElectronFpga
* Core 3 - AtomFPGA

In the [releases](/hoglet67/TangNano20KMultiboot/releases) section you will find a set of pre-built images.

The boot button on the Tang Nano 20K is used to switch between cores:
* a long press will switch to the next core
* a short press will switch to the default core

The default core is set using the Config-0 and Config-1 jumpers on the Tang Nano 20K Dock

| Config-0 | Config-1 | Core                       |
| -------- | -------- | -------------------------- |
| on       | on       | Core 0 - BeebFpga (master) |
| off      | on       | Core 1 - BeebFpga (beeb)   |
| on       | off      | Core 2 - ElectronFpga      |
| off      | off      | Core 3 - AtomFPGA          |


