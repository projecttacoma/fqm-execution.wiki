A [measure’s improvement notation](http://hl7.org/fhir/us/cqfmeasures/2021May/StructureDefinition-measure-cqfm-definitions.html#Measure.improvementNotation) determines whether an increase or decrease in score is the preferred result of the gaps in care calculation. For a positive improvement measure, only patients in the denominator are considered in the calculation.

The following two examples show the output from `fqm-execution`'s gaps in care calculation for measure bundles published in the Connectathon GitHub repository. These examples are both positive improvement measures.

## Gaps in Care Calculation Output for EXM130 Measure

### CLI Command

```
fqm-execution -o gaps -m /path/to/EXM130/measure/bundle.json -p /path/to/EXM130/denominator/patient/bundle.json -s 2019-01-01 -e 2019-12-31 > reports.json
```

For this example, the measure bundle used in the CLI command is the [EXM130-7.3.000 bundle](https://github.com/DBCG/connectathon/blob/28d976d5e2ecf8ffa9badb82964395877323b63f/fhir401/bundles/measure/EXM130-7.3.000/EXM130-7.3.000-bundle.json), and the patient bundle used is the [EXM130-7.3.000 test denominator patient bundle](https://github.com/DBCG/connectathon/blob/28d976d5e2ecf8ffa9badb82964395877323b63f/fhir401/bundles/measure/EXM130-7.3.000/EXM130-7.3.000-files/tests-denom-EXM130-bundle.json). 

In this example, we restrict the starting date to 01/01/2019 and the ending date to 12/31/2019.

### JSON Output
Again, the result of this calculation is a FHIR Bundle containing four resources of type `Composition`, `MeasureReport`, `Patient`, and `DetectedIssue`.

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
      "reference": "Patient/denom-EXM130"
    }],
    "subject": {
      "reference": "Patient/denom-EXM130"
    },
    "date": "2022-01-24T13:48:37.236Z",
    "title": "Gaps in Care Report",
    "status": "preliminary",
    "section": [{
      "title": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130",
      "focus": {
        "reference": "MeasureReport/d68eaf4b-9137-40c8-b683-4759dba127c4"
      },
      "entry": [{
        "reference": "DetectedIssue/69c38db1-a186-49f5-9ab1-a715bf1d60a0"
      }]
    }]
  }
}
```

The `DetectedIssue` resource is as follows:
```json
{
  "resource": {
    "resourceType": "DetectedIssue",
    "id": "69c38db1-a186-49f5-9ab1-a715bf1d60a0",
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
          "reference": "#4dcada98-7168-4c4e-829c-95bdca5f91cf"
        }]
      },
      {
        "detail": [{
          "reference": "#fd2f19bb-4a1b-47b2-ab0b-95d6c1f0255b"
        }]
      },
      {
        "detail": [{
          "reference": "#0ff704de-2da3-44ae-8eea-68916802d7e2"
        }]
      },
      {
        "detail": [{
          "reference": "#86026a55-698b-466e-be7f-e44db43b6ca3"
        }]
      },
      {
        "detail": [{
          "reference": "#9739fc19-1e42-4928-8413-fee449a45343"
        }]
      }
    ],
    "contained": [{
        "resourceType": "GuidanceResponse",
        "id": "4dcada98-7168-4c4e-829c-95bdca5f91cf",
        "dataRequirement": [{
          "type": "Procedure",
          "codeFilter": [{
              "path": "code",
              "valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1020"
            },
            {
              "path": "status",
              "code": [{
                "code": "completed",
                "system": "http://hl7.org/fhir/event-status"
              }]
            }
          ],
          "dateFilter": [{
            "path": "performed.end",
            "valuePeriod": {
              "start": "2009-12-31T00:00:00.000Z",
              "end": "2019-12-31T00:00:00.000Z"
            }
          }]
        }],
        "reasonCode": [{
          "coding": [{
            "system": "CareGapReasonCodeSystem",
            "code": "DateOutOfRange",
            "display": "Key date was not in the expected range",
            "extension": [{
              "url": "ReasonDetail",
              "extension": [{
                  "url": "reference",
                  "valueReference": {
                    "reference": "Procedure/denom-EXM130-2"
                  }
                },
                {
                  "url": "path",
                  "valueString": "performed.end"
                }
              ]
            }]
          }]
        }],
        "status": "data-required",
        "moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
      },
      {
        "resourceType": "GuidanceResponse",
        "id": "fd2f19bb-4a1b-47b2-ab0b-95d6c1f0255b",
        "dataRequirement": [{
          "type": "Observation",
          "codeFilter": [{
              "path": "code",
              "valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.198.12.1011"
            },
            {
              "path": "status",
              "code": [{
                  "code": "final",
                  "system": "http://hl7.org/fhir/observation-status"
                },
                {
                  "code": "amended",
                  "system": "http://hl7.org/fhir/observation-status"
                },
                {
                  "code": "corrected",
                  "system": "http://hl7.org/fhir/observation-status"
                },
                {
                  "code": "preliminary",
                  "system": "http://hl7.org/fhir/observation-status"
                }
              ]
            }
          ],
          "extension": [{
            "url": "http://example.com/dr-value",
            "extension": [{
                "url": "dr-value-attribute",
                "valueString": "value"
              },
              {
                "url": "dr-value-filter",
                "valueString": "not null"
              }
            ]
          }],
          "dateFilter": [{
            "path": "effective",
            "valuePeriod": {
              "start": "2019-01-01T00:00:00.000Z",
              "end": "2019-12-31T00:00:00.000Z"
            }
          }]
        }],
        "reasonCode": [{
          "coding": [{
            "system": "CareGapReasonCodeSystem",
            "code": "NotFound",
            "display": "No Data Element found from Value Set"
          }]
        }],
        "status": "data-required",
        "moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
      },
      {
        "resourceType": "GuidanceResponse",
        "id": "0ff704de-2da3-44ae-8eea-68916802d7e2",
        "dataRequirement": [{
          "type": "Procedure",
          "codeFilter": [{
              "path": "code",
              "valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.198.12.1010"
            },
            {
              "path": "status",
              "code": [{
                "code": "completed",
                "system": "http://hl7.org/fhir/event-status"
              }]
            }
          ],
          "dateFilter": [{
            "path": "performed.end",
            "valuePeriod": {
              "start": "2014-12-31T00:00:00.000Z",
              "end": "2019-12-31T00:00:00.000Z"
            }
          }]
        }],
        "reasonCode": [{
          "coding": [{
            "system": "CareGapReasonCodeSystem",
            "code": "NotFound",
            "display": "No Data Element found from Value Set"
          }]
        }],
        "status": "data-required",
        "moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
      },
      {
        "resourceType": "GuidanceResponse",
        "id": "86026a55-698b-466e-be7f-e44db43b6ca3",
        "dataRequirement": [{
          "type": "Observation",
          "codeFilter": [{
              "path": "code",
              "valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1039"
            },
            {
              "path": "status",
              "code": [{
                  "code": "final",
                  "system": "http://hl7.org/fhir/observation-status"
                },
                {
                  "code": "amended",
                  "system": "http://hl7.org/fhir/observation-status"
                },
                {
                  "code": "corrected",
                  "system": "http://hl7.org/fhir/observation-status"
                },
                {
                  "code": "preliminary",
                  "system": "http://hl7.org/fhir/observation-status"
                }
              ]
            }
          ],
          "extension": [{
            "url": "http://example.com/dr-value",
            "extension": [{
                "url": "dr-value-attribute",
                "valueString": "value"
              },
              {
                "url": "dr-value-filter",
                "valueString": "not null"
              }
            ]
          }],
          "dateFilter": [{
            "path": "effective.end",
            "valuePeriod": {
              "start": "2016-12-31T00:00:00.000Z",
              "end": "2019-12-31T00:00:00.000Z"
            }
          }]
        }],
        "reasonCode": [{
          "coding": [{
            "system": "CareGapReasonCodeSystem",
            "code": "NotFound",
            "display": "No Data Element found from Value Set"
          }]
        }],
        "status": "data-required",
        "moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
      },
      {
        "resourceType": "GuidanceResponse",
        "id": "9739fc19-1e42-4928-8413-fee449a45343",
        "dataRequirement": [{
          "type": "Procedure",
          "codeFilter": [{
              "path": "code",
              "valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1038"
            },
            {
              "path": "status",
              "code": [{
                "code": "completed",
                "system": "http://hl7.org/fhir/event-status"
              }]
            }
          ],
          "dateFilter": [{
            "path": "performed.end",
            "valuePeriod": {
              "start": "2014-12-31T00:00:00.000Z",
              "end": "2019-12-31T00:00:00.000Z"
            }
          }]
        }],
        "reasonCode": [{
          "coding": [{
            "system": "CareGapReasonCodeSystem",
            "code": "NotFound",
            "display": "No Data Element found from Value Set"
          }]
        }],
        "status": "data-required",
        "moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM130"
      }
    ]
  }
}
```

## Gaps in Care Calculation Output for EXM124 Measure

### CLI Command
```
fqm-execution -o gaps -m /path/to/EXM124/measure/bundle.json -p /path/to/EXM124/denominator/patient/bundle.json > reports.json
```
For this example, the measure bundle used in the CLI command is the [EXM124-9.0.000 bundle](https://github.com/DBCG/connectathon/blob/28d976d5e2ecf8ffa9badb82964395877323b63f/fhir401/bundles/measure/EXM124-9.0.000/EXM124-9.0.000-bundle.json), and the patient bundle used is the [EXM124-9.0.000 test denominator patient bundle](https://github.com/DBCG/connectathon/blob/28d976d5e2ecf8ffa9badb82964395877323b63f/fhir401/bundles/measure/EXM124-9.0.000/EXM124-9.0.000-files/tests-denom-EXM124-bundle.json).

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
      "reference": "Patient/denom-EXM124"
    }],
    "subject": {
      "reference": "Patient/denom-EXM124"
    },
    "date": "2022-01-21T16:36:50.634Z",
    "title": "Gaps in Care Report",
    "status": "preliminary",
    "section": [{
      "title": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM124",
      "focus": {
        "reference": "MeasureReport/03a0c39f-869c-4264-803b-6fea34e03097"
      },
      "entry": [{
        "reference": "DetectedIssue/688f0a49-7934-42db-9509-49ca87d524cd"
      }]
    }]
  }
}
```

The `DetectedIssue` resource is as follows:

```json
{
  "resource": {
    "resourceType": "DetectedIssue",
    "id": "688f0a49-7934-42db-9509-49ca87d524cd",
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
          "reference": "#44061d42-5b55-4d33-a606-2fdd51ae703f"
        }]
      },
      {
        "detail": [{
          "reference": "#e89f5c65-cfbd-41bf-ae1f-358b8cd78486"
        }]
      }
    ],
    "contained": [{
        "resourceType": "GuidanceResponse",
        "id": "44061d42-5b55-4d33-a606-2fdd51ae703f",
        "dataRequirement": [{
          "type": "Observation",
          "codeFilter": [{
              "path": "code",
              "valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1017"
            },
            {
              "path": "status",
              "code": [{
                  "code": "final",
                  "system": "http://hl7.org/fhir/observation-status"
                },
                {
                  "code": "amended",
                  "system": "http://hl7.org/fhir/observation-status"
                },
                {
                  "code": "corrected",
                  "system": "http://hl7.org/fhir/observation-status"
                },
                {
                  "code": "preliminary",
                  "system": "http://hl7.org/fhir/observation-status"
                }
              ]
            }
          ],
          "extension": [{
            "url": "http://example.com/dr-value",
            "extension": [{
                "url": "dr-value-attribute",
                "valueString": "value"
              },
              {
                "url": "dr-value-filter",
                "valueString": "not null"
              }
            ]
          }],
          "dateFilter": [{
            "path": "effective.end",
            "valuePeriod": {
              "start": "2016-12-31T00:00:00.000Z",
              "end": "2019-12-31T00:00:00.000Z"
            }
          }]
        }],
        "reasonCode": [{
          "coding": [{
              "system": "CareGapReasonCodeSystem",
              "code": "ValueMissing",
              "display": "Value was missing or null",
              "extension": [{
                "url": "ReasonDetail",
                "extension": [{
                    "url": "reference",
                    "valueReference": {
                      "reference": "Observation/denom-EXM124-3"
                    }
                  },
                  {
                    "url": "path",
                    "valueString": "value"
                  }
                ]
              }]
            },
            {
              "system": "CareGapReasonCodeSystem",
              "code": "ValueMissing",
              "display": "Value was missing or null",
              "extension": [{
                "url": "ReasonDetail",
                "extension": [{
                    "url": "reference",
                    "valueReference": {
                      "reference": "Observation/denom-EXM124-3"
                    }
                  },
                  {
                    "url": "path",
                    "valueString": "effective.end"
                  }
                ]
              }]
            }
          ]
        }],
        "status": "data-required",
        "moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM124"
      },
      {
        "resourceType": "GuidanceResponse",
        "id": "e89f5c65-cfbd-41bf-ae1f-358b8cd78486",
        "dataRequirement": [{
          "type": "Observation",
          "codeFilter": [{
              "path": "code",
              "valueSet": "http://cts.nlm.nih.gov/fhir/ValueSet/2.16.840.1.113883.3.464.1003.110.12.1059"
            },
            {
              "path": "status",
              "code": [{
                  "code": "final",
                  "system": "http://hl7.org/fhir/observation-status"
                },
                {
                  "code": "amended",
                  "system": "http://hl7.org/fhir/observation-status"
                },
                {
                  "code": "corrected",
                  "system": "http://hl7.org/fhir/observation-status"
                },
                {
                  "code": "preliminary",
                  "system": "http://hl7.org/fhir/observation-status"
                }
              ]
            }
          ],
          "extension": [{
            "url": "http://example.com/dr-value",
            "extension": [{
                "url": "dr-value-attribute",
                "valueString": "value"
              },
              {
                "url": "dr-value-filter",
                "valueString": "not null"
              }
            ]
          }],
          "dateFilter": [{
              "path": "effective.start",
              "valuePeriod": {
                "start": "2025-01-01T00:00:00.000Z"
              }
            },
            {
              "path": "effective.end",
              "valuePeriod": {
                "start": "2014-12-31T00:00:00.000Z",
                "end": "2019-12-31T00:00:00.000Z"
              }
            }
          ]
        }],
        "reasonCode": [{
          "coding": [{
            "system": "CareGapReasonCodeSystem",
            "code": "NotFound",
            "display": "No Data Element found from Value Set"
          }]
        }],
        "status": "data-required",
        "moduleUri": "http://hl7.org/fhir/us/cqfmeasures/Measure/EXM124"
      }
    ]
  }
}
```