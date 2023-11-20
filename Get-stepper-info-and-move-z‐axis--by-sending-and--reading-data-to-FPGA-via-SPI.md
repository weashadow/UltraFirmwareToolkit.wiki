To let the data send to FPGA work, one should first move axis manually on Saturn's control panel once, which will issue some init command to FPGA. This requirement should not be need in the future.

The FPGA should be placed into command mode first.

# Get current position

### Command
the command to issue `move axis` to fpga is `0x10fe`
```
const get_axis_info_command = 0x10fe;
```

### Return value from FPGA
* On a random position, the value is            `0x0200401f000001fe`
* After move axis up for 10mm, the value is     `0x0200803e000801fe`
* Continue move axis up for 10mm, the value is  `0x0200c05d000801fe`
* Then move axis down for 10mm, the value is    `0x0280803e000801fe`
* After homing Z axis the value is              `0x02800000008001fe`
* After moving Z axis to near top, the value is `0x0200203c030801fe`

It is showed that `return_value && 0xffffff000000` might be the current position of Z-axis, and `0x0280` , `0x0200` indicate the previous move direction.

# Move stepper motor

## Parameters
### Speed

The speed send to `fpga_stpper_ctrl` in manual control is:
1. move by 10mm and 50 mm: `0d8000`
2. move by 1mm: `0d5600`

### Distance

The distance send to `fpga_stepper_ctrl` is:
* move UP:
  1. move by 1mm: `0d800`
  2. move by 10mm: `0d8000`
  3. move by 50mm: `0d40000`
* move DOWN:
  1. move by 10mm: `0xffffe0c0`
  2. move by 50mm: `0xffff63c0`

It is obvious that move down is simply distance subtract by 0xffffffff.

## Data send to SPI by `spi_write`

1. move up by 10mm: `0x1400 401f 0000 01fe`
2. move down by 10mm: `0x1400 401f 8000 01fe`
3. move up by 1mm: `0x0e00 2003 0000 01fe`
4. move down by 50mm: `0x1400 409c 8000 01fe`

## Algorithm

Say move z axis up by 10mm:

### Speed
1. `fpga_f0` is equal to 671
2. `fpga_df` is equal to 400

```
const request_speed = 8000;
const speed = (request_speed - fpga_f0) / fpga_df;  // speed = 18
const speed_result = ((speed + 2 & 0xff) << 8 | (speed + 2) >> 8) & 0xff // speed_result = 0x1400
```

### Distance

```
const request_distance = 8000;
const distance_result = (request_distance & 0xff) << 8 | ( request_distance >> 8 ) & 0xff; // 0x4000 | 0x001f
                                                                                           // distance_result = 0x401f
```

### Direction

move up:
```
const direction_result = 0x0000;
```

move down:
```
const direction_result = 0x8000;
```

### Control Command
the command to issue `move axis` to fpga is `0x01fe`
```
const move_axis_command = 0x01fe;
```

### Construct data
```
const data_to_move_axis_by_10mm_up = speed_result << 48 + distance_result << 32 + direction_result << 16 + control_command;
// data_to_move_axis_by_10mm_up = 0x1400401f000001fe
```

### Send to FPGA

In order to adjust little endian chip, the data to be send should be reversed.

# Halt the stepper motor
the command to issue `move axis` to fpga is `0x00fe`
