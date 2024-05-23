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

# GitHub Actions
# Running tests locally
# Generating allure report