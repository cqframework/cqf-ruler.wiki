Quality measure processing, part of [FHIR's Quality Reporting](http://build.fhir.org/clinicalreasoning-quality-reporting.html#14.6) use case, provides the means for [evaluating quality measures](http://build.fhir.org/clinicalreasoning-quality-reporting.html#invoking-measures). 

## Usage
 - Build project: `mvn install`
 - Spin up server: `mvn -Djetty.http.port=XXXX jetty:run`
 - [Load resources](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading) necessary to run your quality measure (including terminology if you do not have access to a terminology service)

### Request Format
{} - required, () - optional

`{BASE}/Measure/{measureID}/$evaluate-measure?(patient=patientID | practitioner=practitionerId)&(reportType=patient | reportType=patient-list | reportType=population)&{periodStart=StartDate}&{periodEnd=EndDate}&(source=URL of Terminology provider)&(user=username for provider auth)&(pass=password for provider auth)`

## Examples

The following example screening measures can be found in the [Quality Measure Implementation Guide](http://build.fhir.org/ig/HL7/cqf-measures/index.html).

### Breast Cancer Screening (EXM125)
For reference: [CQL Source](https://github.com/HL7/cqf-measures/blob/master/pages/cql/EXM125_FHIR-7.2.000.cql)

Steps to run:
1. Load the [FHIR Library](https://github.com/HL7/cqf-measures/blob/master/resources/library/library-exm125-FHIR.json) resource. If you need guidance on how to load resources, refer to the [Resource Loading](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading) section of this wiki.
1. Load the [FHIR Measure](https://github.com/HL7/cqf-measures/blob/master/resources/measure/measure-exm125-FHIR.json) resource.
1. Load necessary terminology (CodeSystems and ValueSets - may be provided upon request) 
1. Load test data (resources associated with test patients - may be provided upon request)
1. Run the measure using the request format outlined above. For example the following is a request for a patient-level evaluation:
  - `{BASE}/Measure/measure-exm125-FHIR/$evaluate-measure?patient=Patient/example&periodStart=2018-01-01&periodEnd=2018-12-31`

TODO: Add link to test in the test suite repository when added

### Colorectal Cancer Screening (EXM130)
For reference: [CQL Source](https://raw.githubusercontent.com/HL7/cqf-measures/master/resources/measure/measure-exm130-FHIR.json)

Steps to run:
1. Load the [FHIR Library](https://github.com/HL7/cqf-measures/blob/master/resources/library/library-exm130-FHIR.json) resource. If you need guidance on how to load resources, refer to the [Resource Loading](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading) section of this wiki.
1. Load the [FHIR Measure](https://github.com/HL7/cqf-measures/blob/master/resources/measure/measure-exm130-FHIR.json) resource.
1. Load necessary terminology (CodeSystems and ValueSets - may be provided upon request) 
1. Load test data (resources associated with test patients - may be provided upon request)
1. Run the measure using the request format outlined above. For example the following is a request for a practitioner-level (patient-list) evaluation:
  - `{BASE}/Measure/measure-exm130-FHIR/$evaluate-measure?practitioner=Practitioner/example&periodStart=2018-01-01&periodEnd=2018-12-31`

TODO: Add link to test in the test suite repository when added

### Cervical Cancer Screening (EXM124)
For reference: [CQL Source](https://github.com/HL7/cqf-measures/blob/master/pages/cql/EXM124_FHIR-7.2.000.cql)

Steps to run:
1. Load the [FHIR Library](https://github.com/HL7/cqf-measures/blob/master/resources/library/library-exm124-FHIR.json) resource. If you need guidance on how to load resources, refer to the [Resource Loading](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading) section of this wiki.
1. Load the [FHIR Measure](https://github.com/HL7/cqf-measures/blob/master/resources/measure/measure-exm124-FHIR.json) resource.
1. Load necessary terminology (CodeSystems and ValueSets - may be provided upon request) 
1. Load test data (resources associated with test patients - may be provided upon request)
1. Run the measure using the request format outlined above. For example the following is a request for a practitioner-level (patient-list) evaluation:
  - `{BASE}/Measure/measure-exm124-FHIR/$evaluate-measure?practitioner=Practitioner/example&periodStart=2018-01-01&periodEnd=2018-12-31`

TODO: Add link to test in the test suite repository when added