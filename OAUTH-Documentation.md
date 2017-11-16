## Description
Steps involved in using OAuth 2 to query salesforce DB for real time dynamic data. 
Intention is to be able to query salesforce for information to be reflected in graphs / charts in application. Steps to connect via postman below.

## Step by Step Guide
**Step 1]** Requesting Authorization Token From Sales Force

firstUrl = "https://test.salesforce.com/services/oauth2/authorize?response_type=code&client_id=3MVG967gVD5fuTmJc5eu2QWGPq0v7PYfge_Zf21NYxpnvqmweqaRF5N5Y9fMbi0sElVMZAVM_AEZnjR5vXH_P&redirect_uri=http%3A%2F%2Flocalhost%3A80%2Flogin";

Enter the URL above to be taken to the salesforce login portal, enter valid credentials below

	Username: "yuvi@revature.com.uat"

	Password: ************

This will bring you to an Error page with a different url, as seen below
![](https://github.com/revaturelabs/trackforce/blob/master/images/Database/errorPage1.png)

You will need everything past “code=” from this URL that is sent back, this is your ‘code’ for the next step

**Replace %3D%3D with ==**

 **EXAMPLE]**  
aPrxsrjWS1GI_liBxxKVnsnUedQojQRaUCM06nsnzJaPXqUQE9SMl7mRcq.FnCgXPBVbtjJRPg%3D%3d

becomes:

aPrxsrjWS1GI_liBxxKVnsnUedQojQRaUCM06nsnzJaPXqUQE9SMl7mRcq.FnCgXPBVbtjJRPg==

**Step 2]** Request Access Token from: https://test.salesforce.com/services/oauth2/token

Use Postman to send a POST request to the url above. When done correctly you will receive a set of tokens and access codes in the response.
Be sure to mark for form-urlencoded
![](https://github.com/revaturelabs/trackforce/blob/master/images/Database/tokenAccess2.png)

These 5 parameters must be included for a proper response

      grant_type            authorization_code

      redirect_uri		http://localhost:80/login

      client_id		3MVG967gVD5fuTmJc5eu2QWGPq0v7PYfge_Zf21NYxpnvqmweqaRF5N5Y9fMbi0sElVMZAVM_AEZnjR5vXH_P

      client_secret		213778165460952893

      code		        <code from url>

![](https://github.com/revaturelabs/trackforce/blob/master/images/Database/AccessToken3.png)
From this response, copy and paste the access token as this is needed to perform the actual queries to salesforce


**Step 3]** Send GET request with query to SalesForce
https://revature--UAT.cs64.my.salesforce.com/services/data/v41.0/query?q=SELECT+Name,Batch_Start_Date__c,Batch_End_Date__c,Mapped_To_Account__r.Name,(SELECT+Id,Name,Candidate_Marketing_Status__c+FROM+Contacts__r)+FROM+Training__c+WHERE+Batch_Start_Date__c>2017-01-01

https://revature--UAT.cs64.my.salesforce.com/services/data/v41.0/query?q=SELECT+Id,Name,Candidate_Marketing_Status__c,(SELECT+Id,rnm__Account_X__r.Name,Client_Name__c,rnm__Start_Date__c,rnm__Type_Of_Interview__c,rnm__Overall_Feedback__c+FROM+rnm__Interviews1__r),(SELECT+Id,rnm__Employer__r.Name,rnm__Client_Name__c,rnm__Start_Date__c,rnm__End_Date__c+FROM+rnm__Placements3__r)+FROM+Contact+WHERE+Id='<user_id_here>'

These two queries will get all the information needed for TrackForce application.
Use these for the URL and send a GET request to receive information as a JSON
![](https://github.com/revaturelabs/trackforce/blob/master/images/Database/getRequest4.png)

Authorization: Bearer <access_code>
In the header we notice the Authorication key with the ‘Bearer \<code>’ value. This is where the access token comes from in the previous post response. After this is done, you should witness data in the response

![](https://github.com/revaturelabs/trackforce/blob/master/images/Database/response5.png)

