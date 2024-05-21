# Test cases - Customer-api-data

Summary of test cases, focusing on endpoints for GET accounts:

Endpoint | Number of test cases | Passed | Failed
:-------- | :--------: | :---------: | :---------:
GET account/v1/accounts | 10 | 6 | 4
GET account/v1/account/{AccountId} | 10 | 8 | 2

More details of test cases with expected scenarios inside the [test plan challenge spreadsheet](https://github.com/RaulTomaz/customer-data-api-automation-challenge/blob/main/test_plan_challenge.xlsx)

# Bugs found - evidences

### ConsentId is not required in endpoint for getting account by ID

**Priority: Highest**

When attempting to execute a request passing down the bearer token containing the client info, the endpoint ``account/v1/account/{AccountId}`` returns the data even if the client is with ``AWAITING_AUTHORISATION`` or ``REJECTED`` statuses.

![image](https://github.com/RaulTomaz/customer-data-api-automation-challenge/assets/31389280/c9a8b9d3-fa40-4bbc-bd55-dd34723f5138)
![image](https://github.com/RaulTomaz/customer-data-api-automation-challenge/assets/31389280/390c9fac-da30-4fa6-aced-26e752890424)
![image](https://github.com/RaulTomaz/customer-data-api-automation-challenge/assets/31389280/49cacd46-2c07-469f-9d96-046cbdddf13b)

### Not sending consent id for accounts list should return Unauthorized

**Priority: Higher/Medium**

When not sending the consent id in the token for the accounts list, the response should be Unauthorized since the issue is with the token, instead of the Forbidden response that could mislead the client that they don't have the necessary permission to access the resource.

![image](https://github.com/RaulTomaz/customer-data-api-automation-challenge/assets/31389280/a285f8f6-49d4-4ea6-84d7-37db0eecaf52)

### Endpoint for getting specific account should return Not Found for invalid acct uuid

**Priority: Medium**

When sending a non uuid as the account id for the endpoint, the response returned is Internal Server Error when it should be Not Found

![image](https://github.com/RaulTomaz/customer-data-api-automation-challenge/assets/31389280/507a3fe7-4798-4ff2-9183-86489e1328ce)

### Endpoint with wrong URI path should return Not Found

**Priority: Medium**

When passing a wrong URI the return should be Not Found, but instead is returning Forbidden.

![image](https://github.com/RaulTomaz/customer-data-api-automation-challenge/assets/31389280/2996ab64-98e6-4a12-8487-e6690790daac)

### Adding invalid token for consents endpoint should result in Unauthorised

**Priority: Low**

When sending an incorrect token to the consenst endpoint (specifically a correct token with a plus one letter in it), the endpoint for POST consents/v1/consents returns Internal Server Error with a technical message

![image](https://github.com/RaulTomaz/customer-data-api-automation-challenge/assets/31389280/2fa329dd-dba0-430a-9b82-7a28d08c572f)

### Account data not having standard language

**Priority: Low**

There are parts of the system in portuguese when it should be in english.

![image](https://github.com/RaulTomaz/customer-data-api-automation-challenge/assets/31389280/e47512b1-67d7-4676-9e3e-adcd9c5ac249)

More details of how to reproduce the issues can be found in the [Bug List tab of the spreadsheet](https://github.com/RaulTomaz/customer-data-api-automation-challenge/blob/main/test_plan_challenge.xlsx)

# OpenApi & readme notes

Can be found inside the [Notes tab for the spreadsheet](https://github.com/RaulTomaz/customer-data-api-automation-challenge/blob/main/test_plan_challenge.xlsx). It is divided as open api observations for the document, and also for the github README of the project.

# Security test plan

It can be found inside the [Security Test Plan tab for the spreadsheet](https://github.com/RaulTomaz/customer-data-api-automation-challenge/blob/main/test_plan_challenge.xlsx). It is divided between authorization and data validation, and it contains some points to serve as mitigation for risk assessment, and some tools that can help achieving this.

More at [Guru99 Security Testing](https://www.guru99.com/what-is-security-testing.html)
