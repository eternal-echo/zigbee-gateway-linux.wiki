# zigbee-gateway
网关：
- 主控：香橙派（树莓派）上运行[Zigbee2MQTT](https://www.zigbee2mqtt.io/guide/getting-started/)来接收终端节点的传感器数据。
- [zigbee适配器](https://www.zigbee2mqtt.io/guide/adapters/)：香橙派通过USB接口连接 [Zigbee USB Dongle](https://www.ti.com/tool/CC2531USB-RD)（CC2531芯片）实现Zigbee无线电通信。zigbee适配器[烧录](https://www.zigbee2mqtt.io/guide/adapters/flashing/flashing_the_cc2531.html)了Z-Stack的[协调器固件](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator/Z-Stack_Home_1.2/bin)

