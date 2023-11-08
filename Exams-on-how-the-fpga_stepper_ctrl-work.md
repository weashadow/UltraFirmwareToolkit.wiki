The current goal is get to know how to control stepper motor, the debug info is listed below. Next step is write a small program to send same value to `/dev/spidev0.0`
```
(gdb) break *0x4c258
Breakpoint 4 at 0x4c258
(gdb) continue
Continuing.
[Switching to Thread 529.604]

Thread 14 hit Breakpoint 4, 0x0004c258 in fpga_stepper_ctrl ()
(gdb) info reg
r0             0x0                 0
r1             0x320               800
r2             0x15e0              5600
r3             0x0                 0
r4             0x130600            1246720
r5             0xb01f8c24          2954857508
r6             0x1                 1
r7             0x0                 0
r8             0x320               800
r9             0xe611c             942364
r10            0x130600            1246720
r11            0x127a70            1210992
r12            0x4c258             311896
sp             0xb01f8bc8          0xb01f8bc8
lr             0x32364             205668
pc             0x4c258             0x4c258 <fpga_stepper_ctrl>
cpsr           0x0                 0
(gdb) break *0x4bcf8
Breakpoint 5 at 0x4bcf8
(gdb) continue
Continuing.

Thread 14 hit Breakpoint 5, 0x0004bcf8 in fpga_send_extend_cmd ()
(gdb) break *0x4ba60
Breakpoint 6 at 0x4ba60
(gdb) continue
Continuing.

Thread 14 hit Breakpoint 6, 0x0004ba60 in fpga_spi_write ()
(gdb) info reg
r0             0xb01f89a0          2954856864
r1             0x8                 8
r2             0x0                 0
r3             0x1                 1
r4             0x6                 6
r5             0xb01f8bb0          2954857392
r6             0x1                 1
r7             0x0                 0
r8             0x320               800
r9             0xe611c             942364
r10            0x130600            1246720
r11            0x127a70            1210992
r12            0xb01f89a8          2954856872
sp             0xb01f89a0          0xb01f89a0
lr             0x4bd54             310612
pc             0x4ba60             0x4ba60 <fpga_spi_write>
cpsr           0x0                 0
(gdb) break *0x52250
Breakpoint 7 at 0x52250
(gdb) continue
Continuing.

Thread 14 hit Breakpoint 7, 0x00052250 in spi_write ()
(gdb) info reg
r0             0x12                18
r1             0xb01f89a0          2954856864
r2             0x8                 8
r3             0x12b7f8            1226744
r4             0x6                 6
r5             0xb01f8bb0          2954857392
r6             0x1                 1
r7             0x0                 0
r8             0x320               800
r9             0xe611c             942364
r10            0x130600            1246720
r11            0x127a70            1210992
r12            0xb01f89a8          2954856872
sp             0xb01f89a0          0xb01f89a0
lr             0x4bd54             310612
pc             0x52250             0x52250 <spi_write>
cpsr           0x0                 0
```