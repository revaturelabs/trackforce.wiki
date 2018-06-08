## The application should be production-ready
  - no bugs
  - every feature functioning properly
  - application should be properly tested. Expect lots of questions on
    - Code Coverage (Percentage of application code that is tested; THANKFULLY SonarQube calculates for us)
      - **TODO**: make SonarQube actually do this.
    - Unit
    - Integration
    - Regression
    - Functional (including API)
  - API involving Jersey, REST Assured
## Associate Role
  - As an associate, the user should be able to register and edit information
    - **TODO**: Associates should be approved by a higher permissions person in order to do anything.
    - **TODO:** Only information that needs to be updated by the associate on their “profile” is the username, password, first, and last name. 
    - **TODO:** Associates can create interviews. They enter the interview date, client, interview type (skype, etc), date it was given to them, if 24 hour notice was given, and the job description was given (can be blank). 
  - As an associate, the user should be able to verify that for each Interview, that a Job Description was provided as well as 24 hour notice was provided
    - **TODO:** On the database side, the 24 hour notice check should be a simple yes/no check (1/0). 
    - **TODO:** Method in the DAO to check if a job description is provided, as well as a “yes” in the 24 hour notice given column. 
  - As an associate, the user should be able to provide personal feedback on how the interview went
    - **TODO: Check current implementation; may already be functional, including the front-end to the back-end.** 
  - As an associate, the user should be able to see all feedback provided by the client (can be hidden or displayed by the staging manager)
    - **TODO**: Check current implementation; may already be functional, including the front-end to the back-end. 
## Trainer / Co-Trainer Role
  - ~~As a trainer, the user should only see information pertaining to the trainer's current batch~~
    - ~~**TODO**~~~~: Understand when the batches swap over.~~
  - As a trainer, the user should see the information of any batch assigned to them, past, present, or future. The view a co-trainer has on an assigned batch will not be different from the trainer. 
    - **TODO**: Potentially, trainers can see *every* batch right now. Check in on this.
  - As a trainer, the user should be able to register and edit information
    - **TODO**: Get clarity about what info needs to be here
## Staging Manager  /        Sale-Delivery 
  - Staging Manager is functionally the same as Sale-Delivery 
  - The user should be able to see data from all batches
  - The user should be able to see which Client associates are mapped to in the Predictions tab
  - The user should be able to add information to a respected associate's Interview page. The user should be able to input the Client's feedback for the Interview and optionally display that Client feedback for the Associate view
    - **TODO**: Have the Client feedback invisible to the the associate by default.
    - ~~**TODO: Get clarity about the creation of an interview object, and whether that feature needs to be implemented. NOTE: Associate’s create the interview**~~ 
  - As a staging manager, the user should be able to generate reports about the associates in staging for
    - Number of interviews per associate
    - Days in staging per associate
    - Job Description (provided or not) as well as feedback
    - How they are engaged while in staging (Working on a project, certification preparation, etc)
## Predictions Tab
  - There currently is functionality for generating predictions for the number of associates available between 2 dates, filtered by technology
  - From the associates predicted, there needs to be functionality to see the breakdown of which Client the associate is mapped to
## Other
  - ~~How should higher permission accounts be created~~ **NOTE**: Admins can create a user with any given role

