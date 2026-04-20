### Introduction
The Swiss Terminology Server shall include multiple terminologies, CodeSystems, ValueSets and ConceptMaps. As a result, the content needs to be uploaded and maintained. Therefore, the following documentation divides the maintenance information into two sections. 

### Maintain terminologies (SNOMED CT, ICD10, Loinc, ... )
Since terminologies are quite comprehensive they claim a lot computational resources to be uploaded to the terminology server. Hence, HAPI developed the hapi-cli tool. It includes the operation `upload-terminology` which includes several specific `Loader` supporting the [here](https://hapifhir.io/hapi-fhir/docs/tools/hapi_fhir_cli.html#upload-terminology) mentioned terminologies.    

The Swiss Terminology Server is mainly focused on the following terminologies: 

- SNOMED CT (International & Swiss Extension)
- LOINC
- ICD-10 (International)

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
3. Enter upload command: `hapi-fhir-cli upload-terminology -d ./swissEditionFull.zip -v r4 -t http://localhost:8080/fhir -u http://snomed.info/sct -hp 'X-SNOMED-CT-VERSION: http%3A%2F%2Fsnomed.info%2Fsct%2F2011000195101%2Fversion%2F20251207' -m SNAPSHOT`
4. Workaround-Steps: ([Issue](https://github.com/SwissHDS/swiss-hds-terminology-provider/issues/38))
5. Connect to the postgres database and search for SNOMED CT in `trm_codesystem` table. 
6. Use the `codesystem_pid` to find SNOMED CT in `trm_codesystem_ver` and add the version to the field `cs_version_id`
7. Restart the swiss terminology provider instance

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
5. Enter upload command: ` hapi-fhir-cli upload-terminology -d ./Loinc_2.82.zip -v r4 -t http://localhost:8080/fhir -u http://loinc.org -hp "X-API-KEY: xxxxx" -m SNAPSHOT -d ./loincupload.properties`

Make sure to update the paths and urls to support your own setup!  

#### Upload and Maintain ICD-10 
Uploading ICD-10 to the Swiss Terminology Server includes the following steps:     

_Sources:_ [WHO CDN](https://icdcdn.who.int/icd10/index.html)  
Use latest sources of ICD-10 (international). 

_Hint:_ Uploading ICD-10 requires additional steps, mentioned below. The upload of the terminologies takes several minutes (approx. > 30 min).

_Steps:_   

1. Download ICD-10 sources from the url above
4. Open a preferred terminal  
5. Enter upload command: `hapi-fhir-cli upload-terminology -d ~/Downloads/icd102019en.xml.zip -v r4 -t http://localhost:8080/fhir -u http://hl7.org/fhir/sid/icd-10 -hp "X-API-KEY: xxxxxx" -m SNAPSHOT`

Make sure to update the paths and urls to support your own setup!  

### Maintain CodeSystems, ValueSets and ConceptMaps
