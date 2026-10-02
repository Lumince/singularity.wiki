# Prerequisites
- Quest 2/3/3s/Pro headset running firmware 2.1 - [Pre Sep 24th build of 2.7 ](https://github.com/Lumince/singularity#confirmed-latest-builds)
- ADB Enabled (Optional)

## Install ADB
### Windows 10/11 (WinGet)
  1. In the Windows Terminal app run: `winget install -e --id Google.PlatformTools`
  2. Close and re-open your terminal window you should now have adb.
### Linux (Ubuntu/Debian)
  1. In the terminal run: `sudo apt install android-tools-adb`
  2. Close and re-open your terminal window you should now have adb.
### MacOS (brew)
  1. Follow https://brew.sh/ to install brew.
  2. In a terminal run: `brew install android-platform-tools`

## Installation (Quest Only Method)
Note: This is riskier because we are granting the quest internet access before updates have been blocked
1. In the quest web browser download the latest APK from [releases](https://github.com/Lumince/singularity/releases)
2. IMMEDIATELY disconnect from wifi and forget the network.
3. In the Quest file explorer find the downloaded apk, hit the three dots > Open With > Package Installer
4. Follow the prompts to allow from unknown sources.

## Install (ADB Method)
1. Download the latest release [here](https://github.com/Lumince/singularity/releases)
2. Connect your Quest to your computer with ADB enabled.
3. Install Singularity with the following command ```adb install -g Singularity.apk```


## Setup
1. Open the app (Do NOT enable `Root on Boot` for your first root)
2. Setup Wireless ADB (Follow the guide that pops up)
3. Press Root Now (If it stops and Root Now is no longer greyed out, press it again)
4. Once you gain root, it will soft reboot. Don't try to root again.
5. Check If an app called Singularity-Magisk is in Unknown Sources
6. If it is, open it and it should grant Singularity root (Close and Open Singularity again for this to update)

## Quest 1 Setup (Deprecated?)
1. Follow the install guide above
2. Start adb as root with ```adb root``` \
(If you don't have adb root active, boot to your bootloader and run the following commands) \
```fastboot oem set-appended-cmdline androidboot.adb.rootable=1``` \
```fastboot oem set-enable-adb-on-retail 1```
3. In your root shell, run this command \
```adb shell sh /storage/emulated/0/Android/data/com.lumi.singularity/files/start_root_helper.sh```
4. If Singularity hasn't opened yet, open it and press `Check` to give the app root access
5. Press `Patch boot.img` and wait (it will auto flash and reboot)
6. Open Singularity-Magisk and grant Singularity root access <3