A choice element is used to define a field that allows multiple data types but restricts the input to only one type.

[FHIR - Choice of Datatypes](https://build.fhir.org/formats.html#choice)

### Example
The deceased property can be specified as either a boolean (deceasedBoolean) or a dateTime (deceasedDateTime). 
``` yaml
elements:
  deceased:
    choices: [deceasedBoolean deceasedDateTime]
  deceasedBoolean:  {choiceOf: deceased, type: boolean}
  deceasedDateTime: {choiceOf: deceased, type: dateTime}
```

#### Valid values

``` yaml
deceasedBoolean: true
```

``` yaml
deceasedDateTime: '2017-01-01T00:00:00.000Z'
```

#### Invalid values

``` yaml
deceasedBoolean: true
deceasedDateTime: '2017-01-01T00:00:00.000Z'
```

``` yaml
deceasedCode: "text"
```