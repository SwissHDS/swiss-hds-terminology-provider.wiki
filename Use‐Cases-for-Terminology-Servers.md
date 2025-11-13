# Use-Cases for Terminology Servers

Since the usage of terminology servers are kind of specific to the semantic interoperability between multiple systems, we will introduce some Use-Cases which do need specific terminology functions ($operation).
The following Use-Cases are mentioned in multiple sources, which are: 
- https://www.devdays.com/wp-content/uploads/2021/12/Jim-Steel-FHIR-Terminology-Service-APIs-DevDays-2019-Redmond.pdf
- https://digital.nhs.uk/services/terminology-server#how-it-can-be-used

### Author FHIR ValueSets/Codesystem/Conceptmaps
A Terminology Server is used to publish and maintain national terminologies on behalf of on machine-readable interface. In this context, terminologies like for example EPD-Valuesets can be used by applications via a FHIR API.  To Author new terminologies or implementation guides, the Terminology Server can be used to validate codes, lookup displays or check translations. 
The following list of examples can be supported by a terminology server:

| Resource                  | Operation          | Why you use it                                                                                                              |
| ------------------------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| **ValueSet**              | **$expand**        | Preview the full set of codes (with filters), check multilingual displays, paging, and active-only flags before publishing. |
| **ValueSet / CodeSystem** | **$validate-code** | Prove that a code (system+code+display) is valid and (if ValueSet) **in** the set. Usefull for CI or Publishing             |
| **CodeSystem**            | **$lookup**        | Inspect a code’s official display, properties (e.g., `inactive`) and designations in each language.                         |
| **ConceptMap**            | **$translate**     | Validate and preview mappings (source→target), including equivalence and dependency parameters.                             |

### Developing healthcare applications
As a second use-case, the development of a healthcare application can be mentioned. While developing for example the data entry or to translate labels and texts into multiple languages. 

The following list of examples can be supported by a terminology server:

| **Resource**              | **Operation**                   | **Why you use it**                                                                                                                                         |
| ------------------------- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ValueSet**              | **$expand**                     | Populate dropdowns or autocomplete lists with valid codes and translated labels (e.g. `displayLanguage=de-CH`, `fr-CH`, `it-CH`, `rm-CH`).                 |
| **ValueSet**              | **$validate-code**              | Check that a user-entered or imported code is valid and belongs to the expected ValueSet before saving or processing it. Prevents invalid data entry.      |
| **CodeSystem**            | **$lookup**                     | Retrieve official display names, definitions, and multilingual designations for a specific code to show correct labels or tooltips in the user’s language. |
| **ConceptMap**            | **$translate**                  | Translate a code from one CodeSystem to another (e.g. LOINC → SNOMED) for data exchange or interoperability between systems.                               |
| **CodeSystem / ValueSet** | **$validate-code**              | Validate that the combination of `system` + `code` is active and legitimate when importing or storing coded data.                                          |
| **CodeSystem**            | **$lookup (property=inactive)** | Detect deprecated or inactive codes, so the app can warn users or hide outdated options.                                                                    |
| **ValueSet**              | **$expand (with filter)**       | Support search-as-you-type or filtered autocompletion — for instance, `filter=glucose` to list matching laboratory analytes.                               |
| **ConceptMap**            | **$translate (reverse)**        | Convert external codes back to local or preferred terminology for display, analytics, or export.                                                           |
