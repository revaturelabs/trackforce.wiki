# A Comprehensive List of Every TrackForce URI
### /Trackforce/_{example}_
**methodName**

_HTTPVERB_
* Path: _suburl to resource_
* HeaderParam: 
* PathParam:
* QueryParam:
* MatrixParam:
* Returns:
* Accessible By: 
* Description

# AssociateResource

### /Trackforce/associates


**getAllAssociates** 

_GET_
* Path: /allAssociates
* HeaderParam:  String token
* Returns: List<TfAssociate>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: Get a list of all associates

**countAssociates**

_GET_
* Path : /countAssociates
* HeaderParam: String token
* Returns: int[]
* Accessible By: Admin
* Description: calculates the amount of associates in certain categories and returns a list of numbers

**getAssociateByUserId** 

_GET_
* Path: /{id}
* HeaderParam:  String token
* PathParam: int id
* Returns: TfAssociate
* Accessible By: All
* Description: Gets the associate assocaited with a user 

**getAssociate**

_GET_
* Path: associates/{id}
* HeaderParam:  String token
* PathParam: int id
* Returns: TfAssociate
* Accessible By: All
* Description: same as getAssociateByUserId

**updateAssociates** 

_PUT_
* Path: _none_
* HeaderParam:  String token
* PathParam: List<Integer> ids
* QueryParam: Integer marketingStatusId, Integer clientId, Integer isApproved
* Returns: Success or Fail
* Accessible By: All
* Description: Updates many associates

**updateAssociate** 

_PUT_
* Path: /{associateId}
* HeaderParam:  String token
* PathParam: Integer id, Integer marketingStatusId, Integer clientId, Integer isApproved
* Returns: Success or Fail
* Accessible By: Associate
* Description: Update an associate

**getMappedInfo** 

_GET_
* Path: mapped/{statusId}
* PathParam: int statusId
* Returns: List<GraphedCriteriaResult>
* Accessible By: All
* Description: Gets how many associates are mapped to each client


**getUndeployed** 

_GET_
* Path: undeployed/{mappedOrUnmapped}
* PathParam: String which
* Returns: List<GraphedCriteriaResult>
* Accessible By: All
* Description: Gets how many associates are mapped to each client


**approveAssociate** 

_PUT_
* Path: {assocId}/approve
* PathParam:  int associateId
* Returns: Success or Fail
* Accessible By: Trainer, Admin
* Description: approves an associate

**getAssociatePage** 

_GET_
* Path: /page
* QueryParam: Integer startIndex, Integer numResults, Integer mStatusId, Integer clientId, String sortText
* HeaderParam: String token
* Returns: List<TfAssociate>
* Accessible By: Trainer, Admin
* Description: Get a single page of associates filtered by criteria required for the "Associates" page on the front-end. The results can possibly be filtered by marketing status and/or clientId


# BatchResource

### /Trackforce/batches 


**getAllBatches** 

_GET_
* Path: _(none)_
* HeaderParm: String token
* QueryParams: Long startDate, Long endDate
* Returns: List<TfBatch>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: Get a set of all Batches


**getBatchAssociates** 

_GET_
* Path: {id}/associates
* PathParam: Integer id
* HeaderParm: String token
* Returns: List<TfAssociate>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: Get a list of all associates related to a particular batch given the batch id

**getBatchDetails**

_GET_
* Path: /details
* HeaderParam: String token,
* QueryParam: Long startDate, Long endDate, String courseName
* Returns: JSONObject batchDetails
* Accessible By: All
* Description: Returns a list of batches related to a selected curriculum/technology on the Predictions page. This is used for the Batch Details page.

**getBatchCounts**

_GET_
* Path: /countby
* HeaderParam: String token
* QueryParam: Long startDate, Long endDate, String courseName
* Returns: JSONObject batchDetails
* Accessible By: Admin, Trainer, Sales, Staging
* Description: Super similar to the previous method, except that this
one only returns the aggregate count of all associates in a particular curriculum selected from the Predictions Page.

**getBatchWithinDates**

_GET_
* Path: /withindates
* HeaderParam: String token
* QueryParam: Long startDate, Long endDate
* Returns: List<TfBatch>
* Accessible By: Admin, Trainer, Sales, Staging
* Description: gets all batches within a certain date range, used in batch-details

**getBatchInfo**

_GET_
* Path: /batch/{id}
* HeaderParam: String token
* PathParam: Integer id
* Returns: TfBatch
* Accessible By: All
* Description: Gets a batch with the given id

# ClientResource

### /Trackforce/clients

**getAllClients** 

_GET_
* Path: _(none)_
* HeaderParam:  String token
* Returns: List<TfClient>
* Accessible By: All
* Description: Get a set of all clients

**getMappedAssociatesByClientId** 

_GET_
* Path: /associates/get/{client_id}
* PathParam:  Integer clientId
* Returns: Long[]
* Accessible By: All
* Description: Gets mapped associates by client id

**getMappedClients** 

_GET_
* Path: /mapped/get
* Returns: List<TfClient>
* Accessible By: All
* Description: Gets all mapped Clients

**getFirstFiftyClients** 

_GET_
* Path: /50
* Returns: List<TfClient>
* Accessible By: All
* Description: Get the first 50 clients

# CurriculumResource 

### /Trackforce/skillset


**getAllCurriculums** 

_GET_
* Path: _(none)_
* HeaderParam: String token
* Returns: List<TfCurriculum>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: Get a list of all Curriculum


**getUnmappedInfo** 

_GET_ 
* Path: /unmapped/{statusId}
* HeaderParam: String token
* PathParam: int statusId
* Returns: List<TfCurriculum>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: Generates statistics for the expanded view of the home page unmapped chart



# InterviewResource

### /Trackforce/interviews


**getAllInterviews** 

_GET_ 
* Path: _(none)_
* HeaderParam: String token
* QueryParam: String sort
* Returns: List<TfInterview>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: Get a list of all interviews


**createInterview** 

_POST_ 
* Path: /{associateid}
* HeaderParm: String token, TfInterview interview
* PathParam: int associateid
* Returns: Success or Fail
* Accessible By: Associate
* Description: Creates an interview


**getAllInterviews** 

_GET_ 
* Path: /{associateid}
* HeaderParm: String token
* PathParam: Integer associateid
* Returns: List<TfInterview>
* Accessible By: Admin, Sales Delivery, Staging Manager, Associate
* Description: Get a list of all interviews associated to an associate

**getInterviewById** 

_GET_ 
* Path: /getInterviewById/{associateid}
* HeaderParm: String token
* PathParam: Integer associateid
* Returns: TfInterview
* Accessible By: Admin, Sales Delivery, Staging Manager, Associate
* Description: Get an interview associated to an associate


**updateInterview** 

_PUT_ 
* Path: /{interviewid}
* HeaderParm: String token, TfInterview interview
* PathParam: int interviewId
* Returns: Success or Fail 
* Accessible By: Admin, Sales Delivery, Staging Manager, Associate
* Description: Updates an interview 

# TrainerResource 

### /Trackforce/trainers


**getBatchFromTrainer** 

_POST_ 
* Path: /{id}/batch
* HeaderParam: String token
* PathParam: int id
* Returns: List<TfBatch>
* Accessible By: Admin, Trainer, Sales, Staging
* Description: Gets all batches associated to a particular trainer

**getBatchFromCotrainer** 

_POST_ 
* Path: /{id}/cotrainerbatch
* HeaderParam: String token
* PathParam: Integer id
* Returns: List<TfBatch>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: Displays the batches that the trainer is cotrainer on

**getTrainer**

_HTTPVERB_
* Path: _suburl to resource_
* HeaderParam: 
* PathParam:
* QueryParam:
* MatrixParam:
* Returns:
* Accessible By: 
* Description

**getAllTrainers**

_HTTPVERB_
* Path: _suburl to resource_
* HeaderParam: 
* PathParam:
* QueryParam:
* MatrixParam:
* Returns:
* Accessible By: 
* Description

**updateTrainer**

_HTTPVERB_
* Path: _suburl to resource_
* HeaderParam: 
* PathParam:
* QueryParam:
* MatrixParam:
* Returns:
* Accessible By: 
* Description



# UserResource

### /Trackforce/users


**createUser**

_POST_
* Path: /newUser
* Body: TfUser newUser
* Returns: Success or Fail
* Accessible By: Admin,Trainer, Sales
* Description: Creation of a new user 

**createNewAssociate**

_POST_
* Path: /newAssociate
* Body: TfAssociate newAssociate
* Returns: Success or Fail
* Accessible By: All
* Description: Creates a new associate (not approved, so cannot login) 


**createTrainer**

_POST_
* Path: /newUser
* Body: TfTrainer newTrainer
* Returns: Success or Fail
* Accessible By: All
* Description: Creates a new trainer


**submitCredentials**

_POST_
* Path: /login
* Body: TfUser loginUser
* Returns: TfUser user (found on database); Success or Fail
* Accessible By: All
* Description: Checks the provided username and password on the database, returns the user object if verified 

**checkCredentials**

_HTTPVERB_
* Path: _suburl to resource_
* HeaderParam: 
* PathParam:
* QueryParam:
* MatrixParam:
* Returns:
* Accessible By: 
* Description

**sessionInitialization**

_HTTPVERB_
* Path: _suburl to resource_
* HeaderParam: 
* PathParam:
* QueryParam:
* MatrixParam:
* Returns:
* Accessible By: 
* Description

**returnRole**

_HTTPVERB_
* Path: _suburl to resource_
* HeaderParam: 
* PathParam:
* QueryParam:
* MatrixParam:
* Returns:
* Accessible By: 
* Description