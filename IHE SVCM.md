### Introduction
The [IHE SVCM Profile](https://profiles.ihe.net/ITI/SVCM/index.html) "[...] defines a lightweight interface through which healthcare systems may retrieve centrally managed uniform nomenclature and mappings between code systems based on the HL7 Fast Healthcare Interoperability Resources (FHIR) specification". 

We want to be certain wether the current MVP implementation of the Swiss Terminology Provider is compliant to the profile.  


### Report 
- The profile defines two Actors: Terminology Consumer and Terminology Repository.
- The Swiss Terminology Provider can be classified as "Terminology Repository". Requirements specially for "Terminology Consumer" are not analyzed. 

To claim support it must perform all transactions labeled "R": 

| Actor                  | Transaction                   | Initiator or Responder | Optionallity | Section                                                              | Compliant? |
| ---------------------- | ----------------------------- | ---------------------- | ------------ | ------------------------------------------------------------------- | ---------- |
| Terminology Repository | Query Value Set [ITI-95]      | Responder              | R            | [ITI TF-2: 3.95](https://profiles.ihe.net/ITI/SVCM/ITI-95.html)     | ✅          |
|                        | Query Code system [ITI-96]    | Responder              | R            | [ITI TF-2: 3.96](https://profiles.ihe.net/ITI/SVCM/ITI-96.html)     | ✅          |
|                        | Expand Value Set [ITI-97]     | Responder              | R            | [ITI TF-2: 3.97](https://profiles.ihe.net/ITI/SVCM/ITI-97.html)     | ✅          |
|                        | Lookup Code [ITI-98]          | Responder              | R            | [ITI TF-2: 3.98](https://profiles.ihe.net/ITI/SVCM/ITI-98.html)     | ✅          |
|                        | Validate Code [ITI-99]        | Responder              | R            | [ITI TF-2: 3.99](https://profiles.ihe.net/ITI/SVCM/ITI-99.html)     | ✅          |
|                        | *Query Concept Map [ITI-100]* | *Responder*            | *O*          | *[ITI TF-2: 3.100](https://profiles.ihe.net/ITI/SVCM/ITI-100.html)* | ✅          |
|                        | *Translate Code [ITI-101]*    | *Responder*            | *O*          | *[ITI TF-2: 3.101](https://profiles.ihe.net/ITI/SVCM/ITI-101.html)* | ✅          |

### Profile Requirements

Link: https://profiles.ihe.net/ITI/SVCM/volume-1.html#15111-actor-descriptions-and-actor-profile-requirements

Evaluation: 
- CapabilityStatement ✅
- IHE Integration Statement (need to be and linked (eg. as PDF))

-> Its mentioned that the most requirements are listed in the ITI-TF-2. Those were not evaluated. 

### Actor Grouping

Link: https://profiles.ihe.net/ITI/SVCM/volume-1.html#1513-svcm-required-actor-groupings

Evaluation: 
- Requirements for the grouped Module "ATNA" ❌

-> The deployment of the swiss terminology provider is not evaluated against the "ATNA" requirements. The Swiss Terminology Provider doesn't serve "FHIR AuditEvents" which is requested by "ATNA". On the other hand requirements for "node authentication", "user authentication", "event logging" and "telecom. encryption" should be provided by the current environment of the deployed server. 

### Result

The evaluation of the SVCM Profile results in the following statements: 

1. The Swiss Terminology Provider is compliant to all mentioned transactions of the Actor "Terminology Repository". 

2. The Swiss Terminology Provider **does not** include an "*Audit Trail and Node Authentication (ATNA)*" module. Hence, AuditEvents and parts of the Node Authentication is missing

3. The Swiss Terminology Provider was not evaluated against the three SVCM FHIR Resource profiles "SVCM CodeSystem", "SVCM ValueSet" and "SVCM ConceptMap". Therefore, a deviation from the included constraints is possible. 


-> Based on the statements, I would not claim that the Swiss Terminology Provider is fully compliant to the SVCM IHE Profile. 