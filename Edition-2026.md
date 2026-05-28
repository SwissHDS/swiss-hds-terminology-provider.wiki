During the 2026 Edition of the [ehealthsuisse projectathon](https://www.e-health-suisse.ch/en/technique/epr-projectathon/real-world-testing-the-epr) some functions of the swiss terminology provider are going to be tested. This includes the following mentioned cases. 

All tests are planned as p2p Tests. This involves testers sending predefined inputs to the terminology server as well as observing and comparing the outcome. All input files can be found next to the testcases below.

_Info: Tests included in the 2026 projectathon will focus on persisted FHIR resources (CodeSystems, ValueSets, ConceptMaps). Hence, in-memory operations as for example used by the terminology [tx-ecosystem](https://build.fhir.org/ig/HL7/fhir-tx-ecosystem-ig/testcases.html) tests are not in scope._ 

### Input files
The input files to be used for testing are selected randomly with a focus on easy understandable topics. Hence, ValueSet, CodeSystems and ConceptMaps from [CH Term](https://fhir.ch/ig/ch-term/3.1.0/index.html) are used.  

### Testcases

| ID      | Resource   | Operation      | Input file                                             |
| ------- | ---------- | -------------- | ------------------------------------------------------ |
| term001 | ValueSet   | $expand        | https://fhir.ch/ig/ch-vacd/ValueSet-ch-vacd-vaccines-vs.json |
| term002 | ValueSet    | $validate-code | https://fhir.ch/ig/ch-vacd/ValueSet-ch-vacd-vaccines-vs.json |
| term003 | CodeSystem | $validate-code | https://fhir.ch/ig/ch-vacd/CodeSystem-ch-vacd-swissmedic-cs.json                                                       |
| term004 | CodeSystem | $lookup        | https://fhir.ch/ig/ch-vacd/CodeSystem-ch-vacd-swissmedic-cs.json                                                       |
| term005 | ConceptMap | $translate     |  https://fhir.ch/ig/ch-term/ConceptMap-ch-vacd-vaccines-sm-sct-cm.json                                                      |

### Tests
All tests are stored in one Bruno(Postman)-Collection. The needed http-requests as well as the parameters and authentication is included. Running the tests against the swissHDS terminology provider would require the following steps: 

**Prerequisite**  
- The swissHDS terminology provider is up-and-running
- The needed CodeSystems, ConceptMaps and ValueSets are imported
- Collections: [Bruno](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/v20260423_bruno_SwissTerminologyProvider_Projectathon_2026.yml) & [Postman](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/v20260423_postman_SwissTerminologyProvider_Projectathon_2026.postman_collection.json)

**1. Setup**

1. Download the HTTP Collection (either Bruno or Postman)
2. Open the Collection in a suitable tool. 
3. Choose the environment `swissHDS terminology provider` and add the variable `terminologyServer` with the value `https://swisshds.r.c.bag.admin.ch/terminology/fhir`
4. Open the `Settings` and choose `Auth`  
5. Choose `Bearer token` and a the provided token value (Choose `none` if only GET requests are used!)

---

**2. Validate Environment**  
Before running the testcases, it would be good to validate if all needed resources are available at the swissHDS terminology provider. Todo so, execute the steps as followed. 

_INFO: For each Query executed during the validation we expect to get a positive http status and the requested resource as a result!_ 

1. Navigate into `Validate Setup`
2. Execute `CheckATerminologyProvider` and validate if the `TerminologyCapabilities` is returned
3. Execute `CheckCodeSystem` and validate if the requested system exists
4. Execute `CheckCodeSystem02` and validate if the requested system exists
5. Execute `CheckCodeSystem03` and validate if the requested system exists
6. Execute `CheckConceptMap` and validate if the requested map exists
7. Execute `CheckValueSet` and validate if the requested ValueSet exists

---

**3. Test execution**  
Run all tests provided in the folders `02_ValueSet`, `03_CodeSystem` and `04_ConceptMap`. 

3. Execute `term001_$expand` 
4. Execute `term002_$validate-code` 
5. Execute `term003_$validate-code` 
6. Execute `term004_$lookup` 
7. Execute `term005_$translate` 