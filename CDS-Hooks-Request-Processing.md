The [CDS Hooks](http://cds-hooks.org) API offers a standardized request pattern to invoke [clinical decision support](http://hl7.org/fhir/clinicalreasoning-module.html). 

The cqf-ruler currently supports the following hooks:
- [medication-prescribe](http://cds-hooks.org/#medication-prescribe) 
- [patient-view](http://cds-hooks.org/#patient-view)
- [order-review](http://cds-hooks.org/#order-review)(TODO)

## Usage
- Discovery url: `http://measure.eval.kanvix.com/cqf-ruler/cds-services`
- CDS Request: 
  ```
  http://measure.eval.kanvix.com/cqf-ruler/cds-services/{user defined cds service name}
  ```

## Example
TODO
