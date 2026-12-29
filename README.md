AOSP AOD Enabler is a Root Module that lets your mobile phone or tablet that doesnt support AOD becomes AOD Supported!
This works only for AOSP Based OS, like PixelOS, Infinix XPADs, custom rommed mobile device into AOSP, and others! HyperOS, ColorOS, MIUI, OneUI, and other wont work.
If you dont have root and you really want it, theres another alternative! But... you cant access the toggling in KernelSU of our modules.
Code for Unrooted Device (needs Brevent or other ADB Terminal)
PC (platform-tools): 
adb shell settings put secure doze_always_on 1
adb shell settings put secure doze_enabled 1
Brevent or other Terminal:
settings put secure doze_always_on 1
settings put secure doze_enabled 1
To turn it off, you need to change the 1 to 0, so it turns off.
This is reported working on Infinix XPAD 20 Android 15.
Any mode of root supported, either its temporary root, or permanent root, its all supported atleast if it uses magisk or KernelSU.
For IPS Screen, battery consumption would be noticable.
FEATURES In v1.0
- Enables AOD
- Action telling whether the AOD is active or no
- WebRoot toggle to turn on or off AOD or Always On
