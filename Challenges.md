# Project Scope 

The happy server shall be used to serve
- value sets 
- code systems 
- concept maps

In addition, it shall use the above resources during the validation of messages exchanged.  
   

## Value Sets

A value set can be intensional or extensional defined.

### Extensionally defined

Extensional defined value sets, are enumerated lists of codes where each code is listed explicitly.

TBD add a simple example

### Intensionally defined

An intensionally defined value is in part or totally defined by expressions and algorithms. In general, intensional defined references one or more other value sets and optionally use expressions as filters, e.g. to filter all codes of a referenced code system which matches a specific pattern like containing the word diabetes in the description.

Therefore intensionally defined value sets declare expressions and algorithms to specify all the codes in the value set, without listing them explicitly. The intensionally defined value set may be expanded to explicitly list all the codes which match the expression and algorithm by using the $expand operation (see [Value Set Expansion](https://www.hl7.org/fhir/valueset.html#expansion)).      

The key benefit of intensionally defined value sets is that their expansion can be dynamically updated without changing the value set definition. This helps healthcare organisations keep current for example, when new drugs (and their associated codes) become available or codes for diseases and other clinical concepts are added.

TBD Seems that .compose section of the value set declares the expressions and algorithm to expand 

TBD add a simple example

## Value Set Expansion

When value sets are expanded using the $expand operation, the expressions and algorithm declared in the value set are evaluated to create enumerated lists which codes listed explicitly.

The expanded value set resource includes the same identification details of the value set. It optionally includes the definition of the value set (.compose). In addition, the expanded value set has an .expansion element which contains the codes from the value set expansion.

TBD add simple examples before and after expansion







