The Frontier Silicon Radio binding allows control of internet radios based the chipset manufactured by "Frontier Silicon".

![Hama internet radio image](https://de.hama.com/bilder/00054/abb/00054823abb2.jpg)

At the moment the following devices are tested and known to work:
* Hama Internetradio "IR110"
* Medion P85040 (MD 86988) Internet-Radio

(if you test new devices, please add them to the above list)

## Binding configuration

The binding need to be configured in the openhab.cfg as follows:

     ############################### Silicon Frontier Radio Binding ###################################
     #
     # Refresh/polling rate of the binding in ms
     # (optional, default is 1000 ms)
     #frontiersiliconradio:refreshIntercal=<refresh interval in ms>

     # First Radio
     # Hostname/IP of the first radio to control
     frontiersiliconradio:<device-ID>.host=<IP-address or hostname>
     
     # PIN access code of the radio (as configured in the radio menu)
     frontiersiliconradio:<device-ID>.pin=<access PIN>
     
     # Portnumber of the radio to control (optional, defaults to 80)
     #siliconfrontierradio:<device-ID>.port=<Portnumber>
     
**refreshInterval** is the time between polling the radio status. If you expierience load problems, increase this time to. e.g. 10000 = 10s. Default is 1000 ms => poll once every second.

**device-ID** is the identifier of the radio, e.g. "sleepingroom". You may add more then one radio (not yet tested!)

**host** is the hostname or the IP-adress of the radio, e.g. "192.168.2.42"

**pin** is the remote access pin of the radio, a 4 digit number. It may be configured in the radio settings.

**port** is the portnumber of the radio, usually 80. Its an optional parameter, only configure this, if you are using NAT portforwarding or other special setups.

Example for a binding configuration:

     ############################### Silicon Frontier Radio Binding ###################################
     #
     # Hostname/IP of the radio to control
     frontiersiliconradio:radio.host=192.168.2.137

     # PIN access code of the radio (default: 1234)
     frontiersiliconradio:radio.pin=1234

## Item Binding Configuration

The syntax for the item configuration is as follows:

 { frontiersiliconradio="<device-ID>:<parameter>" }

The **device-id** identifies the radio and must match one of the ID from the binding configuration section.

The **parameter** identifies the parameter/property to bind the the item. The following parameters are currently supported:

POWER
MODE
MUTE
VOLUME
PLAYINFONAME
PLAYINFOTEXT
PRESET