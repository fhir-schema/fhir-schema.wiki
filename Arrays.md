You can define arrays with the `array` key.

### Example

```yaml
array: true
type: integer
```

#### Valid values

```yaml
[]

[1, 2]
```

#### Invalid values

```yaml
[1, "2"]

8
```

## Array cardinality

You can set minimal and maximal amount of elements in the array using `min` and
`max` keywords.

### Example

```yaml
elements:
  given:
    array: true
    type: string
    min: 2
    max: 4
```

#### Valid values

```yaml
given: ["a", "b"]

given: ["a", "b", "c"]

given: ["a", "b", "c", "d"]
```

#### Invalid values

```yaml
given: ["a"]

given: ["a", "b", "c", "d", "e"]
```
