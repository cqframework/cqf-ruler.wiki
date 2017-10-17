The PlanDefinition [$apply](http://hl7.org/fhir/plandefinition-operations.html#apply) operation iterates through a PlanDefinition's actions and dynamically creates a [CarePlan](http://hl7.org/fhir/careplan.html) based on the action's condition criteria.

## Usage
- Locally
  - Build project: `mvn install`
  - Spin up server: `mvn -Djetty.http.port=XXXX jetty:run`
  - Load the PlanDefinition and any resources it references.
  - Make request: 
    ```
    http://localhost:8080/cqf-ruler/baseDstu3/PlanDefinition/ID/$apply
    ```
- Remotely
  - Load the PlanDefinition and any resources it references into http://measure.eval.kanvix.com/cqf-ruler/baseDstu3.
  - Make request: 
    ```
    http://measure.eval.kanvix.com/cqf-ruler/baseDstu3/PlanDefinition/ID/$apply
    ```

## Example
- Load the following files into your local cqf-ruler implementation or the publicly available server:
  - [Library](https://raw.githubusercontent.com/DBCG/cqf-ruler/master/src/test/resources/org/opencds/cqf/plandefinition-apply-library.json)
  - [PlanDefinition](https://raw.githubusercontent.com/DBCG/cqf-ruler/master/src/test/resources/org/opencds/cqf/plandefinition-apply.json)
- GET `[Base]/PlanDefinition/apply-example/$apply`
- You should get the following response:
  ```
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