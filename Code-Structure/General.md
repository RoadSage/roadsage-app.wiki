# App Framework

The RoadSage app uses Flutter as its underlying app framework. This allows us to develop the app for both Android & iOS while only maintaining a single codebase. There are some components of the app that are platform-specific (e.g. Google Assistant vs Siri) but overall the experience users get should be the same for on both the main platforms.

# Important components

The app could be split into 6 logical components.

## UI

User interface. Encompasses everything users can see while using the app and directly interact with. Implemented based on Figma frames provided by Unitic.

## Android & Google Assistant

Voice assistant support on the Android side. Encompasses Android-specific implementations and Google Assistant voice actions.

## iOS and Siri

Voice assistant support on the iOS side. Encompasses iOS-specific implementations and Siri voice actions.

## Bluetooth

Bluetooth support. Necessary for actually communicating with the RoadSage device. Should be triggered by UI & Google Assistant actions and be able to receive messages from the device. Should be able to pass some of the received data from the device into the API.

## Firebase sign in

Firebase login support. Necessary for implementing sign in with Facebook/Google/Apple. Encompasses all aspects relating to authentication etc.

## API

Interactions with the RoadSage API, mainly used for data collection purposes. Located mainly within lib/authentication/auth_services.dart (signup & login side), as well as lib/state/api.dart (non-authentication API requests).

# Code organisation

Inside the main project folder, all Flutter code shared between the two main platforms is located inside lib/. Android-specific files can be found in android/, while iOS-specific files in ios/.

## lib/

Contains the vast majority of the app's code. All Flutter .dart files will be locate here and in subdirectories.

### main.dart

The starting point for the app containing the most important app setup, routes, internationalization, themes etc.

### utils.dart

Dart-language utils for facilitating the implementation of certain app features.

### constants.dart

All constants used in the app such as internationalization key strings, app routes, Flutter framework keys, paths and predefined colours.

### siri_suggestions.dart

Code for setting up Siri suggestions, important for Siri integration on iOS. Adapted from the plugin flutter_siri_suggestions.

### generated_plugin_registrant.dart

Automatically generated file, should not be edited manually.

### state/

Contains dart files with implementations of different models to facilitate maintaining an app-wide state (e.g. theme, connection status, language etc.). Also contains classes for facilitating sqlite database interactions etc, as well as ble.dart with all the Bluetooth-related code.

### screens/

Contains dart files with all the different screens visible in the app. The vast majority of the UI code will be located in this directory.

### authentication/

Contains dart files with the implementation of Firebase & API authentication. Necessary for implementing sign in with Facebook/Google/Apple etc.

# Working with the code

The project structure and ways of working with the codebase do not deviate from the standard for every other Flutter project. All the information necessary to build, modify and test the app can be found in the [official documentation](https://docs.flutter.dev/deployment/android). Building and testing the app should be done using the official 'flutter' command line tool.

In order to deploy the app to Google Play or App Store, official Flutter instructions should be followed. Those can be found either [here](https://docs.flutter.dev/deployment/android) for Android or [here](https://docs.flutter.dev/deployment/ios) for iOS.