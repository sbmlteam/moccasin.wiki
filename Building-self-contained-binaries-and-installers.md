MacOS
-----

Currently, we build binaries for macOS 10.12 (Sierra) and 10.13 (High Sierra). The process is automated through the use of a simple [Makefile](https://github.com/sbmlteam/moccasin/blob/master/Makefile) at the top level of the MOCCASIN source directory. To use it:

1. Start a virtual machine for the desired operating system
2. Change directory to the MOCCASIN source directory
3. `make clean`
4. `make`

If there are no problems, the installer will be left in the `dist` subdirectory.

Linux
-----

Linux builds are much like Mac builds, and use the same [Makefile](https://github.com/sbmlteam/moccasin/blob/master/Makefile) at the top level of the MOCCASIN source directory. To use it:

1. Start a virtual machine for the desired operating system
2. Change directory to the MOCCASIN source directory
3. `make clean`
4. `make`

If there are no problems, the installer will be left in the `dist` subdirectory.

Windows
-------
