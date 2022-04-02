# Bluetooth

This page contains all you should need to know with regards to the Bluetooth implementation

## Current functionality

The app is able to pair with a device that is tagged as "Roadsage" as per the prototype that we received by pressing the button located in the top right of the application. Once paired the user can then use either voice commands or touch commands to send a string value to the device, that should be displayed onto the LED grip array in the finished product. 

There are sections of the application that are blocked off from accessing unless the BLE device is paired with the app, such as the screen that monitor the device statuses.

As the protype we received was very limited in features, only having the ability to accept a string input that is to be displayed onto the device; we could only implement that element of the Bluetooth functionality.

## Implementation

We have used the flutter package "flutter_blue" to handle the Bluetooth instantiation, scanning, connection and data writing. The code that implements these function is located within the ble.dart file. 

Other files that contain code relevant to the Bluetooth functionality are **main.dart**, **home.dart**, **devices.dart**, and **siri_suggestions.dart**.

## Enabling Bluetooth

To enable Bluetooth we had to gain access to various systems resources on both IOS and Android, the primary being location access. For details on what we needed to enable you can see the files:
* **android/app/src/main/AndroidManifest.xml** for the Android configuration
* **ios/Runner/Info.plist** for the IOS configuration