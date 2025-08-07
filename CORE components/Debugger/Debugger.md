The debugger is used for various debugging purposes.

The debugger reserves bus 1. It takes care of profiling, crash recovery, crash detection, logging, and many more. It may be considered as the CORE's buddy, and has the highest privilege.

The Debugger is planned to be the main component supporting `lunatic --rescue` which loads only the debugger module.