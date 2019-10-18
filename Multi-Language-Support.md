[https://github.com/Nesteo/Nesteo-App/issues/25](https://github.com/Nesteo/Nesteo-App/issues/25)

To explore support for multiple languages in an application, we used the following technique from Apin Prastya on 
[Flutter Internationalize (Multi-language feature on flutter)](https://medium.com/@apinprastya/flutter-internationalize-multi-language-feature-on-flutter-2660cb61d87d). The author created a VS Code extension called Flutter-Internationalize that helps will managing multi-language support.

## Using the tool

Once the tool has been installed, use ```CTRL + SHIFT + P``` and search for the tool to open it. 
First, open the settings menu to add a new language group. We used the convention of language_region i.e. EN_EN because a language may have different vocabulary depending on the country.  \
Then, declare a group of keys such as login or screenName. For organization, there will be groups of definitions categorized by where they are primarily used.  \
You will create new keys with a name, description, and definition in each language that has been created in the settings. Save the key and click Add new if there are more keys.  \ 
When you are done, click generate code. Two folders, locales and generated, should have been created. Inside the locales folder, JSON files were created with the key descriptions and for each language defined. Inside the generated folder is locale_base.dart which is how we will access the language definitions.  \
Currently there are German and English JSON files but keys will be in English for ease of development.  \ 

## Accessing Language in the Program

When the app starts, it may automatically detect your region and use one of the defined language files.  \
```if (isSupported(locale)) lang = locale.languageCode;```  \

The locale definitions can be accessed in any screen by importing the locale_base.dart file
and declaring the usage of the localization.  \
```final loc = Localizations.of<LocaleBase>(context, LocaleBase);```  \

You access the specific definition with Localizations.GroupName.KeyName which is a string.  \
```loc.login.username```  \


## Possible naming conventions

Groups and Keys should be written in lower camel case.

