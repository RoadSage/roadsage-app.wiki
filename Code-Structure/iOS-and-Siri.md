All necessary code structure information relating to iOS & Siri should go here.

#What was used?
**flutter_siri_suggestions** is a library that allows implementation of Siri Suggestions in IOS through a platform channel which was written in objective C on the IOS native end, and dart on the flutter end. The native end lacked features and was not responding as expected, as such, it was rewritten in Swift.


### Siri Suggestions 
A function called **assEzSuggestion** which allows us to create siri suggestions for the app . It requires two parameters title and description 
Siri package was initialised in the main function using the function named initSiriSuggestions, suggestions were added there using the function addEzSuggestion, providing suggestion name

**addEzSuggestion** runs a native code to add the particular suggestion to iOS SDK of the mobile and connect the app to siri 

**Event Handler**

We run an event handler to check for the suggestions asked by the user, then preform accordingly . The even handler is written in the **Launch Of The Initialization Code Of Siri**