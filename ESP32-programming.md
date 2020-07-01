An ESP32 processor has been added to the display to provide WiFi and Bluetooth connectivity. Two projects exist that use this: a WiFi access point with a web server that shows machine information such as product and filter info (see the `wifi` branch), and a Bluetooth UART service to allow display use without contact (see the `kul-ble` branch).

**Table of contents:**
- [Windows toolchain setup](https://github.com/tcsullivan/ncdisplay/wiki/ESP32-Support#windows-toolchain-setup)
- [Debian toolchain setup](https://github.com/tcsullivan/ncdisplay/wiki/ESP32-Support#debian-toolchain-setup)
- [Programming the ESP32 chip](https://github.com/tcsullivan/ncdisplay/wiki/ESP32-Support#programming-the-esp32-chip)

Windows toolchain setup
---

### Preparing to work with ESP32 code
First, install the following programs:
* MinGW-w64: [installer](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download)
* Python: [installer](https://www.python.org/ftp/python/3.8.0/python-3.8.0-webinstall.exe), check the box to add Python to your PATH then do the basic install.

Once Python is installed, open a terminal and run `pip install pyserial`. You can close the terminal once the command is done.

Next, download the latest [wifi](https://github.com/tcsullivan/ncdisplay/archive/wifi.zip) or [BLE](https://github.com/tcsullivan/ncdisplay/archive/kul-ble.zip) code. Unzip the archive, then navigate in explorer to `ncdisplay/esp32/esp32/tools` and run `get.exe`. This program obtains the remaining tools needed to compile the code.

### Building ESP32 code
In the start menu, find MinGW-W64 and choose `Run terminal` under it. Then, cd to `ncdisplay/esp32`. To build the code run `mingw32-make`.

Debian toolchain setup
---

### Preparing to work with ESP32 code
Install programs:
```
sudo apt install make python
pip install --user pyserial
```

Download the latest [wifi](https://github.com/tcsullivan/ncdisplay/archive/wifi.zip) or [BLE](https://github.com/tcsullivan/ncdisplay/archive/kul-ble.zip) code, unzip the archive, then cd to the `esp32/esp32/tools` folder and run `./get.py`. This program obtains the remaining tools needed to compile the code.

### Building ESP32 code
Open a terminal and cd to `ncdisplay/esp32`. Run `make` to compile the code.

Programming the ESP32 chip
---

First, plug a USB/serial adapter into the computer, and determine how the computer identifies the adapter (e.g. COM4 on Windows, or /dev/ttyUSB0 on Linux). Next, create the file `ncdisplay/esp32/config.txt` and put in it `PORT = ` followed by the port (COM or /dev/...).

Now, the ESP32 chip must be powered on into its programming mode. This is accomplished by using a wire to ground the chip's IO0 pin while plugging the display into power. The locations of IO0 and ground are shown below:

![](https://raw.githubusercontent.com/tcsullivan/ncdisplay/kul-ble/windows/esp-io0.jpg)

Then, a USB/serial adapter must be connected to the ESP32 using a [Tag-Connect cable](https://www.tag-connect.com/product/tc2030-idc-nl). The adapter should be connected to the cable as shown:

![](https://raw.githubusercontent.com/tcsullivan/ncdisplay/kul-ble/windows/esp-pins.jpg)

Finally, press the cable into the ESP32's programming port, and run `mingw32-make upload` on Windows or `make upload` on Linux. Programming usually takes around 30 seconds.

![](https://raw.githubusercontent.com/tcsullivan/ncdisplay/kul-ble/windows/esp-prog.jpg)
 