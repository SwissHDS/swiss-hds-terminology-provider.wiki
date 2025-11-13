# FHIR Terminology $operation

The following section will introduce the specified operations which can be executed against a terminology server. All functional requirements for the operations are defined in https://hl7.org/fhir/R5/terminology-service.html#operations. 

This section shall explain each operation as comprehensive and yet as understandable as possible. Therefore, if you want to prefer to look into the official definition of the operation, feel free to use the link provided above. Otherwise, you can jump into each operation as mentioned below:

## CodeSystem Operations
This page includes a description for all codesystem operations, including examples and supporting material. Before going through the listed operations, it's recommended to get familiar with the meaning of a CodeSystem in FHIR.     
Please find the definition here: https://hl7.org/fhir/codesystem.html

### Operation: lookup.   
Please find the comprehensive explanation from HL7 here: https://hl7.org/fhir/codesystem-operation-lookup.html 

`$lookup` turns a _technical code_ into _human-understandable information_ - names, translations, and meanings - so both people and systems know exactly what that code represents.

This can be used for example in the following situation:    
CodeSystem: http://hl7.org/fhir/allergy-intolerance-category      
Supplement: https://fhir.ch/ig/ch-term/CodeSystem-allergyintolerance-category-supplement.json.html

“What does this allergy intolerance code mean - and how can I display it correctly in multiple languages?”

```mermaid
sequenceDiagram
participant User as Healthcare professional
participant App as Healthcare Application
participant Service as Terminology Server

User->>App: Selects “Food” as allergy category
App->>Service: Asks “What does the code ‘food’ mean?”
Service-->>App: Reply:<br/>• English: Food<br/>• German: Lebensmittel<br/>• French: aliment<br/>• Italian: alimento<br/>• Status: Active<br/>• Description: Any substance consumed to provide nutritional support for the body.
App-->>User: Shows the correct word in their language<br/>→ e.g. “Lebensmittel” in German 
``` 

### Operation: validate code     
Please find the comprehensive explanation from HL7 here: https://hl7.org/fhir/codesystem-operation-validate-code.html

`$validate-code` checks whether the code exists, is spelled correctly, belongs to the given system, and is still active.

This can be used for example in the following situation:    
CodeSystem: http://hl7.org/fhir/allergy-intolerance-category.    

“Is this code valid in this CodeSystem - and can I safely use it?”

```mermaid
sequenceDiagram
participant User as Healthcare professional
participant App as Healthcare Application
participant Service as Terminology Server

User->>App: Selects allergy category “Food”
App->>Service: Asks “Is code ‘food’ valid for this CodeSystem?”
Service-->>App: Replies with verdict:<br/>• Result: true<br/>• Version: 4.0.1<br/>• Display: food
App-->>User: Accepts the selection and proceeds with “Food” category
```

### Operation: subsume       
Please find the comprehensive explanation from HL7 here: https://hl7.org/fhir/codesystem-operation-subsumes.html

`$subsumes` operation helps determine if one code is related to another one. 



## ValueSet Operations

### Operation: expand    
Please find the comprehensive explanation from HL7 here: https://hl7.org/fhir/valueset-operation-expand.html

Additionally, take a look at the more detailed description here: [FHIR Terminology Resources - ValueSet, expand](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/FHIR-Terminology-Resources#value-set-expansion)

`$expand` operation takes a ValueSet (a rule or group of codes) and lists all the actual codes it contains. 

This can be used for example in the following situation:    
ValueSet: http://fhir.ch/ig/ch-allergyintolerance/ValueSet/CHAllergyIntoleranceReactionManifestationValueSet

“What are all the possible allergy reactions I can choose from, and how are they spelled in different languages?”

```mermaid
sequenceDiagram
participant User as Healthcare professional
participant App as Healthcare Application
participant Service as Terminology Server  

User->>App: Wants to select one or many reactions related to the selected allergy in french
App->>Service: Asks “Show me all french reaction entries I can choose from?”
Service-->>App: Replies<br/>• Result: List of all Codes with french displays and if active or inactive<br/>• Total: Number of total records<br/> etc...
App-->>User: Goes through all the listed entires in the dropdown and chooses the most suitable ones.
```

### Operation: validate-code    
Please find the comprehensive explanation from HL7 here: https://hl7.org/fhir/valueset-operation-validate-code.html

Additionally, take a look at the more detailed description here: [FHIR Terminology Resources - ValueSet, validate-code](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/FHIR-Terminology-Resources#value-set-expansion)

`$validate-code` operation for a ValueSet checks whether a specific code is part of that predefined list of allowed codes.

The difference to the same operation for CodeSystems is:    
- `$validate-code` for a **CodeSystem** checks if the code exists and is valid at all in that code system.    
- `$validate-code` for a **ValueSet** goes one step further - it checks if the code is included in a specific subset or list created/derived from that system.

This can be used for example in the following situation:    
ValueSet: http://fhir.ch/ig/ch-allergyintolerance/ValueSet/CHAllergyIntoleranceReactionManifestationValueSet

```mermaid
sequenceDiagram
participant App as Mobile Symptom-Tracking App
participant EHR as EHR System
participant Terminology as Terminology Server

App->>EHR: Sends reaction: “Anaphylaxis” (SNOMED code 39579001)
EHR->>Terminology: “Is code 39579001 allowed in the the defined list of reactions (ValueSet)? ”
Terminology-->>EHR: Reply:<br/>• Result: true<br/>• Display: Anaphylaxis<br/>• de-CH: Anaphylaxie<br/>• fr-CH: anaphylaxie<br/>• it-CH: anafilassi<br/>• Version: 3.2.0
EHR-->>App: Message accepted
```

An additional possible situation could be to validate if a display-text is valid for a specific code. 

## ConceptMap Operations

### Operation: translate    
Please find the comprehensive explanation from HL7 here: https://hl7.org/fhir/conceptmap-operation-translate.html

`$translate` operation converts a concept from one code system (e.g. LOINC) to an equivalent concept in another (e.g. SNOMED).

This can be used for example in the following situation:    
ConceptMap: 

```mermaid
sequenceDiagram
participant Lab as Laboratory Information-System
participant EHR as EHR-System
participant Terminology as Terminology Server

Lab->>EHR: Sends test result → LOINC code 718-7 (Hemoglobin [Mass/volume] in Blood)
EHR->>Terminology: Asks “What is the SNOMED CT equivalent of LOINC code 718-7?”
Terminology-->>EHR: Replies:<br/>• Source system: LOINC<br/>• Target system: SNOMED CT<br/>• Translation: 2817896012 ... hemoglobin in blood specimen<br/>• Relationship: equivalent
EHR->>EHR: Imports results and stores code in SNOMED CT version
```
