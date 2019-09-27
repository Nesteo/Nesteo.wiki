[https://github.com/Nesteo/Nesteo-App/issues/25](https://github.com/Nesteo/Nesteo-App/issues/25)

To explore support for multiple languages in an application. The following technique is from Apin Prastya on 
[Flutter Internationalize (Multi-language feature on flutter)](https://medium.com/@apinprastya/flutter-internationalize-multi-language-feature-on-flutter-2660cb61d87d). The author created a VS Code extension that helps will managing multi-language support.

When the app starts, it may automatically detect your region and use one of the defined language files. These files are in .json format with keys and definitions. Currently there are German and English .json files but keys will be in English for ease of development. For organization, there will be groups of definitions categorized by where they are primarily used.  There are definitions for the login screen and box information but only the login screen has been implemented in the app at the time of this writing.

## Possible naming conventions

Groups and Keys should be writing in camel case.
