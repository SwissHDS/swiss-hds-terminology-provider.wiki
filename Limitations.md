### Known Issues
Since the FHIR Terminology Server is tailored for the needs of the SwissHDS as well as the "Terminology Server Community", some known limitations exists. All yet known limitations, which are trade-offs and not going to be focused as "Known Issues" are:

- Lucene does not support escaping with backslashes which can be used in regex. [Issue](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/issues/19#issuecomment-3776567171)
- Using $expand with inactive concepts results in a wrong `total` count of expanded concepts [Issue](https://github.com/SwissHDS/swiss-hds-terminology-provider/issues/21) 
- The $lookup implementation is enhanced for persisted ValueSets. In-Memory $lookup operation will still face issues like not showing child concepts and other information [Issue](https://github.com/SwissHDS/swiss-hds-terminology-provider/issues/32)
- No separation between the SNOMED CT international and swiss extension. The server will provide one [Edition](https://docs.snomed.org/snomed-ct-practical-guides/snomed-ct-extension-guide/4-logical-design/4.4-editions#editions) with the version number based on the swiss release. [Issue](https://github.com/SwissHDS/swiss-hds-terminology-provider/issues/29)  
- The current version of the Swiss Terminologyprovider does not claim to fully support IG publisher. As a result, validation of FHIR resource fragments against Profil-Valuesets is not possible.
- The $translate parameter `conceptMapVersion` is not fully supported. A second call with a v`conceptMapVersion` including less concepts will still include all known concepts from the version used before. [Issue](https://github.com/SwissHDS/swiss-hds-terminology-provider/issues/34)   
- The terminology operations $closure, $find-matches and $subsumes are not fully supported. 
- The terminology operation $expand does not support all FHIR specified IN parameter.
- As of `22.05.2026` the Swiss Terminology Provider only supports uploading FHIR resources smaller than 2MB via HTTP. This might change in the future.
- As of `22.05.2026` the Swiss Terminology Provider blocks the usage of certain urls in the HTTP request. Those urls are collected and whitelisted as soon as possible. 