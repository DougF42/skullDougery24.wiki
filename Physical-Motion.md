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


