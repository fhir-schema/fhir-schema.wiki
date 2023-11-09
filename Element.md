
## Definition

The **Element** is a fundamental component of the **FHIR Schema**, allowing for the definition of various **FHIR** data types:

- primitive types _(string, boolean, integer, etc.)_
- complex types _(Address, HumanName, etc.)_
- resources _(Patient, Encounter, Practitioner, etc.)_

#### Example

``` yaml
type: Patient
```

> An element constrained by the Patient resource structure


## Nested elements

The **Element** can describe nested elements

#### Example

``` yaml
type: Patient
elements:
  gender: {type: code}
  name:   {type: HumanName}
```

## Element cardinality

An element can restrict the cardinality of an element within the limits of the base type, with the following restrictions

- A required element cannot become optional (`1..1` cannot change to `0..1`)
- A scalar element cannot become an array (`0..1` cannot change to `0..*`)

### Required element
TODO

### Excluded element
TODO

### Array cardinality
TODO

#### Example

``` yaml
type: Patient
required: [gender, identifier]
excluded: [generalPractitioner]
elements:
  gender: {type: code}
  name:   {type: HumanName, min: 2, max: 3}
```
> The Patient element requires `gender` and `identifier` elements, excludes `generalPractitioner`, and allows for 2-3 instances of `name`.
