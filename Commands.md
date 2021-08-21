Here a list of the available commands, the same list could be obtained with the *help* command on prompt. Some commands are not available in Linux (they have no sense, such like `reboot` or networking commands).
Format is COMMAND : description

# v1.1.0

## System commands

```
help : display this.
time : display date and time.
devinfo : display device information.
meminfo : display short memory information.
netinfo : display network STA/AP interfaces information.
taskinfo : shows running tasks details.
staoff : disconnect STA.
staon : connect/reconnect STA.
stareconnect [on|off] : autoreconnect/do not autoreconnect STA.
apoff : turn off AP interface.
apon : turn on AP interface (will keep intact essid/password).
apnew : turn on AP interface (will CHANGE essid/password).
synctime : sync localtime time with NTP.
log [TAG] [N/E/W/I/D/V] : Sets the log level of specified tag,  type help log for details.
help log : Show details about log command.
reboot : restart device.
```

## Tor testing commands

```
myrealip : Show **REAL** IP address using (NON-TOR REQUEST).
torip : Show **TOR** IP address (TOR REQUEST, uses proxy on 127.0.0.1).
```

## Tor commands

```
torcache : print out the local node cache, all 3 files.
torcache refresh : refresh the tor cache.
torcircuits : print out the current tor circuit status.
torcircuits [restart|stop] : Invalidate all circuits pool, if restart rebuild again.
torproxy [start|stop|status] : Starts/Stops/Prints info SOCKS5 Proxy.
torproxyport [PORT] : Restarts the proxy on the provided custom port.
tor resolve [hostname] : Resolve IPv4 address through tor.
torstats : Prints tor statistics (even if proxy disabled).
```

## Testing commands

The following commands are available only if DEBUG is set (command: `log toresp32 D`)

```
search-guard : if DEBUG active, search and display info for a guard node.
search-exit : if DEBUG active, search and display info for an exit node.
search-middle : if DEBUG active, search and display info for a middle node.
testcircuit : if DEBUG active, build a new circuit, resolve www.torproject.org IP then destroy just for testing.
heapcircuit : if DEBUG active, prints heap size info of the first ready circuit.
```


# v1.0.0

## System commands

```
help : display this.
time : display date and time.
devinfo : display device information.
meminfo : display short memory information.
netinfo : display network STA/AP interfaces information.
taskinfo : shows running tasks details.
wifilog on : outputs all wifi logs.
wifilog off : stop output of all wifi logs.
staoff : disconnect STA.
staon : connect/reconnect STA.
stareconnect [on|off] : autoreconnect/do not autoreconnect STA.
apoff : turn off AP interface.`
apon : turn on AP interface (will keep intact hostname/essid/password).
synctime : sync localtime time with NTP.
loglevel [N/E/W/I/D/V] : Sets the log level, from lower to highest: None/Error/Warning/Info/Debug/Verbose.
reboot : restart device.
```

## Tor testing commands

```
myrealip : Show **REAL** IP address using (NON-TOR REQUEST).
torip : Show **TOR** IP address (TOR REQUEST, uses proxy on 127.0.0.1).
```

## Tor commands

```
torcache : print out the local node cache, all 3 files.
torcache refresh : refresh the tor cache.`
torcircuits : print out the current tor circuit status.
torcircuits [restart|stop] : Invalidate all circuits pool, if restart rebuild again.
torproxy [start|stop|status] : Starts/Stops/Prints info SOCKS5 Proxy.
tor resolve [hostname] : Resolve IPv4 address through tor.
```

## Testing commands

The following commands are available only if DEBUG is set (command: `loglevel D`)

```
search-guard : if DEBUG active, search and display info for a guard node.
search-exit : if DEBUG active, search and display info for an exit node.
search-middle : if DEBUG active, search and display info for a middle node.
testcircuit : if DEBUG active, build a new circuit, resolve www.torproject.org IP then destroy just for testing.
heapcircuit : if DEBUG active, prints heap size info of the first ready circuit.
```