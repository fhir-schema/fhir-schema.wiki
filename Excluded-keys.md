To exclude specific fields, use the `excluded` key to list the fields that should be omitted from the base.

### Example
We're customizing the Patient resource. The `gender` and `name.family` fields is explicitly excluded.

``` yaml
base: Patient
fqn: user-ig#1.0.0/my-fqn
url: http://example.com/my-ig/StructureDefinition/patient
excluded: [gender]
elements:
  name:
    excluded: [family]

```
#### Valid values

``` yaml
resourceType: Patient
meta:
  profile: ['http://example.com/my-ig/StructureDefinition/patient']
name:
- {use: nickname}
```

### Invalid values

``` yaml
resourceType: Patient
meta:
  profile: ['http://example.com/my-ig/StructureDefinition/patient']
gender: male
```

``` yaml
resourceType: Patient
meta:
  profile: ['http://example.com/my-ig/StructureDefinition/patient']
name:
- {family: text}
```