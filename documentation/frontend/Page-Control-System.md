This article works as a description how different views in the app are currently handled.

Every screen that should be added to the app has to inherit either from `NesteoFramedScreen` or `NesteoFullScreen`.
These classes make sure that the page can be included relatively easy.
All new screens should implement the build method and return a container (at the moment).

## NesteoFramedScreen

`NesteoFramedScreen`, the superclass for all screens that feature the `BottomNavigationBar` and a `AppBar` at the top, has a constructor that provides various useful parameters.
* `BuildContext context` always is the first (and only positional argument)
* `Text appBarTitle` is the text that should be displayed in the AppBar
* `List<Widget> appBarActions` is the list of `Widget`s displayed inside the `AppBar`
* `Widget floatingActionButton` is the `Widget`that is displayed in the `FloatingActionButton`-Slot in a `Scaffold`

## NesteoFullScreen

`NesteoFullScreen`, the superclass for all screens that have no `BottomNavigationBar`, also has a constructor with various useful parameters.
* `BuildContext context` always is the first (and only positional argument)
* `bool hasAppBar` determines whether an `AppBar` is shown or not
* `Text appBarTitle` is the text that should be displayed in the AppBar
* `List<Widget> appBarActions` is the list of `Widget`s displayed inside the `AppBar`
* `Widget floatingActionButton` is the `Widget`that is displayed in the `FloatingActionButton`-Slot in a `Scaffold`
