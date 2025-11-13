# Project Description

As the first developed service for the Swiss Health Data Space, a terminology server shall be implemented. The project focuses on creating an MVP which can be used in first showcases to support semantic and syntactic interoperability in the Swiss Health Data Space as well as for interested projects in the Swiss Healthcare System. 

Hence, it's not planned to be fully compatible with requirements from https://build.fhir.org/ig/HL7/fhir-tx-ecosystem-ig/index.html in the beginning.

### MVP 
The implementation of the MVP will be based on https://hapifhir.io/. Therefore, a fork of the currently existing HAPI-FHIR repository will be done as well as missing functions for the compliancy of HAPI-FHIR to the https://build.fhir.org/ig/HL7/fhir-tx-ecosystem-ig/index.html developed.

To find the needed and requested functions (like FHIR $operation) key-opinion leaders of the industry as well as standardization specialists will participate during the requirements phase. Out of all collected requirements, a set of MVP functions will be defined and implemented.

In a final stage, the HAPI-Server shall be extended to serve
- code systems 
- concept maps
- value sets with compose and extension    

In addition, it shall use the above resources during the validation of codes against value sets with compose and expansion.   
 
### Swiss extensions
During the project it's planned to integrate the already existing Swiss ValueSets for the EPD as well as the SNOMED CT - Swiss Extension codes. Those terminologies are going to be imported and deployed with the MVP solution. Any technical support for uploading own terminologies will not be implemented, yet. 