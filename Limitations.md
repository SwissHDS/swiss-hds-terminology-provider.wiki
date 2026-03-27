
### Known Issues
The SwissHDS Terminology Service is s


### Limitations
Since the FHIR Terminology Server is tailored for the needs of the SwissHDS as well as the "Terminology Server Community", some known limitations exists. All yet known limitations, which are trade-offs and not going to be focused as "Known Issues" are:

- Lucene does not support escaping with backslashes which is can be used in regex. [Discussion](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/issues/19#issuecomment-3776567171)
- The $lookup implementation is enhanced for persisted ValueSets. In-Memory $lookup operation will still face issues like not showing child concepts and other information [Issue](https://github.com/SwissHDS/swiss-hds-terminology-provider/issues/32)