This page provides a summary of onboard (not on the FPGA) PWM and GPIO functions that have been identified. Pins are not listed indicates there function are unknown and need further investment.
### PWM
1. /sys/class/pwm/pwm0 is used for control UV light
2. /sys/class/pwm/pwm2 is used for control chassis fan
3. /sys/class/pwm/pwm3 is used for beep

### GPIO
1. 0x56 is used to enable/disable the FPGA's command mode