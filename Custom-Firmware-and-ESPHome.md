If you want to unlock the full potential of your device, and customize it however you see fit, both the previously linked Tasmota and ESPHome projects will allow you to do this. (For the purpose of this project, I'll be using ESPHome, but Tasmota is another option that will work.) Basically, you will replace the stock Tuya firmware running on your device, and add it to Home Assistant using the ESPHome Integration.

If you already know what you're doing and just want to jump to the yaml, click [here.](../blob/master/docs/heater.yaml)

While setting up a Tuya IoT Platform Account isn't strictly necessary for this setup, you will still need to know your device DP IDs, and which controls they are mapped to, so setting up a Tuya account does make this this process easier by taking out all of the guesswork.

# Instructions

## Tuya

Like many Tuya IoT devices, this unit has one Tuya MCU to handle the actual machine operation, and a second WiFi MCU to handle wireless duties, communicating back and forth to the main MCU via serial, and to the Tuya cloud servers or your local Home Assistant instance via WiFi. Since this device uses a secondary Tuya MCU, it is important that we map out the DP IDs before disassembly or flashing. Regardless of whether you plan on going with the LocalTuya or ESPHome/Tasmota options, you'll need to get some information first. While you _**can**_ obtain the Tuya DP IDs from the ESPHome device log or even by directly monitoring the Tx/Rx lines of the Tuya module to intercept traffic with an FTDI module, neither option will provide as much information as the following method about what each DP does, value ranges, etc, so you will be stuck playing guess-and-check until everything works correctly.

### Device ID

Once you have your account setup and your devices added, select "Cloud" --> "Development" from the left menu:

![Development](https://i.imgur.com/hHxBilu.png)

From there, click on your project, and you will be taken to the "Overview":

![Overview](https://i.imgur.com/bD8pIab.png)

Select the "Devices" tab at the far right:

![Devices](https://i.imgur.com/8RxniO2.png)

Record your "Device ID". You'll need it for the next steps.

### Data Point (DP) IDs

There are a pair of good guides on how to obtain the DP IDs [here](https://linkdhome.com/articles/local-tuya-device-control-in-homekit) and [here](https://www.zigbee2mqtt.io/advanced/support-new-devices/03_find_tuya_data_points.html). The first method is a bit easier, but I've found that it often misses some of the DP IDs.

Navigate to "Cloud" --> "API Explorer":

![API Explorer Navigation](https://i.imgur.com/JiSNpJh.png)

This should open the API Explorer in a new window/tab:

![API Explorer Window](https://i.imgur.com/kH16TVv.png)

Navigate to "Smart Home Device System" --> "Device Control" --> "Get Device Specification Attribute", enter the "Device ID" you recorded in the previous step, and click the "Submit Request" button:

![Get Device Specification Attribute](https://i.imgur.com/eNggJU9.png)

(Again, make sure you select the correct "Get Device Specification Attribute" menu option! There are two; the one you want has each word capitalized. The lower case version will not give you all the information you need in the next step!)

This should return a JSON list of your DP IDs, with a code/description, data type, and valid value range for each DP:
```
{
  "result": {
    "category": "qn",
    "functions": [
      {
        "code": "switch",
        "dp_id": 1,
        "type": "Boolean",
        "values": "{}"
      },
      {
        "code": "temp_set",
        "dp_id": 2,
        "type": "Integer",
        "values": "{\"unit\":\"°C\",\"min\":4,\"max\":37,\"scale\":0,\"step\":1}"
      },
      {
        "code": "lock",
        "dp_id": 7,
        "type": "Boolean",
        "values": "{}"
      },
      {
        "code": "temp_unit_convert",
        "dp_id": 19,
        "type": "Enum",
        "values": "{\"range\":[\"c\",\"f\"]}"
      },
      {
        "code": "temp_set_f",
        "dp_id": 20,
        "type": "Integer",
        "values": "{\"unit\":\"℉\",\"min\":40,\"max\":99,\"scale\":0,\"step\":1}"
      }
    ],
    "status": [
      {
        "code": "switch",
        "dp_id": 1,
        "type": "Boolean",
        "values": "{}"
      },
      {
        "code": "temp_set",
        "dp_id": 2,
        "type": "Integer",
        "values": "{\"unit\":\"°C\",\"min\":4,\"max\":37,\"scale\":0,\"step\":1}"
      },
      {
        "code": "temp_current",
        "dp_id": 3,
        "type": "Integer",
        "values": "{\"unit\":\"°C\",\"min\":-9,\"max\":37,\"scale\":0,\"step\":1}"
      },
      {
        "code": "lock",
        "dp_id": 7,
        "type": "Boolean",
        "values": "{}"
      },
      {
        "code": "temp_unit_convert",
        "dp_id": 19,
        "type": "Enum",
        "values": "{\"range\":[\"c\",\"f\"]}"
      },
      {
        "code": "temp_set_f",
        "dp_id": 20,
        "type": "Integer",
        "values": "{\"unit\":\"℉\",\"min\":40,\"max\":99,\"scale\":0,\"step\":1}"
      },
      {
        "code": "temp_current_f",
        "dp_id": 21,
        "type": "Integer",
        "values": "{\"unit\":\"℉\",\"min\":16,\"max\":99,\"scale\":0,\"step\":1}"
      }
    ]
  },
  "success": true,
  "t": <redacted>,
  "tid": "<redacted>"
}
```

"Function" DP IDs are read/write DPs, (used for turning the device on/off, setting the temperature, activating the child lock, etc.) These will be mapped to controllable entities in Home Assistant like switches, climate, etc.

"Status" DP IDs are read-only DPs, and will be mapped to sensor entities in Home Assistant.

From the JSON data, we now have the following DPs mapped:
|Description|DP Code|Data Type|DP ID|Values|
|:-|:-|:-|:-|:-|
|Switch|switch|Boolean|1|0=off,1=on|
|Set Temperature (°C)|temp\_set|Integer|2|Int range (4-37)|
|Current Temperature (°C)|temp\_current|Integer|3|Int range (-9-37)|
|Child Lock|lock|Boolean|7|0=on, 1=off|
|Temperature Scale|temp\_unit\_convert|Enum|19|0=C, 1=F|
|Set Temperature (°F)|temp\_set\_f|Integer|20|Int range (40-99)|
|Current Temperature (°F)|temp\_current\_f|Integer|21|Int range (16-99)|

As I noted earlier, this method tends to miss some of the DP IDs. If you follow second [link](https://www.zigbee2mqtt.io/advanced/support-new-devices/03_find_tuya_data_points.html) I posted at the beginning of this section, you can get the remaining DP IDs:

|Description|DP Code|Data Type|DP ID|Values|
|:-|:-|:-|:-|:-|
|Mode|mode|Enum|4|0=auto, 1=low, 2=high|
|Brightness|level|Enum|5|0=off, 1=10%, 2=50%, 3=100%|
|Fault Alarm|fault|Boolean|13|0=clear, 1=fault|
|Week Program (freestyle)|week\_program1|timing|16|\*See note below|

\* This sends a string to the device with the following format:

```
"TYPE":"<CREATE / DELETED>", "id":<9 Digit ID#>, "time":"24h time", "dps":"<true=turn on/false=turn off>,<Temp in C>,<Temp in F>", "loops":"<1=run, 0=don’t run; SMTWRFS>", "status":"<opened / closed>", "Notification":false
```

As an example, the following string would turn on the heater every day at 0600h, and set it to 65\*F/18\*C:

```
"TYPE":"CREATE", "id":#########, "time":"06:00", "dps":"true,18,65", "loops":"1111111", "status":"opened", "Notification":false
```

I will be using this heater in conjunction with Home Assistant, so I will not need the standalone scheduling functionality, and will skip it for the sake of simplicity.

Record these DP IDs and corresponding functions (or refer to this list) when configuring your ESPHome yaml and mapping them to components/entities. There is also a full list (minus the "Week Program") on the main page of this Github.

## Hardware and Disassembly

### Product Information

The product in question is [this](https://heatstorm.com/collections/wall-heaters/products/phoenix-wifi-smart-heater) WiFi-enabled 1500W infrared heater. Product manual can be found [here](https://cdn.shopify.com/s/files/1/1873/7325/files/HS-1500PHX-WIFI_Manual-compressed.pdf).

![Heat Storm Phoenix Heater](https://i.imgur.com/CaoB4I4.jpg)

### Disassembly

Disassembly is relatively straightforward and will only require a #2 Phillips Screwdriver.
Replacing the Tuya WiFi module, will require a soldering iron, flux, solder wick, solder, and either a hot air station, hotplate, or some semi-advanced soldering skills.

Start by flipping the unit over and removing the (12) screws securing the clamshell enclosure together:

![Rear Screw Locations](https://i.imgur.com/fss9pPR.jpg)

Ten of the screws are accessible from the back, and two more from the bottom:

![Bottom Screw Locations](https://i.imgur.com/mw0i43r.jpg)

Carefully separate the two case halves and lay them out flat, taking care not to overextend the two cables connecting the touch input screen to the control board:

![Case Opened](https://i.imgur.com/VI3YjrI.jpg)

The WiFi module is installed in the touch panel on the front panel, and secured with two screws:

![WiFi/Touch Input Board Location](https://i.imgur.com/E61hDrj.jpg)

Once the two screws are removed, the WBR3 WiFi module is clearly visible:

![WiFi/Touch Input Board](https://i.imgur.com/NrOuuPm.jpg)

Disconnect the two cables. The smaller 2P cable unplugs at the WiFi board. The larger 8P unplugs at the power board:

![WiFi/Touch Input Board Removed](https://i.imgur.com/mbE8Fls.jpg)

### De-soldering the Tuya WiFi Module

The [WBR3 Tuya WiFi module](https://developer.tuya.com/en/docs/iot/wbr3-module-datasheet?id=K9dujs2k5nriy) is not compatible with ESPHome or Tasmota, and must be replaced with an Espressif module. You can use an ESP8266 based module like the ESP-12E or ESP-12F (main difference is just an upgraded WiFi antenna design on the 12F), or an ESP32 based module like the ESP-C3-12F or ESP-12H. I used an [ESP-12F](https://www.amazon.com/dp/B07YYLQJGN) for mine and [this](https://www.amazon.com/dp/B0BG2FBNLJ) burner board to make flashing easier, but any of the mentioned modules will work. If you do use an ESP32 based module, just make sure that you adjust your ESPHome yaml accordingly.

[Blakadder](https://blakadder.com/replace-tuya-esp12/) has a good guide on the steps involved to replace a WiFi module.

For a small board like this with very few through-hole components in the area, I think using a hotplate is the easiest way to de-solder and remove the old Tuya module. You can get a nice commercial version like the [MHP30 on Amazon](https://www.amazon.com/gp/product/B08P5MLGYG) for ~$110, or on Ali Express for ~$20 cheaper. If you're on a budget, you can find a basic hotplate like [this](https://www.amazon.com/dp/B07W1ZZH8T) for under $15, or [build your own](https://github.com/AfterEarthLTD/Solder-Reflow-Plate) for ~$25.

Closeup of the WBR3 MCU:

![Closeup of the WBR3 MCU](https://i.imgur.com/bFnpjhT.jpg)

Tuya WiFi MCU Removed:

![Tuya WiFi MCU Removed](https://i.imgur.com/MZkHu4f.jpg)

WiFi Module Comparison:

![WiFi Module Comparison](https://i.imgur.com/G8kqAn0.jpg)

## Firmware: ESPHome

Once you have the Tuya module de-soldered, you will need to flash the new Espressif module with your ESPHome yaml code before installing.

### ESPHome Installation and Configuring Secrets

If you don't already have the ESPHome Integration installed in Home Assistant, you can install it following [these](https://esphome.io/guides/getting_started_hassio.html) steps. You'll also want to set up your secrets file if you have not done so already.

Once you have the Integration set up and running, open it up, and click on "Secrets" in the top right corner:

![Secrets](https://i.imgur.com/RVaLO36.png)

Paste in the following information, replacing the text inside the quotes with your credentials:

```
# Wifi
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"

# OTA
ota_password: "Password of your choosing for OTA Updates"

# Device Keys
heater_key: "Password of your choosing for API Encryption"
```

### Provisioning and Adopting ESP Device

Once that is completed, connect your ESP Module to your USB-Serial adapter and connect the USB adapter to your local PC. Using a Chromium-based browser (Chromium, Google Chrome, or Microsoft Edge) navigate to [ESPHome Web](https://web.esphome.io/) and click "Connect":

![Connect](https://i.imgur.com/57F7M7N.png)

Select your USB Port:

![Serial Port Linux](https://i.imgur.com/6cJDKTV.png)

(Linux)

![Serial Port Windows](https://i.imgur.com/DhTN1eu.png)

(Windows)

If you are running Windows or Mac, make sure you have the appropriate drivers installed for your USB to serial adapter:

- CP2102: [Windows & Mac](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)
- CH342, CH343, CH9102: [Windows](https://www.wch.cn/downloads/CH343SER_ZIP.html), [Mac](https://www.wch.cn/downloads/CH343SER_ZIP.html)
- CH340, CH341: [Windows](https://www.wch.cn/downloads/CH341SER_ZIP.html), [Mac](https://www.wch.cn/downloads/CH341SER_MAC_ZIP.html)
- FTDI VCP: [Windows](https://ftdichip.com/drivers/vcp-drivers/)

Once you are connected, you will be returned back to the "ESP Device" page. Click "Prepare for first use":

![Prep for first use](https://i.imgur.com/FwkG6hh.png)

Click "Install":

![Install](https://i.imgur.com/clOPZ5B.png)

Click "Close"

![Close](https://i.imgur.com/Q3P6AkW.png)

This will bring up a new popup. Select "Connect to WiFi" and enter your credentials:

![Connect to Wifi](https://i.imgur.com/77MfQrZ.png)

If you get a serial error, you can manually configure your WiFi credentials by clicking the three dots and selecting "Configure WiFi":

![Manual Connect to Wifi](https://i.imgur.com/30Cf65B.png)

This should give you a "Provisioned!" message. Click "Close":

![Provisioned](https://i.imgur.com/N1NbEkL.png)

Click on "Logs". If they are blank like this, click "Reset Device", wait for it to connect to WiFi, and click "Close":

![Reset Device](https://i.imgur.com/bpyRF4O.png)

(You can also just press the reset button on your flasher board.)

You can now close this window and navigate back to your ESPHome Integration Page. There should be a new Discovered Device available. (You may have to refresh the page.) Click "Adopt":

![Adopt](https://i.imgur.com/Ra8CaM0.png)

This should bring up an "Adopt Device" Prompt. Click "Adopt":

![Adopt Device](https://i.imgur.com/jMnHw73.png)

Once adoption is complete, you should get a "Configuration created" popup. Rename your device and click "Install":

![Configuration created](https://i.imgur.com/V6qv4vM.png)

Once you get the "SUCCESS" message at the bottom of the logs, you can click "Close":

![Rename Device](https://i.imgur.com/GbtL7tJ.png)

### ESPHome yaml Configuration

This will close the logs and take you back to the main ESPHome Page. Find your newly created device, and click the "Edit" button:

![Edit](https://i.imgur.com/d3O4Z0n.png)

This will open your heater.yaml (or whatever you named your device) yaml configuration file:

![Default heater.yaml](https://i.imgur.com/CE711To.png)

Replace the contents of this file by pasting the contents of [heater.yaml](../blob/master/docs/heater.yaml) into this file. If you're using an ESP32 based chip, make sure you edit the `esp8266:` line accordingly, replacing it with the appropriate `esp32:` [configuration](https://esphome.io/components/esp32.html). If you're new to ESPHome, there is a full explanation of the yaml code [here](/ESPHome-yaml-Code-Explanation).

![Pasted yaml](https://i.imgur.com/95tjsSr.png)

Click on "Save" then "Install" at the top right corner:

![Install](https://i.imgur.com/esrof32.png)

This will open a new prompt. Select "Wirelessly"

![Wireless Install](https://i.imgur.com/sp11xbQ.png)

This will compile the necessary code from your yaml file and upload it to the ESP chip:

![Flashing the new ESP-12F module with ESPHome](https://i.imgur.com/ZoWq5dB.jpg)

## Software/Frontend: Home Assistant

Now that you have your ESP chip configured and running your ESPHome firmware, I would highly recommend getting everything connected to Home Assistant before re-soldering it to the heater PCB. (It's much easier to troubleshoot if you have both WiFi and direct serial access in case you have any unforeseen issues.)

### ESPHome Integration

You should have a New Device in your notifications. If not, just navigate to your HA Integrations Page, and click "Add Integration" in the lower right corner, and select "ESPHome":

![Add Integration](https://i.imgur.com/OQqSziX.png)

Enter the IP address of your ESP chip (if needed), and click "Submit":

![Connection Settings](https://i.imgur.com/n0yzZ4K.png)

You will be prompted for your API Encryption Key (you can find this in your secrets file that you set up earlier.)

Select your "Area" and click "Finish":

![Location](https://i.imgur.com/kXi3B1c.png)

### Device Page

Now select your heater device from the ESPHome Integration list:

![Integration List](https://i.imgur.com/Q6dsxHZ.png)

...and click on "1 device":

![Device](https://i.imgur.com/zBsY6mR.png)

This will take you to the Device Page:

![Device Page](https://i.imgur.com/uAEOZEG.png)

(All of the entities should show up here, but none of the device data will populate, since the ESP chip is not connected to the heater.)

### Lovelace Card

If you want to add a card to your dashboard, you can click "Add to dashboard":

![Choose a view](https://i.imgur.com/kCBmxK8.png)

Click "Next" then "Add to dashboard". This will add all the entities to your dashboard in a grid card.

Navigate to that dashboard, click the three dots in the top right corner, and select "Edit Dashboard".

Click "Edit" at the bottom of your grid card:

![Grid Card Configuration](https://i.imgur.com/u9ebqa4.png)

You can edit the look of you grid card as you see fit, or paste in my yaml config:

```
square: false
columns: 1
type: grid
title: Wall Heater
cards:
  - type: thermostat
    entity: climate.heater_controls_f
  - type: entities
    entities:
      - entity: select.heater_mode
      - entity: select.heater_brightness
      - entity: switch.heater_child_lock
```

There are two climate entities you can choose from: one in °F and one in °C, aptly named climate.heater_controls_f/Heater Controls (F) and climate.heater_controls_c/Heater Controls (C), respectively. (Note that both cards will show up in whatever you have configured in HA as your default unit set, even though one is sending temperature data in °C, and one in °F.)

## Hardware Reassembly

From here, you just need to solder the new chip to the PCB and reassemble the heater.

### Replacing the Tuya WiFi Module

The spacing and pads are large enough that you should be able to solder the module with a normal soldering iron. Once you get the first pad soldered down, the rest should be fairly easy.

![ESP-12F MCU installed](https://i.imgur.com/BufziUu.jpg)

### Reassembly

Once the new ESP Module is soldered in place, reconnect the two cables to the WiFi/touch input board, and reassemble the heater. If you need any refreshers, just follow the [Disassembly](#disassembly) section in reverse!

Once you have everything reassembled, check the device logs in ESPHome, and the device page in Home Assistant to make sure everything is working and reporting values correctly.