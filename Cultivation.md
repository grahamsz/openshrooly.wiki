## Setting Parameters

Once you have installed [OpenShrooly](/docs/install.md) on your Shrooly you'll be able to add it to your local network and access it with a web browser. Even though the original Shrooly was Bluetooth, the hardware supports WiFi and this means we don't need to also develop a custom app to interact with it.

## Log into web interface

Depending on how your home network is set up, you may be able to access [http://openshrooly](http://openshrooly) or [http://openshrooly.local](http://openshrooly.local), or you might have to go look at your router and figure out which IP address was assigned to the device. When you open in a browser it should look like this

<img width="800" height="395" alt="Screenshot_20250830_130100spng" src="https://github.com/user-attachments/assets/c2dea55a-dabb-4c28-ab11-9064128c1644" />

## Mushroom Selection

See [this page](Mushroom-Settings) for good starting values

## Setting Air Exchange Parameters

The air exchange fan is the big one under the filter at the bottom of the device. Typically you'd have it run a few times per hour and for maybe a minute or two each time.

<img width="701" height="237" alt="image" src="https://github.com/user-attachments/assets/73e07a8f-09a8-4665-92d7-862a9fea7338" />

* `Period` defines how often the fan runs, this is set in minutes
* `Run Duration` defined how long (in each period) the fan will run, this is set in seconds
* `Speed %` lets you set the fan speed. These numbers are pretty arbitrary but this fan does have a tachometer so you can see how fast it spins in the Environment tab

## Setting Humidity 

<img width="695" height="140" alt="image" src="https://github.com/user-attachments/assets/3705ac6b-68ab-4a16-aa44-77177fb14c3a" />

⚠️ My humidifier fan is broken and I can't test this, would love if someone else could ⚠️

* `Target Humidity %` this is the target that we're going to try and hit. I've tried to set this up with a PID control interface which *should* provide a more stable run with less of the "flipping on and off" problem that the shrooly normally has. However I can't test this and am not sure how to tune the parameters. 

*Also if you are looking at the code or debug logs, then ESPHome expects to use PID controllers only to control temperature. So if you see comments or debug output about "heating", just know that it really means "humidifying"

## Setting Lights

<img width="698" height="357" alt="image" src="https://github.com/user-attachments/assets/f5560959-2fdd-4559-bffd-3557e2d314cc" />

* `Sunrise Hour` this sets the time of day that the Shrooly will turn its lights on. Note that this is the hours of day in the UTC time zone (basically London) and not your local time zone. Making this localized would obviously be good, but it's not as easy as I'd like. This probably should be roughly lined up with when your local daylight.
* `Duration (Hours)` how long do the grow lights stay on for each day
* `White LED Intensity` when the lights are on, this controls how bright they are. Typically the Shrooly programs use a very low brightness of 5%.
* `RGB values` The Shrooly has additional RGB LEDs that their app simply doesn't use. I'm not sure why, there's lot of [evidence](https://activegrowled.com/pages/why-blue-light-is-best-for-growing-mushrooms) that Blue light is better for growing mushrooms, but the Shrooly's RGB LEDs are much less bright than the white ones

## Environment Monitoring

<img width="689" height="774" alt="image" src="https://github.com/user-attachments/assets/31b5fdc6-c410-4496-a20a-b9c9c95244ee" />

ESPHome provides pretty limited logging of the environmental data. If you are interesting in monitoring over longer periods, I'd suggest integrating with Home Assistant.

## OTA Update

<img width="717" height="105" alt="image" src="https://github.com/user-attachments/assets/43009206-6546-48ac-b5a2-a8cbf76929bb" />

In the [release folder](https://github.com/grahamsz/openshrooly/releases/tag/dev-latest) you can grab a slightly smaller `ota.bin` file that you can upload here to update the firmware over WiFi (rather than needing a USB cable)

## Debug

Lots of relevant debug information shows up here. If OpenShrooly isn't behaving like you expect, there might be some good clues here.

<img src="https://github.com/user-attachments/assets/5b54aef4-d100-4478-8e75-6a003c426f79" />
