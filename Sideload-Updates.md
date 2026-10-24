# How to sideload updates
1. If you are in the OS and have adb shell access. Use the command `adb reboot bootloader` \
(If you don't have adb shell access, turn the headset off, hold volume down and power)
2. One you are in the bootloader, put your headset on and select the option that says `sideload update`
3. Once you are in sideload mode, run this command `adb sideload name.zip` (name.zip being the name of your downloaded OTA zip)
(You can get updates from a site. You can ask for that link in FreeXR)

# New In Box or Sideloading failing? (x1.00)
If you're headset is on v60 or below **(Or Open Box)**, you need to follow a few steps. \
1. If your headset is below v60 (Quest 2), please unlock the bootloader before proceeding. https://quest1-unlock.skystate.ch
2. There is a certain path you need to take to safely update your headset. If you are below v60, start by sideloading v60 \
**(After every sideload, let the system fully boot back up so UserData gets updated**)
3. Then sideload v64, v72, and then v74. **This is to make sure you don't get stuck on a half failed update.** \
4. From there you can sideload whatever new firmware you want. \
(You can get update zips from a site. You can ask for that link in FreeXR)
5. From here, you will want to setup [Private Quest](https://github.com/Lumince/singularity/wiki/Private-Quest)

# Private Quest failing?
This requires at least v74 or above. I would make sure that if you are below v74, to reference the `New In Box` section above. \
You will need to make sure you follow the `> v60 > v64 > v72 > v74` path. If you are above v60 but below v74, just sideload what firmware is next on the list.

# Downgrading
**You can't downgrade. If you attempt to, nothing happens.** \
**It will fail at 47% with the output `x1.00` which just means it failed.** \
**If the incremental that you are trying to sideload is lower than your current incremental, it will fail.** \
**If its a PTC build that has a higher incremental, but a lower build date, it will fail.**