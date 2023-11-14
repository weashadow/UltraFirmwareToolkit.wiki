The stock firmware (Chitu) can be extracted using this repository's program. After extraction, the firmware is located at `scripts/customer/resources/chitu`. It can then be reverse-engineered using Ghidra.

Understanding the Chitu program isn't easy, even with the help of a reverse engineering tool, due to many function pointers. However, it's possible to use gdb to observe how it actually works. Download [gdb](https://github.com/marcinguy/arm-gdb-static) and place it in the USB storage or internal storage. Then, use `gdbserver --attach 0.0.0.0:3333 pid` to start a gdb server. Subsequently, on a host computer, run `gdb`, followed by `set arch armv7` and `target remote ipaddress:3333` to connect to the gdb server.

Now, you can add breakpoints and observe how the program operates.