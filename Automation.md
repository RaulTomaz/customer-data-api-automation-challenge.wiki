# Structure

The project is divided into Three categories: The tests, some support classes down in main folder, and also the orchestration files from Docker.

```
Automation challenge
│   
│
└─── Main
│    └─── Java
│    |     └─── Config          
│    |     └─── Data
│    |     └─── Domain
│    |     └─── POJO
│    |     └─── Service
│    |     └─── Utils
|    └─── Resources
└─── Test     
     └─── services      
     └─── GetV1AccountIdTest.java
     └─── GetV1AccountsTest.java     

```

**Main Folder**

It contains the packages:    

 **config**: Keeps the BaseUrl and Route config classes, directly connected with the application file for the environment variables;    
 **data**: Contains the jsons supposed to be converted into Base64 for endpoint access;    
 **domain**: Contains representations of each json data as objects for serialization and deserialization as Plain Old Java Object;    
 **pojo**: Plain Old Java Object classes, which includes both serialization and deserialization of json data for each endpoint;    
 **service**: Abstraction of endpoint verbs, broken down per rest assured interactions with spec builder configuration (also present in same package);    
 **Utils**: Contains enums for authorisation possibilities for the client for PUT endpoint consents/v1/consents;    
 **Resources**: Spring boot application property files, which includes environment variables to be passed as a .env file.    

**Test Folder**

Tests for the **account** endpoints, as well as a **service** package that keeps some common endpoint methods to be used inside each test.

**Project's root**

Contains a **Dockerfile** and a **compose.yaml** that can be used for local execution of the project.

# Running tests locally

This project can be easily configured for execution as it maintains a docker container with the needed dependencies for running the tests. For this, the following steps need to be followed:

**Pre condition**    
The customer-data-api project needs to be running beforehand ([see README for more details](https://bitbucket.org/thiagohcn/customer-data-api-java/src/master/))

1 - Git clone the project:    
```
git clone https://github.com/RaulTomaz/customer-data-api-automation-challenge.git
```
   
2 - Create a .env file in the project's root. **IMPORTANT**: The name of the file needs to be .env, as it is specified in the ``compose.yaml`` file.

![image](https://github.com/RaulTomaz/customer-data-api-automation-challenge/assets/31389280/680b3fdd-51d2-450e-bba0-bdf65c4e0dd8)

    
3 - In the .env file, the ``LOCAL_BASE_URL`` must have the IP of the machine that the project will run as the address, the port should be kept as 8080. A .env.example file can be found at the same location for helping:

```
LOCAL_BASE_URL=<localip>:8080/test-api/ 
ROUTE_ACCT_ID=accounts/v1/account -- must have the same value in .env
ROUTE_ACCT_LIST=accounts/v1/accounts -- must have the same value in .env
ROUTE_INVALID_ROUTE_ACCT_LIST=accountss/v1/accountss
ROUTE_INVALID_ROUTE_ACCT_ID=accountss/v1/accountss
ROUTE_INVALID_ACCT_ID=/e58c4536-454a-4608-8bf8-f0389d2ed431
ROUTE_VALID_ACCT_ID=/87caf37b-f70f-440c-bacd-3b9399ca5d74 -- can be changed to the other mocked data in .env
ROUTE_INVALID_UUID_ACCT_ID=/aaa
```    
**Note:** You can check the IP address by typing ``ipconfig /all`` in **mac** and **windows**, and ``ip a`` for **linux distros**.

4 - With the previous steps already taken care of, it is just a matter of starting your containers in the terminal pointing at the root of the project.
```
docker compose up --build
```

![image](https://github.com/RaulTomaz/customer-data-api-automation-challenge/assets/31389280/80c362fd-a196-437d-9a9b-5475e853cb52)


# Generate allure report

At the end of the execution, the ``allure serve <path>`` command will be executed, as stated in docker compose file, and it will stay online through the container, keeping the connection alive. To access the report, type ``http://<localIpAddress>:4444/index.html`` in any browser to see the test suite information.

![image](https://github.com/RaulTomaz/customer-data-api-automation-challenge/assets/31389280/70dd7685-9796-4b55-b9e1-e474c250488d)
