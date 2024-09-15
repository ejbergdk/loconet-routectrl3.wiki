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
| F_CPU=24000000UL | **`Mandatory`** Set to the CPU clock frequency. This project runs at 24 MHz |
| EXTXTAL | Set only if your hardware has the optional 32.768 kHz crystal mounted. Note: The Curiosity Nano board does have such a crystal |
| LNPACKET_SIZE_MAX=6 | Set this to limit the Loconet packet length to max 6 bytes. This saves ram space. Don't do it if you need support for long Loconet packets |
| LNPACKET_CNT=16 | Set to determine the maximum number of Loconet packets that can be processed at the same time. Defaults to 8 if not set |
| LNSTAT | Set to collect statistical data on Loconet communication. Read stat with shell command `ln s` |
| ROUTE_DEBUG | If set, debug info about route handling is printed on the serial shell. Handy when writing/testing new routes |
| FEEDBACK_ADR_MAX=192 | If set, limits the feedback address range to the given number. This can save some ram. Defaults to the full 4096 addresses if not set |
| SW_ADR_MAX=400 | If set, limits the switch address range to the given number. This can save some ram. Defaults to the full 2048 addresses if not set |
| MAXROUTES=250 | Defines how many routes are supported. Don't make this number too large, or you'll waste both ram and cpu processing power. Defaults to 200 if not set |

# Brief overview
Once you have cloned the repository and set up all of the above, you should be able to build the code without errors. If you then put it on an AVR, you'll find that it doesn't really do anything. This is not an error. This project (or at least the `main` branch, which is the one you should use) is an empty framework, ready for you to fill in whatever you want it to do on your train layout.

First you should verify that the code is actually running on the AVR. Connect a USB-serial (logic-level, not RS-232) cable to the serial pins. If you've used the Curiosity Nano board, the serial connection is already included in the debugger USB cable. Open a serial terminal and connect with 115200 baud, 8N1, and you should get a simple text shell. Type `help` to get a list of all the debug commands available.

Now you are ready to add the functionality you want. I recommend you add one or more new .c files that'll hold your code. This will make it easier to get future updates from this repo, without destroying your additions.

## Send a switch request
The most common action you likely is going to do, is to send a switch request to the Loconet bus. First you need to include route.h:  
`#include "route.h"`  
This include has most of the functionality you'll need to create routes and send commands to your layout. To send a switch request, use `route_send_sw(uint16_t adr, bool opt);`  
Example: Set switch (or signal) 28 to green:  
`route_send_sw(28, SW_G);`  
You can send many such requests right after each other. The requests will be queued up and sent with proper intervals in order not to overflow your command central. The `opt` parameter determines the switch direction (or signal aspect). You can use SW_R and SW_G.

## Send a feedback report
Similarly as sending a switch request, you can just as easily send a feedback report using `route_send_fb(uint16_t adr, bool opt);`  
Example: Report that feedback address 42 is occupied:  
`route_send_fb(42, FB_OCCUPIED);`  
Here, `opt` can be FB_OCCUPIED and FB_FREE.

## Event driven programming
Being able to send switch and feedback packets onto the Loconet bus is all fine, but we haven't talked about WHEN to do it. The general idea behind how to use this route controller, is that it only does some actions as a response to input coming from your layout. That could be incoming feedback from contact tracks, a control panel (such as Uhlenbrock Track Control) or even as commands typed in the debug shell.

### Do an action when receiving a feedback report
A simple example will be setting a signal to red when a train passes it. For this we need to listen to feedback reports from contact tracks on the layout. We can do that by including `fb_handler.h`. With this we can create callback functions that will be called when a given feedback address is activated. We need to write a function with all the actions we want performed, and then we need to indicate that this function is to be called when a given feedback report is received. This sounds complicated, bit it is not too bad. An example will show it much better than I can describe it in words:

Lets say we have a signal on address 56, and we want this to go to red when a train hits contact track 49. This is written like this:
```
#include "fb_handler.h"
#include "route.h"

// Function with the actions to do
static void lets_do_this(uint16_t num)
{
    // Set signal 56 to red
    route_send_sw(56, SW_R);
}

// Set up a monitor on feedback address 49 occupied, and call the function above when it happens
FEEDBACK_OCC(49, lets_do_this);
```
This is all that is needed. Let's go through it step by step:  
* First we include the two .h files needed. If you don't know C programming, you only do this once at the top of your .c file.
* Then we define a new function that has the actions we want to be done. In this case setting signal 56 to red. The name of the function can be whatever you like, but it must be a static void function and have a single uint16_t parameter. The parameter (here called `num`) will have the feedback address that caused the function to be called. This isn't used in this simple example, but it can be useful in more advanced scenarios where several different feedback addresses can call the same function.
* Finally `FEEDBACK_OCC` tells the compiler that we want the function "lets_do_this" to be called when contact track 49 becomes occupied. Similarly, if you want something to happen when the track is freed instead, you use `FEEDBACK_FREE` instead.

### Do an action when receiving a switch request
You can also do actions when receiving a switch request, just like when receiving a feedback report as described above. You need to include `sw_handler.h` and use SWITCH_REQ instead of FEEDBACK_OCC/FEEDBACK_FREE. Let's have a look at an example:
```
#include "route.h"
#include "sw_handler.h"

// Function with the actions to do
static void switch17_actions(uint16_t adr, bool dir)
{
    // Add whatever actions you like to perform here
}

// Set up a monitor on switch address 17, and call the function above when it happens
SWITCH_REQ(17, switch17_actions);
```
At first glance, this example is very similar to the previous feedback example, but there are a few important differences.  
The function must now take **two** parameters: A uint16_t holding the address that caused the function to be called, and a bool containing the direction the switch was commanded (SW_R / SW_G). Unlike for the feedback handler, which has separate FEEDBACK_OCC and FEEDBACK_FREE macros, the SWITCH_REQ macro calls the same function for both SW_R and SW_G, hence the need for the extra parameter.

## The route concept
Now we've reached the core functionality of this project: Routes.  
A route is the process of moving a train from one specific spot to another specific spot on your layout. Consider this simple station with two platforms (P1 and P2), one entry (A) and one exit (B):

![station1](images/station1.png)

There are 4 possible routes:
1. From A to P1
2. From A to P2
3. From P1 to B
4. From P2 to B
