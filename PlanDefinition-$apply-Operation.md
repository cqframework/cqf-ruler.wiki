The PlanDefinition [$apply](http://hl7.org/fhir/plandefinition-operations.html#apply) operation iterates through a PlanDefinition's actions and dynamically creates a [CarePlan](http://hl7.org/fhir/careplan.html) based on the action's condition criteria.

## Usage

- Locally
  - Load the PlanDefinition and any resources it references. This includes Libraries, ValueSets and any other knowledge artifact content.
  - Make request:

    <http://localhost:8080/fhir/PlanDefinition/ID/$apply>

- Remotely
  - Load the PlanDefinition and any resources it references into <https://cloud.alphora.com/sandbox/r4/cqm/fhir>.
  - Make request:

    <https://cloud.alphora.com/sandbox/r4/cqm/fhir/PlanDefinition/ID/$apply>

## Example

- Load the following files into your local cqf-ruler implementation or the publicly available server:
  - [Library](https://raw.githubusercontent.com/DBCG/cqf-ruler/master/src/test/resources/org/opencds/cqf/plandefinition-apply-library.json)
  - [PlanDefinition](https://raw.githubusercontent.com/DBCG/cqf-ruler/master/src/test/resources/org/opencds/cqf/plandefinition-apply.json)
- GET `[Base]/PlanDefinition/apply-example/$apply`
- You should get the following response:

  ```json
  {
    "resourceType": "CarePlan",
    "definition": [
      {
        "reference": "apply-example"
      }
    ],
    "status": "draft",
    "title": "This is a dynamic definition!"
  }
  ```
