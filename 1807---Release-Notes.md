- [1807 TrackForce Release Notes](#1804-trackforce-release-notes)
    - [OVERVIEW](#overview)
    - [FRONTEND](#frontend)
            - [Overview](#overview-1)
            - [UI Rework](#ui-rework)
            - [Performance Enhancements](#performance-enhancements)
            - [Recommended Future Work](#recommended-future-work)
    - [BAKCEND](#backend)
    - [TESTING](#testing)
    - [PIPELINE](#pipeline)
            - [Automated Docs](#automated-docs)
            - [Recommended Future Work](#recommended-future-work-1)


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
A detailed document containing unresolved backend issues can be found [here.](https://drive.google.com/file/d/1Aft8w9ZlktWV0UkYU_mWQKHRRlZXjVDA/view?usp=sharing)

#### JSON Web Tokens
The previous iteration began to implement JWT and we continued where they left off. Not all resources are finished; one in particular has not been updated and should be redesigned. Refer to the unresolved backend issues document for details.

#### L2 Caching
Hibernate L2 caching has been implemented using ehcache. When creating new get/load statements in Hibernate, existing code should be referenced to ensure that results will be cached if appropriate.

#### Jmeter
Our iteration focused heavily on performance, and Jmeter was used to benchmark server-side performance improvements. Future iterations can [follow this guide](https://docs.google.com/document/d/1NV5CAAtLnmCC0FojQAIMUxWHOyNPhkSPMLpdqxq3vQ8/edit?usp=sharing) to include Jmeter in their testing. Our Jmeter tests also checked for proper HTTP response codes as well as other things, so these tests can be used for more than just performance testing.

## Testing

#### Overview
Both frontend and backend were heavily refactored to use more appropriate means of validation. For example, many backend unit tests were incorrectly attempting to test database connections without actually making one. On the other side, the frontend tests were using a lot of asserts on truthy values in Javascript, which doesn't check type equality and as a result was passing many tests not caring about the actual data being tested. Additionally there was a large amount of extra tests added and performance boost to the runtime of the tests.

#### Backend Tests Refactoring
* Deprecated/Removed Mockito unit tests on database connections as Mockito only mocks the database calls and assumes it will work. Instead testing the database calls against test data located in a properties file. Data should be updated as the SQL scripts are changed, specifically the tests assume the Trackforce_DB_full.sql file has been run and that is the current state of the database. This file is located in TrackForce/src/main/resources.
* Added about ~150 more unit tests for the Entity and Dao classes
* Completely refactored Cucumber tests

#### Frontend Tests Refactoring
* Refactored Protractor tests to remove truthy tests
* Added about 40-50 more protractor tests

#### Performance Enhancements
The old runtime for all of the tests exceeded 3 hours, mostly due to the Cucumber tests running very slowly. The Cucumber tests were inherently broken as they got stuck in near endless loops of calling the same tests over and over so we decided to completely rewrite them. 

Also the majority of the TestNG regression tests were using thread.sleep() to wait for components to load which slowed down the whole testing process as almost each test had this line somewhere, so we removed them and are now using 
wait.until() to wait for components to load instead of a static amount of wait time.

Total runtime for tests should be around 10-20 minutes now.

#### Recommended Future Work
* Java backend resources tests needs improvement. Some of them don't pass at all simply due to expecting the wrong output or using correct resource paths.
* Jasmine frontend tests were not touched. A lot seemed to be throwing errors but are never addressed and so the tests pass anyways.
* Improve coverage from these values
- frontend - 54% line coverage
- backend - 63% line coverage

## Pipeline
A few broken parts of the pipeline were repaired (details below). In our work with the pipeline the documentation provided by 1804 was the most accurate and useful.

The frontend and testing machines are in a good state and functional but the backend machine needs work ([See below](##recommended-future-work-1)). 

#### Automated Docs
The compodoc functionality was broken due to an out-of-date version of compodoc. The project was moved to a different repo. This dependancy was updated and the generated docs are being published in the same location as before.

#### Recommended Future Work
The pipeline is functioning however you will experience problems with the backend server when a build is finished. Once the backend has built it will not be able to initialize Hibernate. This is due to limited space on the machine. This one needs to be thoroughly cleaned out as the disk is constantly at 100% capacity. This is affecting runnign the backend and SonarQube.

