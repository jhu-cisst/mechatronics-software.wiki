# Block read
Nm = number of motors

Ne = number of encoders

`timestamp`

`status`

`digital io`

`temperature`

`adc_in` * Nm 

`enc_pos` * Ne

`enc_period` * Ne

`enc_qtr1` * Ne

`enc_qtr5` * Ne

`enc_run` * Ne

`motor_status` * Nm

Number of quadlets = 1 + 4 + 2 * Nm + 5 * Ne. 

dRAC = 60.

We append `motor_status` * Nm at the end of the block to maintain backward compatibility with QLA in AmpIO. If we set Nm=4 and Ne=4 and truncate the trailing `motor_status`, the packet has the same structure as v7. 

## Per board
### `status`
|  Bit  | Description |
|-----  |:------------|
| 31-28 | Number of channels (4) **where to put number of encoder channels/number of motor channels?**|
| 27-24 | Rotary Switch     |
|    23 | Watchdog Timeout  |
|    22 | Unused (0; was eth1394 bit in Rev 5-6 firmware) |
|    21 | QLA digital output config valid (Rev 5+ firmware, 0 in prior versions) |
|    20 | QLA digital output config, 0=MOSFET, 1=Bidirectional (Rev 5+ firmware, 0 in prior versions) |
|    19 | Motor voltage good |
|    18 | Power enable control |
|    17 | Safety relay status |
|    16 | Safety relay control |
|    15 | Motor power fault (Rev 6+ firmware, with QLA 1.4+) |
|    14 | **safety chain status**, 0=open, 1=closed |
| 13-0 | Unused (0)        |

## Per motor

### `adc_in`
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
| 15-0 | voltage, DAC output on QLA Rev 1.5+; duty cycle on dRAC|
## Per encoder

# Block write

`header`

`motor_command` * Nm

`status`

## Per board

### `header`

In `motor_command`, `axis enable`=1 and `axis enable mask`=0 is an illegal state. We use this state to detect the first quadlet for each board.

The `header` has the following bitfields: 


`xx10 xxxx xxxx xxxx xxxx iiii jjjj jjjj`


`x` = don't care

`iiii` = board id

`jjjj jjjj` = number of quadlets for this board (Nm + 2)
 

### `status`
|  Bit  | Description |
|-----  |:------------|
| 31-23  | Unused (0) |
|    24  | 1 -> redetect digital output configuration (Rev 7+) |
|    23  | Unused (0; was mask for eth1394 mode, Rev 5-6 firmware) |
|    22  | Unused (0; was eth1394 bit, Rev 5-6 firmware) |
|    21  | Mask for software reset/reboot |
|    20  | Global reset (Rev 1-6), reboot (Rev 7+) |
|    19  | Mask for power enable |
|    18  | Power enable control |
|    17  | Mask for safety relay |
|    16  | Safety relay control |
| 15-0  | Unused (0)        |

## Per motor

### `motor_command`
| Bit | Description |
| --- | --- |
| 31 | valid |
| 30 | collect data |
| 29 | axis enable |
| 28 | axis enable mask |
| 27-24 | control mode, 0=current; 1=voltage/duty cycle |
| 23-0 | setpoint, left-aligned |
