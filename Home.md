# zigbee-gateway
![image](https://user-images.githubusercontent.com/78364027/233913849-b1916de4-d800-4a9e-afc7-b1bb51ad7f70.png)

网关：
- 主控：香橙派（树莓派）
  - zigbee节点的接入：香橙派上运行[Zigbee2MQTT](https://github.com/Koenkk/zigbee2mqtt)来接收终端节点的传感器数据
  - 设备管理：安装Home Assistant作为MQTT服务器，参考[官方教程](https://www.zigbee2mqtt.io/guide/usage/integrations/home_assistant.html)添加[hassio-zigbee2mqtt](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt#installation)的集成组件，管理zigbee2mqtt中的设备
  - 云端：通过linksdk
- [zigbee适配器](https://www.zigbee2mqtt.io/guide/adapters/)：香橙派通过USB接口连接 [Zigbee USB Dongle](https://www.ti.com/tool/CC2531USB-RD)（CC2531芯片）实现Zigbee无线电通信。zigbee适配器[烧录](https://www.zigbee2mqtt.io/guide/adapters/flashing/flashing_the_cc2531.html)了Z-Stack的[协调器固件](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator/Z-Stack_Home_1.2/bin)

