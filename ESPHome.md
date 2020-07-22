*** THIS CONTENT IS DRAFT ***

![](https://esphome.io/_static/logo-text.svg)
This Wiki documents my implementation of [ESPHome](https://esphome.io/) and how my devices are configured. 

* [Install guide](https://github.com/jcallaghan/home-assistant-config/wiki/ESPHome#install-guide)
* [Flashing](https://github.com/jcallaghan/home-assistant-config/wiki/ESPHome#flashing)
* [Common config](https://github.com/jcallaghan/home-assistant-config/wiki/ESPHome#common-config)
* [Custom components](https://github.com/jcallaghan/home-assistant-config/wiki/ESPHome#custom-components)
* [Hardware](https://github.com/jcallaghan/home-assistant-config/wiki/ESPHome#hardware)
* [Devices](https://github.com/jcallaghan/home-assistant-config/wiki/ESPHome#devices)
* [Templates](https://github.com/jcallaghan/home-assistant-config/wiki/ESPHome#templates)
* [Knowledge Articles](https://github.com/jcallaghan/home-assistant-config/wiki/ESPHome#knowledge-articles)
* [Community](https://github.com/jcallaghan/home-assistant-config/wiki/ESPHome#community)


## About
ESP compute modules are a key part to my tinkering projects and wherever I can I use ESPHome to manage and integrate them with Home Assistant.

## Install guide

### Local python installation
I install ESPHome on my main workstation which I use for flashing.

### Docker
I run ESPHome in a Docker container on my Synology NAS. 

1. Download the Docker image down from the Registry or use ```cli```.
	```
	docker pull esphome/esphome:latest``` or ```docker pull esphome/esphome:dev
	```

1. Create a new container.
	```yaml
	esphome:
	  container_name: docker-esphome
	  net: "host"
	  restart: always
	  user: 0:0
	  environment:
	    - HOME = "/"
	  image: esphome/esphome:dev
	  ports:
	    - 0.0.0.0:6052:6052
	    - 0.0.0.0:6123:6123
	  volumes:
	    - /volume1/docker/esphome-config:/config:rw
	  command: config/ dashboard
	```
1. Create the container using docker-compose ```docker-compose -f docker-compose.yaml up -d``` command.
1. ESPHome should be available via the host server at port ```6052```.

## Flashing
* Instructions about how I flash
* USB serial tool or a good quality micro USB lead
* esptool.py
* Create config through the dashboard, compile, download the binary and flash
* Best practice - always start by using secrets, use substitutes to help you create common templates and flash quicker
* Tools - ESPEasy Flasher; ESP Eash Flasher


## Repo and config management
My Github repo and how I manage my config

## Common config
Yaml includes managing standards. + substitutions
Naming etc.

## Custom components
Call out custom work done.

## Hardware
I have a number of different ESP modules which I have captured in the table below and an associated issue where I capture flashing instructions and any board-specific information. 

| Module | Template | Flashing |
|-------|----------|----------|
| D1 Mini | | |
| ESP32 | | |
| [ESP32Cam](https://www.amazon.co.uk/Bluetooth-ESP32-CAM-development-Supports-uploading/dp/B07SQQKB16/)| | [#49](https://github.com/jcallaghan/home-assistant-config/issues/49)|
|Sonoff POWR2 | | |
| ESP8266 | | |

## Devices
Summary of my devices.
| Device | Board | Integration |
|--------|-------|-------------|
| Upstairs (ESP32) | | Xiaomi LYWSD02 |

## Templates
Quick start YAML for the boards

## Knowledge articles
* Renaming a device.
* Secrets
* [Sliding window average](https://esphome.io/components/sensor/index.html#sliding-window-moving-average-exponential-moving-average)

## Community
Links to other repos. Discord. Twitter etc.

* [Discord](https://discord.gg/KhAMKrd)
* [Albert Nisbet - Using ESPHome on a Raspberry Pi with Docker](https://albertnis.com/posts/esphome-arm/)





# Draft
Warning! You are not connected to the Internet.
https://github.com/esphome/issues/issues/999

https://esphome.io/guides/automations.html#automation great for tips on integrating home assistant entities in ESPHome