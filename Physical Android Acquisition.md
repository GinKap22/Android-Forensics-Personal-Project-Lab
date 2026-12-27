**Preparation of my personal old Android device**

  **OPPO CPH1909**

1. Open Settings.
2. Go to About Phone.
3. Tap _version_ (CPH1909EX_11_A.46) seven times.
4. Return to Settings.
5. Open Additional Settings → Developer Options.
6. Enable USB Debugging.
7. Connect your phone to your Windows computer.
8. Unlock the phone and accept the USB debugging authorization prompt.


**Documentation before acquisition**

Used for communication with the Android device.

_Using ADB / Android Platform Tools_

In CMD:

adb devices


Get the manufacturer:
adb shell getprop ro.product.manufacturer


Model:
adb shell getprop ro.product.model


Android version:
adb shell getprop ro.build.version.release


SDK version:
adb shell getprop ro.build.version.sdk


Build fingerprint:
adb shell getprop ro.build.fingerprint


Device architecture:
adb shell getprop ro.product.cpu.abi


Security patch:
adb shell getprop ro.build.version.security_patch


Save the complete device properties:
adb shell getprop > device_properties.txt


Record the date/time reported by the device:
adb shell date

<img width="635" height="430" alt="image" src="https://github.com/user-attachments/assets/91900b30-24c9-4e0d-920f-e1afb5728568" />

======================================================================================================================

**Collecting Information through ADB**

A. Installed applications
adb shell pm list packages > installed_packages.txt


Third-party applications only:
adb shell pm list packages -3 > third_party_packages.txt


B. Running processes
adb shell ps > running_processes.txt


C. Storage information
adb shell df > storage_information.txt


D. System settings
adb shell settings list system > system_settings.txt


E. Global settings
adb shell settings list global > global_settings.txt


F. Device information
adb shell getprop > complete_device_properties.txt


G. Android bug report
adb bugreport bugreport.zip



<img width="935" height="278" alt="image" src="https://github.com/user-attachments/assets/3e0fa8bb-7fea-4f71-8eb1-3205e42c53c7" />






**Performing Android logical Backup**


<img width="807" height="399" alt="image" src="https://github.com/user-attachments/assets/5467144b-b36d-4c9b-a52f-55626ae94273" />



