### Overview

Welcome to the docs of the: **Swiss Terminology Provider**

The national FHIR (Fast Healthcare Interoperability Resources) terminology provider forms a central basis for semantic interoperability in healthcare – in other words, for ensuring that different digital systems “speak the same language.”
Among other things, it enables the supply of SNOMED CT (an internationally used medical classification system) and ValueSets from the electronic patient record (EPR). It also provides validation mechanisms and standard operations in accordance with the FHIR standard, which is now considered an important international standard for digital data exchange in healthcare.

### Objectives

The terminology provider is developed and provided for multiple purposes. With the Swiss Terminology Provider we aim to: 

- enhance semantic and technical interoperability
- create a central repository international and national code systems
- simplify the use of clinical terminology through a machine-readable FHIR API

An initial functional version – a so-called minimum viable product (MVP) – is expected to be available by the second quarter of 2026. This early version will serve to test and further develop the technical processes. Further information on the Roadmap can be found [here](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/Roadmap)

### How to use the terminology provider

Please find below multiple use-cases supported by the terminology provider. Be aware, that some use-cases are not supported or only experimental based on the maturity of the Swiss Terminology Provider (see [Limitations](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/Limitations)).

#### Authoring of terminologies
- Author and maintain CodeSystems, ConceptMaps, ValueSets
- Transform terminologies into multiple formats
- Publish terminologies 

#### Distribution of terminologies
- Upload terminologies to FHIR Server
- Download terminologies from FHIR Server
- Manage large CodeSystems (SNOMED, LOINC, etc.)
- Find suitable CodeSystems, ValueSets or ConceptMaps

#### IG Publishing
- Authoring new implementation guides
- Validate Resources and terminology 

#### Developing healthcare Apps
- Retrieve terminologies via FHIR API
- Search suitable terminologies 
- Retrieve multiple versions of CodeSystems, ValueSets and ConceptMaps

### Guides 
To explore the features, limitations, examples and more of the Swiss Terminology Provider, you can go through our guides. Each guide is provided for a specific user group. Its recommended to go through the documentation based on your needs and interests. 

- **Contributor**  
If you want to help us developing the terminology provider, take a look at [Guide](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/Contributor-Guide) 

- **Implementer**  
If you need to integrate terminologies into your application, take a look at [Guide](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/Implementer-Guide) 

- **Content Creator**  
If you want to create and maintain terminologies, take a look at [Guide](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/Content-Creator-Guide) 

### Community

Since the Swiss Terminology Provider is developed as open-source project, we appreciate every contribution by interested users. Therefore, we maintain a community of industry partners, research partners and individuals. If you're interested to join the community or just want to go through existing information provided and shared by the community, take a look at [Terminology Provider Community](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/Community)

### FAQ
Frequently asked questions can be found here: [FAQs](https://github.com/SwissHDS/swiss-hds-terminolgy-provider/wiki/FAQ)
