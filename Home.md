Header-only [NBD (Network Block Device)](https://github.com/NetworkBlockDevice/nbd/blob/master/doc/proto.md) server and client for Arduino. See the [README](https://github.com/pschatzmann/TinyNBD) for an introduction and installation.

The API of all classes is documented in the [Doxygen class documentation](https://pschatzmann.github.io/TinyNBD/).

- [NBD Server](NBD-Server): exporting storage, block devices, server example and Linux/qemu clients.
- [NBD Client](NBD-Client): API and example for reading and writing an export from an Arduino.
- [Configuration](Configuration): compile-time limits, buffer size, timeout and namespace options.
- [TinyFATFS](TinyFATFS): how the TinyFATFS library relates to this one: `NBDClientIO` (NBD as a FAT drive) and [`FatIOBlockDevice`](https://pschatzmann.github.io/TinyNBD/classnbd_1_1_fat_i_o_block_device.html) (a FAT drive as an NBD export).
- [LittleFS](LittleFS): sharing static files from a LittleFS flash partition that is uploaded with the sketch (recommended, read-only), and mounting an export with [`NBDLittleFS`](https://pschatzmann.github.io/TinyNBD/classnbd_1_1_n_b_d_little_f_s.html) or littlefs-fuse.
- [Usage Notes](Usage-Notes): SD card access, flash wear, performance and security. Read this before using the library.
- [Accessing an Export from Several Machines](Accessing-an-Export-from-Several-Machines): what is safe when several clients share an export, and how to set this up.
- [Running on the Desktop](Running-on-the-Desktop): running the library on Linux, macOS and Windows with the Arduino Emulator; CMake build, desktop examples, tests and [`DesktopFileBlockDevice`](https://pschatzmann.github.io/TinyNBD/classnbd_1_1_desktop_file_block_device.html).
