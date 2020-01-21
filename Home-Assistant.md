## Auto-discovery in Home Assistant
To register the sensor in Home Assistant, connect GPIO12 to GND and push the reset button. New device should pop up in MQTT integration containing Temperature, Humidity and Battery entities.  
**NOTE 1:** This assumes you already have Mosquitto set up and the MQTT credentials correctly set in Temper's web config.  
**NOTE 2:** Use example topics in Config portal when using auto discovery feature.