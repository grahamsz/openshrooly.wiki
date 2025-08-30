[This reddit thread](https://www.reddit.com/r/shrooly/comments/1lz3zpm/shrooly_hardware_teardown/) links to most of my reverse engineering notes and videos.

Things I still haven't figured out:

* How to use the screen. It's definitely SPI but I haven't spent the time to figure out which pins on the ESP32S3 are being used to drive it.
* The beeper is probably on GPIO1 or GPIO2. EspHome as Rtttl component that could use it to make sound effects - but why!?
* The buttons are a mystery. I think the are on GPIO9 - GPIO12 but they don't seem to respond to the ESP Touch interface. There's also a [CAP1206](https://www.microchip.com/en-us/product/cap1206) that might be used for that
* Power monitoring. It seems to be able to monitor the 12V supply and know when its low, but I can't figure out how it does that

Things I don't intend to even try to figure out

* Bluetooth - the device has constant power and I can find no redeeming reason to use Bluetooth
* The Water Level Sensor - i think these levels come in from I2C from the Raspberry Pi daughterboard. But mine is broken and even when it wasn't broken it didn't work very well.

