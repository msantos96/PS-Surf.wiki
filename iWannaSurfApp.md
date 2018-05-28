One of the components of our project is a simple android application to present the data processed by the api.
The language we choose was kotlin ...(reasons)

The application is consisted by three activities:
* MainActivity
* SettingsActivity
* SpotInfoActivity

### MainActivity
The main activity is divided in tabs mentioned bellow:
* Search: In the search tab of the application the user can look for the best surf spot.
...volley
...application

### SettingsActivity
In the settings activity the user can start/stop sharing his/her location, change the range of the search, change the sort criteria of the spots being presented and reset the preferences to its default value.
...generated activity

### SpotInfoActivity
As the name implies this activity is used to show the spot information. Also allows to start the navigation.
...data received in the intent and open google maps

## Dto's
Using the Gson library and the data transfer objects bellow we can represent the data stored in the database and the ones received by the extern api.

![Dto](http://www.clker.com/cliparts/3/4/9/7/15270833881787745183dto.hi.png)

## Architecture
...

## Design Pattern
...