# Requirements
1. Firmware on or above v74
2. Android Phone with BTE Support


# 1. Block your Quest from accessing the internet
> [!CAUTION]
> This step is essential if you want to continue using root!
There are many ways you can do this. Either:

* Shut off your home internet completely while you do setup
* Block your quest's MAC address within your home router (using something like a parental control setting). Please note that a quest by default will use a randomized MAC address, and this is a per-network setting. When connecting your quest to a wifi network, make sure to set that to use device MAC address before connecting!
* Use a pi-hole within your home network to block all of meta's servers
* Use a mobile hotspot on your phone, and make sure to turn off mobile data so that your hotspot can't access the internet

# 2. Access Token & UserID (Android Phone)
1. Install [Apktool-M](https://github.com/Maximoff/Apktool-M-updates/releases/)
2. Download the latest [Meta Horizon](https://www.apkmirror.com/apk/facebook-technologies-llc/oculus-2/) apk
3. Open Apktool-M > Tap apk > Embed Documents Provider > Install the patched APK > Login to the app
4. Install this [Files](https://play.google.com/store/apps/details?id=com.marc.files) app from the play store
5. Tap on `Meta Horizon` on the bottom left > Go to /data/databases/ > Copy the `prefs_db` file to an easily accessible location on your phone
6. Open it with an SQL Editor of your choice, look for `MetaProfileGenericAuthMap` and copy the token and userID values

**Example of what to look for in the Files app** \
<img width="274" height="253" alt="image" src="https://github.com/user-attachments/assets/76cbc505-4fef-45ea-853c-a024e296c2c1" />

# 3. Private Quest
1. Install [Private Quest 1.4b](https://xdaforums.com/attachments/private_quest_1_4b-apk.6335637/)
2. Make sure that the app has access to Bluetooth, Location and Finding Nearby Devices.
1. Open Private Quest and connect your headset (I've you've tried already and have failed, factory reset your headset and try this)
2. Press on the 3 dots on the top right and click on settings
3. Press `generate` and then press `set`
4. Go back to the main page and press the `init` tab, press `Set DeviceKey`
5. Take your token and paste it into the `Oculus AccessToken` and `Meta AccessToken`
6. Take your userID and paste it into the 2 userID sections
7. Press `Set Combined Token` and then Press `Skip NUX`
8. After this, you will want to keep the internet disconnected and follow the [Install-&-Setup-Guide](https://github.com/Lumince/singularity/wiki/Install-&-Setup-Guide)

Info pulled from Discord, [FreeXR Github](https://github.com/FreeXR/freexr-guides), and my brain.