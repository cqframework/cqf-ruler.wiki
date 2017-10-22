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
### Run CDC Opioid Guidance from CDS Sandbox
- Visit http://sandbox.cds-hooks.org
- Change Patient to Patient-12214
- Click Add CDS Service from the CDS Services dropdown
  - Use the following discovery endpoint: 
    ```
    http://measure.eval.kanvix.com/cqf-ruler/cds-services
    ```
- Click the Rx View button
- If not already selected, click on the `cdc-opioid-guidance` service in the CDS Service Exchange view
- Select a medication in the Rx View
  - Try Oxycodone Hydrochloride 10 mg for a warning or Oxycodone Hydrochloride 5 mg for success.