# zigbee网关

该多生理监护系统的基本架构是由香橙派主控节点和Zigbee协调器组成的。Zigbee协调器通过无线连接与各种生理传感器节点进行通信，包括脉率、血压、血氧和体温等传感器节点。传感器节点将采集到的生理数据通过Zigbee协议传输到协调器中，再由协调器将数据传输到香橙派主控节点上。

同时，香橙派主控节点通过连接阿里云IoT平台来实现生理数据的上传和存储。这样用户就可以随时远程查看和分析生理数据，或对传感器节点进行实时监测和控制。此外，系统还使用homeassistant和zha插件进行设备的管理和控制，为用户提供了一个友好的UI界面，包括实时监测、传感器采样频率设置、告警阈值等功能。通过zha插件的支持，homeassistant可以与Zigbee传感器节点进行通信，从而实现更加智能的控制和管理。

## 优势

使用香橙派等Linux设备作为服务器，运行Home assistant的Docker容器，具有以下优势：

- 更加灵活的数据处理能力：香橙派作为一款基于Linux系统的单板计算机，拥有更强大的计算和存储能力，可以更加灵活地处理传感器数据，包括数据处理、存储和上传等功能。
- 更加完善的UI界面和设备管理功能：Home assistant是一款开源免费的基于Web界面的智能家居管理软件，拥有庞大的用户社区和开发者社区，提供了更加友好和易于使用的UI界面和设备管理功能，可以更加方便地对生理传感器节点进行控制和管理。
- 更加灵活的系统扩展性：香橙派作为开源硬件，可以与各种不同的传感器和设备进行连接，拥有更加灵活的系统扩展性，可以根据用户的需求进行自定义开发和定制。

## 系统架构

多生理监护系统的架构如下：

- 香橙派
  - 主控节点
    - 作为系统的核心控制中心，负责对传感器节点进行控制和数据采集。
    - 通过WiFi或NB-IoT(串口控制NB-IoT模块）连接到阿里云IoT平台，实现与云端数据交互，包括数据上传和存储等功能。
    - 安装homeassistant，添加zha插件
      - 作为系统的UI界面，为用户提供友好的设备管理和控制功能。
      - 通过zha插件，与Zigbee传感器节点进行通信，实现更加智能的控制和管理。
  - Zigbee适配器
    - 作为无线网络的中心节点，负责与各个生理传感器节点进行通信，包括脉率、血压、血氧和体温等传感器节点。
    - 将采集到的生理数据通过Zigbee协议传输到香橙派主控节点。
- 生理传感器节点
  - 包括脉率、血压、血氧和体温等传感器节点。
  - 通过Zigbee协议与协调器进行无线连接，将采集到的生理数据传输到协调器中。

## zigbee协调器
### zigbee设备管理
![image](https://github.com/eternal-echo/zigbee-gateway-linux/assets/78364027/f51fa0cb-9975-4b9a-9b8f-e05753cfb715)

使用香橙派，连接zigbee适配器，通过Docker运行Home Assistant，添加ZHA插件即可连接zigbee传感器节点。  

![image](https://github.com/eternal-echo/zigbee-gateway-linux/assets/78364027/937b40f8-446a-4cfb-83b6-fe12924a7b0f)

### 云平台
默认情况下，可以使用板载的WiFi或以太网，即可连接到阿里云IoT平台。也支持通过串口控制NB-IoT模块连接到阿里云IoT平台。

封装AT模块(NB-IoT)或Socket接口(Wi-Fi或以太网)，使用阿里云平台提供的LinkSDK，与阿里云平台建立连接。

### zigbee传感器
修改Z-Stack中提供的Home Automation例程，将CC2530核心板作为zigbee传感器节点，并且连接Home Assistant的ZHA插件。  

目前使用一个DH11模块作为温度传感器，编写对应的驱动，通过CC2530将温度上报到zigbee协调器中，然后再Home Assistant中实时显示。  
![image](https://github.com/eternal-echo/zigbee-gateway-linux/assets/78364027/be46fc64-cf5c-4817-8d05-8bf3cc9ef97d)

使用Ubiqua抓包，可以看到zigbee传感器周期上报温度属性。
![image](https://github.com/eternal-echo/zigbee-gateway-linux/assets/78364027/5f5a8e2f-316f-46b8-8e9d-28a232516fd7)

后续添加新的集群，上传脉率、血压和血氧等属性。