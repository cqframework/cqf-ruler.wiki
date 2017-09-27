The CQF Ruler is an implementation of FHIR's [Clinical Reasoning Module](http://hl7.org/fhir/clinicalreasoning-module.html) and serves as a knowledge artifact repository and clinical decision support service.

The CQF Ruler provides support for the following:
 - Quality Measure Processing ([Quality Reporting](http://hl7.org/fhir/cqif/cqif-quality-reporting.html))
 - [CDS Hooks Request](http://cds-hooks.org) Processing 
 - Publicly available FHIR Server (using [HAPI JPA Server](http://hapifhir.io/doc_jpa.html))
 - PlanDefinition [$apply](http://hl7.org/fhir/plandefinition-operations.html#12.14.10.1.1) operation
 - ActivityDefinition [$apply](http://hl7.org/fhir/activitydefinition-operations.html#12.13.10.1.1) operation
 - Narrative generation for selected resources
 - [Resource loading](https://github.com/DBCG/cqf-ruler/tree/master/src/main/resources/md/load_resources.md) (file->server and server-server)
 - Excel spreadsheet to FHIR ValueSet conversion
 - CQL Execution Service