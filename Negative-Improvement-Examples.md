A [measure’s improvement notation](http://hl7.org/fhir/us/cqfmeasures/2021May/StructureDefinition-measure-cqfm-definitions.html#Measure.improvementNotation) determines whether an increase or decrease in score is the preferred result of the gaps in care calculation. For a negative improvement measure, patients in the numerator are considered in the calculation.

The following two examples show the output from `fqm-execution`'s gaps in care calculation for measure bundles published in the Connectathon GitHub repository. These examples are both negative improvement measures.

## Gaps in Care Calculation Output for EXM506 Measure

### CLI Command
```
fqm-execution -o gaps -m /path/to/EXM506/measure/bundle.json -p /path/to/EXM506/numerator/patient/bundle.json -s 2019-01-01 -e 2019-12-31 > reports.json
```

For this example, the measure bundle used in the CLI command is the [EXM506-2.2.000 bundle](https://github.com/DBCG/connectathon/blob/master/fhir401/bundles/measure/EXM506-2.2.000/EXM506-2.2.000-bundle.json), and the patient bundle used is the [EXM506-2.2.000 test numerator patient bundle](https://github.com/DBCG/connectathon/blob/master/fhir401/bundles/measure/EXM506-2.2.000/EXM506-2.2.000-files/tests-numer-EXM506-bundle.json).

In this example, we restrict the starting date to 01/01/2019 and the ending date to 12/31/2019.

### JSON Output
The result of this calculation is a FHIR Bundle containing four resources of type `Composition`, `MeasureReport`, `Patient`, and `DetectedIssue`.

The `Composition` resource is as follows:
```json
{
  "resourceType": "Composition",
  "type": {
    "coding": [
      {
        "system": "http://hl7.org/fhir/us/davinci-deqm/CodeSystem/gaps-doc-type",
        "code": "gaps-doc",
        "display": "Gaps in Care Report"
      }
    ]
  },
  "author": [
    {
      "reference": "Patient/numer-EXM506"
    }
  ],
  "subject": {
    "reference": "Patient/numer-EXM506"
  },
  "date": "2022-03-23T17:26:29.939Z",
  "title": "Gaps in Care Report",
  "status": "preliminary",
  "section": [
    {
      "title": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM506",
      "focus": {
        "reference": "MeasureReport/f118119d-db32-461c-a599-6491b8ad7e4f"
      },
      "entry": [
        {
          "reference": "DetectedIssue/4c6f2cbe-d99d-4119-8248-3374a824388d"
        },
        {
          "reference": "DetectedIssue/dc459863-9638-4b72-b520-70907de7fe6f"
        }
      ]
    }
  ]
}
```

The two `DetectedIssue` resources are as follows:
```json
{
  "resourceType": "DetectedIssue",
  "id": "4c6f2cbe-d99d-4119-8248-3374a824388d",
  "status": "final",
  "code": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/detectedissue-category",
        "code": "care-gap",
        "display": "Gap in Care Detected"
      }
    ]
  },
  "evidence": [
    {
      "detail": [
        {
          "reference": "#ee6fa868-aa27-4e32-94a0-d2aeed10cb98"
        }
      ]
    }
  ],
  "contained": [
    {
      "resourceType": "GuidanceResponse",
      "id": "ee6fa868-aa27-4e32-94a0-d2aeed10cb98",
      "dataRequirement": [
        {
          "type": "Encounter",
          "codeFilter": [
            {
              "path": "code",
              "valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.666.5.307"
            },
            {
              "path": "status",
              "code": [
                {
                  "code": "finished",
                  "system": "http://hl7.org/fhir/encounter-status"
                }
              ]
            }
          ]
        }
      ],
      "reasonCode": [
        {
          "coding": [
            {
              "system": "CareGapReasonCodeSystem",
              "code": "Present",
              "display": "Data Element is Present"
            }
          ]
        }
      ],
      "status": "data-required",
      "moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM506"
    }
  ]
}
```

``` json
{
  "resourceType": "DetectedIssue",
  "id": "dc459863-9638-4b72-b520-70907de7fe6f",
  "status": "final",
  "code": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/detectedissue-category",
        "code": "care-gap",
        "display": "Gap in Care Detected"
      }
    ]
  },
  "evidence": [
    {
      "detail": [
        {
          "reference": "#cc82adba-e702-4164-a90e-49315ba1a730"
        }
      ]
    }
  ],
  "contained": [
    {
      "resourceType": "GuidanceResponse",
      "id": "cc82adba-e702-4164-a90e-49315ba1a730",
      "dataRequirement": [
        {
          "type": "Encounter",
          "codeFilter": [
            {
              "path": "code",
              "valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.666.5.307"
            },
            {
              "path": "status",
              "code": [
                {
                  "code": "finished",
                  "system": "http://hl7.org/fhir/encounter-status"
                }
              ]
            }
          ]
        }
      ],
      "reasonCode": [
        {
          "coding": [
            {
              "system": "CareGapReasonCodeSystem",
              "code": "Present",
              "display": "Data Element is Present"
            }
          ]
        }
      ],
      "status": "data-required",
      "moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM506"
    }
  ]
}
```