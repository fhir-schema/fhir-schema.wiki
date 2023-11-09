The `required` key describes the elements that are mandatory

### Example

``` yaml
required: [family]
elements:
  family: {type: string}
  given:  {type: string, array: true}
```
> The schema mandates a `family` field and allows an optional `given` field, which is an array of strings
#### Valid values

``` yaml
family: text
```

``` yaml
family: text
given: [text, text]
```

### Invalid values

``` yaml
given: [text, text]

# Family field not present
```