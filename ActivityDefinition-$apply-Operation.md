The ActivityDefinition $apply operation returns a resource, which is specified by the ActivityDefinition.kind property. In addition, any dynamicValues are resolved and populated in the returned resource.

## Usage
- Locally
  - Build project: `mvn install`
  - Spin up server: `mvn -Djetty.http.port=XXXX jetty:run`
  - Load the ActivityDefinition and any libraries it references.
  - Make request: `http://localhost:8080/cqf-ruler/baseDstu3/ActivityDefinition/ID/$apply`
- Remotely
  - Load the ActivityDefinition and any libraries it references into http://measure.eval.kanvix.com/cqf-ruler/baseDstu3.
  - Make request: `http://measure.eval.kanvix.com/cqf-ruler/baseDstu3/ActivityDefinition/ID/$apply`

## Example
- Load the following files into your local cqf-ruler implementation or the publicly available server:
  - [Library](https://raw.githubusercontent.com/DBCG/cqf-ruler/master/src/test/resources/org/opencds/cqf/activitydefinition-apply-library.json)
  - [ActivityDefinition](https://raw.githubusercontent.com/DBCG/cqf-ruler/master/src/test/resources/org/opencds/cqf/activitydefinition-apply.json)
- GET `http://measure.eval.kanvix.com/cqf-ruler/baseDstu3/ActivityDefinition/ad-apply-example/$apply`
- You should get the following response:
  ```
  {
    "resourceType": "ProcedureRequest",
    "status": "draft",
    "intent": "order",
    "doNotPerform": true,
    "code": {
      "coding": [
        {
          "system": "http://snomed.info/sct",
          "code": "303653007",
          "display": "Computed tomography of head"
        }
      ]
    }
  }
  ```