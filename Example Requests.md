## Swiss HDS Terminology Provider - Request Examples
Welcome to the collection of http-request examples providing insights on how to use the terminology provider. Since the server is based on HL7 FHIR® it is recommended to go through the official documentation before heading straight into this collection. The requests are provided as collections which can be used in either [Postman](https://postman.com) or [Bruno](https://usebruno.com).  

The collection contains **"Basic Examples"** for:
- CodeSystem
- ValueSets
- ConceptMaps
- Server

Additionally tests for the `Tx Conformity` related to [FHIR Terminology Ecosystem IG](https://build.fhir.org/ig/HL7/fhir-tx-ecosystem-ig/testcases.html) are included in the collections. 

Feel free to use the examples to get a first look and feel of the terminology provider.

#### Getting started
The variable `terminologyServer` is per default set to `http://localhost:8080/fhir` (Link to test instance will be provided as soon as available) to query the Swiss Terminology Provider. You can use this collection to interact with other FHIR terminology server by changing the `terminologyServer`variable.
Make sure that the Authorization is activated and a registered API-Token is entered (See "Authorization" Tab above) as all requests using write operations need to be secured by an API-KEY. Add the Key and use the method `bearer token`.

*Info: Executing the requests with __Bruno__ requires to select the predefined environment!* 


#### Get the Collection here:   
- [Postman Collection](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/postmancollection_v0.9.json)
- [Bruno Collection](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/brunocollection_v0.9.json)

#### Credits
This postman collection is inspired by the NHS®. Source: https://digital.nhs.uk/services/terminology-server
