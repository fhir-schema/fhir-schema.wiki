When defining an object with specific fields, use the `elements` key.

### Example

``` yaml
elements:
  family: {type: string}
  given:  {type: string, array: true}
```
> The object defines two string fields: `family` and `given` as an array

#### Valid values
``` yaml
family: text
```
``` yaml
family: text
given: [text, text]

```
#### Invalid values

``` yaml
myfield: text

# The `myfield` entry is  invalid because it is not an allowed field within the schema
```

``` yaml
unknown: text
given: [text, text]

# The `myfield` entry is  invalid because it is not an allowed field within the schema
```

## Nested elements

You can also nest elements into each other.

### Example

```yaml
elements:
  name: {type: string}
  contact:
    elements:
      name: {type: string}
      relation: {type: string}
```

### Valid value

```yaml
name: "John"
contact:
  name: "Dana"
  relation: "wife"
```

### Invalid value

```yaml
name: "John"
contact: "Dana"
```
