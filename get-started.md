After powerup the first time, the blue led is on, indicating that an accesspoin is opened with a name like ESP32_C3-12345. Connect to this, browse to 192.168.4.1/WIFIPORTAL and follow the obvious steps.
If you connect a white led on pin5 and gnd, you can test.

You can also very convenient connect via serial console: type **WIFI;ssid;password;** (the semicolons are important!)
If connected type **device-reboot**.