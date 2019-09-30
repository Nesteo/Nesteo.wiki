Prepared by: Randy N., Simon O., Simon S., Marcus W., Ashley H., Alex W.

## Introduction
This team is comprised of six students from Hochschule Hannover (HsH) and Grand Valley State University  (GVSU)  tasked with creating a solution for Nesteo to track nesting bird boxes. The solution that we have planned is a mobile app built using the cross-platform language Dart and a C# backend server that operates on a MariaDB database. We have split the team into two where one is responsible with creating the mobile app and the other is responsible for the database. Each subteam has at least one student from each university to give us experience with international collaboration.

This report documents our intended goals and what we actually accomplished. Also included are reflections on our progress and problems we encountered.

## Intended Progress

### Mobile App

There were two primary objectives for the mobile app during Sprint 1. The first was setting up the project with automated testing with CircleCI. The second task was to create app layouts which included login, map, list, and box information screens.

### Backend

The first goal for the backend during Sprint 1 included specifying the base project structure, setting up Continuous Integrations and automated tests, establishing a data connection and authentication mechanisms. The next large goal was to create each entity class for the database mapper. The last two objectives were to specify the REST-API and deliver dummy data to the frontend.

## Progress Reflection

### Mobile App

The basic structure of the mobile app was built fairly quickly with the aid of the Business Logic Components (BLoC) design pattern. Once we learned how to use the pattern, creating and connecting screens was clean and simple. We were unable to work on the page layouts for adding new boxes because one of our team members was sick during this sprint. However, they were able to create page layouts for other screens and the team looked to accomplish different tasks to make up for this. The frontend team added camera integrations and basic multi language support for our app. These extra features will be part of the Sprint 1 branch. 

### Backend

Due to the missing initiative of two backend team members, the work could not be split between the contributors equally. This resulted in one member doing all the backend work of sprint 1.

The sprint started with the setup of a basic project structure with a lot of structural features that we’ll need during the development of this application. The most recognizable of them are the integration of a database connection, creation of all required entities which compose the database schema, a system for identity management and authentication, continuous integration, automatic swagger API documentation generation and the hosting of development-interfaces for API documentation and testing. The backend has been well documented with a Readme that describes the required steps for the execution of the server in production and development environments. This is particularly important because it enables the frontend team to have a server instance which they can execute API requests against.
Furthermore we have specified the main APIs for data retrieval which can deliver dummy data for now.

## Problems Encountered

### Multi-Language Support Testing

The app includes a feature that chooses a language based on your device’s region. However, this also means that you are not able to view the app in a different language upon startup unless you remove this feature. This will be added to the backlog of issues for Sprint 2.

### Communication

The communication between backend team members did not work out as expected. Two members of the backend team did not actively participate at meetings often enough to be able to contribute to this sprint in any substantial manner. Also, they failed at informing themselves by not reading our documentation and not asking questions where necessary. This resulted in one team member nearly never participating in any way and the other team member developing some code that behaves clearly not as discussed in one of our meetings and documented in the GitHub wiki.

## Projected Progress

### Mobile App

Our work on the mobile app during Sprint 1 had to shift directions to make up for a team member being sick but we are prepared to work on the main objective for Sprint 2, getting data from the backend. While the backend team prepares dummy data, we will be able to finish the remaining screen layouts as well as polish the map and internationalization features.

### Backend

While the markup of the API specification and the writing of some dummy data, we noticed that the API client will need some way to filter the data each API method returns. We’ll need to discuss if we add support for the “OData” query language to some API methods to give the API consumer more control over which data will be returned. The goal for the next sprint will be to retrieve nesting box and inspection data from the database. 

## Update of Burndown Chart

### Summary

Included below is our burndown chart. We thought the deadline for Sprint 1 was one week later so we did not begin focused development until the second week of the sprint. However, the first week was spent on research and learning the foundations of the languages and tools that we would use. 

During the sprint, we added and completed two new issues for basic camera and multi-language support which were three story points in total. Due to one of our teammates being out with a sickness, one issue was partially finished and will be added to Sprint 2.

![Burndown Chart Sprint 1](https://user-images.githubusercontent.com/37269917/65842430-76d64a00-e2f9-11e9-9851-8def937a6402.PNG)

## Changes To The Burndown Chart
### Issues Moved for Sprint 2
App Issue #7 New-Box Dialogues Layout

### Issues Created for Sprint 2
App Issue #36 Multi-language support for all screens

## Conclusion

Our successes with developing the front end were possible with how simple implementing the BLoC design pattern was. The front end team was able to explore different issues such as camera integration and multi-language support.  

For the backend to continue smoothly and for the workload to be fairly distributed, communication must improve. The backend team also needs to work around the recent release of ASP.Net core 3.0.. Getting familiar with these new features by reading some blog posts and documentation pages which can help with the quality and stability of our product. 

Our primary goal for Sprint 2 is to get dummy data from the backend to the mobile app while polishing the appearance of our app screens. 
