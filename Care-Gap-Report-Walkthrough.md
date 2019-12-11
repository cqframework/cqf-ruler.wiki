This walkthrough builds on the [Quality Measure Evaluation Walkthrough](Quality-Measure-Evaluation-Walkthrough), using the same patient:

[denom-cms124-stu3](https://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/Patient/denom-cms124-stu3)

And the same CCS Measure Evaluation Result:

[CCS Measure Evaluation](http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/Measure/measure-exm124-FHIR3/$evaluate-measure?patient=denom-cms124-stu3&periodStart=2019-01&periodEnd=2019-12)

Consider another Preventive Care and Screening Measure:

[Breast Cancer Screening](http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/Measure/measure-exm125-FHIR3)

Here again, the Measure resource identifies CQL expressions that define the population criteria for the measure:

[Initial Population](https://github.com/DBCG/connectathon/blob/master/fhir3/cql/EXM125_FHIR3-7.2.000.cql#L108)

[Denominator](https://github.com/DBCG/connectathon/blob/master/fhir3/cql/EXM125_FHIR3-7.2.000.cql#L54)

[Numerator](https://github.com/DBCG/connectathon/blob/master/fhir3/cql/EXM125_FHIR3-7.2.000.cql#L94)

In this measure, the numerator is looking for a mammography procedure. Again, the measure uses a value set to identify known codes identifying mammography procedures. Note the use of a "grouping" value set here:

[Mammography Valueset](http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/ValueSet/2.16.840.1.113883.3.464.1003.108.12.1018)

It is a best-practice in value set development to draw codes from a single code system, rather than multiple code systems, and then use a "grouping" value set to bring multiple code systems together.

The query for Procedure for this patient in the Mammography value set returns no results:

[Procedure in Mammography](http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/Procedure?patient=denmom-cms-124-stu3&code:in=2.16.840.1.113883.3.464.1003.108.12.1018)

As a result, the patient is not in the numerator, as shown in the result of the BCS evaluation:

[BCS Measure Evaluation](http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/Measure/measure-exm125-FHIR3/$evaluate-measure?patient=denom-cms-124-stu3&periodStart=2019-01&periodEnd=2019-12)

Both of these measures, BCS and CCS, are "Preventive Care and Screening" measures, as indicated with the "topic" element in each Measure. We can search for all measures in this category:

[Preventive Care and Screening Measures](http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/Measure?topic:text=Preventive%20Care%20and%20Screening)

Which is what the $care-gaps operation does:

[Care Gaps Operation](http://cqm-sandbox.alphora.com/cqf-ruler-dstu3/fhir/Measure/$care-gaps?patient=denom-cms-124-stu3&topic=Preventive%20Care%20and%20Screening&periodStart=2019-01&periodEnd=2019-12)

The result of this operation is a document containing an entry for each Measure where the patient is, according to the improvement notation for the measure, outside of the measure. In this case, the improvement notation for both measures is positive, so if the patient is _not_ in the numerator, it represents a gap in care, and the report includes the entry.
