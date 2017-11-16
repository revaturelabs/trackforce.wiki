### Final ERD

![](https://github.com/revaturelabs/trackforce/blob/master/images/Database/FinalERD.png)

Sequences are avoided because of requirements specifying a need to ‘refresh’ the tables from application buttons. Using sequences resulted in conflicting primary / foreign keys since continual delete / repopulate would result in miss matching relationships between table ID’s. Although it was not implemented, to use dynamic data (sales force) that utilizes sequences, drop and recreate sequences on each script call, and ensure data is always provided in the same order.


***

* Drop order for smooth operation

***

**Refer to DropOrder.sql**

***

* placement and interview tables are not referenced in any other table, these start the chain
* associate becomes free after interview and placement, and thus it should be next
* after batch is dropped next, all other look-up tables become un referenced
* role and user are for login, and thus should be left alone


***  



---
### **Tables**
**Refer To TrackForceStructure.sql**
***
**Batch table:** 
***
* contains primary key ID
* batch name provided in a ‘YYMM MMMDD curriculum’ format 
* Start / End date Time stamps
* Foreign keys:
* curriculum of batch
* location of batch training
* Batch location Table:
* Primary key ID
* Name related the location in which a batch is being trained
***
**Associate Table:**
* contains primary key ID
* Associate name split into first and last name
* Foreign keys:
* client / end client ID for respective mapping
* marketing status look up able, indicating current state of associate 
* batch indicating which batch the associate belongs to
***
**Placement Table:**
* contains primary key ID
* Start and End timestamps associate with anticipated project duration / time at end client location
* Foreign keys:
* Id of client associate with revature account
* Id of end client in which project is being done for 
* Associate ID indicating specific associate for the placement

***
**Interview Table:**

* contains primary key ID
* Timestamp for official time of interview
* Feedback column for interview comments and feedback
* Foreign keys:
* Id of client associate with revature account
* Id of end client in which project is being done for 
* Interview type id indicating whether the inverview is phone, skype, in house, ect..
* Associate ID indicating specific associate for the interview
***
**Marketing Status Table:**
* Primary key ID
* Name related to associate status
##
* MAPPED: TRAINING indicates all associated from the moment they start training
* MAPPED: RESERVED indicates all associates that have been promoted and are in staging, before interviews
* MAPPED: SELECTED indicates associated that have had an interview and received feedback for selection
* MAPPED: CONFIRMED indicates associates which have documentation paperwork for starting at client location
* MAPPED: DEPLOYED indicates associates that are currently at the client location
* UNMAPPED: TRAINING –Associates that are training and not mapped
* UNMAPPED: OPEN indicates associates who have gone through interview process and were not selected by client and are in 
* staging, or associates that have returned from previous projects and are free to interview with any client
* UNMAPPED: SELECTED indicates an unmapped associate who has been selected after an interview
* UNMAPPED: CONFIRMED indicates an unmapped associate who has been interviewed and provided paperwork for a start date
* UNMAPPED: DEPLOYED indicates an unmapped associate who is currently working at a client location
* DIRECT PLACEMENT: represents associates that have been hired directly by client
* TERMINATED: associate is no longer with the company for whatever reason
***
**Client Table:**

* Primary key ID
* Name related to client of revature in which an account with revature is held
***
**End Client Table:**
* Primary key ID
* Name related to end client of an account holder, typically represents the client location an associate is being sent to. * Can be the same as account holder.
* Interview Type Table:
* Primary key ID
* Name related to the circumstance of interview, being phone, skype, inhouse, ect..
***
**Curriculum Table:**
* Primary key ID
* Name referring to specification of a batch
***
**User Table:**
* user ID primary key
* user name for login
* hashed password for login
* role number indicating permissions within website
***
**Role Table:**
* user role ID primary key
* user role name for permissions within the website
***
**CONSTRAINTS**

* Series of alter table statements providing foreign key relationships between tables
***
--
### Stored Procedures

**Refer To Procedures.sql**
***
**PROCEDURE GET_ALLCLIENTS_STATUS_COUNT**
* Procedure to return status counts for all existing clients
***
**GET_CLIENT_STATUS_COUNT** 
* procedure selecting status counts for specific clients
***
**batch_by_date_range_PROC** 
* Procedure to take in date strings s MM-YYYY-DD and return batch info that exist or have existed in that
* time range in a cursor
***
**batch_by_name** 
* procedure to return batch info based off of specific name
***
**truncateAllDevTeam**
* procedure to delete all info from tables under dev role, to be accessed via button in application
***
**truncateAll**
* procedure for admin purpose testing to delete all info in tables
***
**populateAllTables_PROC**
* procedure to run population script via button press in app; contains all dummy data insertions.
**Refer to MadeUpData.sql**
***
**populateAllTablesSF_PROC**
* Procedure to run population script via button click in app, contains static data from sales force provided in excel * spread sheet: **Refer to combination.excel**, **LookupData.excel**, and **StaticSalesForceData.sql** 

