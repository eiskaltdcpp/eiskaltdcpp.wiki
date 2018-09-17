The main tool what can be used to provide information about crash is debugger `gdb`:
* `sudo apt-get install gdb`

Information obtained when you run the client under a debugger will be useful only if the client has been compiled with debug information. If you are using Debian/Ubuntu install the package with debug information for `eiskaltdcpp-qt`:
* `sudo apt-get install eiskaltdcpp-qt-dbg`

If you don't use Debian/Ubuntu, and your Linux does not contain a package with debug information for `eiskaltdcpp-qt` you must compile `eiskaltdcpp-qt` from sources (see [Compiling from source](https://github.com/eiskaltdcpp/eiskaltdcpp/wiki/Compiling-from-source)).

Load program into `gdb`:
* `gdb eiskaltdcpp-qt`
* Advice: or use `gdb /other/path/eiskaltdcpp-qt` if program isn't installed, or path to binaries isn't provided by $PATH

**WARNING!** Make sure that the debug information is downloaded in `gdb` successfully, in this case the output of the above command should contain a line like this:

`Reading symbols from /path/to/eiskaltdcpp...done.`

If the debug information is not loaded line would look like this:

`Reading symbols from /path/to/eiskaltdcpp...(no debugging symbols found)...done.`

If debug information is not loaded then `gdb` output will be absolutely useless.

Then type `run` in `gdb` and wait for crash:
* `run`

If a GUI application crashes while running under `gdb`, it looks like window stops from redrawing its contents. If you have detected crash, type in `gdb`:
* `set logging file ~/bt.log`
* `set logging on`
* `thr a all bt full`

So after crash you:
* remember actions which lead to crash
* copy text from file ~/bt.log in https://gist.github.com/
* make [new issue](https://github.com/eiskaltdcpp/eiskaltdcpp/issues/) and attach link to https://gist.github.com/