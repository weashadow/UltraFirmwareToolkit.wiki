> when sending to FPGA, the data to be send should be reversed to satisfy little endian.
## Parameter
The command issue to FPGA via SPI to request interrupt info is `0x12fe`, 

### Check if FPGA endstop enabled
After issue  `0x12fe` into FPGA via SPI. One can read 4 bytes from SPI.
When endstop is (possibly not enabled) and not reached, the value is `0x060f03fe`
command issue to fpga is `0x0e02fe`

### Get Endstop State
After issue  `0x12fe` into FPGA via SPI after enabled FGPA endstop and not endstop reached, the value is `0x060e03fe`
After issue  `0x12fe` into FPGA via SPI after enabled FGPA endstop and endstop reached, the value is `0x070e03fe`

Right now, there is no evidence showing that the FPGA can issue an interrupt to the SoC.