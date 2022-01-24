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
  "resource": {
    "resourceType": "Composition",
    "type": {
      "coding": [{
        "system": "http://hl7.org/fhir/us/davinci-deqm/CodeSystem/gaps-doc-type",
        "code": "gaps-doc",
        "display": "Gaps in Care Report"
      }]
    },
    "author": [{
      "reference": "Patient/numer-EXM506"
    }],
    "subject": {
      "reference": "Patient/numer-EXM506"
    },
    "date": "2022-01-24T13:56:20.493Z",
    "title": "Gaps in Care Report",
    "status": "preliminary",
    "section": [{
      "title": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM506",
      "focus": {
        "reference": "MeasureReport/1dbfdc50-9323-4258-8dec-a985ed96fd95"
      },
      "entry": [{
          "reference": "DetectedIssue/7ed4d15f-475f-4678-be95-de27aef27720"
        },
        {
          "reference": "DetectedIssue/26c4eb92-9b21-4115-b062-f86d56ef6536"
        }
      ]
    }]
  }
}
```

The `DetectedIssue` resource is as follows:
```json
{
  "resource": {
    "resourceType": "DetectedIssue",
    "id": "7ed4d15f-475f-4678-be95-de27aef27720",
    "status": "final",
    "code": {
      "coding": [{
        "system": "http://terminology.hl7.org/CodeSystem/detectedissue-category",
        "code": "care-gap",
        "display": "Gap in Care Detected"
      }]
    },
    "evidence": [{
      "detail": [{
        "reference": "#8c8fec63-3ddc-467b-94a2-be36b4f0a4e8"
      }]
    }],
    "contained": [{
      "resourceType": "GuidanceResponse",
      "id": "8c8fec63-3ddc-467b-94a2-be36b4f0a4e8",
      "dataRequirement": [{
        "type": "Encounter",
        "codeFilter": [{
            "path": "code",
            "valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.666.5.307"
          },
          {
            "path": "status",
            "code": [{
              "code": "finished",
              "system": "http://hl7.org/fhir/encounter-status"
            }]
          }
        ]
      }],
      "reasonCode": [{
        "coding": [{
          "system": "CareGapReasonCodeSystem",
          "code": "Present",
          "display": "Data element was found"
        }]
      }],
      "status": "data-required",
      "moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM506"
    }]
  }
}, {
  "resource": {
    "resourceType": "DetectedIssue",
    "id": "26c4eb92-9b21-4115-b062-f86d56ef6536",
    "status": "final",
    "code": {
      "coding": [{
        "system": "http://terminology.hl7.org/CodeSystem/detectedissue-category",
        "code": "care-gap",
        "display": "Gap in Care Detected"
      }]
    },
    "evidence": [{
      "detail": [{
        "reference": "#bf9418da-72a8-4996-88f7-b423e0a3d27c"
      }]
    }],
    "contained": [{
      "resourceType": "GuidanceResponse",
      "id": "bf9418da-72a8-4996-88f7-b423e0a3d27c",
      "dataRequirement": [{
        "type": "Encounter",
        "codeFilter": [{
            "path": "code",
            "valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.666.5.307"
          },
          {
            "path": "status",
            "code": [{
              "code": "finished",
              "system": "http://hl7.org/fhir/encounter-status"
            }]
          }
        ]
      }],
      "reasonCode": [{
        "coding": [{
          "system": "CareGapReasonCodeSystem",
          "code": "Present",
          "display": "Data element was found"
        }]
      }],
      "status": "data-required",
      "moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM506"
    }]
  }
}
```


## Gaps in Care Calculation Output for ___ Measure

### CLI Command
```
fqm-execution -o gaps -m /path/to/EXM___/measure/bundle.json -p /path/to/EXM___/numerator/patient/bundle.json > reports.json
```

### JSON Output