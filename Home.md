# Introduction

Welcome to the HS-1500-WIFI_Heat_Storm_Phoenix-1500-Watt_Smart_Wall_Mounted_Heater wiki!

This Wiki will include instructions, tips, and information for obtaining Tuya DP IDs, flashing custom ESPHome firmware, and integrating the Heat Storm Phoenix 1500 Watt Smart Wall Mounted Heater with Home Assistant.

# Background

I've tried to avoid Tuya devices (and cloud-based devices in general) when making IOT product selections, but by the end of the recent holiday season, I ended up with two Tuya devices: a Sous Vide stick, and a infrared heater. (For the purpose of this project, we'll focus on the heater, and address the sous vide in a later project.)

I briefly tried using the HA Tuya Integrations, but both options seemed a bit clunky and limiting, and the Sous Vide completely disconnected twice. The second time this happened, I decided it was time to re-flash both devices.

I learned a bit along the way, and thought I would share my experiences, as many of existing guides and tips that I found are either confusing, spread out across multiple sources, or out of date.

# Integration Options

In order to connect your Tuya devices with Home Assistant, you have three primary options:

1. Stock firmware and [Official Tuya Integration](https://www.home-assistant.io/integrations/tuya/) (Cloud Based)
2. Stock firmware and [LocalTuya Integration](https://github.com/rospogrigio/localtuya) (Local)
3. Custom ESPHome/Tasmota firmware, and [ESPHome](https://esphome.io/)/[Tasmota](https://tasmota.github.io/docs/) Integration

Use the navigation links to the right for specific instructions for each option.