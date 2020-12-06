### 도커에 USB 권한

- docker run -t -i --device=/dev/ttyUSB0 ubuntu bash
- docker run -t -i --privileged -v /dev/bus/usb:/dev/bus/usb ubuntu bash