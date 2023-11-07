### SYSFS
After some echo/cat, turns out:
1. /sys/class/pwm/pwm0 is used for control UV light
2. /sys/class/pwm/pwm2 is used for control chassis fan
3. /sys/class/pwm/pwm3 is used for beep 

### Data dumped from onboard UART

## Hardware wiring 
Upon opening the chassis of the Saturn 3 Ultra, a UART port was discovered. After connecting it with a UART/USB converter as shown below and powering up the printer (see image below), several messages were dumped.

![IMG_5170](https://github.com/arsi-apli/UltraFirmwareToolkit/assets/10401396/74f9b9c2-a927-43fd-9c32-bfde76060955)


<details>
  <summary>Click to expand</summary>
  
  ```
   picocom v3.1

port is        : /dev/tty.usbserial-1140
flowcontrol    : none
baudrate is    : 115200
parity is      : none
databits are   : 8
stopbits are   : 1
escape is      : C-a
local echo is  : no
noinit is      : no
noreset is     : no
hangup is      : no
nolock is      : no
send_cmd is    : sz -vv
receive_cmd is : rz -vv -E
imap is        :
omap is        :
emap is        : crcrlf,delbs,
logfile is     : none
initstring     : none
exit_after is  : not set
exit is        : no

Type [C-a] [C-h] to see available commands
Terminal ready

IPL g75a3331
D-1d
HW Reset
0a968360  00000000
Resume? N, addr 00000000
miupll_166MHz
miu_bw_set
utmi_1_init done
utmi_2_init done
utmi_3_init done
usbpll init done......
CPU=1000Mhz
cpupll init done
SPI 54M
clk_init done
P1 USB_rterm trim=0x0001
P1 USB_HS_TX_CURRENT trim=0x0001
P2 USB_rterm trim=0x0001
P2 USB_HS_TX_CURRENT trim=0x0002
P3 USB_rterm trim=0x0001
P3 USB_HS_TX_CURRENT trim=0x0002
PM_vol_bgap trim=0x0004
GCR_SAR_DATA trim=0x0192
ETH 10T output swing trim=0x0000
ETH 100T output swing trim=0x0000
ETH RX input impedance trim=0x0000
ETH TX output impedance trim=0x0001
MIPI_HS_RTERM trim=0x0001
MIPI_LP_RTERM trim=0x0000
64MB
BIST0_0001-OK
Enable MMU and CACHE
Load IPL_CUST from SPINAND
QUAD MODE ENABLE
Checksum OK

IPL_CUST gabf224a
runUBOOT()
runUBOOT()
[SPINAND]
SPI 54M
Load UBOOT from SPINAND
 -Verify UBOOT CRC32 passed!
 -Decompress UBOOT XZ
  decomp_size=0x000aa234
Disable MMU and D-cache before jump to UBOOT�

U-Boot 2015.01 (Sep 05 2023 - 12:01:10), Build: jenkins-PPL_100-PACKAGE-OS-1789

Version: I2gc8dfcad
[WDT] Enalbe WATCHDOG 10s
       Watchdog enabled
I2C:   ready
DRAM:
WARNING: Caches not enabled
SPINAND: _MDrv_SPINAND_GET_INFO: Found SPINAND INFO
(0xC8) (0x1)
SPINAND: board_nand_init: CIS contains part info
128 MiB
MMC:   MStar SD/MMC: 0
In:    serial
Out:   serial
Err:   serial
Net:   No ethernet found.
Saving Environment to NAND...
Erasing redundant NAND...
Erasing at 0x4a0000 -- 100% complete.
Writing to redundant NAND... OK
env_dispout = SLM40_480x800
gpio debug MHal_GPIO_Pad_Set: pin=59
gpio debug MHal_GPIO_Pad_Set: pin=17
gpio debug MHal_GPIO_Pad_Set: pin=18
Saving Environment to NAND...
Erasing NAND...
Erasing at 0x460000 -- 100% complete.
Writing to NAND... OK
(Re)start USB 0...
Check USB port[0]:
[USB] usb_lowlevel_init++
[USB] USB EHCI LIB VER: 2018.01.12
[USB] Port 0 is Enabled
[USB] TV_usb_init (UTMI Init) ++
[USB] UTMI Base 1f284200
[USB] UHC Base 1f284800
[USB] USBC Base 1f284600
[USB] BC Base 1f284400
[USB] config miu select [70] [f8] [ef] ][ef]
[USB] enable miu lower bound address subtraction
[USB] init squelch level 0x2
[USB] TV_usb_init--
[USB] Usb_host_Init++
[USB] Async base addr: 0x3eb9d80
[USB] Reg 0x28: 0x9d80 0x3eb
[USB] disable run
[USB] Host Speed:2
[USB] enable aynch
[USB] Usb_host_Init--
[USB] usb_lowlevel_init--
scanning bus for devices...
[USB] interface[0] conf:1 value 8:
1 USB Device(s) found
       scanning usb for storage devices... [USB] no_of_ep: 2
[USB] find bulk ep: 0
[USB] find bulk ep2: 1

[USB] bulk max packet size: ep(in) 0x200, ep2(out) 0x200
[USB] bulk0 is in
max USB Storage Device reached: 1 stopping
1 Storage Device(s) found
reading ChituUpgrade.bin
** Unable to read file ChituUpgrade.bin **
(Re)start USB 1...
Check USB port[1]:
[USB] usb_lowlevel_init++
[USB] USB EHCI LIB VER: 2018.01.12
[USB] Port 1 is Enabled
[USB] TV_usb_init (UTMI Init) ++
[USB] UTMI Base 1f284a00
[USB] UHC Base 1f285000
[USB] USBC Base 1f284e00
[USB] BC Base 1f284c00
[USB] config miu select [70] [f8] [ef] ][ef]
[USB] enable miu lower bound address subtraction
[USB] init squelch level 0x2
[USB] TV_usb_init--
[USB] Usb_host_Init++
[USB] Async base addr: 0x3eb9d80
[USB] Reg 0x28: 0x9d80 0x3eb
[USB] disable run
[USB] Host Speed:2
[USB] enable aynch
[USB] Usb_host_Init--
[USB] usb_lowlevel_init--
scanning bus for devices...
[USB] interface[0] conf:1 value e0:
1 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found

NAND read: device 0 offset 0x4e0000, size 0x60000
Time:36924 us, speed:10649 KB/s
 393216 bytes read: OK

NAND read: device 0 offset 0x540000, size 0x1d7ab8
Time:163483 us, speed:11817 KB/s
 1931960 bytes read: OK
##  Booting kernel from Legacy Image at 22000000 ...
   Image Name:   MVX4##I2M#gc8dfcad42KL_LX409##[B
   Image Type:   ARM Linux Kernel Image (lzma compressed)
   Data Size:    1931896 Bytes = 1.8 MiB
   Load Address: 20008000
   Entry Point:  20008000
   Verifying Checksum ... OK
-usb_stop(USB_PORT0)
-usb_stop(USB_PORT1)
-usb_stop(USB_PORT2)
   Uncompressing Kernel Image ...
[XZ] !!!reserved 0x21000000 length=0x 1000000 for xz!!
   XZ: uncompressed size=0x3de000, ret=7
OK
atags:0x20000000

Starting kernel ...

Booting Linux on physical CPU 0x0
Linux version 4.9.84 (root@VHS-SZL-0041) (gcc version 8.2.1 20180802 (GNU Toolchain for the A-profile Architecture 8.2-2018-08 (arm-rel-8.23)) ) #15 SMP PREEMPT Tue Sep 5 12:06:22 CST 2023
CPU: ARMv7 Processor [410fc075] revision 5 (ARMv7), cr=50c5387d
CPU: div instructions available: patching division code
CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
early_atags_to_fdt() success
OF: fdt:Machine model: INFINITY2M SSC011A-S01A-S
LXmem is 0x3f00000 PHYS_OFFSET is 0x20000000
Add mem start 0x20000000 size 0x3f00000!!!!

LX_MEM  = 0x20000000, 0x3f00000
LX_MEM2 = 0x0, 0x0
LX_MEM3 = 0x0, 0x0
EMAC_LEN= 0x0
DRAM_LEN= 0x0
deal_with_reserved_mmap memblock_reserve success mmap_reserved_config[0].reserved_start=
0x23300000

deal_with_reserve_mma_heap memblock_reserve success mma_config[0].reserved_start=
0x23a00000

cma: Reserved 4 MiB at 0x23600000
Memory policy: Data cache writealloc
percpu: Embedded 14 pages/cpu @c3249000 s25880 r8192 d23272 u57344
Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 14732
Kernel command line: console=ttyS0,115200 ubi.mtd=UBI,2048 root=ubi:rootfs ro rootfstype=ubifs init=/linuxrc rootwait=1 LX_MEM=0x3f00000 mma_heap=mma_heap_name0,miu=0,sz=0x500000 mma_memblock_remove=1 highres=on mmap_reserved=fb,miu=0,sz=0x300000,max_start_off=0x3300000,max_end_off=0x3600000 mtdparts=nand0:384k@1280k(IPL0),384k(IPL1),384k(IPL_CUST0),384k(IPL_CUST1),768k(UBOOT0),768k(UBOOT1),256k(ENV),256k(ENV1),0x20000(KEY_CUST),0x60000(LOGO),0x500000(KERNEL),0x500000(RECOVERY),-(UBI)
PID hash table entries: 256 (order: -2, 1024 bytes)
Dentry cache hash table entries: 8192 (order: 3, 32768 bytes)
Inode-cache hash table entries: 4096 (order: 2, 16384 bytes)
Memory: 47292K/59392K available (2292K kernel code, 193K rwdata, 1168K rodata, 164K init, 176K bss, 8004K reserved, 4096K cma-reserved)
Virtual kernel memory layout:
    vector  : 0xffff0000 - 0xffff1000   (   4 kB)
    fixmap  : 0xffc00000 - 0xfff00000   (3072 kB)
    vmalloc : 0xc4000000 - 0xff800000   ( 952 MB)
    lowmem  : 0xc0000000 - 0xc3a00000   (  58 MB)
    modules : 0xbf800000 - 0xc0000000   (   8 MB)
      .text : 0xc0008000 - 0xc024530c   (2293 kB)
      .init : 0xc038b000 - 0xc03b4000   ( 164 kB)
      .data : 0xc03b4000 - 0xc03e4568   ( 194 kB)
       .bss : 0xc03e6000 - 0xc0412378   ( 177 kB)
SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
Preemptible hierarchical RCU implementation.
	Build-time adjustment of leaf fanout to 32.
	RCU restricting CPUs from NR_CPUS=4 to nr_cpu_ids=2.
RCU: Adjusting geometry for rcu_fanout_leaf=32, nr_cpu_ids=2
NR_IRQS:16 nr_irqs:16 16
ms_init_main_intc: np->name=ms_main_intc, parent=gic
ms_init_pm_intc: np->name=ms_pm_intc, parent=ms_main_intc
ss_init_gpi_intc: np->name=ms_gpi_intc, parent=ms_main_intc
Find CLK_cpupll_clk, hook ms_cpuclk_ops
<CLK_hemcu_216m> no mux-width, set to default 2 bits
<CLK_miu_xd2miu> no mux-width, set to default 2 bits
arm_arch_timer: Architected cp15 timer(s) running at 6.00MHz (virt).
clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x1623fa770, max_idle_ns: 440795202238 ns
sched_clock: 56 bits at 6MHz, resolution 166ns, wraps every 4398046511055ns
Switching to timer-based delay loop, resolution 166ns
console [ttyS0] enabled
Calibrating delay loop (skipped), value calculated using timer frequency.. 12.00 BogoMIPS (lpj=6000)
pid_max: default: 4096 minimum: 301
Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
CPU: Testing write buffer coherency: ok
CPU0: update cpu_capacity 1024
CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
Setting up static identity map for 0x20008240 - 0x2000828c
CPU1: update cpu_capacity 1024
CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
Brought up 2 CPUs
SMP: Total of 2 processors activated (24.00 BogoMIPS).
CPU: All CPU(s) started in SVC mode.
devtmpfs: initialized
VFP support v0.3: implementor 41 architecture 2 part 30 variant 7 rev 5
clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 1911260446275000 ns
futex hash table entries: 16 (order: -2, 1024 bytes)
NET: Registered protocol family 16
DMA: preallocated 256 KiB pool for atomic coherent allocations


Version : MVX4##I2M#gc8dfcad42KL_LX409##[BR:reference]#XVM

GPIO: probe endhw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
hw-breakpoint: maximum watchpoint size is 8 bytes.
SCSI subsystem initialized
clocksource: Switched to clocksource arch_sys_counter
NET: Registered protocol family 2
TCP established hash table entries: 1024 (order: 0, 4096 bytes)
TCP bind hash table entries: 1024 (order: 2, 20480 bytes)
TCP: Hash tables configured (established 1024 bind 1024)
UDP hash table entries: 128 (order: 0, 6144 bytes)
UDP-Lite hash table entries: 128 (order: 0, 6144 bytes)
NET: Registered protocol family 1
hw perfevents: enabled with armv7_cortex_a7 PMU driver, 5 counters available
workingset: timestamp_bits=30 max_order=14 bucket_order=0
squashfs: version 4.0 (2009/01/31) Phillip Lougher
exFAT: Version 1.2.9
io scheduler noop registered
io scheduler deadline registered (default)
i2c /dev entries driver
1f221000.uart0: ttyS0 at MMIO 0x0 (irq = 30, base_baud = 10800000) is a unknown
1f221200.uart1: ttyS1 at MMIO 0x0 (irq = 31, base_baud = 10800000) is a unknown
1f220400.uart2: ttyS2 at MMIO 0x0 (irq = 32, base_baud = 10800000) is a unknown
[ mstar_mci_init() ]
eMMC: no SD 1006
>> [emmc] get dts [bus-width]: 4
>> [emmc] get dts [max-clks]: 0
>> [emmc] get dts [clk-driving]: 0
>> [emmc] get dts [cmd-driving]: 0
>> [emmc] get dts [data-driving]: 0
[ms_cpufreq_init] Current clk=1005326304
mstar_spinand_probe: mstar_spinand enableClock
MSYS: DMEM request: [BDMA]:0x00000840
MSYS: DMEM request: [BDMA]:0x00000840 success, CPU phy:@0x23642000, virt:@0xC3642000
MDrv_SPINAND_Init: Detected ID: MID =c8, DID =1
_dumpNandInformation:warning, Bytes / Page :  2048
_dumpNandInformation:warning, Pages / Block:  64
_dumpNandInformation:warning, Sector/ Page :  512
_dumpNandInformation:warning, Spare / Page :  64
_dumpNandInformation:warning, Current config r:4 w:4 drv:1
mstar_spinand_probe: Magic memcmp pass
mstar_spinand_probe: Get partition (Block 0 : page 1)
mstar_spinand_probe: CIS contains part info
mstar_spinand_probe: Before nand_scan()...
13 cmdlinepart partitions found on MTD device nand0
mstar_spinand_probe: Mtd parts parse
Creating 13 MTD partitions on "nand0":
0x000000140000-0x0000001a0000 : "IPL0"
0x0000001a0000-0x000000200000 : "IPL1"
0x000000200000-0x000000260000 : "IPL_CUST0"
0x000000260000-0x0000002c0000 : "IPL_CUST1"
0x0000002c0000-0x000000380000 : "UBOOT0"
0x000000380000-0x000000440000 : "UBOOT1"
0x000000440000-0x000000480000 : "ENV"
0x000000480000-0x0000004c0000 : "ENV1"
0x0000004c0000-0x0000004e0000 : "KEY_CUST"
0x0000004e0000-0x000000540000 : "LOGO"
0x000000540000-0x000000a40000 : "KERNEL"
0x000000a40000-0x000000f40000 : "RECOVERY"
0x000000f40000-0x000008000000 : "UBI"
mmc0: new high speed MMC card at address 0001
mmcblk0: mmc0:0001 4FTE4R 3.64 GiB
mmcblk0boot0: mmc0:0001 4FTE4R partition 1 4.00 MiB
mmcblk0boot1: mmc0:0001 4FTE4R partition 2 4.00 MiB
mmcblk0rpmb: mmc0:0001 4FTE4R partition 3 512 KiB
 mmcblk0: p1 p2
NET: Registered protocol family 17
[mstar_pm_init] resume_pbase=0x20011455, suspend_imi_vbase=0xC400D000
ThumbEE CPU extension supported.
Registering SWP/SWPB emulation handler
ubi0: attaching mtd12
ubi0: scanning is finished
ubi0: attached mtd12 (name "UBI", size 112 MiB)
ubi0: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
ubi0: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
ubi0: VID header offset: 2048 (aligned 2048), data offset: 4096
ubi0: good PEBs: 902, bad PEBs: 0, corrupted PEBs: 0
ubi0: user volume: 5, internal volumes: 1, max. volumes count: 128
ubi0: max/mean erase counter: 3/1, WL threshold: 4096, image sequence number: 0
ubi0: available PEBs: 32, total reserved PEBs: 870, PEBs reserved for bad PEB handling: 20
ubi0: background thread "ubi_bgt0d" started, PID 433
hctosys: unable to open rtc device (rtc0)
OF: fdt:not creating '/sys/fiUBIFS (ubi0:0): UBIFS: mounted UBI device 0, volume 0, name "rootfs", R/O mode
UBIFS (ubi0:0): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
UBIFS (ubi0:0): FS size: 43552768 bytes (41 MiB, 343 LEBs), journal size 5967872 bytes (5 MiB, 47 LEBs)
UBIFS (ubi0:0): reserved for root: 0 bytes (0 KiB)
UBIFS (ubi0:0): media format: w4/r0 (latest is w4/r0), UUID 282B756E-5094-41C0-A7CC-5069A8B0AEAB, small LPT model
VFS: Mounted root (ubifs filesystem) readonly on device 0:13.
devtmpfs: mounted
This architecture does not have kernel memory protection.
hostname: can't open '/etc/hostname': No such file or directory
Starting syslogd: /etc/init.d/S01syslogd: line 16: start-stop-daemon: not found
FAIL
Starting klogd: /etc/init.d/S02klogd: line 16: start-stop-daemon: not found
FAIL
Running sysctl: OK
Starting mdev... /etc/init.d/S10mdev: line 12: start-stop-daemon: not found
ERROR
modprobe: can't change directory to '4.9.84': No such file or directory
Saving random seed: SKIP (read-only file system detected)
UBIFS (ubi0:1): background thread "ubifs_bgt0_1" started, PID 467
UBIFS (ubi0:1): recovery needed
UBIFS (ubi0:1): recovery completed
UBIFS (ubi0:1): UBIFS: mounted UBI device 0, volume 1, name "miservice"
UBIFS (ubi0:1): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
UBIFS (ubi0:1): FS size: 9269248 bytes (8 MiB, 73 LEBs), journal size 1650688 bytes (1 MiB, 13 LEBs)
UBIFS (ubi0:1): reserved for root: 0 bytes (0 KiB)
UBIFS (ubi0:1): media format: w4/r0 (latest is w4/r0), UUID A0EE05C0-0393-42B5-B4B7-9663A02FBD14, small LPT model
UBIFS (ubi0:2): background thread "ubifs_bgt0_2" started, PID 470
UBIFS (ubi0:2): recovery needed
UBIFS (ubi0:2): recovery completed
UBIFS (ubi0:2): UBIFS: mounted UBI device 0, volume 2, name "customer"
UBIFS (ubi0:2): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
UBIFS (ubi0:2): FS size: 39489536 bytes (37 MiB, 311 LEBs), journal size 5459968 bytes (5 MiB, 43 LEBs)
UBIFS (ubi0:2): reserved for root: 0 bytes (0 KiB)
UBIFS (ubi0:2): media format: w4/r0 (latest is w4/r0), UUID 8EB3C18D-F835-42E9-8BB8-0004225821F0, small LPT model
UBIFS (ubi0:3): background thread "ubifs_bgt0_3" started, PID 473
UBIFS (ubi0:3): recovery needed
UBIFS (ubi0:3): recovery completed
UBIFS (ubi0:3): UBIFS: mounted UBI device 0, volume 3, name "appconfigs"
UBIFS (ubi0:3): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
UBIFS (ubi0:3): FS size: 3047424 bytes (2 MiB, 24 LEBs), journal size 1142785 bytes (1 MiB, 8 LEBs)
UBIFS (ubi0:3): reserved for root: 0 bytes (0 KiB)
UBIFS (ubi0:3): media format: w4/r0 (latest is w4/r0), UUID 28595C04-1FED-466F-8452-0E6C84938D13, small LPT model
UBIFS (ubi0:4): background thread "ubifs_bgt0_4" started, PID 476
UBIFS (ubi0:4): recovery needed
UBIFS (ubi0:4): recovery completed
UBIFS (ubi0:4): UBIFS: mounted UBI device 0, volume 4, name "parameter"
UBIFS (ubi0:4): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
UBIFS (ubi0:4): FS size: 3047424 bytes (2 MiB, 24 LEBs), journal size 1142785 bytes (1 MiB, 8 LEBs)
UBIFS (ubi0:4): reserved for root: 0 bytes (0 KiB)
UBIFS (ubi0:4): media format: w4/r0 (latest is w4/r0), UUID 845E6A8A-251C-4ADB-ADDD-D5DF4827C20D, small LPT model
mhal: loading out-of-tree module taints kernel.
mhal: module license 'PROPRIETARY' taints kernel.
Disabling lock debugging due to kernel taint
mhal driver init
jpe driver probed
DivpProcInit 515
module [sys] init
MI_SYSCFG_SetupMmapLoader default_config_path:/config/config_tool, argv1:/config/load_mmap,argv2:/config/mmap.ini
Function = init_glob_miu_kranges, Line = 640, Insert KProtect for LX @ MIU: 0
Function = init_glob_miu_kranges, Line = 649, [INIT] for LX0 kprotect: from 0x20000000 to 0x23F00000, using block 0
config...... strPath:/config/config_tool, argv0:/config/load_config
function:parese_Cmdline,pCmd_Section:0x3f00000
mm
a_
he
ap
_n
am
e0
    miu=0,sz=500000  reserved_start=23a00000
r_front->miuBlockIndex:0,r_front->start_cpu_bus_pa:0x20000000,r_front->start_cpu_bus_pa+r_front->length:0x23a00000
mi_sys_mma_allocator_create success, heap_base_addr=23a00000 length=500000
Kernel CONFIG_HZ = 1000
Sigmastar Module version: project_commit.aa96c08 sdk_commit.050b243 /home/causer/swnas/workspace/ALL--ALKAID--ReleaseBuild/alka
module [gfx] init
module [disp] init
module [panel] init
[ss_gpi_intc_domain_alloc] hw:3 -> v:55
----------gsl_ts_init----------
[hr2046]:hr2046_init
Goodix-TS 1-005d: ID 911, version: 1060
Goodix-TS 1-005d: Direct firmware load for goodix_911_cfg.bin failed with error -2
input: Goodix Capacitive TouchScreen as /devices/soc0/soc/1f223200.i2c1/i2c-1/1-005d/input/input0
RPC: Registered named UNIX socket transport module.
RPC: Registered udp transport module.
RPC: Registered tcp transport module.
RPC: Registered tcp NFSv4.1 backchannel transport module.
ntfs: driver 2.1.32 [Flags: R/O MODULE].
insmod: can't insert '/config/modules/4.9.84/exfat.ko': No such file or directory
fuse init (API version 7.26)
MSYS: DMEM request: [AESDMA_ENG]:0x00001000
MSYS: DMEM request: [AESDMA_ENG]:0x00001000 success, CPU phy:@0x23643000, virt:@0xC3643000
MSYS: DMEM request: [AESDMA_ENG1]:0x00001000
MSYS: DMEM request: [AESDMA_ENG1]:0x00001000 success, CPU phy:@0x23644000, virt:@0xC3644000
env name CurrentVersion value 0.0.0
env name EMcryptodev: driver 1.10(a1e738a) loaded.
MCUpgradeEnable vrandom: fast init done
alue 0
env name Mstarbin value 20150709
env name UpgradeDev value usb
env name UpgradeDone value 1
env name UpgradeImage value ChituUpgrade.bin
env name UpgradeStatus value 0
env name autoestart value 0
env name beep_pwm_channel value 3
env name beep_pwm_pad value 12
env name bootargs value console=ttyS0,115200 ubi.mtd=UBI,2048 rousbcore: registered new interface driver usbfs
usbcore: registered new interface driver hub
ot=ubi:rootfs ro rootfstype=ubifs init=/linuxrc rootwait=1 LX_MEM=0x3f00000 mma_heap=mma_heap_name0,miusbcore: registered new device driver usb
u=0,sz=0x500000 mma_memblock_remove=1 highres=on mmap_reserved=fb,miu=0,sz=0x300000,max_start_off=0x3300000,max_end_off=0x3600000 mtdparts=nand0:384k@1280k(IPL0),384k(IPL1),384k(IPL_CUST0),384k(IPL_CUST1),768k(UBOehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
Mstar_ehc_init version:20180309
OT0ehci monitor start running
Sstar-ehci-2 H.W init
Titania3_series_start_ehc start
),768k(UBOOT1),256k(ENV),256k(ENV1[USB] config miu select [70] [e8] [ef] [ef]
[USB] enable miu lower bound address subtraction
[USB] init squelch level 0x2
[USB] no platform_data, device tree coming
[USB][EHC] dma coherent_mask 0xffffffffffffffff mask 0xffffffffffffffff
BC disable
[USB] soc:Sstar-ehci-2 irq --> 38
FAT-fs (mmcblk0p1): utf8 is not a recommended IO charset for FAT filesystems, filesystem will be case sensitive!
FAT-fs (mmcblk0p1): Volume was not properly unmounted. Some data may be corrupt. Please run fsck.
Sstar-ehci-2 soc:Sstar-ehci-2: EHCI Host Controller
Sstar-ehci-2 soc:Sstar-ehci-2: new USB bus registered, assigned bus number 1
Sstar-ehci-2 soc:Sstar-ehci-2: irq 38, io mem 0xfd285000
),0x20000(KEY_CUST),0x60000(LOGO),0x500000(KERNEL),0x5usb usb1: New USB device found, idVendor=1d6b, idProduct=0002
usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
usb usb1: Product: EHCI Host Controller
usb usb1: Manufacturer: Linux 4.9.84 ehci_hcd
usb usb1: SerialNumber: mstar
hub 1-0:1.0: USB hub found
hub 1-0:1.0: 1 port detected
00000(RECOVERY),-(UBI)
env name bootcmd value nand read.e Sstar-ehci-1 H.W init
Titania3_series_start_ehc start
[USB] config miu select [70] [e8] [ef] [ef]
0x2200000[USB] enable miu lower bound address subtraction
[USB] init squelch level 0x2
0 KERNEL 0x1d7ab8; ; bootm 0x22000000; nand read.e 0x22000000 [USB] no platform_data, device tree coming
[USB][EHC] dma coherent_mask 0xffffffffffffffff mask 0xffffffffffffffff
BC disable
[USB] soc:Sstar-ehci-1 irq --> 37
Sstar-ehci-1 soc:Sstar-ehci-1: EHCI Host Controller
Sstar-ehci-1 soc:Sstar-ehci-1: new USB bus registered, assigned bus number 2
Sstar-ehci-1 soc:Sstar-ehci-1: irq 37, io mem 0xfd284800
RECOVERY 0x1d7ab8; bootm 0x22000000;
env name bootusb usb2: New USB device found, idVendor=1d6b, idProduct=0002
usb usb2: New USB device strings: Mfr=3, Product=2, SerialNumber=1
usb usb2: Product: EHCI Host Controller
usb usb2: Manufacturer: Linux 4.9.84 ehci_hcd
usb usb2: SerialNumber: mstar
hub 2-0:1.0: USB hub found
hub 2-0:1.0: 1 port detected
delay value 1
env name chitu_factory_mode value 2
env name default_off_pad value 4,5
env name dispout value SLM40_480x800
env name dnsip value 0.0.0.0
env name ethact value sstar_emac
env naFAT-fs (mmcblk0p2): utf8 is not a recommended IO charset for FAT filesystems, filesystem will be case sensitive!
me ethaddr value 66:66:68:16:[EXFAT] trying to mount...
6b:8b
env name fileaddusbcore: registered new interface driver usb-storage
r value 23a024f8
env [EXFAT] mounted successfully
name filesize value 193008
env name gatewayip value 0.0.0.0
env name ipaddr value usbcore: registered new interface driver usbhid
usbhid: USB HID core driver
192.168.0.207
env name lcd_backlight_inversion value 0
env name lcd_backlight_pad value 90
env name lcd_reset_inversion value 0
env name lcd_reset_pad value 89
env name mtddevname value IPL0
env name mtddevnum v[EXFAT] trying to unmount...
[EXFAT] unmounted successfully
alue 0
env name mtdids value nand0=nand0
env name mtdparts value mtdparts=nand0:384k@1280k(IPL0),384k(IPL1),384k(IPL_CUST0),384k(IPL_CUST1),768k(UBOOT0),768k(UBOOT1usbcore: registered new interface driver usbserial
),256k(ENV),256k(ENV1),0x20000(KEY_CUST),0x60000(LOGO),0x500000(KERNEL),0x500000(RECOVERY),-(UBI)
env name netmask value 255.255.255.0
env name partition value nand0,0
env name rotate_enable value 1
enusbcore: registered new interface driver ch341
usbserial: USB Serial support registered for ch341-uart
==20180309==> hub_port_init 1 #0
Plug in USB Port2
v name rotate_mode value 1
env name serverip value 192.168.0.2
env name shutdown_tip value 0
env name stderr value serial
env name stdiusbcore: registered new interface driver pl2303
usbserial: USB Serial support registered for pl2303
n value serial
env name stdout value serial
env name usb_folder value images
umount: can't unmount /media/mmcblk0p1: Invalid argument
NTFS signusbcore: registered new interface driver cdc_acm
cdc_acm: USB Abstract Control Model driver for USB modems and ISDN adapters
ature is missing.
Failed to mount '/dev/mmcblk0p1': Invalid argument
The device '/dev/mmcblk0p1' doesn't have a valid NTFS.
Maybe you selected the wrong device? Or the whole disk instead of a
partition (e.g. /dev/hda, not /dev/hda1)? Or the other way around?
umount: can't unmount /media/mmcblk0p2: Invalid argument
NTFS signature is missi==20180309==> hub_port_init 1 #0
Plug in USB Port1
ng.
Failed to mount '/dev/mmcblk0p2': Invalid libphy: Fixed MDIO Bus: probed
argument
The device '/dev/mmcblk0p2' doesn't have a valid NTFS.
Maybe you selected the wrong device? Or the whole disk instead of a
partition (e.g. /dev/hda, not /dev/hda1)? Or the other way around?
hl_tpool_create_thread 0x6ffb4
usb 1-1: new high-speed USB device number 2 using Sstar-ehci-2
MSYS: DMEM request: [emac0_buff]:0x00000812
MSYS: DMEM request: [emac0_buff]:0x00000812 success, CPU phy:@0x2364B000, virt:@0xC364B000
libphy: mdio: probed
mdio_bus mdio-bus@emac0: /soc/emac0/mdio-bus@emac0/ethernet-phy@0 has invalid PHY address
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 0
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 1
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 2
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 3
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 4
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 5
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 6
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 7
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 8
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 9
usb 2-1: new high-speed USB device number 2 using Sstar-ehci-1
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 10
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 11
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 12
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 13
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 14
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 15
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 16
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 17
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 18
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 19
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 20
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 21
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 22
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 23
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 24
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 25
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 26
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 27
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 28
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 29
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 30
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 31
usb 1-1: New USB device found, idVendor=0bda, idProduct=c820
usb 1-1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[emac_phy_connect][3287] connected mac emac0 to PHY at mdio-bus@emac0:00 [uid=11112222, driver=SStar 10/100 Ethernet Phy]
usb 1-1: Product: 802.11ac NIC
usb 1-1: Manufacturer: Realtek
usb 1-1: SerialNumber: 123456
usb 2-1: New USB device found, idVendor=0781, idProduct=5591
usb 2-1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
usb 2-1: Product: Ultra USB 3.0
usb 2-1: Manufacturer: SanDisk
usb 2-1: SerialNumber: 4C530000250415118130
usb-storage 2-1:1.0: USB Mass Storage device detected
scsi host0: usb-storage 2-1:1.0
Linux video capture interface: v2.00
usbcore: registered new interface driver uvcvideo
USB Video Class driver (1.1.1)
[sspi]:cs 8 sck 9 miso 11 mosi 10 config 14 status 73 done 13
[gpiospi]:sck 1 miso 3 mosi 2

(none) login: usbcore: registered new interface driver rtl8821cu
hl_tpool_create_thread 0x675cc
echo to syspath /sys/class/block/mmcblk0p2/uevent
echo to syspath /sys/class/block/mmcblk0p1/uevent
echo to syspath /sys/class/block/mmcblk0/uevent
umount: can't unmount /media/mmcblk0p2: Invalid argument
NTFS signature is missing.
Failed to mount '/dev/mmcblk0p2': Invalid argument
The device '/dev/mmcblk0p2' doesn't have a valid NTFS.
Maybe you selectedFAT-fs (mmcblk0p2): utf8 is not a recommended IO charset for FAT filesystems, filesystem will be case sensitive!
[EXFAT] trying to mount...
 the wrong device? Or the whole dis[EXFAT] mounted successfully
k instead of a
partition (e.g. /dev/hda, not /dev/hda1)? Or the other way around?
umount: can't unmount /media/mmcblk0p1: Invalid argument
NTFS signature is missing.
Failed to mount '/dev/mmcblk0p1': Invalid argument
The d[emac_phy_link_adjust] EMAC Link Down
evice '/dev/mmcblk0p1' doesn'FAT-fs (mmcblk0p1): utf8 is not a recommended IO charset for FAT filesystems, filesystem will be case sensitive!
FAT-fs (mmcblk0p1): Volume was not properly unmounted. Some data may be corrupt. Please run fsck.
t have a valid NTFS.
Maybe you selected the wrong device? Or the whole disk instead of a
partition (e.g. /dev/hda, not /dev/hda1)? Or the other way around?
hl_tpool_create_thread 0x62bc0
scsi 0:0:0:0: Direct-Access     SanDisk  Ultra USB 3.0    1.00 PQ: 0 ANSI: 6
sd 0:0:0:0: [sda] 60063744 512-byte logical blocks: (30.8 GB/28.6 GiB)
sd 0:0:0:0: [sda] Write Protect is off
sd 0:0:0:0: [sda] Write cache: disabled, read cache: enabled, doesn't support DPO or FUA
umount: can't unmount /media/mmcblk0: Invalid argument
 sda:
[GOP]HalGopUpdateGwinParam 720: GOP_id=011 not support
sd 0:0:0:0: [sda] Attached SCSI removable disk
[GOP]HalGopSetArgb1555Alpha 1208: GOPId=0x11 not support
NTFS signature is missing.
F[GOP]HalGopSetArgb1555Alpha 1208: GOPId=0x11 not support
ai
sstar_FB_SetBlending 402 u8GOP=1,u8win=0 aType=1 u8constAlpha=255
led to mount '/dev/mmcblk0': Invalid argument
The device '/dev/mmcblk0' doesn't have a valid NTFS.
Maybe you selected the wrong device? Or the whole disk instead of a
partition (e.g. /dev/hda, not /dev/hda1)? Or the other way around?
mount: mounting /dev/mmcblk0 on /media/mmcblk0 failed: Device or resoFreeing fb memory: 3072K
urce busy
umount: can't unmount /media/sda: Invalid argument
NTFS signature is missing.
Failed to mount '/dev/sda': Invalid argument
The device '/dev/sda' doesn't have a valid NTFS.
Maybe you selected the wrong device? Or the whole disk instead of a
partition FAT-fs (sda): utf8 is not a recommended IO charset for FAT filesystems, filesystem will be case sensitive!
(e.g. /dev/hda, not /dev/hdaFAT-fs (sda): Volume was not properly unmounted. Some data may be corrupt. Please run fsck.
1)? Or the other way around?
total face_number = 8
face_index 0 family_name Roboto + Cairo + Noto Sans CJK JP Bold style_name Bold
face_index 1 family_name Roboto + Cairo + Noto Sans CJK JP Regular style_name Regular
face_index 2 family_name Roboto + Cairo + Noto Sans CJK KR Bold style_name Bold
face_index 3 family_name Roboto + Cairrandom: crng init done
o + Noto Sans CJK KR Regular style_name Regular
face_index 4 family_name Roboto + Cairo + Noto Sans CJK SC Bold style_name Bold
face_index 5 family_name Roboto + Cairo + Noto Sans CJK SC Regular style_name Regular
face_index 6 family_name Roboto + Cairo + Noto Sans CJK TC Bold style_name Bold
face_index 7 family_name Roboto + Cairo + Noto Sans CJK TC Regular style_name Regular
width 800, height 480
[hsc32c1][Info][9227]:hsc32c1_init start
[hsc32c1][Info][9236]:##########[ss_gpi_intc_domain_alloc] hw:41 -> v:56
[ss_gpi_intc_domain_alloc] hw:40 -> v:57
[ss_gpi_intc_domain_alloc] hw:58 -> v:58
[ss_gpi_intc_domain_alloc] hw:42 -> v:59
################HSC32C1 VERSION 0326##########################
[lattice][Info][9247]:fpga_lattice_init ok
ERROR: Bus[0] in ms_i2c_xfer_write: Slave dev NAK, Addr: 0x82, Data: 0xff 0x80
i2c_write_reg Unable to send data: Connection timed out
ERROR: Bus[0] in ms_i2c_xfer_write: Slave dev NAK, Addr: 0x82, Data: 0xee 0x1
i2c_write_reg Unable to send data: Connection timed out
ERROR: Bus[0] in ms_i2c_xfer_write: Slave dev NAK, Addr: 0x82, Data: 0xff 0x81
i2c_write_reg Unable to send data: Connection timed out
ERROR: Bus[0] in ms_i2c_xfer_write: Slave dev NAK, Addr: 0x82, Data: 0x0
i2c_read_reg Unable to send data: Connection timed out
[fpga][Info][9413]:#########[fpga]: real_x:11520 real_y:[ss_gpi_intc_domain_alloc] hw:43 -> v:60
5120 x:11520 y:5120 version:41.24 fpga_online 1########
[fpga][Info][9413]:#########[commit]:V1.5.0 --- f554c5f7_c8dfcad42 ########
hl_tpool_create_thread 0x52f00
[axis][Info][9424]:index 0 v0 0.840000 accleration 50.000000 dt 0.010000
[fpga_extend][Info][9427]:In: f0 = 671 accleration = 40000 df = 400 dt = 0.010000
#1#verify digest:9d 63 f5 cf 44 81 2d 8d c1 82 8f 2f 50 f6 59 4d
#2#verify digest:9d 63 f5 cf 44 81 2d 8d c1 82 8f 2f 50 f6 59 4d
hl_tpool_create_thread 0x6ec98
hl_tpool_create_thread 0x68610
hl_tpool_create_thread 0x6aef0
hl_tpool_create_thread 0x69830
hl_tpool_create_thread 0x6c3c0
[hl_net][Info][10526]:eth_callback
[hl_net][Info][10528]:#########thread msg eth0 event 1 status 0#########
client [530] connected, module:sys
hl_tpool_create_thread 0x5598c
[sdcp][Info][10559]:enter pthread sdcp_app_routine!
hl_tpool_create_thread 0x53c40
[sdcp][Info][10559]:enter pthread sdcp_udp_routine!
hl_tpool_create_thread 0x4a570
ERROR: Bus[0] in ms_i2c_xfer_read: Slave dev NAK, Addr: 0xc9, Data: 0x1f 0x69 0x59 0x7e 0xec 0x2e 0xb1
i2c_read Unable to send data: Connection timed out
[core][Info][10809]:verify auth ok
hl_tpool_create_thread 0x335b0
[core][Info][10809]:core_routine start
[widget][Info][10812]:widget_bin_header.window_numbers = 34
[hl_wlan][Info][12516]:wlan_interface_append
[hl_wlan][Info][12520]:wpa_supplicant don't exist
start_addr=(0x8000), end_addr=(0x10000), buffer_size=(0x8000), smp_number_max=(4096)
Successfully initialized wpa_supplicant
rfkill: Cannot open RFKILL control device
[hl_wlan][Info][13328]:wlan init
[hl_net][Info][13332]:wlan_callback: status 2
[hl_net][Info][13332]:#########thread msg wlan0 event 0 status 0#########
[hl_net][Info][13332]:net_init wlan0 enable 1
[hl_net][Info][13332]:net_enable sm received event_id -2
[hl_net][Info][13332]:net_enable sm received event_id 0
[sdcp][Info][13342]:sdcp app routine recv event id : 0
[hl_wlan][Info][13345]:append ssid bysd_2.4G psk qysj123456
udhcpc: started, v1.34.1
udhcpc: broadcasting discover
udhcpc: broadcasting discover
udhcpc: broadcasting discover
udhcpc: broadcasting select for 172.16.21.27, server 172.16.21.1
udhcpc: lease of 172.16.21.27 obtained from 172.16.21.1, lease time 86400
[hl_net][Info][19512]:wlan_callback: status 3
deleting routers
adding dns 223.5.5.5
adding dns 119.6.6.6
[hl_net][Info][19684]:#########thread msg wlan0 event 2 status 2#########
[hl_net][Info][19685]:net_enable sm received event_id 10
[hl_net][Info][19685]:net_enable hl_callback_call1
[hl_net][Info][19685]:net_enable hl_callback_call2
[hl_net][Info][19685]:net_enable hl_callback_call1
[hl_net][Info][19685]:net_enable hl_callback_call2
[hl_net][Info][19685]:net_enable hl_sm_send_event NET_SM_EVENT_ID_DHCP_DISABLE
[sdcp][Info][19691]:sdcp app routine recv event id : 0
[hl_net][Info][19735]:#########thread msg wlan0 event 0 status 2#########
[hl_net][Info][19735]:net_enable sm received event_id 2
[hl_wlan][Info][19735]:current ssid not request ssid
[hl_wlan][Info][19736]:wlan connected bssid 3c:06:a7:c2:e5:aa ssid bysd_2.4G
[hl_net][Info][19785]:#########thread msg wlan0 event 3 status 2#########
[hl_net][Info][19785]:net_enable sm received event_id 6
[hl_net][Info][19785]:dhcp success
[hl_net][Info][19785]:dns 0 223.5.5.5
[hl_net][Info][19785]:dns 1 119.6.6.6
[hl_net][Info][19836]:net_enable sm received event_id 1
[sdcp][Info][19842]:sdcp app routine recv event id : 0
[hl_net][Info][19914]:net_enable sm received event_id 9
[hl_net][Info][19965]:net_enable sm received event_id 0
[sdcp][Info][19974]:sdcp app routine recv event id : 0
udhcpc: started, v1.34.1
udhcpc: broadcasting discover
udhcpc: broadcasting select for 172.16.21.27, server 172.16.21.1
udhcpc: lease of 172.16.21.27 obtained from 172.16.21.1, lease time 86400
deleting routers
adding dns 223.5.5.5
adding dns 119.6.6.6
[hl_net][Info][20308]:net_enable sm received event_id 2
[hl_net][Info][20358]:net_enable sm received event_id 6
[hl_net][Info][20358]:dhcp success
[hl_net][Info][20358]:dns 0 223.5.5.5
[hl_net][Info][20358]:dns 1 119.6.6.6
[hl_net][Info][21534]:wlan0 lan connected
[sdcp][Info][21534]:sdcp :: udp init
[hl_net][Info][21596]:wlan0 wan connected
[sdcp][Info][21604]:sdcp app routine recv event id : 0
Starting SMB services: OK
Starting NMB services: OK
Starting wsdd2 service: init
init1
init2
OK
Starting dropbear service: OK
[978] Jan 01 00:00:40 Running in background

(none) login:
Terminating...
Thanks for using picocom
  ```
</details>

## Things that find out:
The U-Boot on the controller board searches for the ChituUpgrade.bin file on the USB flash drive. If this file exists, U-Boot will perform a firmware flash. This can be used to recover from custom firmware that isn't functioning correctly.
<details>
  <summary>Output message if ChituUpgrade.bin file been placed on USB drive</summary>
  
  ```
picocom v3.1

port is        : /dev/tty.usbserial-110
flowcontrol    : none
baudrate is    : 115200
parity is      : none
databits are   : 8
stopbits are   : 1
escape is      : C-a
local echo is  : no
noinit is      : no
noreset is     : no
hangup is      : no
nolock is      : no
send_cmd is    : sz -vv
receive_cmd is : rz -vv -E
imap is        :
omap is        :
emap is        : crcrlf,delbs,
logfile is     : none
initstring     : none
exit_after is  : not set
exit is        : no

Type [C-a] [C-h] to see available commands
Terminal ready

IPL g75a3331
D-1d
HW Reset
02968368  00000000
Resume? N, addr 00000000
miupll_166MHz
miu_bw_set
utmi_1_init done
utmi_2_init done
utmi_3_init done
usbpll init done......
CPU=1000Mhz
cpupll init done
SPI 54M
clk_init done
P1 USB_rterm trim=0x0001
P1 USB_HS_TX_CURRENT trim=0x0001
P2 USB_rterm trim=0x0001
P2 USB_HS_TX_CURRENT trim=0x0002
P3 USB_rterm trim=0x0001
P3 USB_HS_TX_CURRENT trim=0x0002
PM_vol_bgap trim=0x0004
GCR_SAR_DATA trim=0x0192
ETH 10T output swing trim=0x0000
ETH 100T output swing trim=0x0000
ETH RX input impedance trim=0x0000
ETH TX output impedance trim=0x0001
MIPI_HS_RTERM trim=0x0001
MIPI_LP_RTERM trim=0x0000
64MB
BIST0_0001-OK
Enable MMU and CACHE
Load IPL_CUST from SPINAND
QUAD MODE ENABLE
Checksum OK

IPL_CUST gabf224a
runUBOOT()
runUBOOT()
[SPINAND]
SPI 54M
Load UBOOT from SPINAND
 -Verify UBOOT CRC32 passed!
 -Decompress UBOOT XZ
  decomp_size=0x000aa234
Disable MMU and D-cache before jump to UBOOT�

U-Boot 2015.01 (Sep 05 2023 - 12:01:10), Build: jenkins-PPL_100-PACKAGE-OS-1789

Version: I2gc8dfcad
[WDT] Enalbe WATCHDOG 10s
       Watchdog enabled
I2C:   ready
DRAM:
WARNING: Caches not enabled
SPINAND: _MDrv_SPINAND_GET_INFO: Found SPINAND INFO
(0xC8) (0x1)
SPINAND: board_nand_init: CIS contains part info
128 MiB
MMC:   MStar SD/MMC: 0
In:    serial
Out:   serial
Err:   serial
Net:   No ethernet found.
Saving Environment to NAND...
Erasing redundant NAND...
Erasing at 0x4a0000 -- 100% complete.
Writing to redundant NAND... OK
env_dispout = SLM40_480x800
gpio debug MHal_GPIO_Pad_Set: pin=59
gpio debug MHal_GPIO_Pad_Set: pin=17
gpio debug MHal_GPIO_Pad_Set: pin=18
Saving Environment to NAND...
Erasing NAND...
Erasing at 0x460000 -- 100% complete.
Writing to NAND... OK
(Re)start USB 0...
Check USB port[0]:
[USB] usb_lowlevel_init++
[USB] USB EHCI LIB VER: 2018.01.12
[USB] Port 0 is Enabled
[USB] TV_usb_init (UTMI Init) ++
[USB] UTMI Base 1f284200
[USB] UHC Base 1f284800
[USB] USBC Base 1f284600
[USB] BC Base 1f284400
[USB] config miu select [70] [f8] [ef] ][ef]
[USB] enable miu lower bound address subtraction
[USB] init squelch level 0x2
[USB] TV_usb_init--
[USB] Usb_host_Init++
[USB] Async base addr: 0x3eb9d80
[USB] Reg 0x28: 0x9d80 0x3eb
[USB] disable run
[USB] Host Speed:2
[USB] enable aynch
[USB] Usb_host_Init--
[USB] usb_lowlevel_init--
scanning bus for devices...
[USB] interface[0] conf:1 value 8:
1 USB Device(s) found
       scanning usb for storage devices... [USB] no_of_ep: 2
[USB] find bulk ep: 0
[USB] find bulk ep2: 1

[USB] bulk max packet size: ep(in) 0x200, ep2(out) 0x200
[USB] bulk0 is in
max USB Storage Device reached: 1 stopping
1 Storage Device(s) found
reading ChituUpgrade.bin
16384 bytes read in 179 ms (88.9 KiB/s)
get_version failed V1.5.0
current_version_str get_version failed 0.0.0
[DrvPWMPadSet][407] (pwmId, padId) = (3, 12)
[PWM] set period==0x12bf
[PWM] set duty=0x3bf

NAND read: device 0 offset 0x4e0000, size 0x60000
Time:33258 us, speed:11823 KB/s
 393216 bytes read: OK
[GOP]HalGopUpdateGwinParam 711: GOP_id=011 not support
[GOP]HalGopSetArgb1555Alpha 1196: GOPId=0x11 not support
[GOP]HalGopSetArgb1555Alpha 1196: GOPId=0x11 not support
DEBUG: width 480 height 800 rotate 1
reading ChituUpgrade.bin
22024 bytes read in 29 ms (741.2 KiB/s)
DEBUG: width 480 height 800 rotate 1
CONFIG_UPGRADE_CRC_CHECK disable,skip CRC
DEBUG: width 480 height 800 rotate 1
reading ChituUpgrade.bin
520 bytes read in 29 ms (16.6 KiB/s)
DEBUG: width 480 height 800 rotate 1
CONFIG_UPGRADE_CRC_CHECK disable,skip CRC
DEBUG: width 480 height 800 rotate 1
SPINAND: _MDrv_SPINAND_GET_INFO: Found SPINAND INFO
(0xC8) (0x1)
SPINAND: MDrv_SPINAND_SearchCIS_in_DRAM: Search CIS in DRAM
SPINAND: MDrv_SPINAND_SearchCIS_in_DRAM: SNI v:1.0.6
SPINAND: MDrv_SPINAND_SearchCIS_in_DRAM: Found SNI in given memory
U-Boot BUG at drivers/mtd/mtdcore.c:843!
Removing MTD device #0 (nand0) with use count -1
SPINAND: _MDrv_SPINAND_GET_INFO: Found SPINAND INFO
(0xC8) (0x1)
SPINAND: board_nand_init: CIS contains part info
128 MiB
SPINAND: MDrv_SPINAND_GetMtdParts: Force Search mtdparts from PNI...

DEBUG: width 480 height 800 rotate 1
current partition deleted, resetting current to 0
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
Saving Environment to NAND...
Erasing redundant NAND...
Erasing at 0x4a0000 -- 100% complete.
Writing to redundant NAND... OK
DEBUG: width 480 height 800 rotate 1

NAND erase.part: device 0 offset 0xf40000, size 0x70c0000
Erasing at 0x7fe0000 -- 100% complete.
Time:3034484 us, speed:38961 KB/s
OK
DEBUG: width 480 height 800 rotate 1
UBI: parsing mtd_dev string 'mtd=12'
UBI: attaching mtd2 to ubi0
UBI: scanning is finished
UBI: empty MTD device detected
UBI: attached mtd2 (name "mtd=12", size 112 MiB) to ubi0
UBI: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
UBI: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
UBI: VID header offset: 2048 (aligned 2048), data offset: 4096
UBI: good PEBs: 902, bad PEBs: 0, corrupted PEBs: 0
UBI: user volume: 0, internal volumes: 1, max. volumes count: 128
UBI: max/mean erase counter: 1/0, WL threshold: 4096, image sequence number: 0
UBI: available PEBs: 878, total reserved PEBs: 24, PEBs reserved for bad PEB handling: 20
DEBUG: width 480 height 800 rotate 1
Creating dynamic volume rootfs of size 46137344
DEBUG: width 480 height 800 rotate 1
Creating dynamic volume miservice of size 10485760
DEBUG: width 480 height 800 rotate 1
Creating dynamic volume customer of size 41943040
DEBUG: width 480 height 800 rotate 1
Creating dynamic volume appconfigs of size 4194304
DEBUG: width 480 height 800 rotate 1
Creating dynamic volume parameter of size 4194304
DEBUG: width 480 height 800 rotate 1
reading ChituUpgrade.bin
23528 bytes read in 36 ms (637.7 KiB/s)
DEBUG: width 480 height 800 rotate 1
CONFIG_UPGRADE_CRC_CHECK disable,skip CRC
DEBUG: width 480 height 800 rotate 1

NAND erase.part: device 0 offset 0x140000, size 0x60000
Erasing at 0x180000 -- 100% complete.
Time:18660 us, speed:21072 KB/s
OK
DEBUG: width 480 height 800 rotate 1

NAND write: device 0 offset 0x140000, size 0x5be0
Time:20601 us, speed:1141 KB/s
 23520 bytes written: OK
DEBUG: width 480 height 800 rotate 1

NAND erase.part: device 0 offset 0x1a0000, size 0x60000
Erasing at 0x1e0000 -- 100% complete.
Time:18654 us, speed:21079 KB/s
OK
DEBUG: width 480 height 800 rotate 1

NAND write: device 0 offset 0x1a0000, size 0x5be0
Time:20652 us, speed:1138 KB/s
 23520 bytes written: OK
DEBUG: width 480 height 800 rotate 1
reading ChituUpgrade.bin
21352 bytes read in 41 ms (507.8 KiB/s)
DEBUG: width 480 height 800 rotate 1
CONFIG_UPGRADE_CRC_CHECK disable,skip CRC
DEBUG: width 480 height 800 rotate 1

NAND erase.part: device 0 offset 0x200000, size 0x60000
Erasing at 0x240000 -- 100% complete.
Time:18655 us, speed:21078 KB/s
OK
DEBUG: width 480 height 800 rotate 1

NAND write: device 0 offset 0x200000, size 0x5360
Time:19238 us, speed:1109 KB/s
 21344 bytes written: OK
DEBUG: width 480 height 800 rotate 1

NAND erase.part: device 0 offset 0x260000, size 0x60000
Erasing at 0x2a0000 -- 100% complete.
Time:18655 us, speed:21078 KB/s
OK
DEBUG: width 480 height 800 rotate 1

NAND write: device 0 offset 0x260000, size 0x5360
Time:19068 us, speed:1119 KB/s
 21344 bytes written: OK
DEBUG: width 480 height 800 rotate 1
reading ChituUpgrade.bin
249536 bytes read in 57 ms (4.2 MiB/s)
DEBUG: width 480 height 800 rotate 1
CONFIG_UPGRADE_CRC_CHECK disable,skip CRC
DEBUG: width 480 height 800 rotate 1

NAND erase.part: device 0 offset 0x2c0000, size 0xc0000
Erasing at 0x360000 -- 100% complete.
Time:37655 us, speed:20885 KB/s
OK
DEBUG: width 480 height 800 rotate 1

NAND write: device 0 offset 0x2c0000, size 0x3ceb8
Time:66957 us, speed:3726 KB/s
 249528 bytes written: OK
DEBUG: width 480 height 800 rotate 1

NAND erase.part: device 0 offset 0x380000, size 0xc0000
Erasing at 0x420000 -- 100% complete.
Time:37123 us, speed:21184 KB/s
OK
DEBUG: width 480 height 800 rotate 1

NAND write: device 0 offset 0x380000, size 0x3ceb8
Time:66898 us, speed:3729 KB/s
 249528 bytes written: OK
DEBUG: width 480 height 800 rotate 1
reading ChituUpgrade.bin
64216 bytes read in 36 ms (1.7 MiB/s)
DEBUG: width 480 height 800 rotate 1
CONFIG_UPGRADE_CRC_CHECK disable,skip CRC
DEBUG: width 480 height 800 rotate 1

NAND erase.part: device 0 offset 0x4e0000, size 0x60000
Erasing at 0x520000 -- 100% complete.
Time:18652 us, speed:21081 KB/s
OK
DEBUG: width 480 height 800 rotate 1

NAND write: device 0 offset 0x4e0000, size 0xfad0
Time:17616 us, speed:3644 KB/s
 64208 bytes written: OK
DEBUG: width 480 height 800 rotate 1
reading ChituUpgrade.bin
1931968 bytes read in 162 ms (11.4 MiB/s)
DEBUG: width 480 height 800 rotate 1
CONFIG_UPGRADE_CRC_CHECK disable,skip CRC
DEBUG: width 480 height 800 rotate 1

NAND erase.part: device 0 offset 0x540000, size 0x500000
Erasing at 0xa20000 -- 100% complete.
Time:246441 us, speed:21274 KB/s
OK
DEBUG: width 480 height 800 rotate 1

NAND write: device 0 offset 0x540000, size 0x1d7ab8
Time:514323 us, speed:3756 KB/s
 1931960 bytes written: OK
DEBUG: width 480 height 800 rotate 1

NAND erase.part: device 0 offset 0xa40000, size 0x500000
Erasing at 0xf20000 -- 100% complete.
Time:247973 us, speed:21142 KB/s
OK
DEBUG: width 480 height 800 rotate 1

NAND write: device 0 offset 0xa40000, size 0x1d7ab8
Time:515819 us, speed:3745 KB/s
 1931960 bytes written: OK
DEBUG: width 480 height 800 rotate 1
UBI: detaching mtd2 from ubi0
UBI: mtd2 is detached from ubi0
UBI: parsing mtd_dev string 'mtd=12'
UBI: attaching mtd2 to ubi0
UBI: scanning is finished
UBI: attached mtd2 (name "mtd=12", size 112 MiB) to ubi0
UBI: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
UBI: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
UBI: VID header offset: 2048 (aligned 2048), data offset: 4096
UBI: good PEBs: 902, bad PEBs: 0, corrupted PEBs: 0
UBI: user volume: 5, internal volumes: 1, max. volumes count: 128
UBI: max/mean erase counter: 2/1, WL threshold: 4096, image sequence number: 0
UBI: available PEBs: 32, total reserved PEBs: 870, PEBs reserved for bad PEB handling: 20
DEBUG: width 480 height 800 rotate 1
reading ChituUpgrade.bin
33648648 bytes read in 2376 ms (13.5 MiB/s)
DEBUG: width 480 height 800 rotate 1
CONFIG_UPGRADE_CRC_CHECK disable,skip CRC
DEBUG: width 480 height 800 rotate 1
33648640 bytes written to volume rootfs
DEBUG: width 480 height 800 rotate 1
UBI: detaching mtd2 from ubi0
UBI: mtd2 is detached from ubi0
UBI: parsing mtd_dev string 'mtd=12'
UBI: attaching mtd2 to ubi0
UBI: scanning is finished
UBI: attached mtd2 (name "mtd=12", size 112 MiB) to ubi0
UBI: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
UBI: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
UBI: VID header offset: 2048 (aligned 2048), data offset: 4096
UBI: good PEBs: 902, bad PEBs: 0, corrupted PEBs: 0
UBI: user volume: 5, internal volumes: 1, max. volumes count: 128
UBI: max/mean erase counter: 2/1, WL threshold: 4096, image sequence number: 0
UBI: available PEBs: 32, total reserved PEBs: 870, PEBs reserved for bad PEB handling: 20
DEBUG: width 480 height 800 rotate 1
reading ChituUpgrade.bin
9015304 bytes read in 671 ms (12.8 MiB/s)
DEBUG: width 480 height 800 rotate 1
CONFIG_UPGRADE_CRC_CHECK disable,skip CRC
DEBUG: width 480 height 800 rotate 1
9015296 bytes written to volume miservice
DEBUG: width 480 height 800 rotate 1
UBI: detaching mtd2 from ubi0
UBI: mtd2 is detached from ubi0
UBI: parsing mtd_dev string 'mtd=12'
UBI: attaching mtd2 to ubi0
UBI: scanning is finished
UBI: attached mtd2 (name "mtd=12", size 112 MiB) to ubi0
UBI: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
UBI: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
UBI: VID header offset: 2048 (aligned 2048), data offset: 4096
UBI: good PEBs: 902, bad PEBs: 0, corrupted PEBs: 0
UBI: user volume: 5, internal volumes: 1, max. volumes count: 128
UBI: max/mean erase counter: 2/1, WL threshold: 4096, image sequence number: 0
UBI: available PEBs: 32, total reserved PEBs: 870, PEBs reserved for bad PEB handling: 20
DEBUG: width 480 height 800 rotate 1
reading ChituUpgrade.bin
30474248 bytes read in 2201 ms (13.2 MiB/s)
DEBUG: width 480 height 800 rotate 1
CONFIG_UPGRADE_CRC_CHECK disable,skip CRC
DEBUG: width 480 height 800 rotate 1
30474240 bytes written to volume customer
DEBUG: width 480 height 800 rotate 1
UBI: detaching mtd2 from ubi0
UBI: mtd2 is detached from ubi0
UBI: parsing mtd_dev string 'mtd=12'
UBI: attaching mtd2 to ubi0
UBI: scanning is finished
UBI: attached mtd2 (name "mtd=12", size 112 MiB) to ubi0
UBI: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
UBI: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
UBI: VID header offset: 2048 (aligned 2048), data offset: 4096
UBI: good PEBs: 902, bad PEBs: 0, corrupted PEBs: 0
UBI: user volume: 5, internal volumes: 1, max. volumes count: 128
UBI: max/mean erase counter: 2/1, WL threshold: 4096, image sequence number: 0
UBI: available PEBs: 32, total reserved PEBs: 870, PEBs reserved for bad PEB handling: 20
DEBUG: width 480 height 800 rotate 1
reading ChituUpgrade.bin
1650696 bytes read in 200 ms (7.9 MiB/s)
DEBUG: width 480 height 800 rotate 1
CONFIG_UPGRADE_CRC_CHECK disable,skip CRC
DEBUG: width 480 height 800 rotate 1
1650688 bytes written to volume appconfigs
DEBUG: width 480 height 800 rotate 1
UBI: detaching mtd2 from ubi0
UBI: mtd2 is detached from ubi0
UBI: parsing mtd_dev string 'mtd=12'
UBI: attaching mtd2 to ubi0
UBI: scanning is finished
UBI: attached mtd2 (name "mtd=12", size 112 MiB) to ubi0
UBI: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
UBI: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
UBI: VID header offset: 2048 (aligned 2048), data offset: 4096
UBI: good PEBs: 902, bad PEBs: 0, corrupted PEBs: 0
UBI: user volume: 5, internal volumes: 1, max. volumes count: 128
UBI: max/mean erase counter: 2/1, WL threshold: 4096, image sequence number: 0
UBI: available PEBs: 32, total reserved PEBs: 870, PEBs reserved for bad PEB handling: 20
DEBUG: width 480 height 800 rotate 1
reading ChituUpgrade.bin
1650696 bytes read in 197 ms (8 MiB/s)
DEBUG: width 480 height 800 rotate 1
CONFIG_UPGRADE_CRC_CHECK disable,skip CRC
DEBUG: width 480 height 800 rotate 1
1650688 bytes written to volume parameter
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
Saving Environment to NAND...
Erasing NAND...
Erasing at 0x460000 -- 100% complete.
Writing to NAND... OK
DEBUG: width 480 height 800 rotate 1
Saving Environment to NAND...
Erasing redundant NAND...
Erasing at 0x4a0000 -- 100% complete.
Writing to redundant NAND... OK
DEBUG: width 480 height 800 rotate 1
DEBUG: width 480 height 800 rotate 1
tmp = setenv CurrentVersion 0.0.0
Saving Environment to NAND...
Erasing NAND...
Erasing at 0x460000 -- 100% complete.
Writing to NAND... OK
resetting ...

IPL g75a3331
D-1d
HW Reset
02968368  00000000
Resume? N, addr 00000000
miupll_166MHz
miu_bw_set
utmi_1_init done
utmi_2_init done
utmi_3_init done
usbpll init done......
CPU=1000Mhz
cpupll init done
SPI 54M
clk_init done
P1 USB_rterm trim=0x0001
P1 USB_HS_TX_CURRENT trim=0x0001
P2 USB_rterm trim=0x0001
P2 USB_HS_TX_CURRENT trim=0x0002
P3 USB_rterm trim=0x0001
P3 USB_HS_TX_CURRENT trim=0x0002
PM_vol_bgap trim=0x0004
GCR_SAR_DATA trim=0x0192
ETH 10T output swing trim=0x0000
ETH 100T output swing trim=0x0000
ETH RX input impedance trim=0x0000
ETH TX output impedance trim=0x0001
MIPI_HS_RTERM trim=0x0001
MIPI_LP_RTERM trim=0x0000
64MB
BIST0_0001-OK
Enable MMU and CACHE
Load IPL_CUST from SPINAND
QUAD MODE ENABLE
Checksum OK

IPL_CUST gabf224a
runUBOOT()
runUBOOT()
[SPINAND]
SPI 54M
Load UBOOT from SPINAND
 -Verify UBOOT CRC32 passed!
 -Decompress UBOOT XZ
  decomp_size=0x000aa234
Disable MMU and D-cache before jump to UBOOT�

U-Boot 2015.01 (Sep 05 2023 - 12:01:10), Build: jenkins-PPL_100-PACKAGE-OS-1789

Version: I2gc8dfcad
[WDT] Enalbe WATCHDOG 10s
       Watchdog enabled
I2C:   ready
DRAM:
WARNING: Caches not enabled
SPINAND: _MDrv_SPINAND_GET_INFO: Found SPINAND INFO
(0xC8) (0x1)
SPINAND: board_nand_init: CIS contains part info
128 MiB
MMC:   MStar SD/MMC: 0
In:    serial
Out:   serial
Err:   serial
Net:   No ethernet found.
Saving Environment to NAND...
Erasing redundant NAND...
Erasing at 0x4a0000 -- 100% complete.
Writing to redundant NAND... OK
env_dispout = SLM40_480x800
gpio debug MHal_GPIO_Pad_Set: pin=59
gpio debug MHal_GPIO_Pad_Set: pin=17
gpio debug MHal_GPIO_Pad_Set: pin=18
Saving Environment to NAND...
Erasing NAND...
Erasing at 0x460000 -- 100% complete.
Writing to NAND... OK

NAND read: device 0 offset 0x4e0000, size 0x60000
Time:36850 us, speed:10670 KB/s
 393216 bytes read: OK

NAND read: device 0 offset 0x540000, size 0x1d7ab8
Time:163469 us, speed:11818 KB/s
 1931960 bytes read: OK
##  Booting kernel from Legacy Image at 22000000 ...
   Image Name:   MVX4##I2M#gc8dfcad42KL_LX409##[B
   Image Type:   ARM Linux Kernel Image (lzma compressed)
   Data Size:    1931896 Bytes = 1.8 MiB
   Load Address: 20008000
   Entry Point:  20008000
   Verifying Checksum ... OK
-usb_stop(USB_PORT0)
-usb_stop(USB_PORT1)
-usb_stop(USB_PORT2)
   Uncompressing Kernel Image ...
[XZ] !!!reserved 0x21000000 length=0x 1000000 for xz!!
   XZ: uncompressed size=0x3de000, ret=7
OK
atags:0x20000000

Starting kernel ...

Booting Linux on physical CPU 0x0
Linux version 4.9.84 (root@VHS-SZL-0041) (gcc version 8.2.1 20180802 (GNU Toolchain for the A-profile Architecture 8.2-2018-08 (arm-rel-8.23)) ) #15 SMP PREEMPT Tue Sep 5 12:06:22 CST 2023
CPU: ARMv7 Processor [410fc075] revision 5 (ARMv7), cr=50c5387d
CPU: div instructions available: patching division code
CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
early_atags_to_fdt() success
OF: fdt:Machine model: INFINITY2M SSC011A-S01A-S
LXmem is 0x3f00000 PHYS_OFFSET is 0x20000000
Add mem start 0x20000000 size 0x3f00000!!!!

LX_MEM  = 0x20000000, 0x3f00000
LX_MEM2 = 0x0, 0x0
LX_MEM3 = 0x0, 0x0
EMAC_LEN= 0x0
DRAM_LEN= 0x0
deal_with_reserved_mmap memblock_reserve success mmap_reserved_config[0].reserved_start=
0x23300000

deal_with_reserve_mma_heap memblock_reserve success mma_config[0].reserved_start=
0x23a00000

cma: Reserved 4 MiB at 0x23600000
Memory policy: Data cache writealloc
percpu: Embedded 14 pages/cpu @c3249000 s25880 r8192 d23272 u57344
Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 14732
Kernel command line: console=ttyS0,115200 ubi.mtd=UBI,2048 root=ubi:rootfs ro rootfstype=ubifs init=/linuxrc rootwait=1 LX_MEM=0x3f00000 mma_heap=mma_heap_name0,miu=0,sz=0x500000 mma_memblock_remove=1 highres=on mmap_reserved=fb,miu=0,sz=0x300000,max_start_off=0x3300000,max_end_off=0x3600000 mtdparts=nand0:384k@1280k(IPL0),384k(IPL1),384k(IPL_CUST0),384k(IPL_CUST1),768k(UBOOT0),768k(UBOOT1),256k(ENV),256k(ENV1),0x20000(KEY_CUST),0x60000(LOGO),0x500000(KERNEL),0x500000(RECOVERY),-(UBI)
PID hash table entries: 256 (order: -2, 1024 bytes)
Dentry cache hash table entries: 8192 (order: 3, 32768 bytes)
Inode-cache hash table entries: 4096 (order: 2, 16384 bytes)
Memory: 47292K/59392K available (2292K kernel code, 193K rwdata, 1168K rodata, 164K init, 176K bss, 8004K reserved, 4096K cma-reserved)
Virtual kernel memory layout:
    vector  : 0xffff0000 - 0xffff1000   (   4 kB)
    fixmap  : 0xffc00000 - 0xfff00000   (3072 kB)
    vmalloc : 0xc4000000 - 0xff800000   ( 952 MB)
    lowmem  : 0xc0000000 - 0xc3a00000   (  58 MB)
    modules : 0xbf800000 - 0xc0000000   (   8 MB)
      .text : 0xc0008000 - 0xc024530c   (2293 kB)
      .init : 0xc038b000 - 0xc03b4000   ( 164 kB)
      .data : 0xc03b4000 - 0xc03e4568   ( 194 kB)
       .bss : 0xc03e6000 - 0xc0412378   ( 177 kB)
SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
Preemptible hierarchical RCU implementation.
	Build-time adjustment of leaf fanout to 32.
	RCU restricting CPUs from NR_CPUS=4 to nr_cpu_ids=2.
RCU: Adjusting geometry for rcu_fanout_leaf=32, nr_cpu_ids=2
NR_IRQS:16 nr_irqs:16 16
ms_init_main_intc: np->name=ms_main_intc, parent=gic
ms_init_pm_intc: np->name=ms_pm_intc, parent=ms_main_intc
ss_init_gpi_intc: np->name=ms_gpi_intc, parent=ms_main_intc
Find CLK_cpupll_clk, hook ms_cpuclk_ops
<CLK_hemcu_216m> no mux-width, set to default 2 bits
<CLK_miu_xd2miu> no mux-width, set to default 2 bits
arm_arch_timer: Architected cp15 timer(s) running at 6.00MHz (virt).
clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x1623fa770, max_idle_ns: 440795202238 ns
sched_clock: 56 bits at 6MHz, resolution 166ns, wraps every 4398046511055ns
Switching to timer-based delay loop, resolution 166ns
console [ttyS0] enabled
Calibrating delay loop (skipped), value calculated using timer frequency.. 12.00 BogoMIPS (lpj=6000)
pid_max: default: 4096 minimum: 301
Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
CPU: Testing write buffer coherency: ok
CPU0: update cpu_capacity 1024
CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
Setting up static identity map for 0x20008240 - 0x2000828c
CPU1: update cpu_capacity 1024
CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
Brought up 2 CPUs
SMP: Total of 2 processors activated (24.00 BogoMIPS).
CPU: All CPU(s) started in SVC mode.
devtmpfs: initialized
VFP support v0.3: implementor 41 architecture 2 part 30 variant 7 rev 5
clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 1911260446275000 ns
futex hash table entries: 16 (order: -2, 1024 bytes)
NET: Registered protocol family 16
DMA: preallocated 256 KiB pool for atomic coherent allocations


Version : MVX4##I2M#gc8dfcad42KL_LX409##[BR:reference]#XVM

GPIO: probe endhw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
hw-breakpoint: maximum watchpoint size is 8 bytes.
SCSI subsystem initialized
clocksource: Switched to clocksource arch_sys_counter
NET: Registered protocol family 2
TCP established hash table entries: 1024 (order: 0, 4096 bytes)
TCP bind hash table entries: 1024 (order: 2, 20480 bytes)
TCP: Hash tables configured (established 1024 bind 1024)
UDP hash table entries: 128 (order: 0, 6144 bytes)
UDP-Lite hash table entries: 128 (order: 0, 6144 bytes)
NET: Registered protocol family 1
hw perfevents: enabled with armv7_cortex_a7 PMU driver, 5 counters available
workingset: timestamp_bits=30 max_order=14 bucket_order=0
squashfs: version 4.0 (2009/01/31) Phillip Lougher
exFAT: Version 1.2.9
io scheduler noop registered
io scheduler deadline registered (default)
i2c /dev entries driver
1f221000.uart0: ttyS0 at MMIO 0x0 (irq = 30, base_baud = 10800000) is a unknown
1f221200.uart1: ttyS1 at MMIO 0x0 (irq = 31, base_baud = 10800000) is a unknown
1f220400.uart2: ttyS2 at MMIO 0x0 (irq = 32, base_baud = 10800000) is a unknown
[ mstar_mci_init() ]
eMMC: no SD 1006
>> [emmc] get dts [bus-width]: 4
>> [emmc] get dts [max-clks]: 0
>> [emmc] get dts [clk-driving]: 0
>> [emmc] get dts [cmd-driving]: 0
>> [emmc] get dts [data-driving]: 0
[ms_cpufreq_init] Current clk=1005326304
mstar_spinand_probe: mstar_spinand enableClock
MSYS: DMEM request: [BDMA]:0x00000840
MSYS: DMEM request: [BDMA]:0x00000840 success, CPU phy:@0x23642000, virt:@0xC3642000
MDrv_SPINAND_Init: Detected ID: MID =c8, DID =1
_dumpNandInformation:warning, Bytes / Page :  2048
_dumpNandInformation:warning, Pages / Block:  64
_dumpNandInformation:warning, Sector/ Page :  512
_dumpNandInformation:warning, Spare / Page :  64
_dumpNandInformation:warning, Current config r:4 w:4 drv:1
mstar_spinand_probe: Magic memcmp pass
mstar_spinand_probe: Get partition (Block 0 : page 1)
mstar_spinand_probe: CIS contains part info
mstar_spinand_probe: Before nand_scan()...
13 cmdlinepart partitions found on MTD device nand0
mstar_spinand_probe: Mtd parts parse
Creating 13 MTD partitions on "nand0":
0x000000140000-0x0000001a0000 : "IPL0"
0x0000001a0000-0x000000200000 : "IPL1"
0x000000200000-0x000000260000 : "IPL_CUST0"
0x000000260000-0x0000002c0000 : "IPL_CUST1"
0x0000002c0000-0x000000380000 : "UBOOT0"
0x000000380000-0x000000440000 : "UBOOT1"
0x000000440000-0x000000480000 : "ENV"
0x000000480000-0x0000004c0000 : "ENV1"
0x0000004c0000-0x0000004e0000 : "KEY_CUST"
0x0000004e0000-0x000000540000 : "LOGO"
0x000000540000-0x000000a40000 : "KERNEL"
0x000000a40000-0x000000f40000 : "RECOVERY"
0x000000f40000-0x000008000000 : "UBI"
mmc0: new high speed MMC card at address 0001
mmcblk0: mmc0:0001 4FTE4R 3.64 GiB
mmcblk0boot0: mmc0:0001 4FTE4R partition 1 4.00 MiB
mmcblk0boot1: mmc0:0001 4FTE4R partition 2 4.00 MiB
mmcblk0rpmb: mmc0:0001 4FTE4R partition 3 512 KiB
 mmcblk0: p1 p2
NET: Registered protocol family 17
[mstar_pm_init] resume_pbase=0x20011455, suspend_imi_vbase=0xC400D000
ThumbEE CPU extension supported.
Registering SWP/SWPB emulation handler
ubi0: attaching mtd12
ubi0: scanning is finished
ubi0: attached mtd12 (name "UBI", size 112 MiB)
ubi0: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
ubi0: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
ubi0: VID header offset: 2048 (aligned 2048), data offset: 4096
ubi0: good PEBs: 902, bad PEBs: 0, corrupted PEBs: 0
ubi0: user volume: 5, internal volumes: 1, max. volumes count: 128
ubi0: max/mean erase counter: 2/1, WL threshold: 4096, image sequence number: 0
ubi0: available PEBs: 32, total reserved PEBs: 870, PEBs reserved for bad PEB handling: 20
hctosys: unable to open rtc device (rtc0)
ubi0: background thread "ubi_bgt0d" started, PID 432
OF: fdt:not creating '/sys/firUBIFS (ubi0:0): UBIFS: mounted UBI device 0, volume 0, name "rootfs", R/O mode
UBIFS (ubi0:0): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
UBIFS (ubi0:0): FS size: 43552768 bytes (41 MiB, 343 LEBs), journal size 5967872 bytes (5 MiB, 47 LEBs)
UBIFS (ubi0:0): reserved for root: 0 bytes (0 KiB)
UBIFS (ubi0:0): media format: w4/r0 (latest is w4/r0), UUID 282B756E-5094-41C0-A7CC-5069A8B0AEAB, small LPT model
VFS: Mounted root (ubifs filesystem) readonly on device 0:13.
devtmpfs: mounted
This architecture does not have kernel memory protection.
hostname: can't open '/etc/hostname': No such file or directory
Starting syslogd: /etc/init.d/S01syslogd: line 16: start-stop-daemon: not found
FAIL
Starting klogd: /etc/init.d/S02klogd: line 16: start-stop-daemon: not found
FAIL
Running sysctl: OK
Starting mdev... /etc/init.d/S10mdev: line 12: start-stop-daemon: not found
ERROR
modprobe: can't change directory to '4.9.84': No such file or directory
Saving random seed: SKIP (read-only file system detected)
UBIFS (ubi0:1): background thread "ubifs_bgt0_1" started, PID 466
UBIFS (ubi0:1): start fixing up free space
UBIFS (ubi0:1): free space fixup complete
UBIFS (ubi0:1): UBIFS: mounted UBI device 0, volume 1, name "miservice"
UBIFS (ubi0:1): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
UBIFS (ubi0:1): FS size: 9269248 bytes (8 MiB, 73 LEBs), journal size 1650688 bytes (1 MiB, 13 LEBs)
UBIFS (ubi0:1): reserved for root: 0 bytes (0 KiB)
UBIFS (ubi0:1): media format: w4/r0 (latest is w4/r0), UUID A0EE05C0-0393-42B5-B4B7-9663A02FBD14, small LPT model
UBIFS (ubi0:2): background thread "ubifs_bgt0_2" started, PID 469
UBIFS (ubi0:2): start fixing up free space
UBIFS (ubi0:2): free space fixup complete
UBIFS (ubi0:2): UBIFS: mounted UBI device 0, volume 2, name "customer"
UBIFS (ubi0:2): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
UBIFS (ubi0:2): FS size: 39489536 bytes (37 MiB, 311 LEBs), journal size 5459968 bytes (5 MiB, 43 LEBs)
UBIFS (ubi0:2): reserved for root: 0 bytes (0 KiB)
UBIFS (ubi0:2): media format: w4/r0 (latest is w4/r0), UUID 8EB3C18D-F835-42E9-8BB8-0004225821F0, small LPT model
UBIFS (ubi0:3): background thread "ubifs_bgt0_3" started, PID 472
UBIFS (ubi0:3): start fixing up free space
UBIFS (ubi0:3): free space fixup complete
UBIFS (ubi0:3): UBIFS: mounted UBI device 0, volume 3, name "appconfigs"
UBIFS (ubi0:3): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
UBIFS (ubi0:3): FS size: 3047424 bytes (2 MiB, 24 LEBs), journal size 1142785 bytes (1 MiB, 8 LEBs)
UBIFS (ubi0:3): reserved for root: 0 bytes (0 KiB)
UBIFS (ubi0:3): media format: w4/r0 (latest is w4/r0), UUID 28595C04-1FED-466F-8452-0E6C84938D13, small LPT model
UBIFS (ubi0:4): background thread "ubifs_bgt0_4" started, PID 475
UBIFS (ubi0:4): start fixing up free space
UBIFS (ubi0:4): free space fixup complete
UBIFS (ubi0:4): UBIFS: mounted UBI device 0, volume 4, name "parameter"
UBIFS (ubi0:4): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
UBIFS (ubi0:4): FS size: 3047424 bytes (2 MiB, 24 LEBs), journal size 1142785 bytes (1 MiB, 8 LEBs)
UBIFS (ubi0:4): reserved for root: 0 bytes (0 KiB)
UBIFS (ubi0:4): media format: w4/r0 (latest is w4/r0), UUID 845E6A8A-251C-4ADB-ADDD-D5DF4827C20D, small LPT model
mhal: loading out-of-tree module taints kernel.
mhal: module license 'PROPRIETARY' taints kernel.
Disabling lock debugging due to kernel taint
mhal driver init
jpe driver probed
DivpProcInit 515
module [sys] init
MI_SYSCFG_SetupMmapLoader default_config_path:/config/config_tool, argv1:/config/load_mmap,argv2:/config/mmap.ini
Function = init_glob_miu_kranges, Line = 640, Insert KProtect for LX @ MIU: 0
Function = init_glob_miu_kranges, Line = 649, [INIT] for LX0 kprotect: from 0x20000000 to 0x23F00000, using block 0
config...... strPath:/config/config_tool, argv0:/config/load_config
function:parese_Cmdline,pCmd_Section:0x3f00000
mm
a_
he
ap
_n
am
e0
    miu=0,sz=500000  reserved_start=23a00000
r_front->miuBlockIndex:0,r_front->start_cpu_bus_pa:0x20000000,r_front->start_cpu_bus_pa+r_front->length:0x23a00000
mi_sys_mma_allocator_create success, heap_base_addr=23a00000 length=500000
Kernel CONFIG_HZ = 1000
Sigmastar Module version: project_commit.aa96c08 sdk_commit.050b243 /home/causer/swnas/workspace/ALL--ALKAID--ReleaseBuild/alka
module [gfx] init
module [disp] init
module [panel] init
[ss_gpi_intc_domain_alloc] hw:3 -> v:55
----------gsl_ts_init----------
[hr2046]:hr2046_init
Goodix-TS 1-005d: ID 911, version: 1060
Goodix-TS 1-005d: Direct firmware load for goodix_911_cfg.bin failed with error -2
input: Goodix Capacitive TouchScreen as /devices/soc0/soc/1f223200.i2c1/i2c-1/1-005d/input/input0
RPC: Registered named UNIX socket transport module.
RPC: Registered udp transport module.
RPC: Registered tcp transport module.
RPC: Registered tcp NFSv4.1 backchannel transport module.
ntfs: driver 2.1.32 [Flags: R/O MODULE].
insmod: can't insert '/config/modules/4.9.84/exfat.ko': No such file or directory
fuse init (API version 7.26)
MSYS: DMEM request: [AESDMA_ENG]:0x00001000
MSYS: DMEM request: [AESDMA_ENG]:0x00001000 success, CPU phy:@0x23643000, virt:@0xC3643000
MSYS: DMEM request: [AESDMA_ENG1]:0x00001000
MSYS: DMEM request: [AESDMA_ENG1]:0x00001000 success, CPU phy:@0x23644000, virt:@0xC3644000
env name CurrentVersion value 0.0.0
env name EMMCUpgradeEnable value 0
env name Mstarbin valrandom: fast init done
ue 20150709
env name UpgradeDev value usb
env name UpgradeDone value 1
env name UpgradeImage value ChituUpgrade.bin
env ncryptodev: driver 1.10(a1e738a) loaded.
ame UpgradeStatus value 0
env name autoestart value 0
env name beep_pwm_channel value 3
env name beep_pwm_pad value 12
env name bootargs value console=ttyS0,115200 ubi.mtd=UBI,2048 root=ubi:rootfs ro rootfstype=ubifs init=/linuxrc rootwait=1 LX_MEM=0x3f00000 mma_heap=mma_heap_name0,miu=0,sz=0x500000 mma_memblock_remove=1 highres=on mmap_reserved=fb,miu=0,sz=0x300000,max_start_off=0x3300000,max_end_off=0x3600000 mtdparts=nand0:384k@1280k(IPL0),384k(IPL1),384k(IPL_CUST0)usbcore: registered new interface driver usbfs
usbcore: registered new interface driver hub
,384k(IPL_CUST1),768k(UBOOT0),768k(UBOOT1),256k(Eusbcore: registered new device driver usb
NV),256k(ENV1),0x20000(KEY_CUST),0x60000(LOGO),0x500000(KERNEL),0x500000(RECOVERY),-(UBI)
env name bootcmd value nand read.e 0x22000000 KERNEL 0x1d7ab8; ; bootm 0x22000000; nand read.e 0x22000000 RECOVERY 0x1d7ab8; bootm 0x22000000;
env name bootdelay value 1
env name chitu_factory_mode value 2
env name default_off_pad value 4,5
env name dispout value Sehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
Mstar_ehc_init version:20180309
ehci monitor start running
Sstar-ehci-2 H.W init
Titania3_series_start_ehc start
[USB] config miu select [70] [e8] [ef] [ef]
[USB] enable miu lower bound address subtraction
[USB] init squelch level 0x2
[USB] no platform_data, device tree coming
FAT-fs (mmcblk0p1): utf8 is not a recommended IO charset for FAT filesystems, filesystem will be case sensitive!
[USB][EHC] dma coherent_mask 0xffffffffffffffff mask 0xffffffffffffffff
FAT-fs (mmcblk0p1): Volume was not properly unmounted. Some data may be corrupt. Please run fsck.
BC disable
[USB] soc:Sstar-ehci-2 irq --> 38
Sstar-ehci-2 soc:Sstar-ehci-2: EHCI Host Controller
Sstar-ehci-2 soc:Sstar-ehci-2: new USB bus registered, assigned bus number 1
Sstar-ehci-2 soc:Sstar-ehci-2: irq 38, io mem 0xfd285000
LM40_480x800
env name dnsip value 0.0.0.0
env name ethact value sstar_emac
env name ethausb usb1: New USB device found, idVendor=1d6b, idProduct=0002
ddr value 66:66:68:16:6b:8b
env name fileaddr value 2usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
3a024f8
env name filesize value 193008
env name gatewayip vusb usb1: Product: EHCI Host Controller
usb usb1: Manufacturer: Linux 4.9.84 ehci_hcd
usb usb1: SerialNumber: mstar
hub 1-0:1.0: USB hub found
hub 1-0:1.0: 1 port detected
alue 0.0.0.0
env name ipaddr value 192.168.0.207
env name lcd_backlight_inversion Sstavr-ehci-1 H.W init
Titania3_series_start_ehc start
[USB] config miu select [70] [e8] [ef] [ef]
alue 0
env name lcd_backlight_pad value 90
e[USB] enable miu lower bound address subtraction
[USB] init squelch level 0x2
[USB] no platform_data, device tree coming
nv name lcd_reset_inversion value 0
env nam[USB][EHC] dma coherent_mask 0xffffffffffffffff mask 0xffffffffffffffff
BC disable
[USB] soc:Sstar-ehci-1 irq --> 37
e lcd_reset_pad value 89
env name mtddevname vSstar-ehci-1 soc:Sstar-ehci-1: EHCI Host Controller
Sstar-ehci-1 soc:Sstar-ehci-1: new USB bus registered, assigned bus number 2
Sstar-ehci-1 soc:Sstar-ehci-1: irq 37, io mem 0xfd284800
alue IPL0
env name mtddevnuusb usb2: New USB device found, idVendor=1d6b, idProduct=0002
usb usb2: New USB device strings: Mfr=3, Product=2, SerialNumber=1
m value 0
env name mtdids value nand0=nand0
env name mtdparts value mtdparts=nand0:384k@1280k(IPL0),384k(IPL1),384k(IPL_CUST0),384k(IPL_CUST1)usb usb2: Product: EHCI Host Controller
usb usb2: Manufacturer: Linux 4.9.84 ehci_hcd
usb usb2: SerialNumber: mstar
,hub 2-0:1.0: USB hub found
hub 2-0:1.0: 1 port detected
usbcore: registered new interface driver usb-storage
768k(UBOOT0),768k(UBOOT1),256k(ENV),256k(ENV1),0x20usbcore: registered new interface driver usbhid
usbhid: USB HID core driver
000(KEY_CUST),0x600usbcore: registered new interface driver usbserial
usbcore: registered new interface driver ch341
00(LOGO),0x500000(KERNEL),0x500000(RECOVERY),-usbserial: USB Serial support registered for ch341-uart
usbcore: registered new interface driver pl2303
usbserial: USB Serial support registered for pl2303
usbcore: registered new interface driver cdc_acm
cdc_acm: USB Abstract Control Model driver for USB modems and ISDN adapters
==20180309==> hub_port_init 1 #0
(UBI)Plug in USB Port2
==20180309==> hub_port_init 1 #0
Plug in USB Port1

env name netmask value 255.255.255.0
env name partition value nand0,0
env name rotate_enable value 1
env name rotate_mode value 1
env name serverip value 192.168.0.2
elibphy: Fixed MDIO Bus: probed
nv name shutdown_tip value 0
env name stderr value serial
env name stdin value serial
env name stdout value serial
env name usb_folder value images
umount: can't unmount /media/mmcblk0p1: Invalid argument
NTFS signature is missing.
Failed to mount '/dev/mmcblk0p1': Invalid argument
The device '/dev/mmcblk0p1' doesn't have a valid NTFS.
Maybe you selected the wrong device? Or the whole disk instead of a
partition (e.g. /dev/hda, not /dev/hda1)? Or the other way around?
MSYS: DMEM request: [emac0_buff]:0x00000812
MSYS: DMEM request: [emac0_buff]:0x00000812 success, CPU phy:@0x2364B000, virt:@0xC364B000
libphy: mdio: probed
mdio_bus mdio-bus@emac0: /soc/emac0/mdio-bus@emac0/ethernet-phy@0 has invalid PHY address
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 0
usb 1-1: new high-speed USB device number 2 using Sstar-ehci-2
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 1
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 2
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 3
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 4
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 5
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 6
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 7
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 8
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 9
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 10
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 11
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 12
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 13
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 14
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 15
umount: mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 16
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 17
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 18
can't unmount /media/mmcblk0p2: Invalid argumenmdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 19
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 20
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 21
t
NTFS signaturmdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 22
emdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 23
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 24
mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 25
 is missing.
Failed to mount '/dev/mmcblk0p2': Invalid argummdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 26
ent
The device '/demdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 27
v/mmcblk0p2' doesn't have a valid NTFS.
Maybe you smdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 28
elected the wrong device? Or the whole dimdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 29
sk instead of a
pamdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 30
rtition (e.g. /dev/hda, not /dev/mdio_bus mdio-bus@emac0: scan phy ethernet-phy at address 31
hda1[emac_phy_connect][3287] connected mac emac0 to PHY at mdio-bus@emac0:00 [uid=11112222, driver=SStar 10/100 Ethernet Phy]
usb 2-1: new high-speed USB device number 2 using Sstar-ehci-1
FAT-fs (mmcblk0p2): utf8 is not a recommended IO charset for FAT filesystems, filesystem will be case sensitive!
Linux video capture interface: v2.00
[EXFAT] trying to mount...
usb 2-1: New USB device found, idVendor=0781, idProduct=5591
)? Or tusb 2-1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
he other way around?
usb 2-1: Product: Ultra USB 3.0
usb 2-1: Manufacturer: SanDisk
usb 2-1: SerialNumber: 4C530000250415118130
usb-storage 2-1:1.0: USB Mass Storage device detected
[EXFAT] mounted successfully
[EXFAT] trying to unmount...
[EXFAT] unmounted successfully
scsi host0: usb-storage 2-1:1.0
hl_tpool_create_thread 0x6ffb4
usbcore: registered new interface driver uvcvideo
USB Video Class driver (1.1.1)
[sspi]:cs 8 sck 9 miso 11 mosi 10 config 14 status 73 done 13
[gpiospi]:sck 1 miso 3 mosi 2
usb 1-1: New USB device found, idVendor=0bda, idProduct=c820
usb 1-1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
usb 1-1: Product: 802.11ac NIC
usb 1-1: Manufacturer: Realtek
usb 1-1: SerialNumber: 123456
hl_tpool_create_thread 0x675cc
echo to syspath /sys/class/block/mmcblk0p2/uevent
echo to syspath /sys/class/block/mmcblk0p1/uevent
echo to syspath /sys/class/block/mmcblk0/uevent

(none) login: usbcore: registered new interface driver rtl8821cu
umount: can't unmount /media/mmcblk0p2: Invalid argument
NTFS signature is missing.
Failed to [emac_phy_link_adjust] EMAC Link Down
mount '/dev/mmcblk0p2': Invalid argument
The device '/dev/mmcblk0p2' doesFAT-fs (mmcblk0p2): utf8 is not a recommended IO charset for FAT filesystems, filesystem will be case sensitive!
[EXFAT] trying to mount...
n't have a valid NTFS.
Maybe you se[EXFAT] mounted successfully
lected the wrong device? Or the whole disk instead of a
partition (e.g. /dev/hda, not /dev/hda1)? Or the other way around?
umount: can't unmount /media/mmcblk0p1: Invalid argument
NTFS signature is missing.
Failed to mount '/dev/mmcblk0p1': Invalid argument
The device '/dev/mmcblk0p1' doesn't have a valid NTFS.
Maybe you selecteFAT-fs (mmcblk0p1): utf8 is not a recommended IO charset for FAT filesystems, filesystem will be case sensitive!
FAT-fs (mmcblk0p1): Volume was not properly unmounted. Some data may be corrupt. Please run fsck.
d the wrong device? Or the whole disk instead of a
partition (e.g. /dev/hda, not /dev/hda1)? Or the other way around?
hl_tpool_create_thread 0x62bc0
[GOP]HalGopUpdateGwinParam 720: GOP_id=011 not support
[GOP]HalGopSetArgb1555Alpha 1208: GOPId=0x11 not support
[GOP]HalGopSetArgb1555Alpha 1208: GOPId=0x11 not support
um
sstar_FB_SetBlending 402 u8GOP=1,u8win=0 aType=1 u8constAlpha=255
ount: can't unmount /media/mmcblk0: Invalid argument
NTFS signature is missing.
Failed to mount '/dev/mmcblk0': Invalid argument
The device '/dev/mmcblk0' doesn't have a valid NTFS.
Maybe you selected the wrong device? Or the whole disk instead of a
partition (e.g. /dev/hda, not /dev/hda1)? Or the other way arFreeing fb memory: 3072K
scsi 0:0:0:0: Direct-Access     SanDisk  Ultra USB 3.0    1.00 PQ: 0 ANSI: 6
sd 0:0:0:0: [sda] 60063744 512-byte logical blocks: (30.8 GB/28.6 GiB)
sd 0:0:0:0: [sda] Write Protect is off
ound?
mount: mounting /dev/mmcblk0 on /media/mmcblk0 failed:sd 0:0:0:0: [sda] Write cache: disabled, read cache: enabled, doesn't support DPO or FUA
 Device or resource busy
 sda:
sd 0:0:0:0: [sda] Attached SCSI removable disk
umount: can't unmount /media/sda: Invalid argument
NTFS signature is missing.
Failed to mount '/dev/sda': Invalid argument
The device '/dev/sda' doesn't have a valid NTFS.
Maybe you selected the wrong device? Or the whole disk FAT-fs (sda): utf8 is not a recommended IO charset for FAT filesystems, filesystem will be case sensitive!
instead of a
partition (e.gFAT-fs (sda): Volume was not properly unmounted. Some data may be corrupt. Please run fsck.
. /dev/hda, not /dev/hda1)? Or the other way around?
total face_number = 8
face_index 0 family_name Roboto + Cairo + Noto Sans CJK JP Bold style_name Bold
face_index 1 family_name Roboto + Cairo + Noto Sans CJK JP Regular style_name Regular
face_index 2 family_name Roboto + Cairo + Noto Sans CJK KR Bold style_name Bold
face_index 3 family_name Roboto + Cairo + Noto Sans CJK KR Regular style_name Regular
face_index 4 family_name Roboto + Cairo + Noto Sans CJK SC Bold style_name Bold
face_index 5 family_name Roboto + Cairo + Noto Sans CJK SC Regular style_name Regular
face_index 6 family_name Roboto + Cairo + Noto Sans CJK TC Bold style_name Bold
face_index 7 family_name Roboto + Cairo + Noto Sans CJK TC Regular style_name Regular
width 800, height 480
[hsc32c1][Info][13813]:hsc32c1_init start
[hsc32c1][Info][13821]:#########[ss_gpi_intc_domain_alloc] hw:41 -> v:56
[ss_gpi_intc_domain_alloc] hw:40 -> v:57
[ss_gpi_intc_domain_alloc] hw:58 -> v:58
[ss_gpi_intc_domain_alloc] hw:42 -> v:59
#################HSC32C1 VERSION 0326##########################
[lattice][Info][13833]:fpga_lattice_init ok
ERROR: Bus[0] in ms_i2c_xfer_write: Slave dev NAK, Addr: 0x82, Data: 0xff 0x80
i2c_write_reg Unable to send data: Connectionrandom: crng init done
 timed out
ERROR: Bus[0] in ms_i2c_xfer_write: Slave dev NAK, Addr: 0x82, Data: 0xee 0x1
i2c_write_reg Unable to send data: Connection timed out
ERROR: Bus[0] in ms_i2c_xfer_write: Slave dev NAK, Addr: 0x82, Data: 0xff 0x81
i2c_write_reg Unable to send data: Connection timed out
ERROR: Bus[0] in ms_i2c_xfer_write: Slave dev NAK, Addr: 0x82, Data: 0x0
i2c_read_reg Unable to send data: Connection timed out
[fpga][Info][13998]:#########[fpga]: real_x:11520 rea[ss_gpi_intc_domain_alloc] hw:43 -> v:60
l_y:5120 x:11520 y:5120 version:41.24 fpga_online 1########
[fpga][Info][13998]:#########[commit]:V1.5.0 --- f554c5f7_c8dfcad42 ########
hl_tpool_create_thread 0x52f00
[axis][Info][14010]:index 0 v0 0.840000 accleration 50.000000 dt 0.010000
[fpga_extend][Info][14012]:In: f0 = 671 accleration = 40000 df = 400 dt = 0.010000
#1#verify digest:9d 63 f5 cf 44 81 2d 8d c1 82 8f 2f 50 f6 59 4d
#2#verify digest:9d 63 f5 cf 44 81 2d 8d c1 82 8f 2f 50 f6 59 4d
hl_tpool_create_thread 0x6ec98
hl_tpool_create_thread 0x68610
hl_tpool_create_thread 0x6aef0
hl_tpool_create_thread 0x69830
hl_tpool_create_thread 0x6c3c0
[hl_net][Info][15112]:eth_callback
[hl_net][Info][15113]:#########thread msg eth0 event 1 status 0#########
client [530] connected, module:sys
hl_tpool_create_thread 0x5598c
hl_tpool_create_thread 0x53c40
[sdcp][Info][15138]:enter pthread sdcp_app_routine!
[sdcp][Info][15139]:enter pthread sdcp_udp_routine!
hl_tpool_create_thread 0x4a570
ERROR: Bus[0] in ms_i2c_xfer_read: Slave dev NAK, Addr: 0xc9, Data: 0x1f 0x69 0x59 0x7e 0xec 0x2e 0xb1
i2c_read Unable to send data: Connection timed out
ERROR: Bus[0] in ms_i2c_xfer_read: Slave dev NAK, Addr: 0xc9, Data: 0x1f 0x69 0x59 0x7e 0xec 0x2e 0xb1
i2c_read Unable to send data: Connection timed out
[core][Info][15422]:verify auth ok
hl_tpool_create_thread 0x335b0
[core][Info][15422]:core_routine start
[widget][Info][15433]:widget_bin_header.window_numbers = 34
[hl_wlan][Info][17101]:wlan_interface_append
[hl_wlan][Info][17101]:wpa_supplicant don't exist
start_addr=(0x8000), end_addr=(0x10000), buffer_size=(0x8000), smp_number_max=(4096)
Successfully initialized wpa_supplicant
rfkill: Cannot open RFKILL control device
[hl_wlan][Info][17904]:wlan init
[hl_net][Info][17908]:wlan_callback: status 2
[hl_net][Info][17918]:#########thread msg wlan0 event 0 status 0#########
[hl_net][Info][17918]:net_init wlan0 enable 1
[hl_net][Info][17918]:net_enable sm received event_id -2
[hl_net][Info][17918]:net_enable sm received event_id 0
[hl_wlan][Info][17923]:append ssid bysd_2.4G psk qysj123456
[sdcp][Info][17924]:sdcp app routine recv event id : 0
udhcpc: started, v1.34.1
udhcpc: broadcasting discover
udhcpc: broadcasting discover
[hl_wlan][Info][21970]:hl_wlan_get_scan_result
[hl_wlan][Info][21970]:wlan_constant.scan_result_numbers 0
[hl_wlan][Info][21970]:ssid sort done
[hl_wlan][Info][23661]:hl_wlan_get_scan_result
[hl_wlan][Info][23661]:wlan_constant.scan_result_numbers 28
[hl_wlan][Info][23661]:same ssid wifi 白杨时代成都 case
[hl_wlan][Info][23661]:same ssid wifi 国桢律师 case
[hl_wlan][Info][23661]:same ssid wifi 四川大铁物流有限公司 case
[hl_wlan][Info][23661]:same ssid wifi sg_guest_1 case
[hl_wlan][Info][23661]:same ssid wifi sg_dev_1 case
[hl_wlan][Info][23661]:same ssid wifi ZMS case
[hl_wlan][Info][23661]:ssid sort done
[app_network][Info][23661]:wifi scan results
[hl_net][Info][24057]:wlan_callback: status 3
udhcpc: broadcasting discover
udhcpc: broadcasting select for 172.16.21.27, server 172.16.21.1
udhcpc: lease of 172.16.21.27 obtained from 172.16.21.1, lease time 86400
deleting routers
adding dns 223.5.5.5
adding dns 119.6.6.6
[hl_net][Info][25162]:#########thread msg wlan0 event 2 status 2#########
[hl_net][Info][25162]:net_enable sm received event_id 10
[hl_net][Info][25162]:net_enable hl_callback_call1
[hl_net][Info][25162]:net_enable hl_callback_call2
[hl_net][Info][25162]:net_enable hl_callback_call1
[hl_net][Info][25162]:net_enable hl_callback_call2
[hl_net][Info][25162]:net_enable hl_sm_send_event NET_SM_EVENT_ID_DHCP_DISABLE
[sdcp][Info][25163]:sdcp app routine recv event id : 0
[hl_net][Info][25212]:#########thread msg wlan0 event 0 status 2#########
[hl_net][Info][25212]:net_enable sm received event_id 2
[hl_wlan][Info][25213]:current ssid not request ssid
[hl_wlan][Info][25213]:wlan connected bssid 3c:06:a7:c2:e5:aa ssid bysd_2.4G
[hl_wlan][Info][25229]:hl_wlan_get_scan_result
[hl_wlan][Info][25229]:wlan_constant.scan_result_numbers 28

[hl_wlan][Info][25229]:ssid sort done
[hl_wlan][Info][25229]:place connected ssid first bysd_2.4G
[app_network][Info][25230]:connect wifi succeed
[hl_wlan][Info][25237]:hl_wlan_get_scan_result
[hl_wlan][Info][25237]:wlan_constant.scan_result_numbers 28

[hl_wlan][Info][25237]:ssid sort done
[hl_wlan][Info][25237]:place connected ssid first bysd_2.4G
[hl_net][Info][25262]:#########thread msg wlan0 event 3 status 2#########
[hl_net][Info][25262]:net_enable sm received event_id 6
[hl_net][Info][25262]:dhcp success
[hl_net][Info][25262]:dns 0 223.5.5.5
[hl_net][Info][25262]:dns 1 119.6.6.6
[hl_net][Info][25313]:net_enable sm received event_id 1
[sdcp][Info][25315]:sdcp app routine recv event id : 0
[hl_net][Info][25389]:net_enable sm received event_id 9
[hl_net][Info][25439]:net_enable sm received event_id 0
[sdcp][Info][25446]:sdcp app routine recv event id : 0
udhcpc: started, v1.34.1
udhcpc: broadcasting discover
udhcpc: broadcasting select for 172.16.21.27, server 172.16.21.1
udhcpc: lease of 172.16.21.27 obtained from 172.16.21.1, lease time 86400
deleting routers
adding dns 223.5.5.5
adding dns 119.6.6.6
[hl_net][Info][25730]:net_enable sm received event_id 2
[hl_net][Info][25780]:net_enable sm received event_id 6
[hl_net][Info][25780]:dhcp success
[hl_net][Info][25781]:dns 0 223.5.5.5
[hl_net][Info][25781]:dns 1 119.6.6.6
[hl_net][Info][26122]:wlan0 lan connected
[sdcp][Info][26122]:sdcp :: udp init
[hl_net][Info][26175]:wlan0 wan connected
[sdcp][Info][26184]:sdcp app routine recv event id : 0

Terminating...
Thanks for using picocom
  ```
</details>