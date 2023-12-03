# Dependant node.js module 'energenie-ener314rt' FAQ
## Advanced Debugging
If, after trying the application level debugging in [mqtt-energenie-ener314rt](https://github.com/Achronite/mqtt-energenie-ener314rt/wiki) you are still unable to determine the problem, advanced logging can be enabled but this does require a recompilation of this dependent module.

The logging operates on 2 levels, configured in the file (file: [trace.h](https://github.com/Achronite/energenie-ener314rt/blob/master/C/energenie/trace.h)). This file will be in the `node-modules/energenie-ener314rt/C/energenie` directory from your installation directory.

In the `trace.h` file you will find these lines:
```
// uncomment next line to enable trace debug
//#define TRACE_POSIX
//#define FULLTRACE
```
To enable advanced debugging:
1. Install node-gyp  `sudo install -g node-gyp`.
2. Edit the `trace.h` file and remove the '//' from the TRACE_POSIX line.
3. cd to base directory of the dependent node_module:
e.g. `cd ~/mqtt-energenie-ener314rt/node_modules/energenie-ener314rt`.
4. Recompile `energenie-ener314rt` by: `node-gyp configure build`.
5. Restart the mqtt application (either the service or locally dependent upon your installation)

There is also a mode FULLTRACE which gives a ton more info, you can remove the comments from that line as well if just removing TRACE_POSIX isn't enough.

If you find any code issues, report them in the Issues section.

## SPI Driver
This node module accesses to add-on ENER314-RT card using the SPI interface on the raspberry pi.  It has two ways of doing this.
1) Via the software SPI driver written by @whaleygeek for the original pyenergenie code.
2) Using the linux hardware based SPI driver known as spidev.

It is strongly recommended that you use the hardware based driver.

The application attempts to open spidev on start-up, if it has not been enabled it falls back to using the software driver. The hardware SPI driver is enabled using `sudo raspi-config` choosing Interface Options and SPI. Do this whilst this software is not running. The driver in use is reported within the log on startup.

NOTE: The software SPI driver no longer works on the raspberry pi 5.

### Error: can't open /dev/gpiomem or /dev/mem

This error means that the board cannot be found using the SPI interface using either of the two methods above.  It could be faulty hardware or an issue with your install.  Try re-enabling the hardware SPI driver using `sudo raspi-config` and rebooting first.

### rpi-update error
Sometimes running `rpi-update` can cause an [issue](https://github.com/Achronite/mqtt-energenie-ener314rt/issues/59) with spidev.

It can be fixed by running:

```
sudo apt update
sudo apt install --reinstall raspberrypi-bootloader raspberrypi-kernel
```
This reinstalls the latest supported kernel/bootcode
