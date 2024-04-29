### connect to wifi ###
After poweredup for the first time, the blue led is on, indicating that an accesspoint is opened with a name like ESP32_C3-12345. Connect to this, browse to 192.168.4.1/WIFIPORTAL and follow the obvious steps.
If you connect a white led on pin5 and gnd, you can test.

You can also very convenient connect via serial console: type **WIFI;ssid;password;** (the semicolons are important!)
If connected, type **device-reboot**.

These methods both inform you what ip the device got. When you browse to this ip you get the frontpage of the device.<br>
You will be prompted for a username and password.

### login ### 
If you have provided a password in the wifi config portal you can login with "admin" and that password. Otherwise the password is stil the default value "0000".

### change admin password ###
You can do this by rsetting the wifi (via menu) or via the serial console. (type set-adminpw;password)