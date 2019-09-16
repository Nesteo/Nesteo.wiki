# Feasibility Study - Nesteo


# General


## What is the basic organization of the system?

The system uses a standard client-server-structure with a database to store information.



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Feasibility-Study0.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Feasibility-Study0.png "image_tooltip")



## 


## How will your code repository be organized?

There will be one repository for the frontend-code and one repository for the backend-code. Documentation will be done in the wiki of the main-project-repository so that information is centralized and easier to maintain.



*   [https://github.com/Nesteo/Nesteo](https://github.com/Nesteo/Nesteo)
*   [https://github.com/Nesteo/Nesteo-App](https://github.com/Nesteo/Nesteo-App)
*   [https://github.com/Nesteo/Nesteo-Server](https://github.com/Nesteo/Nesteo-Server)


## Will you be using a database to store information? If so, what database system? Sketch out a possible schema.

To be discussed until wednesday.


## What protocol(s) will be used between the system components?

The frontend will be communicating with the backend through a REST-API via HTTP (1.1 or 2) with TLS. \
The backend accesses the database using the object-relational mapper “Entity Framework Core”. \
The frontend will also be communicating with the Google-Maps API to retrieve map-specific data.


## Work policies


### Integration

With Continuous Integration, new features should be integrated as soon as they are done and successfully tested. \
Due to the team being split up into frontend and backend, the Integration of changes that impact the communication of the app and server should be in sync, while “internal” changes or changes to the GUI can be integrated independently.

Changes in the backend API will be automatically published to a swagger-based API documentation page so that the frontend team can adopt these.


### Testing


# **The frontend** should be tested with unit, widget- and integration-tests. That means single functions/classes, complete app-widgets and the whole system must be tested. \
The author of a class or function is responsible for the unit-test. Widget-tests should be written by everyone that collaborated on the widget for the specific parts. \
Integration-tests should be created by a person mainly responsible for testing in collaboration with the rest of the team.


# **The backend** will be tested using unit- and integration tests that are executed as part of the CI. Tests are built using xUnit and all classes will be outlined using interfaces to enable the generation of mock implementations using the Moq4 library. This necessary to ensure that integration tests can be run isolated from each other. The powerful dependency injection framework that’s integrated into ASP.Net Core will improve the testability of the codebase even further. Integration tests are executed against a dummy database on a MariaDB instance that will be started up as a service in the CI pipeline.


# Frontend


## What languages will be used?

Dart will be the language used for the frontend app because it allows developers to create Flutter apps which will be compiled to native code.


## What frameworks/libraries/APIs will be used?

Flutter will be used as a app-framework.

Packages that will be used:



*   **http** for communication with the backend ([https://pub.dev/packages/http](https://pub.dev/packages/http))
*   **google_maps_flutter** for map-displaying ([https://pub.dev/packages/google_maps_flutter](https://pub.dev/packages/google_maps_flutter))
*   **test** for unit-testing ([https://pub.dev/packages/test](https://pub.dev/packages/test))
*   **mockito** for tests that have external dependencies ([https://pub.dev/packages/mockito](https://pub.dev/packages/mockito))
*   **flutter_test** for widget-testing (part of the SDK)
*   **flutter_driver** for integration-testing (part of the SDK)
*   **flutter_localizations** for localization (part of the SDK)


## Where will you be doing the development? What environments will you use?

Development will be done with vscode ([https://code.visualstudio.com/](https://code.visualstudio.com/)) or Android Studio ([https://developer.android.com/studio/](https://developer.android.com/studio/)) using the flutter and dart-plugins on Windows and Linux.



<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Feasibility-Study1.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Feasibility-Study1.png "image_tooltip")



## Milestones



*   Sprint 1
    *   Setting up a project
        *   Automated tests
    *   Basic App-Layouts without function
        *   Login-Screen
        *   Map-Screen
        *   Box-Adding-Dialogues
*   Sprint 2
    *   Getting Data from the Backend displayed
*   Sprint 3
    *   Sending Data to the Backend
    *   Offline Mode
*   Sprint 4
    *   Visualizing Data
    *   Authentication
*   Sprint 5
    *   Visuals


## Division of labor

Every area needs one responsible person. The area, which a person is responsible for, should be the prioritized area to work on and keep track of other people working on tasks in that area. That doesn’t mean the person can’t work on tasks from other areas. \


**Testing:** Keeping track of unit-test- and widget-test-coverage, creating integration-tests, giving feedback (creating issues) - _Simon Oyen_

**Layout / Design: **Creating the structure as well as the logical connections between every part of the app (routes) - _Simon Schwierzeck_

**Communication: **Aspects of the app that require communication with the backend  - _Simon Oyen_

**Logic: **Main part of the app, layer between the GUI and the communication parts, focuses on getting given data displayable or storable - _Randy Nguyen_




# Backend


## What languages will be used?

The backend will be written in C# and run with the .Net Core runtime.


## What frameworks/libraries/APIs will be used?

ASP.Net Core will be used as web framework and the database communication will be using the object-relational database adapter library Entity Framework Core.

For unit- and integration testing testing we’ll use xUnit together with Moq4.

ASP.Net core identity will provide the authentication and user management system and the management-website will be built upon Razor Pages.

Additionally we’ll use a library named ‘Automapper’ to map between database entities and DTOs as part of the separation of application logic and API.

ASP.Net Core provides powerful authentication, authorization, configuration and dependency injection mechanisms of which we’ll make use of, too.


## Where will you be doing the development? What environments will you use?

We’ll use the Jetbrains Rider C# IDE for programming and Docker for easy deployment of database and backend instances.

The use of Linux is recommended. Developing on Windows is possible, as long as the Docker support for Windows works well enough for our use cases.



<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Feasibility-Study2.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Feasibility-Study2.png "image_tooltip")



## Milestones



*   Sprint 1
    *   Setting up a project
        *   Base project structure
        *   Continuous Integration
        *   Automated tests
        *   Database connection
    *   Specify the REST-API
    *   Deliver (dummy-) data to the frontend
*   Sprint 2
    *   Creation of entity classes for the database mapper
    *   Authentication mechanisms
    *   Data retrieval
*   Sprint 3
    *   APIs for creation and management of nesting boxes
    *   (Attempt to import existing data)
*   Sprint 4
    *   APIs for creation and management of nesting box inspections
    *   Image upload
*   Sprint 5
    *   Razor pages website for user management and other management tasks
    *   CSV export 


## Division of labor

To be discussed until wednesday.