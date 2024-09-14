# Getting the software
This repository uses submodules. Add --recurse-submodules when cloning the project:
```
git clone --recurse-submodules https://github.com/ejbergdk/loconet-routectrl3.git
```
If you have already cloned this repo without --recurse-submodules, run this command:
```
git submodule update --init --recursive
```

# Building the software
## Using Microchip Studio 7
The easiest way to build the software (on Windows), is with Microchip Studio 7. If you don't have it installed already, when asked, you only need to install support for AVR 8-bit MCU using AVR-GCC. There is no need to install anything else (apart from a device pack after the setup is complete).  
Once Studio 7 is up and running, make sure you have the appropriate Device Pack installed within Studio 7 (Tools -> Device Pack Manager -> Install the newest AVR-Dx_DFP pack). When installed, restart Studio 7 (only needed after installing new device packs).

Open the project solution file `loconet-routectrl3.atsln` in Studio 7, and you should be all set.

## Other ways
If running on anything else than Windows, you are more or less on your own. Hopefully you know how to do this already. You should use AVR-GCC, and you'll need to know this:  
This project uses a custom linker script ([avrxmega4.x](https://github.com/ejbergdk/loconet-routectrl3/blob/main/routectrl3/avrxmega4.x)) that you'll need to inform the linker about. This is done with the command line option `-T <linkerfile>`.

## Preprocessor macro defines
Some preprocessor macros must be set globally (with the `-D` command line option, or in Studio 7 `Debug -> routectrl3 Properties -> Toolchain -> AVR/GNU C Compiler -> Symbols`). Others are optional. Here is a list of the most important ones:

| Macro | Description |
| --- | --- |
| F_CPU=24000000UL | (Mandatory) Set to the CPU clock frequency. This project runs at 24 MHz |
| EXTXTAL | Set only if your hardware has the optional 32.768 kHz crystal mounted |
| LNPACKET_SIZE_MAX=6 | Set this to limit the Loconet packet length to max 6 bytes. This saves ram space. Don't do it if you need support for long Loconet packets |
| LNPACKET_CNT=16 | Set to determine the maximum number of Loconet packets that can be processed at the same time. Defaults to 8 if not set |
| LNSTAT | Set to collect statistical data on Loconet communication. Read stat with shell command `ln s` |
| ROUTE_DEBUG | If set, debug info about route handling is printed on the serial shell. Handy when writing/testing new routes |
| FEEDBACK_ADR_MAX=192 | If set, limits the feedback address range to the given number. This can save some ram. Defaults to the full 4096 addresses if not set |
| SW_ADR_MAX=400 | If set, limits the switch address range to the given number. This can save some ram. Defaults to the full 2048 addresses if not set |

# Brief overview
tbd

# Library reference
tbd
