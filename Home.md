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

## Constant values

### Fixed value
Use the `fixed` keyword to specify a value that must exactly match the value of this element in the data, if present. 

**Example:**

``` edn
{:type "Patient"
 :elements {"gender" {:type "code" :fixed "male"}
            "name"   {:type "HumanName" :fixed {"family" "John"}}
```
> The `Patient` element has a fixed `gender` set to "male" and a `name` defined as an object with only one field, `family`, having the value "John".

### Pattern value

Use the `pattern` keyword to specify a value that each occurrence of the element in the instance shall follow - that is.

**Example:**

``` edn
{:type "Patient"
 :elements {"gender" {:type "code" :pattern "male"}
            "name"   {:type "HumanName" :pattern {"family" "John"}}
```

> The `Patient` element has a fixed `gender` set to "male" and a `name` defined as an object that must contain the field `family` with the value "John".