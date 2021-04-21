### Types of Gaps: 
- **OR Gaps** - A set of gaps for which **only one gap** needs to be closed in order for the patient to meet standards for quality of care

- **AND Gaps** - A set of gaps for which **every gap** must be closed in order for the patient to meet standards for quality of care


### Representing Gaps 
Gaps are presented as a resource known as a "GuidanceResponse" as part of a Gaps Bundle containing information for each detected issue. It is important to note that for each detected issue 
Instructions on generating this resource can be found [here](https://github.com/projecttacoma/fqm-execution#calculation-options)
***
An Example of a Guidance Response for a detected issue is shown below.
```{
  "resourceType": "GuidanceResponse",
  "id": "e3505055-e235-401d-9487-e9e250cc16dd",
  "dataRequirement": [
    {
      "type": "Observation",
      "codeFilter": [
        {
          "path": "code",
          "valueSet": "http://example.com/test-vs"
        },
        {
          "path": "status",
          "code": [{
            "system": "http://hl7.org/fhir/observation-status",
            "code": "final"
          }]
        }
      ]
    }
  ],
  "reasonCode": [
    {
      "coding": [
        {
          "system": "CareGapReasonCodeSystem",
          "code": "IncorectAttribute",
          "display": "Data element had an incorrect attribute value"
        }
      ]
    }
  ],
  "status": "data-required",
  "moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
}
***
**Near Misses** - 
***
