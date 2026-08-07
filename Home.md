## Introduction

This project is a build system for an "8-bit Acorn" FPGA multiboot image for the [TangNano20K Dock](https://github.com/hoglet67/TangNano20KDock) that includes:
* Core 0 - Beeb
* Core 1 - Master
* Core 2 - Electron
* Core 3 - Atom

In the [releases](/hoglet67/TangNano20KMultiboot/releases) section you will find a set of pre-built images.

## Configuring the clocks

Please follow the instructions on the [BeebFPGA](https://github.com/hoglet67/BeebFpga/wiki/Tang-Nano-20K#programming-the-ms5351-clock-generator) wiki to configure the MS5351 clock generator on the Tang Nano 20K.

## Programming the multiboot image

The release ZIP includes four variants of the multiboot image
```
$ unzip -l 20250626_30ed265a.zip 
Archive:  20250626_30ed265a.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
  6291456  2025-06-26 16:46   tang20k_debugger_pitube/multiboot_cores_and_roms.bin
  6291456  2025-06-26 16:46   tang20k_debugger_vga/multiboot_cores_and_roms.bin
  6291456  2025-06-26 16:43   tang20k_nodebugger_pitube/multiboot_cores_and_roms.bin
  6291456  2025-06-26 16:43   tang20k_nodebugger_vga/multiboot_cores_and_roms.bin
---------                     -------
 25165824                     4 files
```

These differ in two respects:
- whether the ICE-6502 debugger is included
- whether they allow use of the PiTube or VGA (these being mutually exclusive on the TangNano20K Dock)

You need to program one of these images into FLASH using [openFPGALoader](https://github.com/trabucayre/openFPGALoader) or the [Gowin programmer](https://www.gowinsemi.com/en/support/download_eda/) software.

Use the following options when programming with openFPGAloader:
```
$ openFPGALoader -b tangnano20k -f multiboot_cores_and_roms.bin
```

Use the following options when programming in the Gowin programmer (GUI).
* External FLASH
* Operation: exFlash C Bin Erase,Program thru GAO-Bridge
* Device: Generic FLASH
* Start Address: 0x000000
* Firmware/binary file: multiboot_cores_and_roms.bin

It takes about 5 minutes to program the FLASH.

## Jumpers

The jumpers are used as follows:

Config-0 and Config-1 set the default core on power up (or when button S1 is pressed):

| Config-0 | Config-1 | Core |  Machine |
| -------- | -------- | -----|--------- |
| off      | off      | 0    | Beeb     |
| on       | off      | 1    | Master   |
| off      | on       | 2    | Electron |
| on       | on       | 3    | Atom     |

Config-2 controls the co processor type:

| Config-2 | Coprocessor     |
| -------- | --------------- |
| off      | Disabled        |
| on       | Enabled         |

On the PiTube builds, Config-3 selects between the internal and external co processors:

| Config-3 | Coprocessor      |
| -------- | ---------------- |
| off      | Internal 6502    |
| on       | External PiTube  |

This is currently only implemented on the Beeb/Master cores.

On the VGA builds, Config-3 sets the DSub video format:

| Config-3 | DSub Video Format |
| -------- | ----------------- |
| off      | sRGB (576i)       |
| on       | VGA (720x576p50)  |

This is currently only implemented on the Beeb, Master and Electron cores.

Config-4 sets the HDMI video format:

| Config-4 | HDMI Video Format |
| -------- | ----------------- |
| off      | HDMI              |
| on       | DVI               |

Config-5 controls what the USB UART is attached to on the Debugger builds:

| Config-5 | USB UART     |
| -------- | ------------ |
| off      | Debugger     |
| on       | Serial       |

On PCB v1.01 and v1.02 there are two additional Config Jumpers:

| Config-6 | Joystick 1   |
| -------- | ------------ |
| off      | Analog       |
| on       | Switched     |

| Config-7 | Joystick 2   |
| -------- | ------------ |
| off      | Analog       |
| on       | Switched     |

## Buttons

There are three buttons on the Tang Nano 20K labelled S1, S2 and UPDATE

The S1 button will simulate a power up reset, reloading the default core set by the jumpers

The S2 button function varies by core:
* On the Beeb and Master cores, this button acts as a config modifier for F1..F10 (as does Ctrl-Alt)
* On the Electon and Atom cores, this button toggles between HDMI and DVI modes

The UPDATE button will switch between cores:
* a long press will switch to the next core
* a short press will switch to the default core

Alternatively, to change cores you can change the jumpers and press S1.

## BL616 firmware dependencies

There are several versions of the Tang Nano 20K BL616 microcontroller firmware with differences that affect the operation of the UPDATE button used to switch cores:
- the old (20230306) firmware enables a pullup of ~30K
- the new (20241223 and 20250303) firmware enables a pulldown of ~30K
- there are [other versions](https://wiki.sipeed.com/hardware/en/tang/common-doc/update_debugger.html) that we have not tested

If you have have the 20230306 firmware it's necessary to add a 15K pulldown directly across jumper J5 (KeyConfig) to counter the effect of the pull up enabled by that firmware version:
![image](https://github.com/user-attachments/assets/19999d27-0358-4520-bd55-167fef752acc)

Without this, the system will only boot to Core 0 (the Beeb).

To identify the BL616 firmware version:

* On linux: the firmware version appears as the SerialNumber in the below output:
```
$ dmesg | grep -2 FRIEND
[    3.170027] usb 3-3.4: New USB device found, idVendor=0403, idProduct=6010, bcdDevice= 5.00
[    3.170029] usb 3-3.4: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[    3.170029] usb 3-3.4: Product: 20K's FRIEND
[    3.170030] usb 3-3.4: Manufacturer: SIPEED
[    3.170030] usb 3-3.4: SerialNumber: 2023030621
```
* On windows: in DeviceManager find the USB Serial device and look at the parent property in the detail tab:
![image](https://github.com/user-attachments/assets/0d90314d-0c7e-4e58-938d-64393cada52f)

## SD Card Image

There is a sample SD card image [here](https://github.com/hoglet67/TangNano20KMultiboot/releases/download/release_7/multi_disk_image.zip).

This image includes two partitions with different file systems.

The first partition (800MB) is formatted with a FAT32 file system that includes:
* a BEEB.MMB file with two chunks
   * a Beeb/Master games archive (accessed with *DBASE 0)
   * a Electron games archive (accessed by *DBASE 1) 
* a copy of the latest Atom Software Archive

The second partition (1GB) is formatted with an ADFS file system that includes:
* a DOS Plus 2.1 installation
* a Panos 1.4 installation

To use this disc image it needs to be:
* unzipped to give a multi_disk_image.img file
* written to a 2GB (or larger) SD card using a tool like the [Raspberry Pi Imager](https://www.raspberrypi.com/software)

## Further information

For more information on the TangNano20K Dock see the following:
* the [TangNano20K Dock thread on stardot](https://stardot.org.uk/forums/viewtopic.php?t=31187)

That's probably the best place to raise questions about this multiboot image.

For more information on AtomFpga see the following:
* the [AtomFpga thread on stardot](https://stardot.org.uk/forums/viewtopic.php?t=6313) (started in 2013!)

For more information on ElectronFpga see the following:
* the [ElectronFpga thread on stardot](https://stardot.org.uk/forums/viewtopic.php?t=9911)

For more information on BeebFpga see the following:
* the [BeebFpga thread on stardot](https://stardot.org.uk/forums/viewtopic.php?t=10295)
* the [BeebFpga TangNano20K wiki page](https://github.com/hoglet67/BeebFpga/wiki/Tang-Nano-20K)

[Release Download Statistics](https://tooomm.github.io/github-release-stats/?username=hoglet67&repository=TangNano20KMultiboot)

