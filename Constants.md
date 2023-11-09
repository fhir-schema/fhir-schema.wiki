There are 2 ways to declare data invariants.

## Fixed

If you want a value to have the exact predefined value, you can use `fixed`
option.

### Example

```yaml
elements:
  system: { type: string, fixed: foo }
```

#### Valid value

```yaml
system: foo
```

#### Invalid value

```yaml
system: not-foo
```

## Pattern

`pattern` key behaves exactly like [ElementDefinition.pattern][fhir-pattern] in FHIR.

[fhir-pattern]: https://build.fhir.org/elementdefinition-definitions.html#ElementDefinition.pattern_x_

### Example

```yaml
elements:
  coding:
    pattern: { system: s, code: c }
```

#### Valid values

```yaml
coding: { system: s, code: c }

coding: { system: s, code: c, name: some-name }
```

#### Invalid values

```yaml
coding: { code: c }

# no system value

coding: { system: the-system, code: c }

# wrong value of system
```
