# C++/Arduino示例教程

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
    Serial.println("初始化芯片失败，请确认芯片连接是否正确");
    delay(1000);
  }
  
  delay(500);
  Serial.println("初始化芯片成功");
  while(sensor.openBmv080())
  {
    Serial.println("open失败");
    delay(1000);
  }
  Serial.println("open成功");
  delay(100);
  sensor.getBmv080ID(id);
  Serial.println("id is:" + String(id));
  delay(100);
  if(sensor.setBmv080Mode(0))
    Serial.println("模式设置成功");
}

float pm1,pm2_5,pm10;

void loop() {
  // put your main code here, to run repeatedly:
  if(sensor.getBmv080Data(&pm1,&pm2_5,&pm10))
  {
    Serial.println("读取成功");
    Serial.println("pm1:");
    Serial.println(pm1);
    Serial.println("pm2_5:");
    Serial.println(pm2_5);
    Serial.println("pm10:");
    Serial.println(pm10);
  }
  delay(1000);
  //Serial.println("读取失败");
}
````

## drawRect	
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::drawRect(int16_t x, int16_t y, int16_t w, int16_t h, uint16_t color)
```

* **说明:** 在`(x, y)`位置（左上边缘）绘制一个空心矩形，`w`和`h`是矩形的长和宽。
* **参数:**
    * `x`:矩形的起始点的x坐标位置。
    * `y`:矩形的起始点的y坐标位置。
    * `w`:矩形的宽度。 
    * `h`:矩形的高度。
	* `color`:矩形的颜色，该颜色为RGB565格式。
* **返回值:** 无

## begin

* **C++/Arduino原型:**

```C++
int DFRobot_BMV080_I2C::begin(void)
```

* **说明:** 初始化通信总线。
* **参数:** 无
* **返回值:** 无

## openBmv080

* **C++/Arduino原型:**

```C++
uint8_t DFRobot_BMV080::openBmv080(void)
```

* **说明:** 将bmv080句柄、写回调、读回调、延时回调函数传给bmv080 SDK，需要优先调用此函数再进行后续操作。
* **参数:** 无
* **返回值:** 
    * `0`:成功。
    * `其他值`:失败状态码。

## closeBmv080

* **C++/Arduino原型:**

```C++
bool DFRobot_BMV080::closeBmv080(void)
```

* **说明:** 关闭BMV080。
* **参数:** 无
* **返回值:** 
    * `1`:成功。
    * `0`:失败。

## resetBmv080

* **C++/Arduino原型:**

```C++
bool DFRobot_BMV080::resetBmv080(void)
```

* **说明:** 重置传感器单元，包括先前的配置都将恢复默认值。
* **参数:** 无
* **返回值:** 
    * `1`:成功。
    * `0`:失败。

## getBmv080DV

* **C++/Arduino原型:**

```C++
bool DFRobot_BMV080::getBmv080DV(uint16_t &major, uint16_t &minor, uint16_t &patch)
```

* **说明:** 获得传感器的驱动版本。
* **参数:** 
    * `major`:主要版本号。
    * `minor`:次要版本号。
    * `patch`:补丁版本号。
* **返回值:** 
    * `1`:成功。
    * `0`:失败。

## getBmv080ID

* **C++/Arduino原型:**

```C++
bool DFRobot_BMV080::getBmv080ID(char *id)
```

* **说明:** 获取传感器的ID。
* **参数:** 
    * `id`:用于存储ID的数组。
* **返回值:** 
    * `1`:成功。
    * `0`:失败。