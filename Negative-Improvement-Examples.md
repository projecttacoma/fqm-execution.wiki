A [measure’s improvement notation](http://hl7.org/fhir/us/cqfmeasures/2021May/StructureDefinition-measure-cqfm-definitions.html#Measure.improvementNotation) determines whether an increase or decrease in score is the preferred result of the gaps in care calculation. For a negative improvement measure, patients in the numerator are considered in the calculation.

The following two examples show the output from `fqm-execution`'s gaps in care calculation for measure bundles published in the Connectathon GitHub repository. These examples are both negative improvement measures.

## Gaps in Care Calculation Output for EXM506 Measure

### CLI Command
```
fqm-execution -o gaps -m /path/to/EXM506/measure/bundle.json -p /path/to/EXM506/numerator/patient/bundle.json > reports.json
```

### JSON Output

## Gaps in Care Calculation Output for ___ Measure

### CLI Command
```
fqm-execution -o gaps -m /path/to/EXM___/measure/bundle.json -p /path/to/EXM___/numerator/patient/bundle.json > reports.json
```

### JSON Output