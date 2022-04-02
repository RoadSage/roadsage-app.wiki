This page contains all the necessary information relating to Android & Google Assistant integration.

# Overall architecture

Logically, the app codebase could be split into 3 main categories - Flutter (shared between Android & iOS), Android-specific and iOS-specific. The main challenge in integrating Google Assistant into the app is setting up functional communications between the Android-specific parts of the code and the shared parts.

# App Actions

The most important concept central to working with Google Assistant is [App Actions](https://developers.google.com/assistant/app/overview). App Actions let various Android apps integrate themselves into the Google Assistant ecosystem. Unfortunately, due to how they are implemented, the actions need to follow one of the patterns pre-defined by Google ([built-in intents](https://developers.google.com/assistant/app/reference/built-in-intents/bii-index)).  Additionally, the set of available BIIs varies between different locales and for any locale other than en-US it is not possible to define a custom one.

App Actions in the Road Sage app are defined in **android/app/src/main/res/xml/shortcuts.xml**. The only action used at the time of writing is OPEN_APP_FEATURE which includes an inline inventory (pre-defined list of acceptable values) with phrases such as "thank you", "cheers" and "turn off high beam".

# Communicating with the Flutter app

The most straightforward way to pass a query from an App Action into the Flutter app turns out be using deep links. In the current implementation, we specify an url-template inside the action in **shortcuts.xml**. Currently the url is "roadsage://app/home{?phraseType}") which results in the specific query being passed in place of **phraseType** the same way queries to web urls are passed.

The scheme for the deep link urls is defined within **android/app/src/main/AndroidManifest.xml** using the deep-linking metadata, as described in [this](https://docs.flutter.dev/development/ui/navigation/deep-linking) section of the Flutter documentation.

Once deep links are set up for the app, the Flutter framework will treat the urls as new routes with names identical as the final urls. Those routes will be received by MaterialApp's **onGenerateRoute** method which can be overriden to extract the query. This is implemented in main.dart inside the main MaterialApp widget.

After successfully extracting the query, it can be passed anywhere within the app, for instance to the Bluetooth section of the code and trigger the intended command on the device. 

# Deployment challenges

Because App Actions are part of the Google Assistant ecosystem, in order for an app using them to be published those actions need to be taken through the Google Developer console process and approved by Google. Otherwise users will not be able to invoke their apps with Google Assistant.

Reading around the Google Assistant documentation can be very helpful in order to understand the entire process. A good starting point can be found [here](https://developers.google.com/assistant/app/get-started).