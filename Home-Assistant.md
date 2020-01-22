## Auto-discovery in Home Assistant
1) To register the sensor in Home Assistant, open Config portal and select YES for "Register in HASS on next wake-up"
2) Next time Temper wakes up, it will register send discovery data to Home Assistant.    

**NOTE 1:** This assumes you already have Mosquitto set up and the MQTT credentials correctly set in Temper's web config.  
**NOTE 2:** Use example topics in Config portal when using auto discovery feature.