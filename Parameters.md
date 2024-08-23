# PARAMETERS 
Parameters are stored in the nvs partition in flash, and can be set by user commands.

The 'version

The PWMFREQ is set at compile time. The min/max limits are run-time prefrences 
stored in FLASH.

The 'flashversion
* PWMFREQ=50 (hz) ALL SERVOS use a PWM frequency of 50Hz (20 msec).
* JAWmin, JAWmax 
The JAW, ROTATE, TILTPAN_1 and TILTPAN_2 servos are configured with a max and min value.
* For TILT and PAN servos, a reverse kinetics module translates angles (in degrees) to 
the required motion.
