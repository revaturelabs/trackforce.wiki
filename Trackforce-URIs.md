

# /Trackforce/users

**Class: UserResource**

_GET_
* PathParam: N/A
* QueryParams: int roleId
* Returns: List<UserJSON>
* Accessible By: Admin
* Description: Get all Users

_POST_
* PathParam: N/A
* QueryParams: N/A
* Body: N/A
* Returns: 201 for success || 500 for fail
* Accessible By: Admin
* Description: Create a new user

### /login
POST
* PathParam: N/A
* QueryParams: N/A
* Body: LoginJSON login
* Returns: UserJSON
* Accessible By: All
* Description: Checks the given credentals and returns the appropriate user if they are good

### /{username}

_GET_
* PathParam: int userId
* QueryParams: N/A
* Returns: UserJSON
* Accessible By: Admin
* Description: Get the user with the specified ID


# /Trackforce/clients

**Class: ClientResource**

_GET_
* PathParam: N/A
* QueryParams: N/A
* Returns: Set<ClientInfo>
* Accessible By: Admin, VP, Manager
* Description: Get a set of all clients

### /{id}
_GET_
* PathParam: int id
* QueryParams: N/A
* Returns: ClientInfo
* Accessible By: Admin, VP, Manager
* Description: Get the Client with the specified ID

# /Trackforce/batchs

**Class: BatchResource**

_GET_
* PathParam: N/A
* QueryParams: Long startDate, Long endDate
* Returns: Set<BatchInfo>
* Accessible By: Admin, VP, Manager
* Description: Get a set of all Batches

### /{id}
_GET_
* PathParam: int batchId
* QueryParams: N/A
* Returns: ClientInfo
* Accessible By: Admin, VP, Manager
* Description: Get the Batch with the specified ID
 
# /Trackforce/associates

**Class: AssociateResource**

_GET_
* PathParam: N/A
* QueryParams: batchId
* Returns: Set<AssociateInfo>
* Accessible By: Admin, VP, Manager
* Description: Get a set of all Associates

_PUT_
* PathParam: N/A
* QueryParams: N/A
* Body: int[] ids, int statusId, int clientId
* Returns: 200 if success || 500 if fail
* Accessible By: Admin, VP, Manager
* Description: update one or more associates to the given status and client

### /{id}
_GET_
* PathParam: int id
* QueryParams: N/A
* Returns: AssoicateInfo
* Accessible By: Admin, VP, Manager
* Description: Get the Associate with the specified ID

### /mapped/{statusId}
_GET_
* PathParam: int statusId
* QueryParams: N/A
* Returns: Collection<ClientMappedJSON>
* Accessible By: Admin, VP, Manager
* Description: Get statistics on mapped associates

### /umapped/{statusId}
_GET_
* PathParam: int statusId
* QueryParams: N/A
* Returns: Collection<CurriculumJSON>
* Accessible By: Admin, VP, Manager
* Description: Get statistic on Unmapped associates
 
# /Trackforce/skillset

**Class: CurriculumResource**

_GET_
* PathParam: N/A
* QueryParams: N/A
* Returns: Set<CurriculaInfo>
* Accessible By: Admin, VP, Manager
* Description: Get a set of all Curricula

# /Trackforce/technologies

**Class: TechResource**

_GET_
* PathParam: N/A
* QueryParams: N/A
* Returns: Set<TechInfo>
* Accessible By: Admin, VP, Manager
* Description: Get a set of all Technologies