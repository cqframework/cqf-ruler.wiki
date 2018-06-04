This walkthrough builds on the [Quality Measure Evaluation Walkthrough](Quality-Measure-Evaluation-Walkthrough), using the same patient:

[Patient-1153](http://ec2-52-41-179-209.us-west-2.compute.amazonaws.com/cqf-ruler/baseDstu3/Patient/Patient-1153)


And the same BCS Measure Evaluation Result:

[BCS Measure Evaluation](http://ec2-52-41-179-209.us-west-2.compute.amazonaws.com/cqf-ruler/baseDstu3/Measure/measure-bcs/$evaluate-measure?patient=Patient-1153&periodStart=2017-01&periodEnd=2017-12)


Consider another Preventive Care and Screening Measure:

[Cervical Cancer Screening](http://ec2-52-41-179-209.us-west-2.compute.amazonaws.com/cqf-ruler/baseDstu3/Measure/measure-ccs)


Here again, the Measure resource identifies CQL expressions that define the population criteria for the measure:

[Initial Population](https://github.com/cqframework/hedis-ig/blob/master/pages/cql/ccs-logic.cql#L97)


[Numerator](https://github.com/cqframework/hedis-ig/blob/master/pages/cql/ccs-logic.cql#L247)


In this measure, the numerator is looking for a cervical cytology test. Again, the measure uses a value set to identify known codes identifying cervical cytology tests or procedures. Note the use of a "grouping" value set here:

[Cervical Cytology Valueset](http://ec2-52-41-179-209.us-west-2.compute.amazonaws.com/cqf-ruler/baseDstu3/ValueSet/2.16.840.1.113883.3.464.1004.1208)

It is a best-practice in value set development to draw codes from a single code system, rather than multiple code systems, and then use a "grouping" value set to bring multiple code systems together.

The query for DiagnosticReport for this patient in the Cervical Cytology value set returns results:

[Diagnostic Report in Cervical Cytology Valueset](http://ec2-52-41-179-209.us-west-2.compute.amazonaws.com/cqf-ruler/baseDstu3/DiagnosticReport?patient=Patient-1153&code:in=2.16.840.1.113883.3.464.1004.1208)


As a result, the patient is in the numerator, as shown in the result of the CCS evaluation:


[CCS Measure Evaluation](http://ec2-52-41-179-209.us-west-2.compute.amazonaws.com/cqf-ruler/baseDstu3/Measure/measure-ccs/$evaluate-measure?patient=Patient-1153&periodStart=2017-01&periodEnd=2017-12)


Both of these measures, BCS and CCS, are "Preventive Care and Screening" measures, as indicated with the "topic" element in each Measure. We can search for all measures in this category:


[Preventive Care and Screening Measures](http://ec2-52-41-179-209.us-west-2.compute.amazonaws.com/cqf-ruler/baseDstu3/Measure?topic:text=Preventive%20Care%20and%20Screening)

Which is what the $care-gaps operation does:

[Care Gaps Operation](http://ec2-52-41-179-209.us-west-2.compute.amazonaws.com/cqf-ruler/baseDstu3/Measure/$care-gaps?patient=Patient-1153&topic=Preventive%20Care%20and%20Screening&periodStart=2017-01&periodEnd=2017-12)

The result of this operation is a document containing an entry for each Measure where the patient is, according to the improvement notation for the measure, outside of the measure. In this case, the improvement notation for both measures is positive, so if the patient is _not_ in the numerator, it represents a gap in care, and the report includes the entry.
