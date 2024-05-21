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

### Not sending consent id for accounts list should return Unauthorized

**Priority: Higher/Medium**

# OpenApi & readme notes
# Security test plan
