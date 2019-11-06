# $cpg-next-step
The focus of the cpg-next-step operation is to provide clinical decision support using the Questionnaire and QuestionnaireResponse FHIR resources. The operation is triggered by POSTing a QuestionnaireResponse resource, which references the Questionnaire that holds the necessary questions to be answered by the user, to the operation with a status of 'in-progress'.

## Usage
POST {fhirServerBase}/QuestionnaireResponse/$cpg-next-step

BODY: ```{ "resourceType": "QuestionnaireResponse", "status": "in-progress", "questionnaire": "Questionnaire/<questionnaireId>", ... }```

<questionnaireId> - The id of the Questionnaire that you would like to complete. (A Questionnaire Resource with this id must exist on the server)

## 


http://localhost:8080/cqf-ruler-dstu3/fhir/Measure/measure-exm124-FHIR/$cpg-next-step