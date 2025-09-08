![OpenShrooly logo](https://github.com/user-attachments/assets/9fa4725c-00c0-42ce-ba5d-a9dcd2bbc7c9)


**OpenShrooly** is a very early experimental replacement firmware for the Shrooly mushroom growing device.  
The intent is to convert the Shrooly into a **Wi-Fi–only device**, controllable from a local web interface or integrated with [Home Assistant](https://www.home-assistant.io/).

The 0.1 release should have enough to cultivate mushrooms (unfortunately my own shrooly is kind of broken so I haven't been able to test this yet)

⚠️ **Warning:** Use at your own risk! This project is experimental and may brick your device.


## Important

We've discovered an issue with the humidity fan control and the way that Shrooly initialize the co-processor. This is a remarkably complex process and we're trying to reproduce it but it might take a few weeks to figure out an answer.

For now if you want humidity control to work in openshrooly then you'll have to first flash the official shrooly firmware, let it boot up and run for a minute, then flash the openshrooly firmware and then proceed to cultivate WITHOUT powering off your unit. If your unit loses power then the two processors will no longer communicate.

This may not matter a lot in areas with high humidity - the air exchange fan will pull some air of the wick and some users report they already get 90% humidity with the humidifier fan off. However if you are in a desert area that likely wont be enough.

## Table of Contents

* [Installation & Removal](Installation)
* [Cultivation](Cultivation)
* [Mushroom Recipes](Mushroom-Settings)
* [Home Assistant Integration](Home-Assistant)

## History

This was inspired because my Shrooly broke and I tore it apart to investigate. [My original teardown is here](https://graha.ms/posts/blog/2025-07-13-shrooly-teardown/)