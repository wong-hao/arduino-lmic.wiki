### 1 Overall
1. [LoRaWAN libraries](https://www.thethingsnetwork.org/forum/t/overview-of-lorawan-libraries-howto/24692/29)
   - [Semtech LMIC](https://lora-developers.semtech.cn/learn/hands-on-labs/how-to-build-deploy-a-lorawan-network/how-to-build-deploy-a-lorawan-network-introduction/)
   - [LoRaMAC](https://lora-developers.semtech.cn/learn/hands-on-labs/loramac-node-lab/loramac-node-lab-overview/)
### 2 Library
1. [Chirpstack](https://www.chirpstack.io/application-server/use/devices/#generic-arduino-lmic-based-devices
)

2. LMIC官方未提供CN470地区支持：
   - 需要自己手动根据LoRaWAN Regional Parameter文件添加支持
   - [Dragino CN470 support prototype](https://www.dragino.com/downloads/downloads/LoRa_IoT_Kit/v2-Kit/Single%20Channel%20LoRa%20IoT%20Kit%20v2%20User%20Manual_v1.0.7.pdf)

3. 下发MACCommand / OTAA入网注意事项: 
   - 要网关距离节点近
   - ``LMIC_DEBUG_LEVEL = 1``会增加成功率 (需要将``ControlOption = 0``，否则内存压力过大无法正常输出)

4. [限制Payload长度以更好Debug](https://github.com/mcci-catena/arduino-lmic#enabling-long-messages)
5. [调整RX窗口以更好处理下行链路及OTAA入网](https://github.com/mcci-catena/arduino-lmic#lmic_setclockerror) 

### 3 LoRa chip
1. [Dragino](https://www.dragino.com/products/lora/item/102-lora-shield.html)
- [sx1278](https://wiki.dragino.com/index.php?title=LoRa_Questions)
s
### 4 Sensors
1. [DHT22温湿度传感器](https://wiki.dfrobot.com.cn/_SKU_SEN0137_%E9%AB%98%E7%B2%BE%E5%BA%A6DHT22%E6%B8%A9%E6%B9%BF%E5%BA%A6%E4%BC%A0%E6%84%9F%E5%99%A8)
   - [adafruit](https://github.com/adafruit/DHT-sensor-library)
   - [Dragino](https://wiki.dragino.com/index.php?title=MyDevices)
   - 接线更改注意: VCC-3.3V / S-A1

2. [CCS811空气质量传感器](https://wiki.dfrobot.com.cn/_SKU_SEN0339_CCS811%E7%A9%BA%E6%B0%94%E8%B4%A8%E9%87%8F%E4%BC%A0%E6%84%9F%E5%99%A8)
   - [adafruit](https://github.com/adafruit/Adafruit_CCS811)

### 5 IDE
1. Arduino注意串口波特率与程序设置相同
2. [Visual Micro破解](https://blog.csdn.net/qq_43406116/article/details/120744326)
3. [Visual.Micro.Processing.Sketch.dll](https://link.jscdn.cn/sharepoint/aHR0cHM6Ly9zZXVlZHVjbjEtbXkuc2hhcmVwb2ludC5jb20vOnU6L2cvcGVyc29uYWwvMjIwMjA0NjAxX3NldV9lZHVfY24vRVZQWUpBV1hLclJOb2hVT2RZaUpqOUlCYlVaZFdCemNDekxfVmFuZG1nRFJkUT9lPTVmZm9NaA.jpg)