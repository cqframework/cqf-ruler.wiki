Care Gaps specification: <http://build.fhir.org/ig/HL7/davinci-deqm/>.

* Info: <http://build.fhir.org/ig/HL7/davinci-deqm/#gaps-in-care-reporting-scenarios>
* Details: <http://build.fhir.org/ig/HL7/davinci-deqm/gaps-in-care-reporting.html>
* Example scenarios: <http://build.fhir.org/ig/HL7/davinci-deqm/gaps-examples.html>
* $care-gaps operation: <http://build.fhir.org/ig/HL7/davinci-deqm/OperationDefinition-care-gaps.html>
* Example resources: <http://build.fhir.org/ig/HL7/davinci-deqm/all-examples.html> (everything prefaced with "Gaps")

Care Gaps (DEQM) IG repository: <https://github.com/HL7/davinci-deqm.git>

Reference Implementation repository: <https://github.com/DBCG/cqf-ruler>

* $care-gaps STU3: <https://github.com/DBCG/cqf-ruler/blob/master/dstu3/src/main/java/org/opencds/cqf/dstu3/providers/MeasureOperationsProvider.java>
* $care-gaps R4: <https://github.com/DBCG/cqf-ruler/blob/master/r4/src/main/java/org/opencds/cqf/r4/providers/MeasureOperationsProvider.java>

Reference Implementation backlog: <https://github.com/DBCG/cqf-ruler/projects/1>

* CQF Ruler issues in the "Gaps in Care" project
* "Da Vinci GIC" tag

Reference Implementation endpoint: <http://gic-sandbox.alphora.com/fhir/>

Testing: <https://touchstone.aegis.net/touchstone/>

* create a user and request to join the Da Vinci Organization
* Test Scenarios: <https://touchstone.aegis.net/touchstone/testdefinitions?selectedTestGrp=/FHIRSandbox/DaVinci/FHIR4-0-1-DEQM-GIC/Care-Gaps-3-0-0/04-Parameters&activeOnly=false&contentEntry=TEST_SCRIPTS>
* Uses the Reference Implementation endpoint (above)

Test Plan Template: <https://confluence.hl7.org/display/DVP/%24care-gaps+Test+Plan+Template>

Touchstone tests:

* <https://github.com/HL7/davinci-deqm.git>, branch = touchstone (temporarily)
* Data: input\tests\Scenarios
* Test Scenarios: input\tests\Touchstone\FHIRSandbox\DaVinci\FHIR4-0-1-DEQM-GIC\Care-Gaps-3-0-0\04-Parameters

Example: <https://cloud.alphora.com/sandbox/r4/gic/fhir/Measure/$care-gaps?periodStart=2019-01-01&periodEnd=2019-12-31&status=open-gap&status=closed-gap&measureId=measure-EXM130-7.3.000&subject=Patient/caregaps-parameters-standard>
