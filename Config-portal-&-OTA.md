Config portal will start automatically at first run. 

## Starting Config portal manually
1) Connect microUSB power or pull GPIO12 to GND (either of those will enable Config AP)
2) Push the reset button

## Exit Config portal
Push reset button or click Save in Config portal.

## OTA Firmware update
1) Start config access point and connect to it from pc or phone
2) Head over to http://10.10.10.1/update
3) Upload the binary.  

**NOTE:** To generate binary in Arduino IDE, select Sketch -> Export compiled binary. The binary will be saved to the projects directory.

![alt text](https://github.com/mcer12/Temper-ESP8266/raw/master/Images/webconfig.png)