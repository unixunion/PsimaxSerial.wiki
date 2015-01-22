Welcome to the PsimaxSerial wiki!

# About

PsimaxSerial is a serial library for Kerbal Space Program and other Unity based games. It is basically a re-namespace of System.IO.Ports and contains a few extra features like Firmata protocol support.

# Usage

### SerialPort

All standard methods from .NET's serial port class are implemented.

```
using Psimax.IO.Ports;
...
SerialPort port = new SerialPort ("/dev/tty.usbmodem621", 115200);
```

### Firmata

Flash your arduino with FirmataStandard ( 2.3.6+ )

```
using Psimax.IO.Ports;
...
Firmata port = new Firmata ("/dev/tty.usbmodem621", 57600, true, 3000);
port.pinMode (13, Firmata.OUTPUT);
port.pinMode (8, Firmata.INPUT);
port.digitalWrite (13, Firmata.HIGH);
```