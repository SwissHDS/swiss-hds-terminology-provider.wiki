
### Known Issues
The SwissHDS Terminology Service is s


### Limitations
Since the FHIR Terminology Server is tailored for the needs of the SwissHDS as well as the "Terminology Server Community", some known limitations exists. All yet known limitations, which are trade-offs and not going to be focused as "Known Issues" are:

- Lucene does not support escaping with backslashes which is can be used in regex. [Issue](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/issues/19#issuecomment-3776567171)
- Using $expand with inactive concepts results in a wrong `total` count of expanded concepts [Issue](https://github.com/SwissHDS/swiss-hds-terminology-provider/issues/21) 
- The $lookup implementation is enhanced for persisted ValueSets. In-Memory $lookup operation will still face issues like not showing child concepts and other information [Issue](https://github.com/SwissHDS/swiss-hds-terminology-provider/issues/32)
- No separation between the SNOMED CT international and swiss extension. The server will provide one [Edition](https://docs.snomed.org/snomed-ct-practical-guides/snomed-ct-extension-guide/4-logical-design/4.4-editions#editions) with the version number based on the swiss release. [Issue](https://github.com/SwissHDS/swiss-hds-terminology-provider/issues/29)  
	