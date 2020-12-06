### 알아야할 규격

#### MQTT
TCP/IP 기반 publish/subscribe 메시징 전송 기술

#### z-wave
- 880 EU
- 900 US
- 920 KR

#### zigbee
- CC2531

### 도커에 USB 권한

- docker run -t -i --device=/dev/ttyUSB0 ubuntu bash
- docker run -t -i --privileged -v /dev/bus/usb:/dev/bus/usb ubuntu bash (USB에 대한 모든 권한을 주기 때문에 상당히 민감하게 취급해야한다)