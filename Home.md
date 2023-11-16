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
> The `Patient` element requires the `gender` and `identifier` elements.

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
You can set minimal and maximal amount of elements in the array using `min` and `max` keywords.

**Example:**

``` edn
{:type "Patient"
 :elements {"gender" {:type "code"}
            "name"   {:type "HumanName" :min 2 :max 3}}
```
> The `Patient` element must contain 2 to 3 names. 