# ADXL345 (3-axis Accelerometer)
## FEATURES:
* Ultralow power: as low as 23 µA in measurement mode and 0.1 µA in standby mode at VS = 2.5 V (typical)
* Power consumption scales automatically with bandwidth
* User-selectable resolution
   * Fixed 10-bit resolution
   * Full resolution, where resolution increases with g range, up to 13-bit resolution at ±16 g (maintaining 4 mg/LSB scale factor in all g ranges)
* Embedded memory management system with FIFO technology minimizes host processor load
* Single tap/double tap detection
* Activity/inactivity monitoring
* Free-fall detection
* Supply voltage range: 2.0 V to 3.6 V
* I/O voltage range: 1.7 V to VS
* SPI (3- and 4-wire) and I2C digital interfaces
* Flexible interrupt modes mappable to either interrupt pin
* Measurement ranges selectable via serial command
* Bandwidth selectable via serial command 

> Specification: https://www.analog.com/media/en/technical-documentation/data-sheets/ADXL345.pdf

## Register
![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/ADXL345-Registermap.png)

## Adress of ADXL345
The adress of ADXL345 is `0x53`

```
SAMPLE CODE SNIPPET:

import smbus
i2c_bus = smbus.SMBus(1)    # Get I2C bus: 0 = /dev/i2c-0 , 1 = /dev/i2c-1
DEVICE_ADDRESS = 0x53  
```

## BW_RATE (Sampling Time Selection Register)
The register of BW_Rate is `0x2c`

![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/ADXL345-0x2c.png)

**LOW_POWER Bit**
A setting of 0 in the LOW_POWER bit selects normal operation, and a setting of 1 selects reduced power operation, which has somewhat higher noise (see the Power Modes section for details).

**Rate Bits**

![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/ADXL345-BW_Rate.png)

```
SAMPLE CODE SNIPPET:

# Select bandwidth rate register: 0x2C , 0x0A(hex)=0000 1010(bin)
# Normal mode, Output data rate = 100 Hz 
bus.write_byte_data(_DEVICE_ADDRESS_, 0x2C, 0x0A) 
```

## POWER_CTL (Power-Saving Features Control)
The register of POWER_CTL is `0x2d`

![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/ADXL345-0x2d.png)

**Link Bit**
A setting of 1 in the link bit with both the activity and inactivity functions enabled delays the start of the activity function until inactivity is detected. After activity is detected, inactivity detection begins, preventing the detection of activity. This bit serially links the activity and inactivity functions. When this bit is set to 0, the inactivity and activity functions are concurrent. When clearing the link bit, it is recommended that the part be placed into standby mode and then set back to measurement mode with a subsequent write. This is done to ensure that the device is properly biased if sleep mode is manually disabled; otherwise, the first few samples of data after the link bit is cleared may have additional noise, especially if the device was asleep when the bit was cleared.

**AUTO_SLEEP Bit**
If the link bit is set, a setting of 1 in the AUTO_SLEEP bit enables the auto-sleep functionality. In this mode, the ADXL345 automatically switches to sleep mode if the inactivity function is enabled and inactivity is detected (that is, when acceleration is below the THRESH_INACT value for at least the time indicated by TIME_INACT). If activity is also enabled, the ADXL345 automatically wakes up from sleep after detecting activity and returns to operation at the output data rate set in the BW_RATE register. A setting of 0 in the AUTO_SLEEP bit disables automatic switching to sleep mode. 
When clearing the AUTO_SLEEP bit, it is recommended that the part be placed into standby mode and then set back to measurement mode with a subsequent write. This is done to ensure that the device is properly biased if sleep mode is manually disabled; otherwise, the first few samples of data after the AUTO_SLEEP bit is cleared may have additional noise, especially if the device was asleep when the bit was cleared. 

**Measure Bit**
A setting of 0 in the measure bit places the part into standby mode, and a setting of 1 places the part into measurement mode. The ADXL345 powers up in standby mode with minimum power consumption.

**Sleep Bit**
A setting of 0 in the sleep bit puts the part into the normal mode of operation, and a setting of 1 places the part into sleep mode.

**Wakeup Bits**

![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/ADXL345-Wakeup_Bits.png)

```
SAMPLE CODE SNIPPET:

# Select power control register: 0x2D, 0x08(hex)=0000 1000(bin)
# Auto Sleep disable 
bus.write_byte_data(_DEVICE_ADDRESS_, 0x2D, 0x08)
```

## DATA_FORMAT (Data Format Control)
The register of BW_Rate is `0x31`

![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/ADXL345-Data_Format.png)

**SELF_TEST Bit**
A setting of 1 in the SELF_TEST bit applies a self-test force to the sensor, causing a shift in the output data. A value of 0 disables the self-test force.

**SPI Bit**
A value of 1 in the SPI bit sets the device to 3-wire SPI mode, and a value of 0 sets the device to 4-wire SPI mode. 

**INT_INVERT Bit**
A value of 0 in the INT_INVERT bit sets the interrupts to active high, and a value of 1 sets the interrupts to active low.

**FULL_RES Bit**
When this bit is set to a value of 1, the device is in full resolution mode, where the output resolution increases with the g range set by the range bits to maintain a 4 mg/LSB scale factor. When the FULL_RES bit is set to 0, the device is in 10-bit mode, and the range bits determine the maximum g range and scale factor.

**Justify Bit**
A setting of 1 in the justify bit selects left-justified (MSB) mode, and a setting of 0 selects right-justified mode with sign extension.

**Range Bits**

![](https://github.com/msandholz/RaspberryPi_Sensors/blob/master/images/ADXL345-Range.png)

```
SAMPLE CODE SNIPPET:

# Select data format register: 0x31, 0x08(hex)=0000 1000(bin)
# Self test disabled, 4-wire interface, Full resolution, Range = +/-2g
bus.write_byte_data(_DEVICE_ADDRESS_, 0x31, 0x08)
```


## DATAX (X-Axis Data)
Reading acceleration on x-axis in register LSB `0x32` and MSB `0x33`

```
SAMPLE CODE SNIPPET:

# Read data back from X-Axis LSB (0x32) and X-Axis MSB (0x33)
data0 = bus.read_byte_data(_DEVICE_ADDRESS_, 0x32)
data1 = bus.read_byte_data(_DEVICE_ADDRESS_, 0x33)

# Convert the data to 10-bits
xAccl = ((data1 & 0x03) * 256) + data0

if xAccl > 511 :
    xAccl -= 1024
```

## DATAY (Y-Axis Data)
Reading acceleration on y-axis in register LSB `0x34` and MSB `0x35`

```
SAMPLE CODE SNIPPET:

# Read data back from Y-Axis LSB (0x34) and Y-Axis MSB (0x35)
data0 = bus.read_byte_data(_DEVICE_ADDRESS_, 0x34)
data1 = bus.read_byte_data(_DEVICE_ADDRESS_, 0x35)

# Convert the data to 10-bits
yAccl = ((data1 & 0x03) * 256) + data0

if yAccl > 511 :
    yAccl -= 1024
```

## DATAZ (Z-Axis Data)
Reading acceleration on z-axis in register LSB `0x36` and MSB `0x37`

```
SAMPLE CODE SNIPPET:

# Read data back from Y-Axis LSB (0x36) and Y-Axis MSB (0x37)
data0 = bus.read_byte_data(_DEVICE_ADDRESS_, 0x36)
data1 = bus.read_byte_data(_DEVICE_ADDRESS_, 0x37)

# Convert the data to 10-bits
yAccl = ((data1 & 0x03) * 256) + data0

if yAccl > 511 :
    yAccl -= 1024
```


## INT_ENABLE (Interrupt Enable Control)

## INT_Source (Source of Interrupts)

```
====
Here is the code

Source code	   
# ADXL345 Python library for Raspberry Pi 
#
# author:  Jonathan Williamson
# license: BSD, see LICENSE.txt included in this package
# 
# This is a Raspberry Pi Python implementation to help you get started with
# the Adafruit Triple Axis ADXL345 breakout board:
# http://shop.pimoroni.com/products/adafruit-triple-axis-accelerometer
 
import smbus
from time import sleep
 
# select the correct i2c bus for this revision of Raspberry Pi
revision = ([l[12:-1] for l in open('/proc/cpuinfo','r').readlines() if l[:8]=="Revision"]+['0000'])[0]
bus = smbus.SMBus(1 if int(revision, 16) >= 4 else 0)
 
# ADXL345 constants
EARTH_GRAVITY_MS2   = 9.80665
SCALE_MULTIPLIER    = 0.004
 
DATA_FORMAT         = 0x31
BW_RATE             = 0x2C
POWER_CTL           = 0x2D
 
BW_RATE_1600HZ      = 0x0F
BW_RATE_800HZ       = 0x0E
BW_RATE_400HZ       = 0x0D
BW_RATE_200HZ       = 0x0C
BW_RATE_100HZ       = 0x0B
BW_RATE_50HZ        = 0x0A
BW_RATE_25HZ        = 0x09
 
RANGE_2G            = 0x00
RANGE_4G            = 0x01
RANGE_8G            = 0x02
RANGE_16G           = 0x03
 
MEASURE             = 0x08
AXES_DATA           = 0x32
 
class ADXL345:
 
    address = None
 
    def __init__(self, address = 0x53):        
        self.address = address
        self.setBandwidthRate(BW_RATE_100HZ)
        self.setRange(RANGE_2G)
        self.enableMeasurement()
 
    def enableMeasurement(self):
        bus.write_byte_data(self.address, POWER_CTL, MEASURE)
 
    def setBandwidthRate(self, rate_flag):
        bus.write_byte_data(self.address, BW_RATE, rate_flag)
 
    # set the measurement range for 10-bit readings
    def setRange(self, range_flag):
        value = bus.read_byte_data(self.address, DATA_FORMAT)
 
        value &= ~0x0F;
        value |= range_flag;  
        value |= 0x08;
 
        bus.write_byte_data(self.address, DATA_FORMAT, value)
 
    # returns the current reading from the sensor for each axis
    #
    # parameter gforce:
    #    False (default): result is returned in m/s^2
    #    True           : result is returned in gs
    def getAxes(self, gforce = False):
        bytes = bus.read_i2c_block_data(self.address, AXES_DATA, 6)
 
        x = bytes[0] | (bytes[1] << 8)
        if(x & (1 << 16 - 1)):
            x = x - (1<<16)
 
        y = bytes[2] | (bytes[3] << 8)
        if(y & (1 << 16 - 1)):
            y = y - (1<<16)
 
        z = bytes[4] | (bytes[5] << 8)
        if(z & (1 << 16 - 1)):
            z = z - (1<<16)
 
        x = x * SCALE_MULTIPLIER 
        y = y * SCALE_MULTIPLIER
        z = z * SCALE_MULTIPLIER
 
        if gforce == False:
            x = x * EARTH_GRAVITY_MS2
            y = y * EARTH_GRAVITY_MS2
            z = z * EARTH_GRAVITY_MS2
 
        x = round(x, 4)
        y = round(y, 4)
        z = round(z, 4)
 
        return {"x": x, "y": y, "z": z}
 
if __name__ == "__main__":
    # if run directly we'll just create an instance of the class and output 
    # the current readings
    adxl345 = ADXL345()
 
    axes = adxl345.getAxes(True)
    print "ADXL345 on address 0x%x:" % (adxl345.address)
    print "   x = %.3fG" % ( axes['x'] )
    print "   y = %.3fG" % ( axes['y'] )
    print "   z = %.3fG" % ( axes['z'] )


```
 




