## Home Assistant

It should also be very easy to make this work with [Home Assistant](https://www.home-assistant.io/) because this firmware is developed entirely with ESPHome which is now part of the Home Assistant ecosystem. 

You can use the ESPHome add on.

## ESPHome Builder steps

I think the steps are rougly

* Install OpenShrooly normally over USB
* Create a new device in the ESPHome Builder addon for your shrooly
<img width="378" height="242" alt="image" src="https://github.com/user-attachments/assets/643197eb-7d6e-41de-a056-85ed4d1bbebc" />

* Skip initializing the device
<img width="390" height="335" alt="image" src="https://github.com/user-attachments/assets/a9ab2c23-e703-40e3-a9f9-f1812e33a4a9" />

* Choose ESP32-S3
<img width="390" height="564" alt="image" src="https://github.com/user-attachments/assets/311453d3-81a8-40ed-9eab-df4cb68fa781" />

* Then Edit the YAML for the device. You'll need to merge the values that ESPHome Builder gives you with the [OpenShrooly code](https://github.com/grahamsz/openshrooly/blob/main/esphome/openshrooly.yaml)
<img width="1064" height="740" alt="image" src="https://github.com/user-attachments/assets/8320a852-d623-40b1-b2f9-21c24e94923b" />

Start with the code from github and replace the `api` `ota` and `wifi` blocks with the code that ESPBuilder gives you. Don't try to use the keys in the screenshot above, they won't work for you

* Opt for the Manual Download and then use that file in the OTA section of OpenShrooly's main page.
* This should give you a version of OpenShrooly that shows up directly in HomeAssistant with all the benefits of data logging


## Extra Bonus

I haven't done this yet, but I think you should be able to add a heating mat with a smart plug and have home assistant cycle it on and off to maintain a stable temperature inside your OpenShrooly



