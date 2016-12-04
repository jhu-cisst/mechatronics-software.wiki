## TODO
* Rename swig file to Amp1394.i & change module name
* Write some testing files 
* Document swig typemap techniques 

## AmpIO Wrapper

| No. | Methods         | Status | Python  |
|-----|-----------------|--------|---|
| 1   | ReadStatus      | Y      |   |
| 2   | ReadPowerStatus | Y      |   |
| 3   | ReadSafetyRelayStatus | Y      |   |
| 4   | ReadSafetyAmpDisable | Y      |   |
| 5   | ReadEncoderPreload | Y      |   |
| 6   | ReadDoutControl | Y      | [ret, high, low] = ReadDoutControl(index) |
| 7   | WritePowerEnable | Y      |   |
| 8   | WriteAmpEnable | Y      |   |
| 9   | WriteSafetyRelay | Y      |   | 
| 10   | WriteEncoderPreload | Y      |   |
| 11   | WriteDigitalOutput | Y      |   |
| 12   | WriteWatchdogPeriod | Y      |   |
| 13   | WriteDoutControl | Y      |   |
| 14   | WritePWM | Y      |   |
| 15   | GetDoutCounts | Y      |   |