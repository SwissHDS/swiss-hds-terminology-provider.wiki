## Swiss HDS Terminology Provider - Request Examples
Welcome to the collection of http-request examples providing insights on how to use the terminology provider. Since the server is based on HL7 FHIR® it is recommended to go through the official documentation before heading straight into this collection. The requests are provided as collections which can be used in either [Postman](https://postman.com) or [Bruno](https://usebruno.com).  

The collection contains basic examples for:
- CodeSystem
- ValueSets
- ConceptMaps
- Server

Feel free to use the examples to get a first look and feel of the terminology provider.

#### Getting started
The variable `terminologyServer` is per default set to `http://localhost:8080/fhir` to query the Swiss HDS Terminology Provider. You can use this collection to interact with other FHIR terminology server by changing the `terminologyServer`variable.
Make sure that the Authorization is activated and a registered API-Token is entered (See "Authorization" Tab above) as all requests using write operations need to be secured by an API-KEY.


#### Get the Collection here:   
- [Postman Collection](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/postmancollection_v0.8.json)
- [Bruno Collection](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/brunocollection_v0.8.json)

#### Credits
This postman collection is inspired by the NHS®. Source: https://digital.nhs.uk/services/terminology-server
