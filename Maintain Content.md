### Introduction
The Swiss Terminology Server shall include multiple terminologies, CodeSystems, ValueSets and ConceptMaps. As a result, the content needs to be uploaded and maintained. Therefore, the following documentation divides the maintenance information into two sections. 

### Maintain terminologies (SNOMED CT, ICD10, Loinc, ... )
Since terminologies are quite comprehensive they claim a lot computational resources to be uploaded to the terminology server. Hence, HAPI developed the hapi-cli tool. It includes the operation `upload-terminology` which includes several specific `Loader` supporting the [here](https://hapifhir.io/hapi-fhir/docs/tools/hapi_fhir_cli.html#upload-terminology) mentioned terminologies.    

The Swiss Terminology Server is mainly focused on the following terminologies: 

- SNOMED CT (International & Swiss Extension)
- LOINC
- ICD-10 GM
- ICD-10 (International) (optional)

Further terminologies may be added in the future. The hapi-cli supports also custom terminologies or other versions if they match the needed structure of the custom HAPI `Loader`. Examples for additional terminologies are ICD-10 GM, CHOP, UCUM and many more. 

#### Upload and Maintain SNOMED CT
Uploading SNOMED CT to the Swiss Terminology Server includes the following steps:     

_Sources:_ [Release Center Switzerland](https://mlds.ihtsdotools.org/#/landing/CH?lang=de) (Free registration needed)  
SNOMED CT International: Release monthly.   
SNOMED CT Swiss: Twice a year.

_Hint:_ Uploading SNOMED CT (International & Swiss) includes multiple steps to prepare. The upload of the terminologies takes several minutes (approx. > 45 min).

_Preparation Steps:_   

1. Navigate to the website of the Swiss National Release Center for SNOMED CT 
2. Login and navigate to Downloads
3. Download the latest SNOMED CT International Release which has a compatible Swiss Extension version
4. Use [snomed-edition-packager](https://github.com/IHTSDO/snomed-edition-packager) to create one SNOMED CT "Edition" to get uploaded together
5. Step 4 merges all international and swiss extended codes together to one uploadable .zip archive
6. Store the archive to be used in the next step 


_Upload Steps:_   

1. Use the sources from the preparation step
2. Open a preferred terminal  
3. Enter upload command:   
`hapi-fhir-cli upload-terminology -d ./swissEditionFull.zip -v r4 -t http://localhost:8080/fhir -u http://snomed.info/sct --bearer-token <your_token>  -hp 'X-SNOMED-CT-VERSION: http%3A%2F%2Fsnomed.info%2Fsct%2F2011000195101%2Fversion%2F20251207' -m SNAPSHOT`
4. Workaround(!) if `X-SNOMED-VERSION` canot be used: Details see [Issue](https://github.com/SwissHDS/swiss-hds-terminology-provider/issues/38)  
	4.1 Connect to the postgres database and search for SNOMED CT in `trm_codesystem` table.   
	4.2. Use the `codesystem_pid` to find SNOMED CT in `trm_codesystem_ver` and add the URL (decoded) to the field `cs_version_id`
5. Restart the swiss terminology provider instance

Make sure to update the paths and urls to support your own setup!  

#### Upload and Maintain LOINC
Uploading LOINC to the Swiss Terminology Server includes the following steps:     

_Sources:_ [Loinc.org](https://loinc.org/downloads/) (Free registration needed)  
Loinc.org releases their terminology usually twice a year in february and august. 

_Hint:_ Uploading Loinc [isn't straight forward](https://forum.loinc.org/t/is-this-loinc-fhir-terminology-server-implementation-foss/1059/5) at the moment. It requires additional steps, mentioned below. The upload of the terminologies takes several minutes (approx. > 30 min).

_Steps:_   

1. Download LOINC sources from the url above
2. Create a file named `loinc.properties`
3. Add this to the file content `loinc.hierarchy.file=AccessoryFiles/ComponentHierarchyBySystem/ComponentHierarchyBySystem.csv` 
4. Open a preferred terminal  
5. Enter upload command: ` hapi-fhir-cli upload-terminology -d ./Loinc_2.82.zip -v r4 -t http://localhost:8080/fhir -u http://loinc.org --bearer-token <your_token> -m SNAPSHOT -d ./loincupload.properties`

Make sure to update the paths and urls to support your own setup!  

#### Upload and Maintain ICD-10GM
Uploading ICD-10GM to the Swiss Terminology Server includes the following steps:     

_Sources:_ [bfarm](https://terminologien.bfarm.de/CodeSystem-icd10gm-2024.html)  
Use latest sources of ICD-10GM. 

_Hint:_ Uploading ICD-10GM requires the usage of the already transformed FHIR-JSON. Using the hapi-cli is currently not supported due to missing CLamL support [Issue](https://github.com/SwissHDS/swiss-hds-terminology-provider/issues/37#issuecomment-4432955258)  

_Steps:_   

1. Download ICD-10GM sources from the url above
2. Extract the FHIR-JSON containing the whole CodeSystem (~40MB)
3. Use a HTTP Client and `PUT` CodeSystem as followed `HTTP PUT http://localhost:8080/fhir/CodeSystem/icd10gm-2024` (check ICD-10 Version!)

Make sure to update the paths and urls to support your own setup!  

#### Upload and Maintain ICD-10 (International)
Uploading ICD-10 (International) to the Swiss Terminology Server includes the following steps:     

_Sources:_ [WHO CDN](https://icdcdn.who.int/icd10/index.html)  
Use latest sources of ICD-10 (international). 

_Hint:_ Uploading ICD-10 (International) requires additional steps, mentioned below. The upload of the terminologies takes several minutes (approx. > 30 min).

_Steps:_   

1. Download ICD-10 (International) sources from the url above
4. Open a preferred terminal  
5. Enter upload command: `hapi-fhir-cli upload-terminology -d ~/Downloads/icd102019en.xml.zip -v r4 -t http://localhost:8080/fhir -u http://hl7.org/fhir/sid/icd-10 --bearer-token <your_token> -m SNAPSHOT`

Make sure to update the paths and urls to support your own setup!  

### Maintain CodeSystems, ValueSets and ConceptMaps
Maintaining content other than the terminologies mentioned above needs additional steps. The following section will introduce the steps to maintain content for CH EPR specifically. As a second part, general steps for maintaining other CodeSystems, ConceptMaps and ValueSets are introduced. 

#### Maintain EPR Content
Most terminological resources for CH EPR are stored in CH Term implementation guide. This includes ValueSets, ConceptMaps and CodeSystems. Additionally, some CodeSystems are not included and used from other sources. As a result, these CodeSystems need to be imported on top of CH Term. This includes: 

- DICOM - cid 29 AcquisitionModality [source](https://tx.fhir.ch/r4/CodeSystem/dicom-dcim?_format=html/json)
- DICOM - UID für Format Code [Source](https://tx.fhir.ch/r4/CodeSystem/dcmuid?_format=html/json)
- IHE Format Codes [Source](https://profiles.ihe.net/fhir/ihe.formatcode.fhir/1.1.0/CodeSystem-formatcode.json.html)
- Tags for Identifying Languages - RFC5646 [Source,Internal Reference in HAPI](https://tx.fhir.ch/r4/CodeSystem/x-countries) 
- Media Type --> von AINA [Source, Internal Reference in HAPI](https://tx.fhir.ch/r4/CodeSystem/x-mimetypes)

To import and maintain all needed CodeSystems, follow the steps below: 

1. Import SNOMED (see above)
2. Import CH TERM (Github Repository)
3. Import DICOM, AcquisitionModality (Github Repository)
4. Import IHE Format Codes (Github Repository)
5. Create DICOM - UID (Supplement)  (Github Repository)
6. Create country codes (no-content) (Github Repository)
7. Create mimetypes (no-content) (Github Repository)

HINT: For Step 2 - 7 the sources need to be added to Github Repositories in the SwissTerminology Organization first. Afterwards uploaded via Github Action.

#### Maintain content using Github Repository
Content can be created and maintained using the repositories included in https://github.com/Swiss-Terminology-Server.

- Create Repository foreach exchange format (e.g EPR, VACD, ELM)
- Add the Folders `CodeSystem`, `ValueSet` and `ConceptMap` 
- Create or import all content to the folders using only (!) FHIR JSON or FHIR XML Format  
- Add the following Github action to the repository: 
- Create the environment variable `API-KEY` to the repository and enter your api-key. 

Now with every merged Pull-Request into the main branch of the repository, the Github action is triggered and: 

- Searches for files that changed in the repository
- For each changed file:
	- Check wether its a `CodeSystem`, `ValueSet` and `ConceptMap` 
	- Creates/Updates the FHIR resource using HTTP `POST` requests

HINT: This should change into HTTP `PUT` requests including the resource `id` appended to the `CodeSystem`, `ValueSet` and `ConceptMap` endpoint. Otherwise, a FHIR resource is created with a new `id` which will be different from the one already defined. 


#### Maintain content as third party institution 
As a third party institution it is possible to get access to upload an maintain your own content.   

Therefore, a `API-KEY` is required. The key can be requested at ehealthsuisse using the following contact: XXX As third party, its up to you how to upload and maintain your content. Some example Requests can be found [here](https://github.com/SwissHDS/swiss-hds-terminology-provider/wiki/Example-Requests)