
### Example

``` yaml
elements:
  generalPractitioner:
    refers: [Organization, Practitioner]
    type: Reference
    array: true
```

### Valid values

``` yaml
generalPractitioner: {reference: Practitioner/1}
```

``` yaml
generalPractitioner: {reference: Organization/1}
```

### Invalid values

``` yaml
generalPractitioner: {reference: Patient/1}
```
