The mosquitto in-topic is ESP32-C3-12131415 (ESP32-C3- + the chipid) this is hardcoded.

The ESP32-C3-Switch listens to incoming mosquitto messages in json format. you can use
- {"switch":"on"} and {"switch":"off"} 
- {"duty":0} or {"duty":2000} to set the pwm

When the switch is changed otherwise, mosquitto messages are send, 
- format 1 {"idx":123,"nvalue":1} or {"idx":123,"nvalue":0}
- format 2 {"idx":123,"state":1,"duty":1234} or {"idx":123,"state":0,"duty":0}