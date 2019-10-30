Prepared by: Simon O., Simon S., Marcus W., Randy N.

## Introduction

This sprint introduced a change in team composition. Randy N. (GVSU) switched to the backend team to assist Marcus W. (HsH) as the project team is now four members. Simon O. (HsH) and Simon S. (HsH) remained on the frontend team. We decided that having dedicated roles would be more productive for team members than having to work in both frontend and backend at once.

This report documents our intended goals and what we actually accomplished. Also included are reflections on our progress and problems we encountered.

## Intended Progress
### Mobile App
The main focus of this sprint was to be able to send (test-) data to the backend and to finalize displaying data from the backend. This includes restructuring the screens that display data and also introducing a new screen that lists all inspections that refer to a specific nesting box.
Besides that, issues for improvements in the documentation, an automated deployment of the app to the playstore, markers on the map and more unit tests had been created for the sprint.

### Backend

Two of the highest priority implementations for the backend during this sprint were, adding management operations to CRUD base and an API method for retrieving the inspections for a given nesting box. Other issues included improving our test coverage through a combination of unit tests and integration tests and adding management APIs for nesting boxes and inspections. These management APIs will be implemented after the CRUD operations. Lastly, the lowest priority goal for this sprint was to start building a tool for importing existing data into the database. 

## Progress Reflection
### Mobile App

We improved usability a lot by improving the design and implementing comfort features. The box-list now shows time since last inspection for every box by changing the color of the list element. The back-button now works as expected throughout the app without further modifications needed if there are new screens coming. The design over all got a lot of polish on most screens. The box-list and the new inspection-list screen can now be sorted by name and date, ascending and descending, with an easy way of adding more sorting options in the future. The map-screen can now show boxes in their correct location. Under the hood the pagecontrol system got a refactoring which made it easier to use.
The documentation improved, but work has to be done there in the next sprints. The intended progress on expanding unit tests was not achieved and will done in sprint 4.
Due to time-management problems we did not get data sent to the backend this sprint and will prioritize this in sprint 4.


### Backend
The major tasks for this sprint are finished, we have added many integration tests to ensure high code quality and security and have enhanced the service layer to support data insertion and management. The only part missing is some API endpoints to enable the frontend app to access these management functionalities.
Since Randy switched to the backend team this sprint, time was needed for setting up the environment and learn ways to contribute to the project. This lost time is one of the explanations for the backend team being behind schedule but it was a necessary change for the future sprints. One way to improve productivity is to assign Randy an enclosed task such as importing existing data, which will help him get familiar with the backend. The data import and test coverage will be moved to sprint 4.

## Problems Encountered
### Auto-generated dart-documentation
We generated a documentation based on code-comments, but the generated files had file-endings that caused issues with git on windows-machines. We decided that we should fix that later due to other issues having a much higher priority for now.
The documentation itself works very good though and comments are shown in-editor without it, so we continue documenting our code and generate and host the documentation later.

### Integration tests didn't run well in Circle CI
After building integration tests to test the security and behaviour of our API endpoints, we ran into issues with running them in our CI. First there were some strange issues with getting Circle CI to run our integration tests and troubleshooting this got very hard because of incomplete logging output. After partially fixing the logging output we discovered that were some synchronization issues with the databases initialization which caused the tests to fail. This is caused by the asynchronous nature of our unit testing framework. We have deactivated the tests execution inside of our CI pipeline for now and will take a second look at it later again.

## Projected Progress

### Mobile App
Sending post requests will be the main focus of sprint 4, including a redesign of screens that are used to edit the data that will be sent.
Besides that, some useful functionalities like showing a box from the list on the map and showing the info screen of a box from the map should be done fairly easy.
Another milestone that we planned for sprint 4 was authentication, which will be implemented before post-requests so that we can build on top of that.
Most likely we will have to move some issues to sprint 5 at the end of sprint 4, because the whole frontend team will be in the USA for a week and that will probably impact the amount of work that can be put into the project.


### Backend
Troubleshooting the Circle CI pipelines cost us a lot of time which we could have spent better into implementing other features. But we still believe that continuous testing is an important thing and we are looking forward to fix this in sprint 4.
The setbacks from this sprint will affect the available time to work on Sprint 4 tasks. In the next sprint, the action items are creating APIs for offline synchronization, importing data from .csv files and providing an upload and storage solution for nesting box/inspection images.


## Update of Burndown Chart
### Frontend
![Sprint 3 Frontend Burndown](https://user-images.githubusercontent.com/37269917/67862269-32a4b800-faf8-11e9-83b6-0a0ba687d5e4.PNG)

### Backend
![Sprint 3 Backend Burndown](https://user-images.githubusercontent.com/37269917/67863248-ece8ef00-faf9-11e9-884b-1e8d84017c08.PNG)


### Summary
We experienced a slower start because of the change in team configurations which affected the backend team the most. The front end team completed tasks consistently. However, the graph for the backend graph is not precise because issues that were completed this sprint were closed late while we had moved on to other issues. Sprint 4 will see an improvement because we will have gotten past the initial set up for our team change. 


## Changes To The Burndown Chart
### Issues Moved for Sprint 4
#### Frontend
- #10 Sending data to the backend Contains: #84 Implement services and wrappers for POST requests
- #85 Automatically generate the contents in dropdown-boxes
- #83 Automate Deployment to the Playstore
- #111 Localization of popup when sorting (box-) list(s)

#### Backend
- #3 Data Import
- #14 Inspection Management APIs
- #15 Nesting Box Management APIs

### Issues Created for Sprint 4
#### Frontend
- #121 Show a box from the list on the map
- #122 Show the info to a box form the map
- #123 Restructure the map-system
- #124 Object to json serialization
- #125 Finalize screens that only display data (Epic)
- #130 Rework and finalize screens that have data input (Epic)
- #133 Clarify the new box workflow

#### Backend
- #23 Fix integration testing in CI
- #24 APIs for offline synchronization
- #25 Image upload

### Issues Modified for Sprint 4
#### Frontend
- #88 Update the documentation
- #89 More unit-tests
- #11 Offline mode - closed, feature not realistic with 4 developers
- #12 Visualizing data - closed, feature not realistic with 4 developers

## Conclusion
We have made great progress during this sprint and the app fastly gains fuctionallity and usefulness.
Even though we had some difficulties with matching our time estimates on the backend side, we are very statisfied with our overall progress.
