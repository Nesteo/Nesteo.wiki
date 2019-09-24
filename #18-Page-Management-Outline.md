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

Of course we can build in transitioning-states so that we can load in stuff before displaying the map or something like this.

## Definitions

Here the States, Events and what happens between them should be collected before implementing.