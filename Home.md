1. [TTN](https://www.thethingsnetwork.org/forum/t/overview-of-lorawan-libraries-howto/24692/29)

2. [Chirpstack](https://www.chirpstack.io/application-server/use/devices/#generic-arduino-lmic-based-devices
)

3. [CN470 support prototype](https://www.dragino.com/downloads/downloads/LoRa_IoT_Kit/v2-Kit/Single%20Channel%20LoRa%20IoT%20Kit%20v2%20User%20Manual_v1.0.7.pdf)

4. 下发MACCommand / OTAA入网注意事项: 
   - 要网关距离节点近
   - ``LMIC_DEBUG_LEVEL = 1``会增加成功率 (需要将``ControlOption = 0``，否则内存压力过大无法正常输出)

5. [DHT22温湿度传感器说明](https://wiki.dfrobot.com.cn/_SKU_SEN0137_%E9%AB%98%E7%B2%BE%E5%BA%A6DHT22%E6%B8%A9%E6%B9%BF%E5%BA%A6%E4%BC%A0%E6%84%9F%E5%99%A8)
   - [最新的库](https://github.com/adafruit/DHT-sensor-library)
   - [Dragino](https://wiki.dragino.com/index.php?title=MyDevices)

6. Cayenne LPP
   - [官方](https://developers.mydevices.com/cayenne/docs/lora/#lora-cayenne-low-power-payload)
   - [TTN](https://www.thethingsnetwork.org/forum/t/no-fields-is-shown-while-cayennelpp-payload-formats-configured/32798/2?u=learner)
   - [Chirpstack](https://forum.chirpstack.io/t/cayenne-lpp-decoding-error/1300/2?u=shirou_emiya)
   - [Rak](https://docs.rakwireless.com.cn/Product-Categories/WisNode/RAK7204/Quickstart/#%E6%95%B0%E6%8D%AE%E6%A0%BC%E5%BC%8F%E8%AF%B4%E6%98%8E)
   
