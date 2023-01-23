If you want a local-only option, there is a third-party [Local Tuya Integration](https://github.com/rospogrigio/localtuya) available for Home Assistant. It does require a bit more to set up, but frees you from the cloud, and can decrease the latency of your devices. There are full instructions in the link above, but in a nutshell, you'll still need to set up a Tuya IoT Platform Account like the Official Tuya Integration and add your device(s) to the phone app. 

Additionally, you'll also need to know the following information about each device:
- Local Key
- Host (Device IP Address on your local network)
- Device ID
- Protocol Version
- DP IDs (in most cases, the Local Tuya Integration will automatically retreive these IDs for you, but you'll still need to know which DP ID corresponds to which command; ie DP #1 turns your device on/off, DP #2 sets the temperature, etc.)

![Local Tuya Integration Setup Screen](https://i.imgur.com/1EhckPy.png)

# Instructions

Like many Tuya IOT devices, this unit has one Tuya MCU to handle the actual machine operation, and a second Wifi MCU to handle wireless duties, communicating back and forth to the main MCU via serial, and to the Tuya cloud servers or your local Home Asssistant instance via Wifi. Regardless of whether you plan on going with the LocalTuya or ESPHome/Tasmota options, you'll need to get some information first.

## Device ID

Once you have your account setup and your devices added, select "Cloud" --> "Development" from the left menu:

![Development](https://i.imgur.com/hHxBilu.png)

From there, click on your project, and you will be taken to the "Overview":

![Overview](https://i.imgur.com/bD8pIab.png)

Select the "Devices" tab at the far right:

![Devices](https://i.imgur.com/8RxniO2.png)

Record your "Device ID". You'll need it for the next steps. If you're using the Local Tuya Integration, you'll also need to enter it when setting up the Integration in HA.

## Local Key

Navigate to "Cloud" --> "API Explorer":

![API Explorer Navigation](https://i.imgur.com/JiSNpJh.png)

This should open the API Explorer in a new window/tab:

![API Explorer Window](https://i.imgur.com/kH16TVv.png)

Navigate to "General Device Capabilities"-->"General Devices management" --> "Get Device Information", enter the "Device ID" you recorded in the previous step, and click the "Submit Request" button:

![Get Device Information](https://i.imgur.com/dua6Ome.png)

(Make sure you select the correct "Get Device Information" menu option! There are two; the one you want has each word capitalized. The lower case version will not give you all the information you need in the next step!)

This should return a JSON list of your Device Information Attributes. The one you're after is "local_key":

![Local Key](https://i.imgur.com/KE3bpDZ.png)

Copy this down. You'll need it when configuring the Local Tuya Integration.

## Data Point (DP) IDs

There are a pair of good guides on how to obtain the DP IDs [here](https://linkdhome.com/articles/local-tuya-device-control-in-homekit) and [here](https://www.zigbee2mqtt.io/advanced/support-new-devices/03_find_tuya_data_points.html). The first method is a bit easier, but I've found that it often misses some of the DP IDs.

Navigate to "Smart Home Device System" --> "Device Control" --> "Get Device Specification Attribute", enter the "Device ID" you recorded in the previous step, and click the "Submit Request" button:

![Get Device Specification Attribute](https://i.imgur.com/eNggJU9.png)

(Again, make sure you select the correct "Get Device Specification Attribute" menu option! There are two; the one you want has each word capitalized. The lower case version will not give you all the information you need in the next step!)

This should return a JSON list of your DP IDs, with a code/descritpion, data type, and valid value range for each DP:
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

Record these DP IDs and corresponding functions (or refer to this list) when setting up the Integration and mapping them to entities. There is also a full list (minus the "Week Program") on the [main page](/HS-1500-WIFI_Heat_Storm_Phoenix-1500-Watt_Smart_Wall_Mounted_Heater#dp-ids) of this Github.

# Configuring the Local Tuya Integration

![Local Tuya Integration Setup Screen](https://i.imgur.com/1EhckPy.png)

- Name = Name for your device (however you want it to show up in HA)
- Local key = Local Key from above
- Host = Local IP Address of your device
- Device ID = Device ID from above
- DP IDs from above to map to entity types