# Block read

## Per motor

### `motor_potcur`

### `motor_status`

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
| 27-24 | control mode |
| 23-0 | setpoint |
