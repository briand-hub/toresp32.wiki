Version 1.1.0 comes with new features:

* Consensus for cache (no more microdescriptors)
* Exit policy check with default ports
* Faster proxy with async and parallel read/write, custom port enabled.
* 8 ready circuits
* Better performances
* Less memory used
* Support for ESP32-S2 and ESP32-WRover, full support for SPI RAM
* Statistics
* New commands and better, selective, log output
* Total debug suppression (increased performances)

## Consensus

The method to build the nodes cache is now based on consensus download from authority directories (previously v.1.0.0 used microdescriptors, pre-release used Onionoo service).

## Exit policy check

In the settings file *BriandTorDefines.hxx* now is available a new array where you can define "must-have" exit-node ports.

## Faster proxy 

New proxy uses now async (FreeRTOS) tasks and separated read/write operations. Some SDK config settings needed to be updated to achieve good performances and avoid crashes.

## Better performances, 8 ready circuits, less memory

Changes to sdkconfig settings allowed to have up to 8 built circuits and max. 6 working proxy connections. A queue has been implemented. Changes to settings led to more RAM available.

## Support for ESP32-S2 and ESP32-WRover, full support for SPI RAM

Thanks to the updates and testing of the basic library [LibBriandIDF](https://www.github.com/briand-hub/LibBriandIDF).

## Statistics 

Implemented a small statistics library, statistics are available through `torstats` command.

## New commands and better, selective, log output

New commands have been added and some other suppressed. Now a unique log command can manage specific levels for output to stdout. See [[Commands]].

## Total debug suppression (increased performances)

`ESP_LOGD` calls have been conditioned to a #define , if no variable `SUPPRESSDEBUG` is defined then all `ESP_LOGD` around the code are suppressed at compile-time. The `SUPPRESSDEBUG` is enabled by default but can be easly changed in the settings file *BriandTorDefines.hxx*.

Statistics shows a better performance on small platforms like ESP32:

### Suppress disabled



### Suppress enabled








 
