1. [TTN](https://www.thethingsnetwork.org/forum/t/overview-of-lorawan-libraries-howto/24692/29)

2. [Chirpstack](https://www.chirpstack.io/application-server/use/devices/#generic-arduino-lmic-based-devices
)

3. [CN470 support prototype](https://www.dragino.com/downloads/downloads/LoRa_IoT_Kit/v2-Kit/Single%20Channel%20LoRa%20IoT%20Kit%20v2%20User%20Manual_v1.0.7.pdf)

4. 下发MACCommand / OTAA入网注意事项: 
   - 要网关距离节点近
   - ``LMIC_DEBUG_LEVEL = 1``会增加成功率 (需要将``ControlOption = 0``，否则内存压力过大无法正常输出)

   
