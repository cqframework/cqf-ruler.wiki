## Overview

The CQF Ruler project provides a [HAPI FHIR Server](https://hapifhir.io/docs/server_jpa.html) preconfigured with plugins for various [FHIR](https://www.hl7.org/fhir/) related functionality.

Collectively, the CQF Ruler is:

* A FHIR-based Clinical Data Repository accessible via the FHIR [REST API](https://www.hl7.org/fhir/http.html)
* A [CDS Hooks](http://cds-hooks.org) based clinical decision support service
* A [CQL](https://cql.hl7.org/) evaluation service
* A Knowledge Artifact Repository
* A Terminology Service
* An implementation of the FHIR [Clinical Reasoning Module](http://hl7.org/fhir/clinicalreasoning-module.html).
* An implementation of various other FHIR IGs such as DEQM, GIC.

In short, it's a one-stop shop for all things related to FHIR Clinical Reasoning.

The CQF Ruler can:

* Perform [Quality Measure Processing](https://build.fhir.org/ig/HL7/cqf-measures/)
  * Patient-level
  * Practitioner-level
  * Population-level
* Perform [DEQM Operations](http://build.fhir.org/ig/HL7/davinci-deqm/operations.html)
  * $submit-data
  * $data-requirements
  * $collect-data
* Perform [CDS Hooks Request](http://cds-hooks.org) Processing
* Perform GIC Operations
* [$apply](http://hl7.org/fhir/plandefinition-operations.html#12.14.10.1.1) PlanDefinitions
* [$apply](http://hl7.org/fhir/activitydefinition-operations.html#12.13.10.1.1) ActivityDefinitions
* Evaluate CQL
* And *more* as the list of plugins grow!

Visit the pages linked in the sidebar for more information.

## Deployment

See the [Deployment](/Deployment) page for more information.

## Architecture

See the [Architecture](/Architecture) page for more information.

## Migrating from Prior Versions

CQF Ruler 0.5.0+ contains major breaking changes. See the [Migration Guide](/Migration-Guide) for guidance on how to update.
