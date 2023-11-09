### Example
``` yaml
elements:
  gender:
    type: code
    binding: {valueSet: 'http://hl7.org/fhir/ValueSet/administrative-gender', strength: required}
```

#### Valid values
``` yaml
gender: male
```
``` yaml
gender: female
```
#### Invalid values
``` yaml
gender: x
```