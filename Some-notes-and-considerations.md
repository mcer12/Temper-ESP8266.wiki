## Charging
- Charging is set to around 130mA for slow and healthy charging. For faster charging you can replace R6 (10Kohm) with a different value. Check TP4054 datasheet for more details.
- TP4054 gets warm when charging and does negatively affect temperature measurement(~+5°C), I recommend to disable temperature measurement while charging(there is an option for that in Config portal).

## Improvement ideas
- remove breakout for GPIO2 as it's useless anyway (can't be pulled low at the startup).
- connect CHRG pin of TP4054 to GPIO12 to check if battery is fully charged. This would enable temperature sensing when charging is finished, regardless if the USB is still connected.
- connect reset button to EN pin instead of RST. This should allow to distinguish between timed wakeup and hard reset via _ESP.getResetInfoPtr()_. With current design, this is solved by comparing NTP time, therefore the sensor needs internet access. NTP checking can be removed but it would mean the temperature will be displayed on every startup.  
(Discussion about this here: https://www.reddit.com/r/esp8266/comments/erbmcm/distinguish_deep_sleep_wake_up_by_timer_vs_a/)
- use E-ink instead of led grid as a display (expensive but perfect for this purpose as it's always-on)
- Although testing proved current setup to be perfectly stable, ESP is pushing the 3.3V regulator to it's limit during bootup. If you're making custom PCB I suggest to add 470uF tantalum capacitor on 3.3V rail close to ESP.
- Add an option in Config portal for temperature / humidity offset. SHT30s that I use proved to be within spec temperature-wise (+-0.2°C) but difference between lowest and highest measured value was 7%. Simple offset value should be a good fix for that.