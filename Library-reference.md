Under construction. Please be patient.

# Initial remarks
Most of the software blocks described here has two common functions, a xxx_init(void) and a xxx_update(void).  
The init function is called once at startup, before interrupts are enabled, and is used to initialize local variables, set up peripherals etc.  
The update function is called continuously from the mainloop, and is used to do a bit of work in the software block. The entire system relies on these calls to xxx_update doesn't take up too much time each. This way we can make a program that feels like it is multitasking, without using an actual operating system.  
The xxx_init and xxx_update functions won't be described individually below.

# collision_check.c / .h
Collision checker.  
When a collision happens on the Loconet bus, this little utility makes a 250 ms long pulse on port D3. Connect a LED (and series resistor) to this port to get a visual indication of these collisions. If this LED flashes a lot, then there is a problem with Loconet.  
This is in no way essential to the operation of the rest of the software. It can be removed if desired.

# fb_handler.c / .h
tbd

# main.c
The main entry point.
## int main(void)
Main is the start of the entire program. It sets up the internal clock to 24 MHz, and, if configured, enables the external 32.768 kHz crystal. Then it initializes other parts of the software, enables interrupts and finally runs the mainloop.

# mmi.c / .h
tbd

# route.c / .h
tbd

# route_cmd.c
tbd

# route_queue.c / .h
tbd

# sw_handler.c / .h
tbd

# switch_queue.c / .h
tbd

# term.c / .h
Debug terminal.  
This takes care of the UART communication for the debug shell. Everything written to stdout (like printf) is buffered up here and sent out the serial port. Incoming serial data is read and put together to a command line, which is then sent to `lib/avr-shell-cmd/cmd.c` (a submodule) that'll try to locate and execute the command.

# test_cmds.c
Various test commands.  
A collection of test commands that didn't naturally belong anywhere else. Mostly they are leftovers from earlier software development. They can (and probably should) be deleted some day.
## void inCmd(uint8_t argc, char *argv[])
Debug command to send an OPC_INPUT_REP to Loconet.
## void swCmd(uint8_t argc, char *argv[])
Debug command to send an OPC_SW_REQ to Loconet.
## void timeCmd(uint8_t argc, char *argv[])
Debug command to measure the execution time of another debug command. Just put `time` in front of the command to measure. Execution time is given in ticks (see ticks.c).

# ticks.c / .h
tbd

# timer.c / .h
tbd
