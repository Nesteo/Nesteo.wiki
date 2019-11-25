Prepared by: Simon O., Simon S., Marcus W., Randy N.

## Introduction
This report documents our intended goals and what we actually accomplished. Also included are reflections on our progress and problems we encountered.
## Intended Progress
### Mobile App
Simon O: This sprint i intended to polish the workflow for new nesting boxes and implement everything that is needed to add inspections to nesting boxes. I wanted to add support for POST-requests to the inspection API connection and also to the wrapper class.
Another thing I wanted to do was the “view a box on the map” and “show info of a box on the map” functionality from last sprint.

Simon S: I wanted to finish all the screens in terms of making sure every datapoint we want to display from the nesting boxes and inspections is there, all static Strings are localized and the data like enums from the database is correctly mapped to localized strings so that we no longer show those (enums) directly in the app. Also on the pages used to create new boxes / inspection all the fields have to be there and inputs like dropdown boxes and sliders are localized together with all static strings.

### Backend
Marcus W: I intended to build a management website that’s directly hosted by the server and provides some management functionalities to all authenticated users. There will be a table with details about all registered users as well as actions for managing these, creating new ones, changing passwords and more. This will also be a good place to add download-buttons for the CSV export feature.

Randy N: In the data import, I wanted to add the ability for the user to input a filename and filetype. Also the import should log any exceptions and only save any changes to the database if there were no exceptions in the file. Another task for this sprint was to implement nesting box and inspection export functions so that users can use the management interface to create csv files.  User Inputs Filename and Type
All or Nothing ImportUser InUser Inputs Filename and Type
All or Nothing Importputs Filename and Type
## Progress Reflection
### Mobile App
Simon O: I successfully added support for new inspections and finished up the nesting box workflow. Due to being sick for a week, my progress was pushed towards the end of the sprint, but the prioritized issues have been completed.
The things I wanted to get done from last sprint had to be moved to sprint 6 though, but we agreed that those fit well to the “polishing”-phase.

Simon S: Everything worked out, the pages are finished as planned. I started to collect bugs, typos and other small things that will be fixed in the last sprint.
### Backend
Marcus W: Due to the bad data quality and the fact that the data to import is all in german I had to assist Randy with the import task and helped him with improving the conversion logic. Also I worked on multiple code improvements for the import tool.
Additionally, I started working on the management interface but do still need to consider how to engineer the loading, packing, compiling and delivering of the web frontend dependencies. I’m thinking about using a combination of gulp and npm for this task.
Because I invested more time than expected into the import task, I did not manage to finish the management interface as intended.

Randy N: I completed the user inputs and exception checking in the data import before changing ownership with Marcus and. I completed the data export, which was faster than working on the import because the mapping was mostly automatic and only clean data is stored. 


## Problems Encountered
### Poor Data Quality of Imports
Since the .csv files had inconsistent data within fields, there was a lot of exception handling. Marcus developed several heuristics to convert some information to be usable, but this took time away from other tasks.
## Projected Progress

### Mobile App

Simon O: In sprint 6, polishing and some refactoring will be the main focus. The only new features that I want to add are the ones I moved over from last sprint.
I will try to help Simon S. with some UI-polishing as well to get the app ready for the final presentation.

Simon S:. For the last sprint there is now time to polish the design a bit further also bug fixing if something comes up. Maybe for some strings we will choose different translations.

### Backend

Marcus W.: In sprint 6 I will work on finishing the management interface as well as implementing a few minor improvements here and there. Also, I'll take a deeper look into the mobile app and do some extended testing to discover eventual bugs and make sure the input forms reflect all possible use cases. I’ll create issues where needed that should be fixable as part of the sprint 6 polishing work.

Randy N: I will be making any enhancements necessary for the data export feature. For this coming sprint, I will be testing the iOS version of the app as I am the only one with a Mac that has an iPhone emulator.
## Update of Burndown Chart
### Frontend
![Sprint 5 Front End](https://user-images.githubusercontent.com/37269917/69540942-f37e5100-0f55-11ea-8264-ac83408e8cce.PNG)

### Backend
![Sprint 5 BackEnd](https://user-images.githubusercontent.com/37269917/69540941-f37e5100-0f55-11ea-873d-c1d7e6a75ead.PNG)

### Summary
#### Frontend
Finalizing of the different screens was a task that required work everywhere in the UI-code, so the issues were closed collectively near the end of sprint 5.
The inspection API code was also finished around that time, due to a team member being sick.
In general progress was as planned.

#### Backend
The razor pages for the management interface were delayed because dealing with the data import took longer than expected. The data export is completed and is in the review stage, it will be closed during Sprint 6.


## Changes To The Burndown Chart
### Issues Moved for Sprint 6
#### Frontend
#121 - Show box on map
#122 - Show box from map on list

#### Backend
#33 Razor pages website for user management and other management tasks
#34 Data Export


### Issues Created for Sprint 6
#### Frontend
#156 Adjust GPS button position
#157 missing translation on inspection info "last inspection"

#### Backend
#35 Store region city name separately

### Issues Modified for Sprint 6

#### Backend
#33 Razor pages website for user management and other management tasks
## Conclusion
This sprint saw most of the remaining implementations for this project. The next sprint will primarily be enhancements and fixes. 
