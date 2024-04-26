The serial monitor has the possibility to issue some commands. You should set no newline no carriagereturn. Now if you type **list-commands**, you get a list of the possible commands.
 
P.e you can set a variable "diagNose". When this is true, a lot of information is spit-out in the serial monitor. Please type "setvar;diagnose;1". This setting is remembered in eeprom. Better set it to 0 when you don't need the debug information.

![serial](https://github.com/patience4711/ESP32-C3-espressif-webserver/assets/12282915/e1c60b3d-0f96-42a4-93a6-700cade3ff87)
 