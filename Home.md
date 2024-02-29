Welcome to the skullDougery24 wiki!

# OVERVIEW:
* All motion is driven by HS-318 Servos.

We use an ESP32 to drive the Skull, which is configured as follows:
1.  Each Eye has 1 LED, (LEYE and REYE) driven from the ESP32's LED driver.
1. There are two motion servos (LEFT and RIGHT)that (combined) determine nod and tilt combined.
1. One JAW servo.
1. One ROTATE servo.

The ESP32 is responsible for motion.
1. Direct connection to another processor (Raspberry PI) ?
1. XLights or other network driver over WiFi?

Can the ESP32 do real-time sound analysis to drive the skull? 
Does the ESP32 have enough flash / eeprom to store music file?