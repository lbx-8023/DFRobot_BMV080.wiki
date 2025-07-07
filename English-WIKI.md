# BMV080 API Function List
* [C++/Aduino Example Tutorial](#C++/Aduino Example Tutorial)
* [References](#References)
    * [begin](#begin)
    * [openBmv080](#openBmv080)
    * [closeBmv080](#closeBmv080)
    * [resetBmv080](#resetBmv080)
    * [stopBmv080](#stopBmv080)
    * [getBmv080DV](#getBmv080DV)
    * [getBmv080ID](#getBmv080ID)
    * [getBmv080Data](#getBmv080Data)
    * [setBmv080Mode](#setBmv080Mode)
    * [setIntegrationTime](#setIntegrationTime)
    * [getIntegrationTime](#getIntegrationTime)
    * [setDutyCyclingPeriod](#setDutyCyclingPeriod)
    * [getDutyCyclingPeriod](#getDutyCyclingPeriod)
    * [setObstructionDetection](#setObstructionDetection)
    * [getObstructionDetection](#getObstructionDetection)
    * [setDoVibrationFiltering](#setDoVibrationFiltering)
    * [getDoVibrationFiltering](#getDoVibrationFiltering)
    * [setMeasurementAlgorithm](#setMeasurementAlgorithm)
    * [getMeasurementAlgorithm](#getMeasurementAlgorithm)
    * [DFRobot_BMV080_I2C](#DFRobot_BMV080_I2C)


# C++/Arduino Example Tutorial

```C++
#include "DFRobot_BMV080.h"
#include <string>

SET_LOOP_TASK_STACK_SIZE(60 * 1024); // 60KB

DFRobot_BMV080_I2C sensor(&Wire);


void setup() {
  // put your setup code here, to run once:
  char id[13];
  Serial.begin(115200);
  delay(500);

  while(sensor.begin() != 0){
    Serial.println("Initialization of the chip failed. Please confirm if the chip connection is correct.");
    delay(1000);
  }
  
  delay(500);
  Serial.println("Initialization of the chip was successful.");
  while(sensor.openBmv080())
  {
    Serial.println("open error");
    delay(1000);
  }
  Serial.println("open successful");
  delay(100);
  sensor.getBmv080ID(id);
  Serial.println("id is:" + String(id));
  delay(100);
  if(sensor.setBmv080Mode(0))
    Serial.println("Mode setting successful");
}

float pm1,pm2_5,pm10;

void loop() {
  // put your main code here, to run repeatedly:
  if(sensor.getBmv080Data(&pm1,&pm2_5,&pm10))
  {
    Serial.println("Read successfully");
    Serial.println("pm1:");
    Serial.println(pm1);
    Serial.println("pm2_5:");
    Serial.println(pm2_5);
    Serial.println("pm10:");
    Serial.println(pm10);
  }
  delay(1000);
}
````
# References

## begin

* **C++/Arduino Example Tutorial:**

```C++
int DFRobot_BMV080_I2C::begin(void)
```

* **Description:** Initialize the communication bus.
* **Parameter:** none
* **Return Value:** none

## openBmv080

* **C++/Arduino Example Tutorial:**

```C++
uint8_t DFRobot_BMV080::openBmv080(void)
```

* **Description:** Pass the bmv080 handle, write callback, read callback, and delay callback functions to the bmv080 SDK. It is necessary to call this function first before proceeding with the subsequent operations.
* **Parameter:** 无
* **Return Value:** 
    * `0`:successful.
    * `Other values`: Failure status codes.

## closeBmv080

* **C++/Arduino Example Tutorial:**

```C++
bool DFRobot_BMV080::closeBmv080(void)
```

* **Description:** Close BMV080。
* **Parameter:** none
* **Return Value:** 
    * `1`:successful。
    * `0`:error。

## resetBmv080

* **C++/Arduino Example Tutorial:**

```C++
bool DFRobot_BMV080::resetBmv080(void)
```

* **Description:** Reset the sensor unit, including the previous configuration, and all settings will revert to their default values.
* **Parameter:** none
* **Return Value:** 
    * `1`:error。
    * `0`:successful。

## stopBmv080

* **C++/Arduino Example Tutorial:**

```C++
bool DFRobot_BMV080::stopBmv080(void)
```

* **Description:** Stop the sensor measurement.
* **Parameter:** none
* **Return Value:** 
    * `1`:successul。
    * `0`:error。

## getBmv080DV

* **C++/Arduino Example Tutorial:**

```C++
bool DFRobot_BMV080::getBmv080DV(uint16_t &major, uint16_t &minor, uint16_t &patch)
```

* **Description:**Obtain the driver version of the sensor.。
* **Parameter:** 
    * `major`:Main version number.
    * `minor`:Secondary version number.
    * `patch`:Patch version number.
* **Return Value:** 
    * `1`:successful。
    * `0`:error。

## getBmv080ID

* **C++/Arduino Example Tutorial:**

```C++
bool DFRobot_BMV080::getBmv080ID(char *id)
```

* **Description:** Obtain the ID of the sensor.
* **Parameter:** 
    * `id`:An array used for storing IDs.
* **Return Value:** 
    * `1`:successful。
    * `0`:error。

## getBmv080Data

* **C++/Arduino Example Tutorial:**

```C++
bool DFRobot_BMV080::getBmv080Data(float *PM1, float *PM2_5, float *PM10)
```

* **Description:** Obtain the output data from the sensor.
* **Parameter:** 
    * `PM1`:Used to store PM1 data.
    * `PM2_5`:Used to store PM2.5 data.
    * `PM10`:Used to store PM10 data.
* **Return Value:** 
    * `1`:successful
    * `0`:error。

## setBmv080Mode

* **C++/Arduino Example Tutorial:**

```C++
bool DFRobot_BMV080::setBmv080Mode(uint8_t mode)
```

* **Description:** Set the measurement mode of the sensor.
* **Parameter:** 
    * `mode`: 0: Continuous measurement 1: Measurement at specified time intervals

* **Return Value:** 
    * `1`:sucessful。
    * `0`:error。

## setIntegrationTime

* **C++/Arduino Example Tutorial:**

```C++
bool DFRobot_BMV080::setIntegrationTime(float integration_time)
```

* **Description:** Set the interval measurement time in the interval measurement mode.
* **Parameter:** 
    * `integration_time`:The set interval measurement time.

* **Return Value:** 
    * `1`:successful。
    * `0`:error。

## getIntegrationTime

* **C++/Arduino Example Tutorial:**

```C++
bool DFRobot_BMV080::getIntegrationTime(float integration_time)
```

* **Description:** Obtain the interval measurement time in the interval measurement mode.
* **Parameter:** 
    * `integration_time`:The interval measurement time obtained.

* **Return Value:** 
    * `1`:successful。
    * `0`:error。

## setDutyCyclingPeriod

* **C++/Arduino Example Tutorial:**

```C++
bool DFRobot_BMV080::setDutyCyclingPeriod(uint16_t duty_cycling_period)
```

* **Description:** Set the working period.
* **Parameter:** 
    * `integration_time`:Set the working cycle time.

* **Return Value:** 
    * `1`:successful。
    * `0`:error。

## getDutyCyclingPeriod

* **C++/Arduino Example Tutorial:**

```C++
bool DFRobot_BMV080::getDutyCyclingPeriod(uint16_t *duty_cycling_period)
```

* **Description:** 
* **Parameter:** 
    * `integration_time`:Obtain the working period.

* **Return Value:** 
    * `1`:successful。
    * `0`:error。

## setObstructionDetection

* **C++/Arduino原型:**

```C++
bool DFRobot_BMV080::setObstructionDetection(bool obstructed)
```

* **说明:** 设置是否开启障碍物检测。
* **参数:** 
    * `obstructed`: 0：关闭， 1：开启

* **返回值:** 
    * `1`:成功。
    * `0`:失败。

## getObstructionDetection

* **C++/Arduino原型:**

```C++
bool DFRobot_BMV080::getObstructionDetection(void)
```

* **说明:** 获取障碍物检测开启/关闭状态。
* **参数:** 无

* **返回值:** 
    * `1`:开启。
    * `0`:关闭。

## setDoVibrationFiltering

* **C++/Arduino原型:**

```C++
bool DFRobot_BMV080::setDoVibrationFiltering(bool do_vibration_filtering)
```

* **说明:** 是否启动震动过滤功能。
* **参数:** 
    * `do_vibration_filtering`: 0：关闭， 1：开启

* **返回值:** 
    * `1`:成功。
    * `0`:失败。

## getDoVibrationFiltering

* **C++/Arduino原型:**

```C++
bool DFRobot_BMV080::getDoVibrationFiltering(void)
```

* **说明:** 获取震动过滤功能开启/关闭状态。
* **参数:** 无

* **返回值:** 
    * `1`:开启。
    * `0`:关闭。

## setMeasurementAlgorithm

* **C++/Arduino原型:**

```C++
bool DFRobot_BMV080::setMeasurementAlgorithm(uint8_t measurement_algorithm)
```

* **说明:** 设置传感器测量算法。
* **参数:** 
    * `measurement_algorithm`:1：快速响应算法，2：平衡算法，3：高精度算法。

* **返回值:** 
    * `1`:成功。
    * `0`:失败。

## getMeasurementAlgorithm

* **C++/Arduino原型:**

```C++
uint8_t DFRobot_BMV080::getMeasurementAlgorithm(void)
```

* **说明:** 获取当前算法模式。
* **参数:** 无
    
* **返回值:** 
    * `1`:快速响应算法。
    * `2`:平衡算法。
    * `3`:高精度算法。

## DFRobot_BMV080_I2C

* **说明:** IIC通信模式下BMV080的构造函数。
* **用法:** 
```C++
DFRobot_BMV080_I2C sensor(&Wire);
```
