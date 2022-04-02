This page contains information related to how the application's UI is implemented.

# Screens

All screens in the app are implemented in the standard Flutter way, ie using Scaffolds. They can be split into two categories - "standalone" screens with their own Scaffolds like for example FAQScreen and screens meant to be used within bottom navigation like for instance HomeScreen.
Both categories can easily be distinguished by checking whether the <name>Screen widget has a Scaffold at its root or not.
Screens intended for bottom navigation (help, devices, home, recents) are inserted into the Scaffold defined at the end of main.dart.
Standalone screens can be navigated to from any part of the app.

# Light & dark mode

The RoadSage app uses Flutter's built in support for themes to achieve the functionality of being able to switch between light & dark mode.
Both themes are defined inside MaterialApp in main.dart, with light theme being defined in the field **theme** and the dark one in the field **darkTheme**.
It's useful to read through Flutter's [ThemeData documentation](https://api.flutter.dev/flutter/material/ThemeData-class.html) to understand how the themes are supposed to work.
Essentially, themes for different widgets of the app (e.g. buttons and text) are defined within **theme/darkTheme** and then those defined themes are applied to those widgets depending on which theme is selected in the app.
Specific widgets can override the theme by just defining their own colours directly but that is not advised as it can interfere with the overall theming functionality.
The currently active theme is set in the **themeMode** field. In the current implementation, that field gets its value from the app-wide state model which is explained below in the section "App state".

# Navigation

The navigation in the app is done in two main ways - named routes and dynamic routes. Named routes are defined within the MaterialApp widget of main.dart and are used for destinations that are frequently used in the app, such as HomeScreen or PreferencesScreen.
Dynamic routes, on the other hand, are created on the fly using Flutter's Navigator in order to navigate to a specific screen. Those are mainly used for things like authentication screens or submitting a question, essentially screens that do not make sense as a standalone destination.

As an additional aspect, named routes can be accessed directly through deep links for instance put on a website or into a Google Assistant query. That's why it's important to make sure that named routes are only used for standalone destinations.

# App state

In addition to per-screen state contained in StatefulWidgets, the app also implements an app-wide state management system using Flutter's [Riverpod](https://riverpod.dev/) plugin. The setup of this is split into several different "models".

Together, those models can be accessed in close to every part of the app, their values can be subscribed to and modified as shown all throughout the app and also in the Riverpod documentation.

By having one true source of state we can ensure consistency throughout different screens present in the app.

## RoadSageModel

Contains properties relevant to the entire app, such as the login status, selected theme and language code.

Additionally, this model has integrated support for SharedPreferences (persistent app key-value data storage) so that any changes made to it are also persisted on the device. When the app is closed and reopened, the model pulls its initial values from that same storage, thus ensuring consistency across different times the user will use the app.

## DisplayModel

Contains properties relevant to the display device, such as the display & sensor status, battery level, brightness level etc.

## RemoteModel

Contains properties relavant to the status & battery level of the remote control device.

## DataBaseProvider

Contains code for accessing the on-device sqlite database used for storing recents entries.

## RecentsProvider

Contains code for connecting the UI with the underlying sqlite database with recents entries. This class makes it possible to add recents to the list and communicate with the database to have them persistently saved on the device. It also exposes the list so that it can be displayed within RecentsScreen.

# Internationalization

Internationalization support is implemented using the [flutter_translate](https://pub.dev/packages/flutter_translate) plugin.
Supported locales are defined within the main() method at the top of main.dart.
Then, all strings to be used in the app need to be defined within language files in **assets/i18n/** in the json format, as shown by the existing examples with **fr.json** (French) and **en.json** (English).
All language files need to have the same structure and the same keys but with differing values based on the language.
Afterwards, within different widgets, those translatable values can be accessed by using **translate(key)** in place of any string literals. The 'key' in this function call needs to be a path within the json structure delineated by periods.
The method employed in the current implementation is defining those paths as string constants in constants.dart and only then using those constants within various widgets to ensure consistency and good error checking.
With this setup in place, the app will insert the correct text based on the currently selected language and replace them as needed if the language is changed during runtime.

# Constants

All constants in the app are collected within the constants.dart file. Ideally, nothing should be hardcoded within any widgets as hardcoding things makes it difficult to catch errors in case anything changes later on.
constants.dart contains things like the app's named routes for navigation, keys for SharedPreferences, keys with paths to translations for internationalization, predefined colours and other similar things.