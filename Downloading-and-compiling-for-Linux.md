## Linux Porting

Debugging and testing in ESP32 could be a very hard task. So I defined the needed IDF functions to my base [library](https://www.github.com/briand-hub/LibBriandIDF) and made the project easy to compile and debug on Linux systems (Using Debian 10.0 Buster)

### Requirements

* gcc/g++ with version greater than 8.4 
* MbedTLS Library (*sudo apt install libmbedtls-dev*)
* Sodium Library (*sudo apt install libsodium-dev*)
* LibBriandIDF (see below)

## Compiling

First, clone the repo:

```bash
$ git clone https://github.com/briand-hub/toresp32
```

**WARNING: always refer to the latest release in order to have a stable and working code! For example:**

```bash
$ git clone https://github.com/briand-hub/toresp32.git -b v1.0.0
```

Install required libraries and switch the path to project root:

```bash
$ sudo apt install libsodium-dev libmbedtls-dev
$ cd toresp32
```

Then just clone the LibBriandIDF repo in the default path, like PlatformIO would do:

```bash
toresp32$ mkdir .pio
toresp32$ mkdir .pio/libdeps
toresp32$ mkdir .pio/libdeps/lolin_d32
toresp32$ cd .pio/libdeps/lolin_d32
toresp32/.pio/libdeps/lolin_d32$ git clone https://github.com/briand-hub/LibBriandIDF
```

Ready to build, use:

```bash
toresp32$ make
```

## Executing or debugging

To execute:

```bash
toresp32$ ./main_linux_exe
```

To debug with valgrind:

```bash
toresp32$ sudo apt install valgrind
toresp32$ make
toresp32$ valgrind ./main_linux_exe
```

