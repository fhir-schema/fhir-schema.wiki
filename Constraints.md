The `constraints` key defines invariants using [FHIRPath](http://hl7.org/fhirpath/N1/) expressions.

[FHIR - Constraints ](https://hl7.org/fhir/conformance-rules.html#constraints)
### Example
``` yaml
base: Patient
fqn: user-ig#1.0.0/my-fqn
url: http://example.com/my-ig/StructureDefinition/patient
constraints:
  my-constraint-1: {severity: error, expression: name.exists(use = 'nickname')}

```

#### Valid values
``` yaml
resourceType: Patient
meta:
  profile: ['http://example.com/my-ig/StructureDefinition/patient']
gender: male
name:
- {use: nickname}
```
#### Invalid values
``` yaml
resourceType: Patient
meta:
  profile: ['http://example.com/my-ig/StructureDefinition/patient']
gender: male
name:
- {use: anonymous}
```