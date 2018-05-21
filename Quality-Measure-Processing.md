Quality measure processing, part of [FHIR's Quality Reporting](http://hl7.org/fhir/cqif/cqif-quality-reporting.html) use case, provides the means for [evaluating quality measures](http://build.fhir.org/ig/cqframework/payerextract/implementation-documentation.html). 

## Usage
 - Build project: `mvn install`
 - Spin up server: `mvn -Djetty.http.port=XXXX jetty:run`
 - [Load resources](https://github.com/DBCG/cqf-ruler/wiki/Resource-Loading) necessary to run your quality measure (including terminology if you do not have access to a terminology service)

### Request Format
{} - required, () - optional

`{BASE}/Measure/{measureID}/$evaluate-measure?(patient=patientID | practitioner=practitionerId)&(reportType=patient | reportType=patient-list | reportType=population)&{periodStart=StartDate}&{periodEnd=EndDate}&(source=URL of Terminology provider)&(user=username for provider auth)&(pass=password for provider auth)`