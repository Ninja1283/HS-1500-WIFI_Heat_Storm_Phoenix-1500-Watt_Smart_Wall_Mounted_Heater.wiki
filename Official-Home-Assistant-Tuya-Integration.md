If you plan on using the Official (Cloud Based) Tuya Integration in Home Assistant, you'll need to set up a Tuya IoT Platform Account (see [here](https://www.home-assistant.io/integrations/tuya/) for instructions.) This is by far the easiest way to get your Tuya devices working with Home Assistant, but it also means that they are still reliant on a cloud service to work.

To set up this Integration, you'll need the following information:
- Tuya IoT Access ID
- Tuya IoT Access Secret
- Email & Password that you use to log in to the Smart Life or Tuya phone app
- Your Tuya device(s) added to one of these two apps

![Official Tuya Integration Setup Screen](https://i.imgur.com/kivCL4f.png)

# Instructions

## Tuya IoT Acces ID and Secret

Once you have your account setup and your devices added, select "Cloud" --> "Development" from the left menu:

![Development](https://i.imgur.com/hHxBilu.png)

From there, click on your project, and you will be taken to the "Overview":

![Overview](https://i.imgur.com/bD8pIab.png)

If you are running the Official Tuya Integration, record your "Access ID" and "Access Secret". You'll need them both to set up the integration. Along with the credentials to log in to the Tuya/SmartLife app, this is all you will need, as long as your devices are showing up in the devices tab below:

Select the "Devices" tab at the far right:

![Devices](https://i.imgur.com/8RxniO2.png)

# Configuring the Official Tuya Integration

![Official Tuya Integration Setup Screen](https://i.imgur.com/kivCL4f.png)

- Country = Your Country
- Access ID = Access ID from above
- Access Secret = Access Secret from above
- Account = Email that you use to log in to the Tuya/SmartLife App (ie, not the email you used to set up the IoT Platform.
- Password = Password that you use to log in to the Tuya/SmartLife App (ie, not the password you used to set up the IoT Platform.