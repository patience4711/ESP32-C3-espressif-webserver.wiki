This software is intended as an examle of the usage of the espressif webserver. The idea is that it should have all important functions working, like
- serving webpages
- handle forms
- handle events
- a simple wifi config portal
- setting of a static ip

As a bonus, the pwm is implemented.

### working ###
The switch can be operated in several ways, via the webinterface, a button (not yet implemented), via a timer, http api or mosquitto.
The frontpage has a switch button and a slider.
When we operate the slider, the duty value is changed, this determines the light intensity.
When we switch off, and on again, (manual, via a timer, via http api or mosquitto) this duty value is used.
We can save a duty value to be default, so after a reboot, this value is used.

Currently when we browse to **ip_of_esp/RUNACTION?sw=on**, or  **ip_of_esp/RUNACTION?sw=off** the switch is operated.



