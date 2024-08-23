# Adafruit 16-channel servo driver (HW-170)
* [DataSheet for PCA9685](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf)
* [Adafruit page](https://www.adafruit.com/product/1411)
* [Adafruit Servo library](https://learn.adafruit.com/adafruit-16-channel-pwm-slash-servo-shield/using-the-adafruit-library)

This is an device to control up to 16 servos built around PCA9685
(it was originally marketed to control LEDs strings)

* I2c communication link (4 addresses avail)
* This operates between 2.8v and 5.5v.
* Pulse width in 4096 steps
* Outputs are 5.5v tolerant. 
* 25Ma drive capability. 
* PWM freq range 24Hz to 1526 Hz.

# HS-318 SERVOS:
All motion is driven by HS-318 servos, which are controlled thru the LED driver (which provides PWM outputs, perfect for controlling these.)

Purchased from [ServoCity-HS318](https://www.servocity.com/hs-318-servo/)
* Pulse width 20 msec (50 hertz)
* Pulse rate rates 437 thru 2637 usec, 
* max rotation 210 degrees.
* Rotates CLOCKWISE with increasing Pulse Width.

# DOF
All 6 are driven by the ESP32's LED driver. In our code, the 'Servo' class handles these.
1. Rotate.
1. Nod/Tilt uses two servos (left and right) combine for tilt and nod.
1. Jaw (1 servo)
1. Eyes - one LED per per eye (LEYE and REYE).


