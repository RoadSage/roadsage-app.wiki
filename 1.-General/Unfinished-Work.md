This page contains all the information about the sections of the codebase that can be considered unfinished and will need adjustments by either the customer or any team that takes over the codebase. Most of them relate to things that were either out of the scope of our own work or require implementation from the side of other projects that have not been finalised as of the code freeze.

# Signup with phone number

We have implemented screens for signing up using a phone number, as the customer has requested in one of the meetings. However, the API provided to us only supports signing up with email & password. Because of this, while the phone signup screens are there UI-wise, they do not interact with the API in any way and do not work. This will have to be fixed by the customer whenever the API has support for that way of signing in.

# Signup with Firebase (Google, Facebook, Apple)

We have implemented the app-side code to support signups with Firebase using the aforementioned platforms. However, we have not been provided with a backend Firebase instance connected to the API to actually connect them to, which is why this feature is not functional as of the code freeze. Nevertheless, the underlying code is there, so once the Firebase is set up and integrated with the website the customer should easily be able to fix that.

# Email verification when signing up with email

We have implemented signing up and logging in with email and password using the RoadSage API. We also added screens to support verification with OTP sent to the users' email address. However, the API does not support any verification of this kind and does not send the emails, so as of the code freeze the verification screens do not serve any purpose. Once this is implemented on the API side, it should be straightforward to implement the actual verification in the app.

# Internationalization

We have implemented the framework for internationalizing the app along with sample translations into French and a complete English-language file with different strings. For production, however, if the customer wants the app to be internationalized they should ensure that translations files are translated properly and complete. Beyond implementing the functionality, translating every string in the app was beyond the scope of our project.

# Device sliders and parameters on device screen

DeviceScreen contains sliders and parameters that the customer included in their Figma frames but that the hardware team did not include in the actual device we were provided with. In production code, those should either be completely removed or connected to the device in order for them to be useful. We left them in the UI because that's what the customer wanted according to their Figma frames but we also had no way of making them useful.

# Sensor readings

The Figma frames provided by customer and conversations with the customer indicated that the app should have the capability to get sensor readings from the device and send them to the API. This is supported by the API using the /sensor-readings endpoind, which was implemented by us in api.dart. However, the bluetooth device currently does not transmit any sensor readings and so there was no way for us to use those API calls in the app. Nevertheless, the implementation is there in case it can be useful in the future.

# Bluetooth

The bluetooth communication is fully functional. In home.dart, there's a commented out code block that should replace the code following it. It is left commented out so that the recents and API functionality can be presented without needing an actual connected RoadSage device but in a production environment it should be adjusted as described in the relevant comment.

There are some aspects that were specified to us as features that were wanted on the app, however as the prototype device we were given did not have any of these features we could not implement any of them. Features such as the battery life monitor, brightness adjustability and device status reading would still have to be implemented if the device is ever capable of sending/receiving that data to/from the app