This page contains all information regarding integration with the RoadSage API.

# Web server

The address of the web server requests are issued to is set within constants.dart using the field Constants.webServerAddress. This should be set to whatever the final domain is once the website is deployed, as of the time of writing this was not the case.

# Authentication

In order to be able to issue further RoadSage API requests, the user first needs to be authenticated and have a Bearer token. Authentication-related code is located within lib/authentication/auth_services.dart. There, the relevant functions are called signUpAPI, signInAPI and getAuthenticationToken. signUpAPI tries to create a user described by the function's arguments by issuing a post request to the /signup endpoint. signInAPI tries to log in using the /login endpoint and upon success saves the Bearer token in device's secure storage as 'api_key'. getAuthenticationToken simply retrieves that token.

# API requests

Non-authentication related API code is located within lib/state/api.dart. This file contains functions for getting & adding sensor readings, as well as sending recent app commands to the API for data collection purposes.

Every function in this file requires the user to be logged in. At the start, every function tries to fetch the Bearer token from on-device secure storage. If the user is logged in, the token will be present and the function will proceed. If not, the function returns after showing an error. The token needs to be included in every API request for it to be accepted by the web server.

API-related functions all follow the same pattern and as such are very easy to modify or extend. Additional information can be found in the docs for the Flutter [http](https://pub.dev/packages/http) package.