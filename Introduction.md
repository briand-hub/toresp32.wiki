## Basics

The software is a ESP32 / Linux Tor proxy client.
The advantage to use an ESP32 is to keep clean your computer from a Tor browser/client installation. However Tor Browser and Tor clients could be easly removed. Remember also that this system will not be able to remove logs/traces from your computer when web navigation or other programs are used!
The working principle is connecting the ESP32 station wifi interface to an existing, internet connected, WiFi and start a Circuit Manager instance to keep a certain number of Tor circuits built and ready to stream. The Access Point interface of ESP32 will accept one connection (you) and will provide a SOCKSv5 Proxy to redirect incoming/outgoing traffic through the Tor network.
The main components are:

* **Serial interface**: the serial interface provides communication between your computer and the system.
* **CircuitManager**: provides to keep Tor circuits ready to be used.
* **SOCKS5 Proxy**: an instance of a SOCKS5 proxy that will listen on all ESP interfaces (STA/AP/lo) and will provide to redirect traffic through Tor.
* **Command prompt**: a very tiny command prompt to execute useful commands, available within the serial interface.


## The STA interface

The station interface will be connected to a WiFi with Internet connection. This will be used for Tor network communications, but could also be used to access the proxy.
MAC address is changed randomly by default.

## The AP interface

This interface is started with random ESSID and Password in order to accept connection only from you.
MAC address is changed randomly by default.

## Settings file

Settings are kept in the header file in the *include/BriandTorDefines.hxx*. You can change any setting.

## Configuration file

When a valid STA connection is done at startup, you will be asked to save the configuration by entering a 16-char password. This password is the KEY for AES-128, ESSID and Password will be saved encrypted on the SPIFFS file system.

## The command prompt

The command prompt provides useful commands for interacting with the system. See the dedicated wiki page or type the *help* command in prompt.
