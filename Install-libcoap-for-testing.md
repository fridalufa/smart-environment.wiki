# Install libcoap

To test coap requests to the native nodes you need a coap client. A tool similar to wget is provided by the libcoap.
There are no binaries available for Ubuntu, so we have to build it ourselves, which is pretty straight forward except for one small issue. In the home directory of the VM issue the following commands:

- Fetch the repository: `git clone https://github.com/obgm/libcoap.git`
- Change into the directory: `cd libcoap`
- Create the build scripts: `./autogen.sh`
- Configure the build: `./configure --disable-documentation`
- Make sure, that the linker library path is set correctly. Check the output of `echo $LD_LIBRARY_PATH`
  - If the output is empty issue: `export LD_LIBRARY_PATH=/usr/local/lib`. You may also want to add this line to your `.bashrc`, otherwise you won't be able to use the coap client when you start a new session.
- Run `make`
- Install everything with `sudo make install`

This should give you the `coap-client` command at hand!