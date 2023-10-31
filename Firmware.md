## Flashing controller

For this operation you need J-Link clone programmer, like this:

![Image of programmator](https://i.imgur.com/nZcdqkH.jpg)

**[Aliexpress 5.49$](https://aliexpress.com/item/32669702891.html)**

## Unlocking controller

First of all download and install [SEGGER J-Link **6.70b**](https://www.segger.com/downloads/jlink/#J-LinkSoftwareAndDocumentationPack)

And download [J-Flash project](https://github.com/Ladniy/TK44/releases/download/v1.2.0/tk44_project.jflash)

![Image of J-Flash](https://i.imgur.com/0X5wmET.png)

* Connect programmer's pins (best way to do it - solder them directly) **VCC, GND, SWC, SWD** to PCB's pins (same pins, marked by silkscreen).
  * Also, you can connect only SWC and SWD pins, in this case power PCB via USB-C **(please, make sure that battery not installed and power switch in OFF positon)**.
  * Be careful, don't shortcut any of wires.
* Connect programmer to PC via USB cable.
* Open JFlash.
* Choose **Open recent project** and choose project file, that you download earlier.
* Click **Start J-Flash**.

**After that:**

* Connect to controller: Target --> Connect
* After succesfull connect: Target --> Disconnect

## Bootloader

Download [TK44 bootlader](https://github.com/Ladniy/TK44/releases/download/v1.0.0/tk44_bootloader.hex)

Move bootlader hex file into root directory (as example: disk C: for windows)

![Image of J-Flash Lite](https://i.imgur.com/kco8mwP.png)

* Open JFlashLite, select NRF52840_XXAA if it doesn't at program start.
* Select bootloader and press Program Device, wait for flashing.

## Building Firmware

I've created special repository for more convenience:

[TK44 ZMK Firmware](https://github.com/Ladniy/tk44-zmk-config)

Use the instructions described in this repository

## Flashing Firmware

* After flashing controller you need to download ZMK firmware file:
  * [ZMK firmware](https://github.com/Ladniy/TK44/releases/download/v1.2.0/tk44-zmk.uf2)
* Move file from download folder to a directory of your choice for easy access.
* Connect PCB through USB Type-C.
* Move tk44-zmk.uf2 file into opened explorer window (just like moving files to a USB flash drive).

**After this you can freely connect your TK44 keyboard to PC!**

## References

[Joric's flashing instuction (a lot of variants)](https://github.com/joric/nrfmicro/wiki/Bootloader)

[luantty2 flashing instruction](https://github.com/luantty2/nRF52840-instruction#%E6%A8%A1%E5%9D%97%E7%83%A7%E5%BD%95%E5%9B%BA%E4%BB%B6%E5%89%8D%E7%9A%84%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C)
