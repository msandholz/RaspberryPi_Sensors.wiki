# GY-521 (Accelerometer + Gyroscope + Temperature)
## FEATURES:
* MPU6050 sensor module is an integrated 6-axis Motion tracking device.
* It has a 3-axis Gyroscope, 3-axis Accelerometer, Digital Motion Processor and a Temperature sensor, all in a single IC.
* It can accept inputs from other sensors like 3-axis magnetometer or pressure sensor using its Auxiliary I2C bus.
* If external 3-axis magnetometer is connected, it can provide complete 9-axis Motion Fusion output.
* A microcontroller can communicate with this module using I2C communication protocol. Various parameters can be found by reading values from addresses of certain registers using I2C communication.
* Gyroscope and accelerometer reading along X, Y and Z axes are available in 2’s complement form.
* Gyroscope readings are in degrees per second (dps) unit; Accelerometer readings are in g unit.

> Specification: https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Register-Map1.pdf

> Further Information: https://elektro.turanis.de/html/prj075/index.html

## Output-Register
![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/GY521_Output_Registers.png)

> Note: Register Names ending in _H and _L contain the high and low bytes, respectively, of an internal register value. 

### Temperature Measurement (TEMP_OUT_H and TEMP_OUT_L):
The temperature in degrees C for a given register value may be computed as:

**Temperature in degrees C = (TEMP_OUT Register Value as a signed quantity)/340 + 36.53**

Please note that the math in the above equation is in decimal!


## Adress of MPU6050
The adress of MPU6050 is `0x68`

```
SAMPLE CODE SNIPPET:

import smbus
i2c_bus = smbus.SMBus(1)    # Get I2C bus: 0 = /dev/i2c-0 , 1 = /dev/i2c-1
DEVICE_ADDRESS = 0x68  
```

## Sample Rate Divider
The register of SMPRT_DIV is `0x19`

![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/GY521_Sample_Rate_Divider.png)


## Gyroscope Configuration
The register of GYRO_CONFIG is `0x1B`

![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/GY521_Gyro_Config_Register.png)

![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/GY521_Gyro_Config_Register_Values.png)


## Accelerometer Configuration
The register of ACCEL_CONFIG is `0x1C`


![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/GY521_Accelerator_Config_Register.png)

![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/GY521_Accelerator_Config_Register_Values.png)
