# Element

The **Element** is a fundamental component of the **FHIR Schema**, allowing for the definition of various **FHIR** data types:

- primitive types _(string, boolean, integer, etc.)_
- complex types _(Address, HumanName, etc.)_
- resources _(Patient, Encounter, Practitioner, etc.)_

**Example:**

``` edn
{:type "Patient"}
```

> An element constrained by the Patient resource structure.


## Nested elements

The **Element** can describe nested elements.

**Example:**

``` edn
{:type "Patient"
 :elements {"gender" {:type "code"}
            "name"   {:type "HumanName"}}
```
> The `Patient` element defines `gender` and `name` elements.

## Element cardinality

Cardinality rules limit the number of times an element can be repeated. Each element inherits its cardinality from the parent type.

The cardinality restriction of the parent type has the following limitations:

- A required element cannot become optional (`1..1` cannot change to `0..1`)
- A scalar element cannot become an array (`0..1` cannot change to `0..*`)


### Required elements

Use the `required` keyword to define elements that must be present in the data.

**Example:**
``` edn
{:type "Patient"
 :required #{"gender" "identifier"}
 :elements {"gender" {:type "code"}
            "name"   {:type "HumanName"}}
```
> The `Patient` element requires the `gender` and `identifier` fields.

### Excluded elements

Use the `excluded` keyword to define elements that must not be present in the data.

**Example:**

``` edn
{:type "Patient"
 :excluded #{"gender" "identifier"}
 :elements {"gender" {:type "code"}
            "name"   {:type "HumanName"}}
```

> The `Patient` element has the `gender` and `identifier` elements excluded.

### Array cardinality
Use the `min` and `max` keywords to set the allowed number of elements.

**Example:**

``` edn
{:type "Patient"
 :elements {"gender" {:type "code"}
            "name"   {:type "HumanName" :min 2 :max 3}}
```
> The `Patient` resource must contain 2 to 3 names. 

## Constant value

### Fixed values
Use the `fixed` keyword to specify a value that must exactly match the value of this element in the data, if present. 

**Example:**

``` edn
{:type "Patient"
 :elements {"gender" {:type "code" :fixed "male"}
            "name"   {:type "HumanName" :fixed {"family" "John"}}
```
> A fixed value of `gender` equal to "male" and a `name` that must contain only one field, `family`, equal to "John".

### Pattern value

Use the `pattern` keyword to specify a value that each occurrence of the element in the data shall follow - that is.

**Example:**

``` edn
{:type "Patient"
 :elements {"gender" {:type "code" :pattern "male"}
            "name"   {:type "HumanName" :pattern {"use" "usual"}}
```

>  A fixed value of `gender` equal to "male" and a `name` that must contain a `use` field equal to "usual".

## Coded values

To define an element with a fixed set of coded values, use the `binding` keyword. Specify the value set (`valueSet`) and the degree of conformance (`strength`).

This keyword can be specified on types such as:
- code
- Coding
- CodeableConcept

**Example:**

``` edn
{:type "Patient"
 :elements {"gender" {:binding {:valueSet "http://hl7.org/fhir/ValueSet/administrative-gender"
                                :strength "required"}}
```
> The patient's `gender` must necessarily correspond to a value from the `administrative-gender` value set.


## Choice elements 

The elements have a choice of more than one datatype for their content.

### Allowed datatypes

To restrict the allowed data types, it is necessary to describe an element that enumerates the allowed fields.

``` edn
{:type "Patient"
 :elements {"deceased" {:choices ["deceasedBoolean"]}
```
> Choice element with the name `deceased` limited to one type `boolean`



