# 1804 TrackForce Release Notes


<!-- TOC -->

- [1804 TrackForce Release Notes](#1804-trackforce-release-notes)
    - [Overview](#overview)
    - [Frontend](#frontend)
            - [Overview](#overview-1)
            - [UI Rework](#ui-rework)
            - [Performance Enhancements](#performance-enhancements)
            - [Recommended Future Work](#recommended-future-work)
    - [Backend](#backend)
    - [Testing](#testing)
    - [Pipeline](#pipeline)
            - [Automated Docs](#automated-docs)
            - [Recommended Future Work](#recommended-future-work-1)

<!-- /TOC -->


## Overview
This sprint focused on performance and usability enhancements to the current feature set. Specifically the resource response time on the backend and the speed of response on the frontend.

The testing the coverage on the backend was increased while also removing the false positive tests that have been added over time. The frontend testing coverage was reduced due to a combination of redesigning the functionality and UI along with the removal of false positive tests.

- Bug fixes for all backlog bugs
- Added messages into forms for feedback on fail submitting
- Began moving to a pagination data fetching model 
	- This has been completed in the associate list but needs to be implemented in other areas
- The L2 cache was implemented / fixed
- Improved rigor of tests and removed false positive tests
- Repaired Cucumber tests to enable them to run in 10 minutes (previously took 3 hours) 
- Major UI overhaul, migrated to Bootstrap 4 and revamped all of the UI on Admin pages

## Frontend

#### Overview
The frontend UI was redesigned and performance enhancements have begun to be integrated. The use of services are not properly implemented and were causing duplication of data as well as many round trips to the server reducing performance.


#### UI Rework
The frontend was upgraded to Bootstrap 4 and then used to revamp the current UI. This affected all user types however the sprint focused on Admin, Staging Manager, and Delivery/Sales functionality. Other user roles should be more thoroughly tested and improved.

#### Performance Enhancements
The main issue on the frontend for performance was resolved in this sprint. The changes to the backend (making it respond to requests faster) improved the speed of navigation. 

Switching to using Subjects for multi-cast instead of returning an Observable will allow the application to have a pseudo global store. We were advised against the use of ngrx therefore this was the best implementation that would reduce the number of round trips to the server.  

The associate service acted as our proof of concept. Previously all data was being fetched at once essentially grabbing the entire database to the frontend. The change to the associate service introduced pagination which is now functioning on the associate list page. This change should be spread to the other services that interact with large sets of data (client service would be the next large one).


#### Recommended Future Work
There are three tasks that are recommended to work on.

1. The app uses a single module and contains no code splitting. This causing many side effects and performance hindrances. ([Link to Issue](https://github.com/revaturelabs/trackforce/issues/795))

2. The services and data flow need to be refined. Many components of the application are not doing null checking for async resources so the changes to the services had to also still function with the existing code, this is why behavior subjects are heavily used so that the observable has a default starting value.

3. The UI changes have not made it to the pages involved in the interview workflow. The tracking of interviews is the feature that needs the most work.

## Backend

## Testing

## Pipeline
A few broken parts of the pipeline were repaired (details below). In our work with the pipeline the documentation provided by 1804 was the most accurate and useful.

The frontend and testing machines are in a good state and functional but the backend machine needs work ([See below](##recommended-future-work-1)). 

#### Automated Docs
The compodoc functionality was broken due to an out-of-date version of compodoc. The project was moved to a different repo. This dependancy was updated and the generated docs are being published in the same location as before.

#### Recommended Future Work
The pipeline is functioning however you will experience problems with the backend server when a build is finished. Once the backend has built it will not be able to initialize Hibernate. This is due to limited space on the machine. This one needs to be thoroughly cleaned out as the disk is constantly at 100% capacity. This is affecting runnign the backend and SonarQube.

