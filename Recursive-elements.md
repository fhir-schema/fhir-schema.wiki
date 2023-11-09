
### Example
``` yaml
base: Questionnaire
fqn: user-ig#1.0.0/my-questionnaire
url: http://example.com/my-ig/StructureDefinition/questionnaire
elements:
  item:
    elements:
      text: {type: string}
      item:
        elementReference: [user-ig#1.0.0/my-questionnaire, elements, item]
```
#### Valid values
``` yaml
resourceType: Questionnaire
meta:
  profiles: ['http://example.com/my-ig/StructureDefinition/questionnaire']
item:
- text: '1'
  item:
  - text: '1.1'
```

#### Invalid values

``` yaml
resourceType: Questionnaire
meta:
  profiles: ['http://example.com/my-ig/StructureDefinition/questionnaire']
item:
- text: '1'
  item:
  - unknown: '1.1'
```