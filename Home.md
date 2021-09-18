The CQF Ruler is an implementation of FHIR's [Clinical Reasoning Module](http://hl7.org/fhir/clinicalreasoning-module.html), built on top of the [HAPI FHIR Server](https://hapifhir.io/docs/server_jpa.html). The CQF Ruler functions as a clinical data repository, a clinical decision support service, a knowledge artifact repository, and a cql evaluation service.

More details about the CQF Ruler's internal design can be found on the architecture page.

The CQF Ruler provides support for the following (visit pages in sidebar for more information):
 - FHIR Server (using [HAPI JPA Server](https://hapifhir.io/docs/server_jpa.html))
 - [Quality Measure Processing](https://build.fhir.org/ig/HL7/cqf-measures/)
   - Patient-level
   - Practitioner-level
   - Population-level
 - [FHIR DEQM Operations](http://build.fhir.org/ig/HL7/davinci-deqm/operations.html)
   - $submit-data
   - $data-requirements
   - $collect-data
 - [CDS Hooks Request](http://cds-hooks.org) Processing 
 - PlanDefinition [$apply](http://hl7.org/fhir/plandefinition-operations.html#12.14.10.1.1) operation
 - ActivityDefinition [$apply](http://hl7.org/fhir/activitydefinition-operations.html#12.13.10.1.1) operation
 - Narrative generation for selected resources
 - Bulk Data Import/Export
 - Resource loading (file->server and server->server)
 - CQL Execution Service