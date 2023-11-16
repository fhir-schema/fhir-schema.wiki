
## Definition

The **Element** is a fundamental component of the **FHIR Schema**, allowing for the definition of various **FHIR** data types:

- primitive types _(string, boolean, integer, etc.)_
- complex types _(Address, HumanName, etc.)_
- resources _(Patient, Encounter, Practitioner, etc.)_

**Example:**

``` yaml
type: Patient
```

> An element constrained by the Patient resource structure.


## Nested elements

The **Element** can describe nested elements.

**Example:**

``` yaml
type: Patient
elements:
  gender: {type: code}
  name:   {type: HumanName}
```
> The `Patient` element defines `gender` and `name` elements.

## Element cardinality

An element can restrict the cardinality of an element within the limits of the base type, with the following restrictions:

- A required element cannot become optional (`1..1` cannot change to `0..1`)
- A scalar element cannot become an array (`0..1` cannot change to `0..*`)


### Required elements

Use the `required` keyword to define an **Element** that must be present in the data.

**Example:**

``` yaml
type: Patient
required: [gender, identifier]
elements:
  gender: {type: code}
  name:   {type: HumanName}
```
> The `Patient` element requires the `gender` and `identifier` elements.

### Excluded elements

To exclude element, use the `excluded` key to list the elements that should be omitted.

**Example:**
``` yaml
type: Patient
excluded: [name, generalPractitioner]
elements:
  gender: {type: code}
  name:   {type: HumanName}
```
> The `Patient` element has the `name` and `generalPractitioner` elements excluded.

### Array cardinality
You can set minimal and maximal amount of elements in the array using `min` and `max` keywords.

**Example:**
``` yaml
type: Patient
elements:
  gender: {type: code}
  name:   {type: HumanName, min: 2, max: 3}
```
> The `Patient` element must contain 2 to 3 names. 