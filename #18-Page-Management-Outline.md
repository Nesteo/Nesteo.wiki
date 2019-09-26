<https://github.com/Nesteo/Nesteo-App/issues/18>

To control which page the app currently displays, a BlocBuilder (or multiple BlocBuilders) could be used, that decides depending on various states.

Example:
When the "main" app screens are
* LoginScreen
* MapScreen
* ListScreen

there could be a state for each, for example
* LoginScreenState
* MapScreenState
* ListScreenState

The LoginScreen may be shown immediately when the app starts (there is an Event built-in for this).

When the user logs in, an event can be dispatched to the PageControlBloc (name is subject to be changed) which then changes the app's state to MapScreenState (our default-view). The BlocBuilder will rebuild the View and display the Map.

Of course we can build in transitioning-states so that we can load in stuff before displaying the map or something like this. At first we should consider transitioning states for all views and maybe reduce that later.

## Possible Naming-Conventions

We do not have to worry about the naming-conventions of the screens/views as that is all just in the presentation-layer (we just use the names from there so that it's easier for us to see connections).

For the states that control immediate display of a screen, I would suggest:
* for screen `Map` the state is `MapScreenState`

For states that are transitioning states to another screen I would suggest:
* for transitioning to screen `Map` the state is `ToMapScreenState`

Events cannot always be named corresponding to a screen or state so there context should be used, but they should always end with `Event`

The future might show that this needs to be reworked, but for the first outlines these conventions could be used.

## Definitions

States, Events and what happens between these should be documented before implementing.

### PageControl

|State|Description|
|-----|-----------|
|LoginScreenState|The initial state of the PageControlBloc, will most likely be changed by an event sent by an login-managing bloc|
|ToHomeScreenState|Transitioning state before changing to the home screen. This state is after GoToHomeEvent dispatched.|
|HomeScreenState|State when the home screen is shown. This state is after HomeEvent is dispatched.|
|ToMapScreenState|Transitioning state before changing to the map screen. This state is after GoToMapEvent dispatched.|
|MapScreenState|State when the map screen is shown. This state is after MapEvent event is dispatched.|
|ToNewBoxScreenState|Transitioning state before changing to the new box screen. This state is after GoToNewBoxEvent dispatched.|
|NewBoxScreenState|State when the new box screen is shown. This state is after NewBoxEvent is dispatched.|
|ToInfoBoxScreenState|Transitioning state before changing to the box info screen. This state is after GoToInfoBoxEvent dispatched.|
|InfoBoxScreenState|State when the box info screen is shown. This state is after InfoBoxEvent is dispatched.|
|ToInspectionScreenState|Transitioning state before changing to the inspection screen. This state is after GoToInspectionEvent dispatched.|
|InspectionScreenState|State when the inspection screen is shown. This state is after InspectionEvent is dispatched.|

|Event|Description|
|-----|-----------|
|GoToHomeEvent|Event that signals that the home screen should be shown, leads to a transitioning state ToHomeScreenState|
|HomeEvent|Event that signals to show the home screen, leads to state HomeScreenState|
|GoToMapEvent|Event that signals that the map screen should be shown, leads to a transitioning state ToMapScreenState|
|MapEvent|Event that signals to show the map screen, leads to state MapScreenState|
|GoToBoxListEvent|Event that signals that the box list screen should be shown, leads to a transitioning state ToBoxListScreenState|
|BoxListEvent|Event that signals to show the box list screen, leads to state BoxListScreenState|
|GoToNewBoxEvent|Event that signals that the new box screen should be shown, leads to a transitioning state ToNewBoxScreenState|
|NewBoxEvent|Event that signals to show the new box screen, leads to state NewBoxScreenState|
|GoToInfoBoxEvent|Event that signals that the box info screen should be shown, leads to a transitioning state ToInfoBoxScreenState|
|InfoBoxEvent|Event that signals to show the box info screen, leads to state InfoBoxScreenState|
|GoToInspectionEvent|Event that signals that the inspection screen should be shown, leads to a transitioning state ToInspectionScreenState|
|InspectionEvent|Event that signals to show the inspection screen, leads to state InspectionScreenState|

### OfflineMode

The first offline-mode could just be a on/off switch so that we can test combinations with other states and maybe have some changed UI-Colors to signalize we are currently offline. Later we will need transitioning states to handle stuff like downloading box-info for offline mode and reserving IDs. So we have

|State|Description|
|-----|-----------|
|OnlineState|The state when we are "online"|
|OfflineState|The state when we are "offline"|

|Event|Description|
|-----|-----------|
|OfflineEvent|Signals to switch to offline mode|
|OnlineEvent|Signals to switch to online mode|
