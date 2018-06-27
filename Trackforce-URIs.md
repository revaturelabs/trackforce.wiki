# /Trackforce/associates

### AssociateResource


** getAllAssociates ** 

_GET_
* Path: /allAssociates
* HeaderParam:  String token
* Returns: List<TfAssociate>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: Get a list of all associates


** getAssociateByUserId ** 

_GET_
* Path: /{id}
* HeaderParam:  String token
* PathParam: int id
* Returns: TfAssociate
* Accessible By: All
* Description: Gets the associate assocaited with a user 


** updateAssociate ** 

_PUT_
* Path: /{associateId}
* HeaderParam:  String token
* PathParam: Integer id
* Returns: Success or Fail
* Accessible By: Associate
* Description: Update an associate


** updateAssociates ** 

_PUT_
* Path: 
* HeaderParam:  String token
* PathParam: List<Integer> ids
* QueryParam: Integer marketingStatusId, Integer clientId, Integer isApproved
* Returns: Success or Fail
* Accessible By: All
* Description: Updates many associates


** getMappedInfo ** 

_GET_
* Path: mapped/{statusId}
* PathParam: int statusId
* Returns: 
* Accessible By: All
* Description: 


** getUndeployed ** 

_GET_
* Path: undeployed/{mappedOrUnmapped}
* PathParam: String which
* Returns: 
* Accessible By: All
* Description: 


** approveAssociate ** 

_PUT_
* Path: {assocId}/approve
* PathParam:  int associateId
* Returns: Success or Fail
* Accessible By: All
* Description: 



# /Trackforce/batches

### BatchResource


** getAllBatches ** 

_GET_
* Path:
* HeaderParm: String token
* QueryParams: Long startDate, Long endDate
* Returns: List<TfBatch>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: Get a set of all Batches


** getBatchAssociates** 

_GET_
* Path: {id}/associates
* PathParam: Integer id
* HeaderParm: String token
* Returns: List<TfAssociate>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: Get a list of all associates related to a particular batch given the batch id



# /Trackforce/clients

### ClientResource


** getAllClients ** 

_GET_
* Path: 
* HeaderParam:  String token
* Returns: List<TfClient>
* Accessible By: All
* Description: Get a set of all clients



# /Trackforce/skillset

### CurriculumResource 


** getAllCurriculums** 

_GET_
* Path:
* HeaderParm: String token
* Returns: List<TfCurriculum>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: Get a list of all Curriculum


** getUnmappedInfo ** 

_GET_ 
* Path: /unmapped/{statusId}
* HeaderParm: String token
* PathParam: int statusId
* Returns: List<TfCurriculum>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: 



# /Trackforce/interviews

### InterviewResource


** getAllInterviews ** 

_GET_ 
* Path: 
* HeaderParm: String token
* QueryParam: String sort
* Returns: List<TfInterview>
* Accessible By: Admin, Sales Delivery, Staging Manager, Trainer
* Description: Get a list of all interviews


** createInterview ** 

_POST_ 
* Path: /{associateid}
* HeaderParm: String token, TfInterview interview
* PathParam: int associateid
* Returns: Success or Faile
* Accessible By: Associate
* Description: Creates an interview


** getAllInterviews ** 

_GET_ 
* Path: /{associateid}
* HeaderParm: String token
* PathParam: Integer associateid
* Returns: List<TfInterview> interviews
* Accessible By: Admin, Sales Delivery, Staging Manager, Associat
* Description: Get a list of all interviews associated to an associate


** updateInterview ** 

_PUT_ 
* Path: /{interviewid}
* HeaderParm: String token, TfInterview interview
* PathParam: int interviewId
* Returns: Success or Fail 
* Accessible By: Admin, Sales Delivery, Staging Manager, Associat
* Description: Updates an interview 



# /Trackforce/trainers

### TrainerResource 


** getBatchFromTrainer ** 

_POST_ 
* Path: 
* HeaderParm: String token
* PathParam: int id
* Returns: List<TfBatch>
* Accessible By: 
* Description: Gets all batches associated to a particular trainer





# /Trackforce/users

### UserResource


**createUser**

_POST_
* Path: /newUser
* Body: TfUser newUser
* Returns: Success or Fail
* Accessible By: All 
* Description: Creation of a new user by an admin 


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