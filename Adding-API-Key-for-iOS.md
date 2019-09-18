## Get API Key
If you do not already have an API key, create a project on the Google API site and go to the credentials page to create the key. 

## Enable API
Go to the API Library on https://console.developers.google.com/apis/library and enable _Maps SDK for iOS_

## Edit Restrictions
Go to the project credentials page and add the _Maps SDK for iOS_ to the list of restrictions

## Add Key to App
In your flutter folder, go to ios\Runner\AppDelegate.swift and add _import GoogleMaps_ at the top and GMSServices.provideAPIKey("YOUR_API_KEY") before the return statement. Replace "YOUR_API_KEY".