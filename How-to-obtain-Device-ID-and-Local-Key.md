## Attention!

This is a crucial step to make the plugin communicate with Tuya devices, I made this tutorial entirely from scratch based on gathered info across the internet, especially this [Tutorial](https://github.com/codetheweb/tuyapi/blob/master/docs/SETUP.md) from [codetheweb](https://github.com/codetheweb). <br>
This tutorial requires a Developer Account on Tuya IoT Cloud Service, I'll guide on how to set this up and don't worry because this account is totally free. <br>
There are another method to obtain this info, but I couldn't make it work, and its based on packet sniffing using an Android phone and a third-part app that work with Tuya. I didn't like this method because you can't use the official Tuya app or Smart Life, and if you remove the device from the app its `Local Key` changes. But if you want to try and manage to get it working here's the [Tutorial](https://github.com/clach04/python-tuya/wiki/Setup) <br><br>

## Before you start

### Devices compatibility
I have a fair amount of Tuya devices at my home, but they are a mix of brands and specially a mix of older ones and new ones. <br>
Before jumping in finding the required information I must say that some newer devices with specific MCU version worked better than the older ones, so to check this out you must go to your Tuya/Smart Life app, go to your device, then click on the right upper corner in the pencil logo, and go to the Device Update (images below on where to find it).<br> 
There you'll see the MCU Module version. I found that devices with version 1.1.7 or lower are not that reliable with the plugin and tend to disconnect from it when you try to interact. The same doesn't happen with the MCU version 1.3.0 or above, of course this is just my personal experience and if you manage to find some different results let the community know in the [Discussions](https://github.com/andrelucca/OctoTuya-SmartPlug/discussions) area.
