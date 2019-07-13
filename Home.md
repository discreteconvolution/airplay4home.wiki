Steps to success...

1. flash an SD card with the lite raspbian image (downloaded [here](https://www.raspberrypi.org/downloads/raspbian/)), using Balena flash utility (on mac)
2. Use this [tutorial](https://learn.adafruit.com/raspberry-pi-zero-creation/text-file-editing) to make it headless and connect to the wifi network.
    * cp wpa_supplicant.conf and edit for wifi credentials
    * `touch ssh` in the boot directory to make an ssh file

Hardware required...
* Raspberry Pi Zero W
* SD Card
* Power supply for Rpi
* DAC card, compatible with hifiberry