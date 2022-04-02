All code structure information related to Firebase sign ins (Google, Facebook etc.) should go here

# Firebase Authentication 
Authentication integration of various platforms was used namely:
   -  Apple
   -  Google
   -  Facebook
   -  Email

**Apple, Google and Facebook Authentication**

For all platforms excluding email authentication method, a developer account was set up that was used to generate authentication tokens which was submitted to the firebase dashboard that allows mobile sdk connections.

**Email Authentication**

No authentication tokens are required for email and password login as it is already pre-defined in firebase

**Mainly we made sure that switches on all the required authentication techniques in the console**

# Mobile Side Firebase Integration 
both android and iOS mobile applications were connected with firebase using json and a plist files provided by firebase, then stored that files in android/app folder and ios/Runner folder respectively 

# Implementation 
In the login.dart file, authentication instance of firebase was created then called the respective functions of social logins and according to their responses of status we moved forward