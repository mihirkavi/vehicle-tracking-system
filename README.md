# Vehicle Tracking System

An Arduino sketch for a GPS and GSM vehicle tracker. When the device is switched on, it reads its position from a GPS module and sends the coordinates as an SMS, with a Google Maps link, through a GSM module.

This is an academic hardware project from 2017. It is not maintained.

## How it works

1. The sketch waits for pin 13 to read high. Treat this as the enable input.
2. It reads NMEA data from the GPS module with the TinyGPS library and extracts latitude and longitude.
3. It puts the GSM module in text mode (`AT+CMGF=1`) and sends an SMS (`AT+CMGS`) containing the coordinates and a Google Maps search link.
4. It prints the same information to the serial monitor.

## Hardware

- An Arduino-compatible board
- A serial GPS module on pins 2 (RX) and 3 (TX), 9600 baud
- A GSM module that accepts AT commands, on pins 9 and 10 via software serial, 9600 baud
- A SIM card with SMS service
- A switch or signal on pin 13 as the enable input

## Software requirements

- Arduino IDE
- [TinyGPS](https://github.com/mikalhart/TinyGPS) library (`SoftwareSerial` ships with the IDE)

## Build and upload

1. Install the TinyGPS library.
2. Open `vts/vts.ino` in the Arduino IDE.
3. Replace the destination phone number in the `AT+CMGS` line with your own number.
4. Select your board and port, then upload.
5. Open the serial monitor at 4800 baud to watch the output.

## Status

The code was written for one hardware setup and has not been re-tested. The recipient number is hard-coded in the sketch and there is no error handling for missing GPS fixes or failed SMS sends.

## License

MIT. See [LICENSE](LICENSE).
