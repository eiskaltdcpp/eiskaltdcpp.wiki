First, go to the directory where you prefer to store source code:
* `cd /the/directory/you/want/to/store/sources/`

Perform the following command to obtain latest sources snapshot:
* `git clone https://github.com/eiskaltdcpp/eiskaltdcpp.git`

Now you should change your current directory to one containing sources:
* `cd eiskaltdcpp`

Next create and go into a build directory:
* `mkdir -p build && cd build`

If you are using Debian/Ubuntu install all the required dependencies (list of all required dependencies is given in the file [INSTALL](https://raw.githubusercontent.com/eiskaltdcpp/eiskaltdcpp/master/INSTALL)):
* `sudo apt-get build-dep eiskaltdcpp`
* `sudo apt-get install qtmultimedia5-dev`
* `sudo apt-get install libboost-all-dev`
* `sudo apt-get install libqt5webkit5-dev qttools5-dev-tools libqt5svg5-dev qtmultimedia5-dev`

Run the cmake-utility, it would locate all the libraries required and generate a Makefile:
* `cmake -DCMAKE_BUILD_TYPE=Debug ..`
* Advice: If you need the assembly without debug info use: `-DCMAKE_BUILD_TYPE=Release`
* Advice: If you need the assembly with certain features disabled by default, you have to enable them by using special cmake-flags (flags description is given in the file [INSTALL](https://raw.githubusercontent.com/eiskaltdcpp/eiskaltdcpp/master/INSTALL))

Run make (for 2-core processor):
* `make -j2`

If the program is successfully assembled, then you can install it (but not necessarily):
* `sudo make install`