This quality evaluation walkthrough will use the following test patient:

[denom-cms124-stu3](https://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/Patient/denom-cms124-stu3)

First, take a look at the Cervical Cancer Screening measure definition as loaded in the server:

[Cervical Cancer Screening Measure](http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/Measure/measure-exm124-FHIR3)

The Measure resource specifies the CQL expressions to use for the various population criteria, providing the structure for the measure:

[Initial Population](https://github.com/DBCG/connectathon/blob/master/fhir3/cql/EXM124_FHIR3-7.2.000.cql#L103)

[Denominator](https://github.com/DBCG/connectathon/blob/master/fhir3/cql/EXM124_FHIR3-7.2.000.cql#L60)

[Numerator](https://github.com/DBCG/connectathon/blob/master/fhir3/cql/EXM124_FHIR3-7.2.000.cql#L56)

For the numerator, the measure is looking for the presence of at least one of several types of qualifying tests. For example, evidence of a pap test. This is determined by looking for procedures that have a code in a value set of known pap test result codes:

[Pap Test Valueset](http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1017)

This value set is available from terminology servers, and can also be loaded locally for offline evaluation. The request for procedures in this value set for this patient returns no results:

[Procedure in the pap test value set](http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/Procedure?patient=denom-cms124-stu3&code:in=2.16.840.1.113883.3.464.1003.108.12.1017)

As a result, the patient is in the numerator, as seen in the result of evaluating the measure:

[CCS Measure Evaluation](http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/Measure/measure-exm124-FHIR3/$evaluate-measure?patient=denom-cms124-stu3&periodStart=2019-01&periodEnd=2019-12)

To evaluate the measure for the entire population available on the server, omit the patient parameter:

[CCS Measure Evaluation - Population](http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/Measure/measure-exm124-FHIR3/$evaluate-measure?periodStart=2019-01&periodEnd=2019-12) (NOTE: This can take some time...)

