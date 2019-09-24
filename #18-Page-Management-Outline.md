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

The LoginScreen could be the thing that is shown on App-Start (there is an Event built-in for this).

When the Login finishes, an event can be dispatched to the PageControlBloc (name is subject to be changed) which then changes its state to MapScreenState (our default-view). This leads the BlocBuilder to rebuilt the View and display the Map.

Of course we can build in transitioning-states so that we can load in stuff before displaying the map or something like this. At first we should consider transitioning states for all views and maybe reduce that later.

## Possible Naming-Conventions

We don't have to worry about the naming-conventions of the screens/views as that is all just in the presentation-layer (we just use the names from there so that it's easier for us to see connections).

For the states that control immediate display of a screen i would suggest
* for screen `Map` the state is `MapScreenState`

For states that are transitioning states to another screen i suggest
* for transitioning to screen `Map` the state is `ToMapScreenState`

Events can't always be named corresponding to a screen or state so there context should be used, but they should always end with `Event`

The future might show that this needs to be reworked, but for the first outlines these conventions could be used.

## Definitions

Here the States, Events and what happens between them should be collected before implementing.

### PageControl

|State|Description|
|-----|-----------|
|LoginScreenState|The initial state of the PageControlBloc, will most likely be changed by an event sent by an login-managing bloc|
|ToMapScreenState|Transitioning state before changing to the map screen, is the state after a GoToMapEvent event is dispatched|
|MapScreenState|State when the map screen is shown, is the state after a MapEvent event is dispatched|

|Event|Description|
|-----|-----------|
|GoToMapEvent|Event that signals that the map screen should be shown, leads to a transitioning state ToMapScreenState|
|MapEvent|Event that signals to show the map screen, leads to state MapScreenState|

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