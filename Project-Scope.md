# Overview 

The hapi server shall be extended to used to serve
- code systems 
- concept maps
- value sets with compose and extension

In addition, it shall use the above resources during the validation of codes against value sets with compose and expansion.   
   

## Value Sets

A value set can be intensional or extensional defined.

### Extensionally defined

Extensional defined value sets, are enumerated lists of codes where each code is listed explicitly.

TBD add a simple example

### Intensionally defined

An intensionally defined value is in part or totally defined by expressions and algorithms. In general, intensional defined references one or more other value sets and optionally use expressions as filters, e.g. to filter all codes of a referenced code system which matches a specific pattern like containing the word diabetes in the description.

Therefore intensionally defined value sets declare expressions and algorithms to specify all the codes in the value set, without listing them explicitly. The intensionally defined value set may be expanded to explicitly list all the codes which match the expression and algorithm by using the $expand operation (see [Value Set Expansion](https://www.hl7.org/fhir/valueset.html#expansion)).      

The key benefit of intensionally defined value sets is that their expansion can be dynamically updated without changing the value set definition. This helps healthcare organisations keep current for example, when new drugs (and their associated codes) become available or codes for diseases and other clinical concepts are added.

```
{
  "resourceType" : "ValueSet",
  "id" : "test-id",
  ... omitted for brevity ...
  "compose" : {
    "include" : [{
      "valueSet" : ["http://hl7.org/fhir/test/ValueSet/simple-filter-isa"]
    }]
  }
}
```

Caption: A simple value set including all codes from a master value set.

```
{
  "resourceType" : "ValueSet",
  "id" : "test-id",
  ... omitted for brevity ...
  "compose" : {
    "include" : [{
      "system" : "http://hl7.org/fhir/test/CodeSystem/simple",
      "filter" : [{
        "property" : "code",
        "op" : "regex",
        "value" : "[^ \\t\\r\\n\\f]{4}[0-9]"
      }]
    }]
  }
}
```

Caption: A value set including all codes from a code system which match a regular expression. 

**Remark:** 
* Intensionally defined value sets are the standard way to define a value set which reference codes from code systems. 
* Thus the [Swiss value sets](https://build.fhir.org/ig/hl7ch/ch-term/valuesets.html) are intensionally defined value sets, which must be expanded before a code can be validated against the value set.
* But the [Swiss value sets](https://build.fhir.org/ig/hl7ch/ch-term/valuesets.html) only use the simple code references in the intensionally defined value sets.

```
{
  "resourceType" : "ValueSet",
  "id" : "treatmentreason",
  ... omitted for brevity ...
  "compose" : {
    "include" : [{
      "system" : "http://snomed.info/sct",
      "concept" : [{
        "code" : "64572001",
        "display" : "Disease"
      },
      {
        "code" : "55566008",
        "display" : "Accident"
      },
      {
        "code" : "77386006",
        "display" : "Pregnancy"
      },
      {
        "code" : "169443000",
        "display" : "Prevention"
      },
      {
        "code" : "276720006",
        "display" : "Birth defect"
      },
      {
        "code" : "261665006",
        "display" : "Unknown"
      }]
    }]
  }
}
```

Caption: A Swiss value set including specific codes from snowed ct code system.

## Value Set Expansion

When value sets are expanded using the $expand operation, the expressions and algorithm declared in the value set are evaluated to create enumerated lists which codes listed explicitly.

The expanded value set resource includes the same identification details of the value set. It optionally includes the definition of the value set (.compose). In addition, the expanded value set has an .expansion element which contains the codes from the value set expansion.

The requirements for the $expand operation to expand a value set are: 

**If the value set already has an expansion element:** Verify that the parameters associated with the [$expand](https://www.hl7.org/fhir/valueset-operation-expand.html) operation are consistent with the parameters recorded in the expansion. If the parameters are inconsistent, then either generate a new expansion, or, if there is no definition (.compose), return an error. Additional parameters may be applied to an existing expansion if the server has validated that the result will be the same as if the expansion was generated directly from the value set definition (e.g. text filter, designations included).

**If the value set has no expansion element:**
* Lookup the referenced code system with the correct version, evaluate the expression and algorithm and add the matching codes of the referenced code system to the result set. If many filters are present, process them in order and add the intersection of the matching codes to the result set. 
* For codes listed in the expansion expression, select the valid and active codes and add them to the result set (the parameters of the [$expand](https://www.hl7.org/fhir/valueset-operation-expand.html) operation may be used to control whether active codes are included).
* Lookup the referenced value set by ValueSet.url, expand the value set using the [$expand](https://www.hl7.org/fhir/valueset-operations.html#expand) operation and add the result to the result set. 
* Add the intersection of the result set from the code systems and all of the result sets from the value sets to the expansion element.
* For each compose.exclude, follow the same process as for compose.include, but remove codes from the expansion in step 3 instead of adding them.

Note: 
* Expansion may be recursive process. A value set may reference another value set with an expansion, a.s.o.
* ValueSet.status and ValueSet.version from the initially value set resource shall be returned in the expanded value set.


## Code Validation

When a code from a value set is validated and the value set is included in the request as reference to a value set stored in the terminology server, the referenced value set shall be expanded before validation. 







