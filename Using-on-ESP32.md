Using on ESP32 requires a serial monitor.
The serial monitor is included in VSCode with PlatformIO extension, (just click on "Monitor") but if you do not plan to use VSCode, you can use any serial monitor. The best you can use is PuTTy.

## Using with PuTTy

Open PuTTy, check "Serial" as Connenction Type, then enter the port name on the "Serial line" textbox and set 115200 as the baud rate. Press the reboot command on the ESP in order to see the full output since system start.

## Startup

The software has a startup phase, where some tests and preparation is done. You will see some output then a logo is printed.

If no previous configuration is saved, the ESSID to connect (WiFi with Internet connection) will be asked, followed by the password. If connection succeds, you can save this parameters for the next time by giving a password of exactly 16 chars. If no password is given, you will be requested to enter ESSID and password each time (*configuration is saved on SPIFFS flash encrypted with AES-128 that is the 16-char password/key*). If a password is given but the configuration file is not decrypted (wrong password/key) the configuration will be destroyed and the system will ask for ESSID/password again.
If the connection fails, system will reboot.
System will do other operations such as starting the AP interface, then will try to build Tor circuits. When at least one circuit is built and ready the SOCKS5 Proxy will be started and system will be ready giving a tiny command prompt:

`toresp32> `

You can type *help* to see available commands.

## Using proxy

Proxy is a SOCKS5 with or without authentication. On command prompt you can type *torproxy status* in order to see listening port (default: 80) and the user/password if authentication is required. Proxy will listen on all interfaces (AP/STA/loopback).
You can use the proxy from the same network of station interface if you are connected there or you can connect to the Access Point provided by the ESP32 system (type *netinfo* command to see ESSID and Password in order to connect).
Just configure your program to use the proxy (SOCKS5, DNS through SOCKS5 and so on). 
For example Firefox browser could be set by entering following options on the Proxy configuration (assuming you are connected to default system AP):

* HOST SOCKS: **10.0.0.1** Port: **80**
* SOCKSv5 **checked**
* Do not ask for credentials if password has been saved **checked**
* DNS Proxy for SOCKS v5 **checked**

Remember: do not expect high performances on web navigation!

