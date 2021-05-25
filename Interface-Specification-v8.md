# Block read

## Per motor

### `motor_potcur`
| Bit | Description |
| --- | --- |
| 31-16 | pot |
| 15-0 | current |

### `motor_status`
| Bit | Description |
| --- | --- |
| 31-30 | unused |
| 29 | axis enable |
| 28-20 | unused |
| 19-16 | axis fault code |
| 15-0 | voltage: DAC output on QLA Rev 1.5+; duty cycle on dRAC|
## Per encoder

# Block write

## Per motor

### `motor_command`
| Bit | Description |
| --- | --- |
| 31 | valid |
| 30 | collect data |
| 29 | axis enable |
| 28 | axis enable mask |
| 27-24 | control mode: 0=current; 1=voltage/duty cycle |
| 23-0 | setpoint: left-aligned |
