Definitions
-----------

#### Extensible binding for CodeableConcept Datatype

Extensible binding to a value set definition for this IG means that if the data type is CodeableConcept, then one of the coding values SHALL be from the specified value set if a code applies, but if no suitable code exists in the value set, alternate code(s) may be provided in its place. **If only text available, then just text may be used.**

#### Required binding for Code and CodeableConcept Datatype

Required binding to a value set definition for this IG means that one of the codes from the specified value set SHALL be used. For CodeableConcept you may have additional codings elements as translations as is discussed below. If only text is available or the local (proprietary, system) cannot be mapped to one of the required codes the The [core specification] provides guidance which we have summarized:

1.  Send the resource with coded element element empty
2.  Use the [DataAbsentReason Extension] in the data type
3.  Use the code ‘unsupported’ - The source system wasn't capable of supporting this element.

Note that is will still be ambiguous when using a status based queries

Example: AllergyIntolerance resource with a status that is text only or cannot be mapped to the status value set.

    {
        resourceType”:“AllergyIntolerance”,
       ...
       “status”:{ 
        “url” : “[http://hl7.org/fhir/StructureDefinition/data-absent-reason]”, 
       “valueCode” : “unsupported” 
        ...
      },
       
     }

  [core specification]: http://hl7-fhir.github.io/extensibility.html#2.20.0.2.2
  [DataAbsentReason Extension]: http://hl7-fhir.github.io/extension-data-absent-reason.html
  [`http://hl7.org/fhir/StructureDefinition/data-absent-reason`]: http://hl7.org/fhir/StructureDefinition/data-absent-reason