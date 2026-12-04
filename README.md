## Adafruit Newxie Nine Controller Board PCB

<a href="http://www.adafruit.com/products/6581"><img src="assets/6581.jpg?raw=true" width="500px"><br/>
Click here to purchase one from the Adafruit shop</a>

PCB files for the Adafruit Newxie Nine Controller Board. 

Format is EagleCAD schematic and board layout
* https://www.adafruit.com/product/6581
* https://www.adafruit.com/product/6580

### Description

The Newxie Nine is a 9" x 1.25" controller board that drives NINE [Adafruit 1.14" 240x135 Color Newxie TFT Displays](https://www.adafruit.com/product/6113). We originally designed it to either function as a TFT menorah (yes, technically a hannukiah because it has 9 not 7 lights), or a desk clock with animated digits. But there's probably other ridiculous possibilities\! (Pack of virtual pets? Home assistant remote control? Sensor instrument panel? Tracker for 9 stocks? Memory game?)

The main board has an ESP32-S3 driver module with 4MB flash and 2MB PSRAM, so that will give you WiFi for wireless time-sync or other data transfer. The S3 also has BLE support, if desired. Each display has separate chip-select and backlight control pins. All nine share a D/C line, while clock and data are shared within two groups: five displays on one SPI bus and four on the other. Both buses can transfer data simultaneously using DMA for faster display updates. This kit comes with nine 1.14" TFT Newxies that plug into the 2x7 sockets up top.

For user interactivity, there's a capacitive touch pad in front of each display, read by an [MPR121](https://www.adafruit.com/product/1982), so you can use that to select different modes or turn on/off each display. There's also a separate Stemma QT I2C port on the end for adding more sensors, or an external RTC if you don't want to use WiFi for time sync. There's also a reset button, and an on/off switch. The 'boot' button can get into the bootloader or be used to switch modes separately from the capacitive touch pads.

For storing images or animations, there's a MicroSD card slot, which is wired up with 4-bit SDIO for high speed reads. The ESP32-S3's 2 MB of PSRAM is a good place to buffer it before blitting to the 9 TFTs. Our menorah & split-flap clock demos above use the built in flash for images, so no microSD is required.

Power comes from the USB-C on the back, that's also how you can upload new firmware designs. Since everything is open source hardware and documented, you don't have to stick with our demos: design your own\!

This Newxie Nine Controller Board comes with:

* Newxie Nine Controller Board, fully assembled.  
* Newxie Nine Base Plate, to help the assembly sit flat and protect components.  
* 4 x M3 Machine Screws to attach the base plate  
* 4 x Rubber Bumpers, put these on the bottom  

### License

Adafruit invests time and resources providing this open source design, please support Adafruit and open-source hardware by purchasing products from [Adafruit](https://www.adafruit.com)!

Designed by Limor Fried/Ladyada for Adafruit Industries.

Creative Commons Attribution/Share-Alike, all text above must be included in any redistribution. 
See license.txt for additional details.
