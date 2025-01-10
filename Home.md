Steps to success (new way)...
1)  Download Raspberry Pi Imager (used v1.8.5)
2)  Select pi zero w and default os, configure the settings page to enable ssh and the wifi credentials
https://learn.adafruit.com/raspberry-pi-zero-creation/using-rpi-imager
3) SSH into the pi. Let it boot and (hopefully) it will automatically connect to the wifi using the credentials configured in the Imager app.  Use a shell to get in:
`ssh jcraig@backyard` (for example)
4) Configure hifiberry DAC in the OS (from this [tutorial](https://www.hifiberry.com/build/documentation/configuring-linux-3-18-x/))
    1. edit the file `/boot/firmware/config.txt`
    2. remove the line `dtparam=audio=on`
    3. replace it with `dtoverlay=hifiberry-dac`
    4. there should be no other lines in the config file, just dtoverlay=hifiberry-dac.  comment out all the other lines if they exist already.
5)  reboot and test it with `aplay -l` we should see the hifiberry driver active:\
`**** List of PLAYBACK Hardware Devices ****
card 0: sndrpihifiberry [snd_rpi_hifiberry_dac], device 0: HifiBerry DAC HiFi pcm5102a-hifi-0 [HifiBerry DAC HiFi pcm5102a-hifi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0`
6)  Use this [tutorial](https://thepi.io/how-to-set-up-a-raspberry-pi-airplay-receiver/) to setup shairport-sync (airplay software)


Steps to success (old way)...

1. flash an SD card with the lite raspbian image (downloaded [here](https://www.raspberrypi.org/downloads/raspbian/)), using Balena flash utility (on mac)
2. Use this [tutorial](https://learn.adafruit.com/raspberry-pi-zero-creation/text-file-editing) to make it headless and connect to the wifi network.
    * cp wpa_supplicant.conf and edit for wifi credentials
    * `touch ssh` in the boot directory to make an ssh file
3. Figure out the IP address of the pi (use router to see what pops up)
4. ssh into the pi using `ssh pi@192.168.1.xxx`.  default password is `raspberry`
5. change password from default, using `passwd`.
6. Configure hifiberry DAC in the OS (from this [tutorial](https://www.hifiberry.com/build/documentation/configuring-linux-3-18-x/))
    1. edit the file `/boot/config.txt`
    2. remove the line `dtparam=audio=on`
    3. replace it with `dtoverlay=hifiberry-dac`
7. Use this [tutorial](https://thepi.io/how-to-set-up-a-raspberry-pi-airplay-receiver/) to setup shairport-sync (airplay software)
8. reboot, and now shairport should be working.  the device is called `Raspberrypi`.  Let's change it
9. edit `/usr/local/etc/shairport-sync.conf`
    * uncomment the line and edit for the name, `name = "YOURNAMEGOESHERE"; // This means "Hostname" -- see below. This is the name the service will advertise to iTunes.`

***

Hardware required...
* Raspberry Pi Zero W
* SD Card
* Power supply for Rpi
* DAC card, compatible with hifiberry ($5 pHat based on PMC 5102 [here](https://www.diymore.cc/products/i2s-pcm5102-dac-decoder-32bit-player-module-than-es9023-pcm1794-for-raspberry-pi))

I'm now buying PCM5102 boards from aliexpress for about $1 (search GY-PCM5102)
![image](https://github.com/user-attachments/assets/455303b7-0f4f-4c55-a1f7-fb90ec11190a)

NOTE:  may need to solder the connection to gnd for SCK since the Pi does not drive they system clock; the codec needs to boot with SCK low for internal PLL to source the system clock.  This connection was not made on the batch of boards I received.  Just solder blob a jumper to gnd.

This is how it might look after wiring to the Raspberry Pi Zero W

<img src="https://github.com/user-attachments/assets/3c040a01-118a-4cc4-b3f3-4288a7c84529" width="300">

Only 5 pins are required to connect to the Pi using a 3-wire i2s interface:
| rPi pin number | DAC name | Note |
| -------------- | -------- | ---- |
| 2              | +5V      |      |
| 6              | GND      |      |
| 35             | LCK      | Left/Right frame sync |
| 40             | DIN      | data, rPi -> DAC |
| 12             | BCK      | bit clock |

![rpiPins](https://github.com/user-attachments/assets/cf4c4c0b-3ea9-4d9a-ac1f-7f66f5dcade9)


these other pins should already be default config'd: \
XMT = +3.3V \
FMT = GND \
FLT = GND \
DMP = GND \
SCK = GND 