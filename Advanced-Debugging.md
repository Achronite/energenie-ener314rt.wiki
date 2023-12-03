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
