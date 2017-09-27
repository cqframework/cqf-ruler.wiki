Quality measure processing, part of [FHIR's Quality Reporting](http://hl7.org/fhir/cqif/cqif-quality-reporting.html) use case, provides the means for [evaluating quality measures](http://build.fhir.org/ig/cqframework/payerextract/implementation-documentation.html). 

### Usage
 - Build project: `mvn install`
 - Spin up server: `mvn -Djetty.http.port=XXXX jetty:run`
 - [Load resources](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading) necessary to run your quality measure (including terminology if you do not have access to a terminology service)

### Request Format
{} - required, () - optional

```
{BASE}/Measure/{measureID}/$evaluate?{patient=patientID}&{startperiod=StartDate}&{endPeriod=EndDate}&(source=URL of Terminology provider)&(user=username for provider auth)&(pass=password for provider auth)
```

### Example
Copy and paste the following GET request into a web browser or HTTP client (like [Postman](https://www.getpostman.com/docs/postman/sending_api_requests/requests)):

```
http://measure.eval.kanvix.com/cqf-ruler/baseDstu3/Measure/col/$evaluate?patient=Patient-12214&startPeriod=2014-01-01&endPeriod=2014-12-31
```

You should get a response similar to the following:
```
{
  "resourceType": "MeasureReport",
  "contained": [
    {
      "resourceType": "Bundle",
      "id": "171b9449-f9dd-467b-a070-d64776173401",
      "type": "collection",
      "entry": [
        {
          "fullUrl": "Procedure/Procedure-9/_history/61",
          "resource": {
            "resourceType": "Procedure",
            "id": "Procedure-9",
            "meta": {
              "versionId": "61",
              "lastUpdated": "2017-09-27T16:52:17.944-06:00"
            },
            "extension": [
              {
                "url": "http://mihin.org/fhir/templateId",
                "valueString": "2.16.840.1.113883.10.20.24.3.64"
              },
              {
                "url": "http://mihin.org/fhir/templateId",
                "valueString": "2.16.840.1.113883.10.20.22.4.14"
              }
            ],
            "identifier": [
              {
                "system": "http://hl7.org/fhir/identifier",
                "value": "1.3.6.1.4.1.115:579f4eb5aeac500a550c5c7b"
              }
            ],
            "status": "completed",
            "category": {
              "coding": [
                {
                  "system": "http://snomed.info/sct",
                  "code": "387713003",
                  "display": "Surgical Procedure"
                }
              ]
            },
            "code": {
              "coding": [
                {
                  "system": "http://snomed.info/sct",
                  "code": "36192008"
                }
              ],
              "text": "Procedure, Performed: Total Colectomy"
            },
            "subject": {
              "reference": "Patient/Patient-12214",
              "display": "2  N Geriatric Jr"
            },
            "performedPeriod": {
              "start": "2010-10-12T06:00:00-04:00",
              "end": "2010-10-12T08:15:00-04:00"
            },
            "performer": [
              {
                "role": {
                  "coding": [
                    {
                      "system": "http://hl7.org/fhir/ValueSet/performer-role",
                      "code": "112247003",
                      "display": "Medical doctor (occupation)"
                    }
                  ]
                },
                "actor": {
                  "reference": "Practitioner/Practitioner-12208",
                  "display": "Jay McCann Sawyer MD"
                }
              }
            ]
          }
        },
        {
          "fullUrl": "Condition/Condition-13/_history/61",
          "resource": {
            "resourceType": "Condition",
            "id": "Condition-13",
            "meta": {
              "versionId": "61",
              "lastUpdated": "2017-09-27T16:52:18.048-06:00"
            },
            "extension": [
              {
                "url": "http://mihin.org/fhir/templateId",
                "valueString": "2.16.840.1.113883.10.20.22.4.3"
              },
              {
                "url": "http://mihin.org/fhir/templateId",
                "valueString": "2.16.840.1.113883.10.20.24.3.137"
              }
            ],
            "clinicalStatus": "active",
            "verificationStatus": "confirmed",
            "category": [
              {
                "coding": [
                  {
                    "system": "http://hl7.org/fhir/condition-category",
                    "code": "diagnosis",
                    "display": "Diagnosis"
                  }
                ],
                "text": "This is a judgment made by a healthcare provider that the patient has a particular disease or condition"
              }
            ],
            "code": {
              "coding": [
                {
                  "system": "http://snomed.info/sct",
                  "code": "363414004"
                }
              ],
              "text": "Diagnosis: Malignant Neoplasm Of Colon"
            },
            "subject": {
              "reference": "Patient/Patient-12214",
              "display": "2  N Geriatric Jr"
            },
            "asserter": {
              "reference": "Practitioner/Practitioner-12208",
              "display": "Jay McCann Sawyer MD"
            }
          }
        }
      ]
    }
  ],
  "type": "individual",
  "measure": {
    "reference": "Measure/col"
  },
  "patient": {
    "reference": "Patient/Patient-12214"
  },
  "period": {
    "start": "2001-01-01T00:00:00-07:00",
    "end": "2015-03-01T00:00:00-07:00"
  },
  "group": [
    {
      "identifier": {
        "value": "in-demographic"
      },
      "population": [
        {
          "count": 0
        }
      ]
    },
    {
      "identifier": {
        "value": "history-of-colorectal-cancer"
      },
      "population": [
        {
          "count": 1
        }
      ]
    },
    {
      "identifier": {
        "value": "history-of-total-colectomy"
      },
      "population": [
        {
          "count": 1
        }
      ]
    },
    {
      "identifier": {
        "value": "colonoscopy-performed"
      },
      "population": [
        {
          "count": 0
        }
      ]
    },
    {
      "identifier": {
        "value": "colonoscopy-results"
      },
      "population": [
        {
          "count": 0
        }
      ]
    },
    {
      "identifier": {
        "value": "sigmoidoscopy-procedure"
      },
      "population": [
        {
          "count": 0
        }
      ]
    },
    {
      "identifier": {
        "value": "sigmoidoscopy-observation"
      },
      "population": [
        {
          "count": 0
        }
      ]
    },
    {
      "identifier": {
        "value": "fobt-procedure"
      },
      "population": [
        {
          "count": 0
        }
      ]
    },
    {
      "identifier": {
        "value": "fobt-observation"
      },
      "population": [
        {
          "count": 0
        }
      ]
    }
  ],
  "evaluatedResources": {
    "reference": "#171b9449-f9dd-467b-a070-d64776173401"
  }
}
```