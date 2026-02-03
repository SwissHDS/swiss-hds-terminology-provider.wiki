
### Known Issues
The SwissHDS Terminology Service is s


### Limitations
Since the FHIR Terminology Server is tailored for the needs of the SwissHDS as well as the "Terminology Server Community", some known limitations exists. All yet known limitations, which are trade-offs and not going to be focused as "Known Issues" are:

- Lucene does not support escaping with backslashes which is can be used in regex. [Discussion](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/issues/19#issuecomment-3776567171)
- Patient, Provenance and Task resources are activated but cannot be used. Those cannot be excluded because of [Discussion](https://github.com/hapifhir/hapi-fhir-jpaserver-starter/issues/830)
   